---
title: 'Two-factor sign-in with Spring Boot and React'
description: An overview of how I added authenticator-app (TOTP) two-factor sign-in to a project - the Spring side, the React side and its QR code, how I'd open it up to every user, and what I'd improve next.
pubDate: 2026-12-16
tags: [Java, Spring Boot, Spring Security, React, Security]
draft: true
---

Multi-factor authentication is one of those things I've used every day for years and never really thought about. You scan a QR code, an app gives you six digits every thirty seconds, and somehow the server knows which six digits are right. When it came to building it myself, it **really** intimidated me. The RFCs are dense, the blog posts I found were either "just install this library" or a wall of cryptography.

What finally got me over the line was working through it with Claude into something I could actually understand, then asking "why?" about every piece until I could explain it back. That's the version of this I want to share: not a line-by-line tutorial, but an overview of how it fits together.

All the code is in the deli project repo, as with my [Spring Security post](/blog/opinionated-spring-security/):

[deli-project](https://github.com/ABaulderstone/deli-project)

## Who gets it

The CRM has three roles: `EDITOR` (staff who edit the catalogue), `ADMIN` (the client) and `MAINTAINER` (me, on support). Right now only the maintainer needs a second factor. That account can do everything, and it's the one I sign into from wherever I happen to be, so it's the one I most want to protect. I'll come back to opening it up to everyone later.

## How TOTP works, in one paragraph

This was the bit that clicked first. When you set up an authenticator app, the server and the app agree on a random **secret**. From then on, both sides take the current time, divide it into 30-second **steps** (seconds since 1970, divided by 30), run an HMAC of the step number keyed with the secret, and chop the result down to six digits. Nothing is sent between your phone and the server; they just both do the same maths on the same clock. If the six digits you type match the ones the server works out, you have the secret, which means you have the phone.

That's it. The QR code is just a way of getting the secret onto the phone without typing it.

## The Spring side

### Two steps, two cookies

The sign-in flow from the Spring Security post issues an access token and a refresh token as `HttpOnly` cookies. For the maintainer, a correct password doesn't get you those yet:

```java
if (user.getRole() == Role.MAINTAINER) {
    boolean enrolled = mfaService.isEnabled(user.getId());
    MfaPendingTokens.Purpose purpose = enrolled ? Purpose.VERIFY : Purpose.SETUP;
    cookies.setMfaPending(response, pendingTokens.issue(user.getId(), purpose));
    return ResponseEntity.ok(LoginResponse.of(
            enrolled ? Status.MFA_REQUIRED : Status.MFA_SETUP_REQUIRED));
}
```

Instead, `/auth/login` sets a short-lived `mfa_pending` cookie: a JWT that lasts five minutes and only proves the password step passed. It carries a purpose (`VERIFY` if two-factor is already set up, `SETUP` if this is the first sign-in), so a token for one can't be used for the other.

The part I'm happiest with is that it's signed with a key **derived** from the main JWT secret, not the secret itself. So if someone takes a pending token and tries to use it as an access token, the signature check fails. Half-signed-in can never be mistaken for signed in.

The three MFA endpoints (`/auth/mfa/setup`, `/confirm` and `/verify`) are `permitAll` in the filter chain, because the user doesn't have a session yet. Each one checks the pending cookie itself, and CSRF still applies to all of them.

### Setting it up

1. **`/setup`** makes a 160-bit random secret, stores it **encrypted**, and returns it as an `otpauth://` URI (the thing the QR code holds) plus the raw secret for typing in by hand.
2. **`/confirm`** takes a code from the app. If it matches, two-factor is switched on, the user is signed in, and they get ten one-time **recovery codes**.

Until it's confirmed the setup is pending, so scanning the code and wandering off doesn't lock anyone out.

A couple of choices that came straight out of asking "why?":

- **The secret is encrypted (AES-GCM), not hashed.** My instinct was to hash it like a password, but the server needs the actual secret to work out the current code, so a hash is no use. GCM also authenticates the value, so a tampered secret fails to decrypt rather than producing wrong codes.
- **Recovery codes _are_ hashed.** They're only ever compared, never recomputed, so they can be stored like passwords. They're random, so a fast SHA-256 is fine; there's nothing to brute force.

### Checking a code

`/verify` accepts a code from the app or an unused recovery code. The checks that matter:

- **Clock drift**: it accepts the current step and one either side, because phones and servers are never perfectly in sync.
- **No replays**: it remembers the last step that was accepted and refuses anything at or before it, so a code someone saw over your shoulder is already dead.
- **Guessing**: six digits is only a million options, so five wrong codes in a row locks checking for 15 minutes. The failure count has to survive the request failing, so the transaction uses `noRollbackFor`, and the row is locked while it's checked so parallel guesses can't race the counter.
- **Constant-time comparison** with `MessageDigest.isEqual`, so response times don't leak how many digits were right.

I didn't use a TOTP library in the end. Claude helped a lot here and the algorithm is about 20 lines of `javax.crypto`, and it's tested against the test vectors in the RFC, which felt better than trusting a dependency I didn't understand.

### Local development

Needing my phone every time I signed into a local CRM got old fast, so in the `dev` profile only there's a fixed code (`000000`) that's accepted alongside real ones. Because a fixed code anywhere else would be a disaster, there's a guard that refuses to start the app in any other profile if that property is set at all, and a test that fails if the `@Profile("dev")` annotation is ever removed.

## The React side

The CRM's login page reads the status from `/auth/login` and routes to one of two pages:

- `MFA_REQUIRED` goes to `/login/two-factor`: a single code field, with a toggle to use a recovery code instead.
- `MFA_SETUP_REQUIRED` goes to `/login/two-factor/setup`: scan a QR code, type a code, save your recovery codes.

### The QR code

The only new package was [`react-qr-code`](https://www.npmjs.com/package/react-qr-code), which renders a QR code as an SVG:

```tsx
<div className="rounded-lg bg-white p-3">
  <QRCode
    value={setup.data.otpauthUri}
    size={168}
    role="img"
    aria-label="QR code for your authenticator app"
  />
</div>
```

It's drawn in the browser on purpose. A lot of tutorials point you at a "QR code API" that returns an image, which means sending the user's secret to a third party in a URL. The white background is there because the CRM has a dark mode, and some scanners struggle with a light-on-dark code.

Under the QR code, a "Can't scan it?" `<details>` shows the secret split into groups of four, for typing in by hand.

### The small things

- The code input has `inputMode="numeric"` and `autoComplete="one-time-code"`, so phones show a number pad and password managers can offer to fill it.
- Codes are validated with Zod before they're sent (six digits, spaces stripped, or a recovery code like `abcde-fghij`), and server errors land on the same field.
- Recovery codes are shown once, with a copy button, and you have to tick "I've saved these" before you can carry on, because there's no getting them back.
- If the five-minute pending cookie expires mid-setup, the page says so and links back to sign in, rather than showing a generic error.

## Opening it up to every user

The good news is the data model is already per user: there's a `user_mfa` row keyed by user id, and nothing in `MfaService` knows about roles. The only role-specific line is the `if` in the login controller. To scale it out, I'd:

1. **Replace the role check with a policy.** Something like `mfaPolicy.requires(user)`: true if the user has turned it on, or if their role demands it. That keeps "the maintainer must" while letting anyone opt in, and makes "admins must too" a one-line change.
2. **Add self-service setup from a signed-in profile page.** The current setup endpoints hang off the pending cookie, because the maintainer is forced to enrol before they can sign in. An opt-in user is already signed in, so they'd need versions that use the session instead, and should ask for the password again first so a borrowed laptop can't enrol its own phone.
3. **Let users turn it off and regenerate recovery codes**, again behind the password and a current code.
4. **Give admins a reset.** With more users, someone _will_ lose their phone and their recovery codes. An admin should be able to clear another user's two-factor so they re-enrol on next sign-in, with an email to that user and an audit log entry.
5. **Give a grace period when a role starts requiring it**, so a policy change doesn't lock out everyone at once: a banner for a week, then enforcement.

## Potential improvements

- **Passkeys.** Recent versions of Spring Security have WebAuthn support built in, and passkeys are both easier for users and phishing resistant, which TOTP isn't: a convincing fake login page can ask for your six digits and use them straight away. I'd like to offer them alongside TOTP.
- **Email notifications** when two-factor is turned on or a recovery code is used, so an account owner finds out if it wasn't them.
- **Encryption key rotation.** Today, changing the encryption key makes every stored secret unreadable. Storing a key id alongside each secret would let old and new keys live side by side while secrets are re-encrypted.
- **"Remember this device"** for 30 days, as a signed cookie, so the maintainer isn't reaching for a phone on every sign-in from the same machine.
- **Lockout tuning.** A per-account lockout means someone who already has the password could keep locking the real user out. That's a pretty narrow threat (they'd need the password first), but per-IP limits on the verify endpoint would narrow it further.

## Wrapping up

None of the individual pieces here are complicated, which is the thing I'd tell anyone who's as intimidated by this as I was. The difficulty is that the knowledge is spread across RFCs, OWASP cheat sheets and a lot of half-right blog posts, and the consequences of misunderstanding any one of them are invisible until they aren't. Having Claude pull it together, and then interrogating it until I understood every line, turned a feature I'd been putting off into one I'd happily build again.

As always, the full code is in the [repo](https://github.com/ABaulderstone/deli-project), and if you'd like to know more about any of it, [get in touch](/contact/).
