---
title: 'Breaking @Transactional on purpose: the Spring gotchas that bit me'
description: A hands-on tour of the ways Spring's @Transactional silently fails - no transaction, self-invocation, checked exceptions, swallowed exceptions, objects created with new, side effects before commit and @Async - each shown with a failing test and the fix.
pubDate: 2026-12-13
tags: [Java, Spring Boot, Transactions, Testing]
draft: false
---

When I was learning Spring Boot, `@Transactional` was one of those magical annotations you throw on a method and stop thinking about. Put it on, everything inside is "all or nothing", job done. It was a while before I realised how many ways it can **silently fail**. There's no exception and no warning; your end to end and integration tests pass (unless you're very carefully checking edge cases) but something inside the transaction wasn't rolled back.

It was a real pain point for me, hopefully this will help you avoid some of the real head scratcher bugs I ran into. In my first ever tech job I was taught the best way to fix a bug is to write a failing test to document it, and I've taken that into my teaching practice. The best way I've found to teach any concept is to write some obvious code, write a test that forces a failure halfway through, then fix it. So that's what this post does.

## Following along

I've put together a small project you can work through:

[Demo Repository](https://github.com/ABaulderstone/transfer_demo)

The commits mirror the gotchas - just find the right one and check out to it if you want to explore the code at that point. Instructions are in the repo readme.

The example is a tiny money transfer API. **Clients** own **accounts** with a balance, and a **transfer** moves money from one account to another. That's three writes (a `PENDING` transfer row, a debit and a credit), and they all need to succeed or fail together. Later on we add an audit log, a fee run, email notifications and background statements, and each one walks straight into a different trap. Don't worry too much about the domain; you'll recognise the same patterns in whatever you're building.

## The two rules that explain everything

I'm not going to go deep into how Spring does this under the hood - if you're really interested do some research on proxies - but two rules explain almost every bug below:

1. **The transaction only starts if the call comes from outside the bean.** Spring hands other beans a wrapper around your service, and the wrapper is what begins, commits and rolls back. Calls that don't go through that wrapper get no transaction, annotation or not.
2. **The wrapper decides commit or rollback from the exception that leaves your method.** If no exception gets out, it commits.

## Before we start: don't make your tests `@Transactional`

I've seen this used **a lot** and it makes sense initially. Spring lets you put `@Transactional` on a test class so each test rolls back at the end and the database stays clean. It's not unlike Ruby's `Database Cleaner` gem.

**It hides every bug in this post.** If the test opens a transaction first, your service joins it instead of starting its own, so broken code suddenly has a transaction it shouldn't have. And because nothing ever commits, you can't see what _would_ have been committed.

So the tests in this project aren't transactional. They empty the tables before each test and check the results with plain JDBC, which reads what's actually committed in the database:

```java
assertThat(balanceOf(from)).isEqualByComparingTo("100.00");
assertThat(rowsIn("transfers")).isZero();
```

The project also has a tiny helper, `TxProbe.log("...")`, that prints whether there's a transaction active at that line, and the name of the method that started it. It's very handy when you're trying to work out what's going on.

## Gotcha 1: no transaction at all

The simplest code you might write - I'm not going to go into every line of code so make sure you check out what's in the **starter repo** - feel free to drop me a line if something doesn't make sense.

```java
public Transfer transfer(TransferRequest request) throws InsufficientFundsException {
    Account from = accountService.get(request.fromAccountId());
    Account to = accountService.get(request.toAccountId());

    Transfer transfer = transfers.save(Transfer.pending(from, to, request.amount()));

    from.debit(request.amount());
    accounts.save(from);

    to.credit(request.amount());      // throws if the destination is frozen
    accounts.save(to);

    transfer.complete();
    return transfers.save(transfer);
}
```

The test freezes the destination account so the credit fails **after** the debit, then checks nothing changed:

```java
@Test
void aFailedTransferChangesNothing() {
    Long client = newClient("Joe Citizen");
    Long from = newAccount(client, "100.00");
    Long to = newAccount(client, "0.00");
    accountService.freeze(to);   // the credit will fail, AFTER the debit

    assertThatThrownBy(() -> transferService.transfer(new TransferRequest(from, to, new BigDecimal("30.00"))))
            .isInstanceOf(AccountFrozenException.class);

    assertThat(balanceOf(from)).as("source balance").isEqualByComparingTo("100.00");
    assertThat(balanceOf(to)).as("destination balance").isEqualByComparingTo("0.00");
    assertThat(rowsIn("transfers")).as("transfer rows").isZero();
}
```

```text
[ERROR] TransferAtomicityTest.aFailedTransferChangesNothing [source balance]
expected: 100.00
 but was: 70.00
```

The API returned a perfectly reasonable 422, and **30 dollars left the source account and arrived nowhere**.

Spring Data's repository methods are transactional themselves, so with nothing around them, **each `save` commits on its own**. The transaction log makes it really clear:

```text
Creating new transaction with name [SimpleJpaRepository.save]   ← PENDING transfer
Committing JPA transaction
Creating new transaction with name [SimpleJpaRepository.save]   ← the debit
Committing JPA transaction
                                                                ← credit throws, nothing to roll back
```

**The fix** is the one everyone knows:

```java
@Transactional
public Transfer transfer(TransferRequest request) throws InsufficientFundsException {
   // ...
}
```

Now there's one transaction started by `transfer`, every repository call joins it, and the exception rolls the lot back. Easy. Now let's break it.

## Gotcha 2: calling your own method

A new requirement: a batch endpoint. Check the repo for all of the code.

Post a list of transfers, run each one independently, and keep each transfer all or nothing on its own. We already have a `transfer` method that works, so the obvious thing is to loop over it **in another method inside the same service class**:

```java
public List<BatchItemResult> transferAll(List<TransferRequest> requests) {
    List<BatchItemResult> results = new ArrayList<>();
    for (TransferRequest request : requests) {
        try {
            Transfer transfer = transfer(request);   // same class, so this.transfer(...)
            results.add(BatchItemResult.completed(transfer.getId()));
        } catch (InsufficientFundsException | RuntimeException e) {
            results.add(BatchItemResult.failed(e.getMessage()));
        }
    }
    return results;
}
```

The test sends three transfers out of account A, with the middle one going to a frozen account. Only the 10 and the 5 should leave A:

```java
class BatchTransferTest extends IntegrationTest {

    @Test
    void eachTransferInABatchIsAllOrNothing() throws Exception {
        Long client = newClient("Joe Citizen");
        Long a = newAccount(client, "100.00");
        Long b = newAccount(client, "0.00");
        Long frozen = newAccount(client, "0.00");
        accountService.freeze(frozen);

        mvc.perform(post("/api/transfers/batch")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {"transfers": [
                                  {"fromAccountId": %1$d, "toAccountId": %2$d, "amount": 10},
                                  {"fromAccountId": %1$d, "toAccountId": %3$d, "amount": 20},
                                  {"fromAccountId": %1$d, "toAccountId": %2$d, "amount": 5}
                                ]}
                                """.formatted(a, b, frozen)))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$[0].error").doesNotExist())
                .andExpect(jsonPath("$[1].error").value("Account " + frozen + " is frozen"))
                .andExpect(jsonPath("$[2].error").doesNotExist());

        // Only the 10 and the 5 should have left account A. The 20 must not.
        assertThat(balanceOf(a)).as("balance of A").isEqualByComparingTo("85.00");
        assertThat(balanceOf(b)).as("balance of B").isEqualByComparingTo("15.00");
        assertThat(balanceOf(frozen)).as("balance of the frozen account").isEqualByComparingTo("0.00");
        assertThat(rowsIn("transfers")).as("transfer rows").isEqualTo(2);
    }
}

```

Running this of course fails.

```text
[ERROR] BatchTransferTest.eachTransferInABatchIsAllOrNothing [balance of A]
expected: 85.00
 but was: 65.00
```

`transfer` is annotated, but it doesn't matter. Rule 1: the call came from **inside** the same class, so it never went through Spring's wrapper and the annotation was never read. The probe confirms it:

```text
[tx-probe] TransferService.transfer -> active=false, name=null
```

### The first instinct (that doesn't work)

My first instinct when I hit this was "sure, I'll put `@Transactional` on `transferAll` too". It seems like a sensible solution and when you're more or less presented `@Transactional` as magic it feels like it should work. Now there's **one** transaction for the whole batch, the middle transfer's exception gets caught by our own `catch` before Spring ever sees it, and the batch happily commits the debit for the failed transfer along with everything else

### The fix

Make the call come from outside. Move the loop into its own bean:

```java
@Service
public class BatchTransferService {

    private final TransferService transferService;

    public BatchTransferService(TransferService transferService) {
        this.transferService = transferService;
    }

    // Deliberately NOT @Transactional: each transfer gets its own transaction
    public List<BatchItemResult> transferAll(List<TransferRequest> requests) {
        List<BatchItemResult> results = new ArrayList<>();
        for (TransferRequest request : requests) {
            try {
                Transfer transfer = transferService.transfer(request);
                results.add(BatchItemResult.completed(transfer.getId()));
            } catch (InsufficientFundsException | RuntimeException e) {
                results.add(BatchItemResult.failed(e.getMessage()));
            }
        }
        return results;
    }
}
```

Now each `transferService.transfer(...)` goes through the wrapper, gets its own transaction, and the failed one rolls back on its own. The `catch` here is fine, because by the time the exception reaches it, that transfer has **already been rolled back**.

The same applies to **private methods**: `@Transactional` on a `private` method is always ignored, because it can only ever be called from inside its own class. Some IDEs will warn you about it. Spring won't.

If the boundary genuinely needs to be inside a method (say, committing an import every 500 rows), have a look at `TransactionTemplate`, which lets you start a transaction in code. The starter repo has an exercise on it.

## Gotcha 3: checked exceptions commit

This is one of those historical quirks that everyone has to put up with here. The idea is that checked exceptions are an expected business outcome and need to be dealt with, so they don't roll back a transaction. Whereas runtime exceptions represent an unforeseen error and do.

We talked about the wrapper or proxy object earlier. It works a bit like this **this isn't real code, it's a simplified version**

```java

class TransferService$$SpringCGLIB$$0 extends TransferService {

    private TransferService target;            // real object
    private PlatformTransactionManager txManager;

    @Override
    public Transfer transfer(TransferRequest request) throws InsufficientFundsException {
        TransactionStatus tx = txManager.getTransaction(definitionFrom(@Transactional));  // begin, or join
        try {
            Transfer result = target.transfer(request);   // actual method running
            txManager.commit(tx);
            return result;
        } catch (Throwable e) {
            if (rollbackRulesSay(e)) txManager.rollback(tx);
            else txManager.commit(tx);                    // checked exception commits... really
            throw e;
        }
    }
}
```

`InsufficientFundsException` is a checked exception (it extends `Exception`). That's a perfectly defensible Java design; running out of money is an expected outcome the caller should be forced to handle. Remember the transfer saves the `PENDING` row **before** the debit:

```java
@Test
void notEnoughMoneyLeavesNoTrace() {
    Long client = newClient("Joe Citizen");
    Long from = newAccount(client, "5.00");
    Long to = newAccount(client, "0.00");

    assertThatThrownBy(() -> transferService.transfer(new TransferRequest(from, to, new BigDecimal("10.00"))))
            .isInstanceOf(InsufficientFundsException.class);

    // The PENDING transfer row was written before the debit failed. It must not survive.
    assertThat(rowsIn("transfers")).as("transfer rows").isZero();
}
```

```text
[ERROR] InsufficientFundsTest.notEnoughMoneyLeavesNoTrace [transfer rows]
expected: 0
 but was: 1
```

And the log:

```text
Creating new transaction with name [TransferService.transfer]
Participating in existing transaction
Participating in existing transaction
Participating in existing transaction
Committing JPA transaction                 ← with a checked exception in flight
```

There **was** a transaction, and the exception **did** leave the method. Spring committed anyway, because by default it only rolls back on unchecked exceptions (`RuntimeException` and `Error`). That rule is a hangover from the old EJB days, and almost everyone finds it surprising now.

**The fix**, at its simplest:

```java
@Transactional(rollbackFor = InsufficientFundsException.class)
public Transfer transfer(TransferRequest request) throws InsufficientFundsException {
    //..
}
```

That works, but it's fragile. Someone could forget the rollBackFor.

Personally I'd rather make domain exceptions extend `RuntimeException` so the default does the right thing, and that's what most modern Spring codebases do. Whatever you choose, **have a test that checks the database after a failure**.

## Gotcha 4: caught and not rethrown

This is the most common one I see in real code, because the `catch` block gives you a false sense of security.

The requirement: keep a record of failed transfers with a `FAILED` status, and still return a 422. So we catch the failure, mark the transfer, and return it.
(Check the repo for the full code)

```java
@Transactional(rollbackFor = InsufficientFundsException.class)
public Transfer transfer(TransferRequest request) {
    Account from = accountService.get(request.fromAccountId());
    Account to = accountService.get(request.toAccountId());

    Transfer transfer = transfers.save(Transfer.pending(from, to, request.amount()));

    try {
        from.debit(request.amount());
        accounts.save(from);

        to.credit(request.amount());      // throws if the destination is frozen
        accounts.save(to);

        transfer.complete();
    } catch (InsufficientFundsException | AccountFrozenException e) {
        transfer.fail(e.getMessage());    // keep a record for operations
    }
    return transfers.save(transfer);
}
```

If we just tested the API layer everything looks to be passing.

```java

class TransfersApiTest extends IntegrationTest {

    @Test
    void transfersAndReadsBack() throws Exception {
        Long client = newClient("Joe Citizen");
        Long from = newAccount(client, "100.00");
        Long to = newAccount(client, "0.00");

        mvc.perform(post("/api/transfers")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {"fromAccountId": %d, "toAccountId": %d, "amount": 25.50}
                                """.formatted(from, to)))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.status").value("COMPLETED"));

        mvc.perform(get("/api/transfers/1"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.amount").value(25.50));
    }

    @Test
    void aFrozenDestinationIsA422() throws Exception {
        Long client = newClient("Joe Citizen");
        Long from = newAccount(client, "100.00");
        Long to = newAccount(client, "0.00");
        accountService.freeze(to);

        mvc.perform(post("/api/transfers")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {"fromAccountId": %d, "toAccountId": %d, "amount": 10}
                                """.formatted(from, to)))
                .andExpect(status().isUnprocessableContent())
                .andExpect(jsonPath("$.title").value("Transfer rejected"))
                .andExpect(jsonPath("$.detail").value("Account " + to + " is frozen"));
    }

    @Test
    void notEnoughMoneyIsA422() throws Exception {
        Long client = newClient("Joe Citizen");
        Long from = newAccount(client, "5.00");
        Long to = newAccount(client, "0.00");

        mvc.perform(post("/api/transfers")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {"fromAccountId": %d, "toAccountId": %d, "amount": 10}
                                """.formatted(from, to)))
                .andExpect(status().isUnprocessableContent());
    }
}
```

The endpoint returns a 422 with a nice error message, exactly as specified. From the outside everything looks right, but remember our earlier test.

```java
@Test
void aFailedTransferChangesNothing() {
    Long client = newClient("Joe Citizen");
    Long from = newAccount(client, "100.00");
    Long to = newAccount(client, "0.00");
    accountService.freeze(to);   // the credit will fail, AFTER the debit

    assertThatThrownBy(() -> transferService.transfer(new TransferRequest(from, to, new BigDecimal("30.00"))))
            .isInstanceOf(AccountFrozenException.class);

    assertThat(balanceOf(from)).as("source balance").isEqualByComparingTo("100.00");
    assertThat(balanceOf(to)).as("destination balance").isEqualByComparingTo("0.00");
    assertThat(rowsIn("transfers")).as("transfer rows").isZero();
}
```

```text
[ERROR] TransferAtomicityTest.aFailedTransferChangesNothing [source balance]
expected: 100.00
 but was: 70.00
```

The money has moved.

Rule 2: nothing left the method, so Spring saw a normal return and committed: the `FAILED` row, sure, but also the debit that happened before the credit failed. Notice the `rollbackFor` from the last gotcha is still sitting there doing nothing. Rollback rules only apply to exceptions that actually get out.

**The fix** is to stop catching. Let the exception leave `transfer`, and deal with it at the edges: an `@ExceptionHandler` for the 422, and the batch loop from Gotcha 1, which catches outside the transaction. I like to leave a comment for the next person:

```java
/**
 * Moves money between two accounts, all or nothing.
 * Failures leave this method as exceptions, so the transaction rolls back.
 * Don't catch them in here: a caught exception means a commit.
 */
@Transactional(rollbackFor = InsufficientFundsException.class)
public Transfer transfer(TransferRequest request) throws InsufficientFundsException {
    //...
}
```

But we still need that record of failed attempts. Which leads to...

## Gotcha 5: the audit log that only records successes

Even though this is a small example app "show me every attempt to move money out of this account" is a pretty reasonable expectation of anything dealing with money. In general the idea of Auditing or recording things changing within our application is pretty common. So let's add an `AuditService`, and this time we've learned our lesson: catch, record, **rethrow**.

```java
@Transactional(rollbackFor = InsufficientFundsException.class)
public Transfer transfer(TransferRequest request) throws InsufficientFundsException {
    try {
        Transfer transfer = moveMoney(request); // check the repo for this.
        audit.record(request.fromAccountId(), request.toAccountId(), request.amount(),
                AuditOutcome.SUCCEEDED, "Transfer " + transfer.getId());
        return transfer;
    } catch (InsufficientFundsException | RuntimeException e) {
        audit.record(request.fromAccountId(), request.toAccountId(), request.amount(),
                AuditOutcome.FAILED, e.getMessage());
        throw e;
    }
}
```

`AuditService.record` has a plain `@Transactional`. The test makes a transfer fail and checks the audit log:

```java
class AuditTest extends IntegrationTest {

    @Autowired
    TransferService transferService;

    @Test
    void aSuccessfulTransferIsAudited() throws Exception {
        Long client = newClient("Joe Citizen");
        Long from = newAccount(client, "100.00");
        Long to = newAccount(client, "0.00");

        transferService.transfer(new TransferRequest(from, to, new BigDecimal("30.00")));

        mvc.perform(get("/api/audit").param("accountId", from.toString()))
                .andExpect(jsonPath("$.length()").value(1))
                .andExpect(jsonPath("$[0].outcome").value("SUCCEEDED"))
                .andExpect(jsonPath("$[0].detail").value("Transfer 1"));
    }

    @Test
    void aFailedTransferIsAuditedEvenThoughItRolledBack() {
        Long client = newClient("Joe Citizen");
        Long from = newAccount(client, "100.00");
        Long to = newAccount(client, "0.00");
        accountService.freeze(to);

        assertThatThrownBy(() -> transferService.transfer(new TransferRequest(from, to, new BigDecimal("30.00"))))
                .isInstanceOf(AccountFrozenException.class);

        // The transfer rolled back...
        assertThat(balanceOf(from)).isEqualByComparingTo("100.00");
        assertThat(rowsIn("transfers")).isZero();
        // ...but the record of the attempt survived.
        assertThat(jdbc.queryForList("SELECT outcome, detail FROM audit_log"))
                .as("audit rows")
                .containsExactly(Map.of("outcome", "FAILED", "detail", "Account " + to + " is frozen"));
    }
}
```

```text
[ERROR] AuditTest.aFailedTransferIsAuditedEvenThoughItRolledBack
[audit rows]
Expecting actual:
  []
to contain exactly (and in same order):
  [{"detail"="Account 2 is frozen", "outcome"="FAILED"}]
```

The transfer rolled back, which is correct. But the `FAILED` row went with it. By default `@Transactional` **joins** whatever transaction is already running, so the audit write was part of the transfer's transaction and got rolled back with it. We've built an audit log that only records the attempts that succeeded, which is the exact opposite of what we wanted.

**The fix** is `REQUIRES_NEW`, which means "always start a brand new transaction, even if one's running". But be careful: success and failure need **different** settings.

```java
// Joins the caller's transaction. If the caller rolls back, this row goes with it,
// which is right: the transfer didn't happen after all.
@Transactional
public void recordSuccess(Long fromAccountId, Long toAccountId, BigDecimal amount, String detail) {
    repo.save(new AuditEntry(fromAccountId, toAccountId, amount, AuditOutcome.SUCCEEDED, detail));
}

// Its own transaction, which commits independently, so the row survives the rollback.
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void recordFailure(Long fromAccountId, Long toAccountId, BigDecimal amount, String detail) {
    repo.save(new AuditEntry(fromAccountId, toAccountId, amount, AuditOutcome.FAILED, detail));
}
```

If you slap `REQUIRES_NEW` on success too, you'll eventually log a `SUCCEEDED` row for something that was later rolled back (the fee run in the next section does exactly that).

`REQUIRES_NEW` isn't free, either. While it runs, the thread is holding **two** database connections: the paused outer one and the new one. The finished repo has a test that shrinks the connection pool to one and shows the thread waiting forever for a connection that only it can release. In production that looks like a pile of requests timing out under load.

## Gotcha 6: objects created with `new`

Next up, an advice fee run: charge a fee from every account a client holds. **All or nothing**; a half-charged client is a complaint. A fee run has some state of its own, so it's a little class created per run, with `@Transactional` on its `run()` method:

```java
public class FeeRun {
    // ...fields and constructor

    @Transactional(rollbackFor = InsufficientFundsException.class)
    public List<Long> run() throws InsufficientFundsException {
        for (Account account : accounts.findByClientIdOrderByIdAsc(clientId)) {
            Transfer fee = transferService.transfer(
                    new TransferRequest(account.getId(), request.feeAccountId(), request.amountPerAccount()));
            transferIds.add(fee.getId());
        }
        return List.copyOf(transferIds);
    }
}
```

```java
public List<Long> chargeClient(Long clientId, FeeRunRequest request) throws InsufficientFundsException {
    clientService.get(clientId);
    return new FeeRun(transferService, accounts, clientId, request).run();
}
```

The test freezes the client's second account, so the second fee fails after the first succeeds:

```java
package com.example.transfers.fees;

class FeeRunTest extends IntegrationTest {

    @Test
    void chargesEveryAccountOfTheClient() throws Exception {
        Long adviser = newClient("Adviser Practice");
        Long feeAccount = newAccount(adviser, "0.00");
        Long client = newClient("Joe Citizen");
        Long first = newAccount(client, "100.00");
        Long second = newAccount(client, "50.00");

        mvc.perform(post("/api/clients/{id}/fee-run", client)
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {"feeAccountId": %d, "amountPerAccount": 10}
                                """.formatted(feeAccount))) // $10 per account
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.transferIds.length()").value(2));

        assertThat(balanceOf(first)).isEqualByComparingTo("90.00");
        assertThat(balanceOf(second)).isEqualByComparingTo("40.00");
        assertThat(balanceOf(feeAccount)).isEqualByComparingTo("20.00");
    }

    @Test
    void aFeeRunIsAllOrNothing() throws Exception {
        Long adviser = newClient("Adviser Practice");
        Long feeAccount = newAccount(adviser, "0.00");
        Long client = newClient("Ada Lovelace");
        Long first = newAccount(client, "100.00");
        Long second = newAccount(client, "50.00");
        accountService.freeze(second);   // the second fee will fail, after the first succeeded

        mvc.perform(post("/api/clients/{id}/fee-run", client)
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {"feeAccountId": %d, "amountPerAccount": 10}
                                """.formatted(feeAccount)))
                .andExpect(status().isUnprocessableContent());

        assertThat(balanceOf(first)).as("first account").isEqualByComparingTo("100.00");
        assertThat(balanceOf(feeAccount)).as("fee account").isEqualByComparingTo("0.00");
        assertThat(rowsIn("transfers")).as("transfer rows").isZero();
        // The SUCCEEDED audit row for the first fee rolled back with the run (it joined
        // the transaction). Only the FAILED row, written with REQUIRES_NEW, is left.
        assertThat(jdbc.queryForList("SELECT outcome FROM audit_log ORDER BY id", String.class))
                .as("audit outcomes")
                .containsExactly("FAILED");
    }
}
```

```text
[ERROR] FeeRunTest.aFeeRunIsAllOrNothing [first account]
expected: 100.00
 but was: 90.00
```

The API returned 422, and the client was charged anyway. `new FeeRun(...)` is a plain Java object. Spring never created it, so there's no wrapper and nobody ever reads that annotation. It's just decoration. Each fee is its own transaction, and the first one is already committed by the time the second fails.

**The fix:** start the transaction on a bean method, and let the plain object run inside it.

```java
@Transactional(rollbackFor = InsufficientFundsException.class)
public List<Long> chargeClient(Long clientId, FeeRunRequest request) throws InsufficientFundsException {
    clientService.get(clientId);
    return new FeeRun(transferService, accounts, clientId, request).run();
}
```

Take the annotation off `FeeRun` too, so it doesn't mislead anyone. Each `transferService.transfer(...)` now joins the fee run's transaction, and one failure rolls back every fee.

## Gotcha 6: the email for a transfer that never happened

The requirement: email the client when a transfer completes. It seems sensible to call the notification service right at the end of `transfer`, after the audit row:

```java
Transfer transfer = moveMoney(request);
audit.recordSuccess(request.fromAccountId(), request.toAccountId(), request.amount(),
        "Transfer " + transfer.getId());
notifications.transferCompleted(transfer.getFrom().getClient().getEmail(),
        transfer.getId(), transfer.getAmount());
return transfer;
```

It's the last line, so it looks safe. But `transfer` also runs **inside** the fee run's transaction now:

```java
class NotificationTest extends IntegrationTest {

    @Autowired
    TransferService transferService;

    @Autowired
    FeeService feeService;

    @Autowired
    FakeEmailSender emailSender;

    @BeforeEach
    void clearSentEmails() {
        emailSender.clear();
    }

    @Test
    void aCompletedTransferSendsAnEmail() throws Exception {
        Long client = newClient("Joe Citizen");
        Long from = newAccount(client, "100.00");
        Long to = newAccount(client, "0.00");

        transferService.transfer(new TransferRequest(from, to, new BigDecimal("30.00")));

        assertThat(emailSender.sent())
                .containsExactly(new Email("joe.citizen@example.com", "Transfer 1 of $30.00 completed"));
    }

    @Test
    void noEmailForAFeeRunThatRolledBack() {
        Long feeAccount = newAccount(newClient("Adviser Practice"), "0.00");
        Long client = newClient("Joe Citizen");
        newAccount(client, "100.00");
        Long second = newAccount(client, "50.00");
        accountService.freeze(second); // the first fee succeeds, the second fails, the run rolls back

        assertThatThrownBy(
                () -> feeService.chargeClient(client, new FeeRunRequest(feeAccount, new BigDecimal("10.00"))))
                .isInstanceOf(AccountFrozenException.class);

        assertThat(emailSender.sent()).as("emails sent").isEmpty();
    }
}
```

```text
[ERROR] NotificationTest.noEmailForAFeeRunThatRolledBack [emails sent]
Expecting empty but was: [Email[to=joe.citizen@example.com, subject=Transfer 1 of $10.00 completed]]
```

The first fee's email went out, the second fee failed, the whole run rolled back, and Joe has an email about a fee that was never charged. **The database rolls back. Emails don't.** Same goes for messages to a queue, calls to other services, files, caches: anything outside the database belongs after the commit.

**The fix:** publish an event instead, and listen for it after the commit.

```java
// In TransferService: nothing is sent yet
events.publishEvent(new TransferCompleted(transfer.getId(),
        transfer.getFrom().getClient().getEmail(), transfer.getAmount()));
```

```java
// In NotificationService: only runs if the transaction commits
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void on(TransferCompleted event) {
    emailSender.send(new Email(event.clientEmail(),
            "Transfer " + event.transferId() + " of $" + event.amount() + " completed"));
}
```

If the transaction rolls back, the event is thrown away. In the fee run, both emails wait for the outer fee run's transaction, not each individual transfer.

A couple of things that caught me out with these listeners:

- **If there's no transaction when you publish, the listener never runs.** Silently, of course.
- **Database writes inside an `AFTER_COMMIT` listener get lost** unless they use `REQUIRES_NEW`. The listener still _looks_ like it's in a transaction, but that transaction has already committed and nothing will commit it again.
- **If the listener throws, nobody hears about it.** The transfer's already committed and the exception just gets logged.

## Gotcha 7: `@Async` leaves the transaction behind

The last one. Generating an account statement might be slow, so the API returns **202 Accepted** with a `PENDING` statement straight away, and a background thread does the work:

```java
@Transactional
public Statement request(Long accountId) {
    Account account = accountService.get(accountId);
    Statement statement = statements.save(Statement.pending(account));
    generator.generate(statement.getId());   // @Async: returns at once
    return statement;
}
```

```java
@Async
public void generate(Long statementId) {
    Statement statement = statements.findById(statementId).orElseThrow(...);
    // ...save one StatementLine per transfer, then...
    String addressedTo = statement.getAccount().getClient().getName();
    statement.complete(addressedTo, forAccount.size(), totalIn, totalOut);
    statements.save(statement);
}
```

The test polls until the statement is `COMPLETED`, and gives up after five seconds:

```text
org.awaitility.core.ConditionTimeoutException:
expected: "COMPLETED"
 but was: "PENDING" within 5 seconds.
```

The real error is buried in the log, on a different thread:

```text
ERROR [task-1] SimpleAsyncUncaughtExceptionHandler : Unexpected exception occurred invoking async method
org.hibernate.LazyInitializationException: Could not initialize proxy [Account#1] - no session
```

Spring keeps the current transaction attached to the **thread**. `@Async` runs the work on a different one, which starts with no transaction at all. So each statement line committed on its own, then loading the client's name caused an error because the original session holding that information was closed (one of the downsides of Lazy Loading). The database ends up with **half a statement**, stuck on `PENDING` forever, and the HTTP request returned 202 long ago, so nobody gets told.

There's a second, sneakier bug hiding in there too. The background thread can start **before** `request` has committed, so sometimes it can't even find the `PENDING` statement yet. Undefined behaviour like this is a real nightmare to solve

**The fix** is three annotations, each doing one job:

```java
// In StatementService.request: publish instead of calling the generator
events.publishEvent(new StatementRequested(statement.getId()));
```

```java
@Async                                                          // run on a background thread...
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT) // ...after request() commits...
@Transactional(propagation = Propagation.REQUIRES_NEW)          // ...in a transaction of its own
public void generate(StatementRequested event) {
    //... see the repo for full generation code
}
```

Waiting for the commit fixes the race, `@Async` keeps the request fast, and the new transaction means the lines and the `COMPLETED` status commit together or not at all. (Spring insists on `REQUIRES_NEW` here: plain `@Transactional` on a transactional event listener stops the app from starting. That's because of the lost write from the previous section.)

Also worth knowing: `@Async` follows the same rules as `@Transactional`. Call it from the same class, on a private method or on an object you created with `new`, and it just runs synchronously on the caller's thread, without any warning.

## The cheat sheet

| You see                                            | Suspect                                                                                                             |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Partial writes after an exception                  | No transaction (calling your own method, private method, `new`, `@Async`), checked exception, or a caught exception |
| A row you wrote in a `catch` block is missing      | It joined a transaction that then rolled back. `REQUIRES_NEW`                                                       |
| `UnexpectedRollbackException`                      | A method that joined your transaction failed, and you caught it inside the same transaction                         |
| `LazyInitializationException ... no session`       | Code running outside a transaction, often on another thread                                                         |
| An email or message for something that rolled back | Side effect inside the transaction. `AFTER_COMMIT` listener                                                         |
| A background job that silently never finished      | A `void @Async` method threw, and it was only logged                                                                |

The best way to debug this is to turn on transaction logging

```properties
logging.level.org.springframework.orm.jpa.JpaTransactionManager=DEBUG
```

If you see several `Creating new transaction with name [SimpleJpaRepository.save]` lines in a row, there's no transaction around your code.

## Wrapping up

What makes these pitfalls dangerous is that they don't throw errors; you find them in production if you're looking hard enough, or as remediation for some kind of customer complaint.

The habit that catches them is simple: **write a test that forces a failure halfway through, then check what's actually in the database.** Not what the API returned, and not through a `@Transactional` test that rolls everything back anyway.

If you're learning Spring, grab the starter repo and break things. It's a lot more fun than memorizing a list.
