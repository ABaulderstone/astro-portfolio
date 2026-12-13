---
title: 'Spring Security for a SPA: an opinionated take'
description: How I set up Spring Security for a React CRM - JWTs in HttpOnly cookies, rotating refresh tokens with reuse detection, stateless double submit CSRF, and one frontend API client that hides the retries and refreshes - built up test by test.
pubDate: 2026-12-13
tags: [Java, Spring Boot, Spring Security, React, Testing]
draft: true
---

Spring Security really feels like a legacy hold over; its defaults assume a server rendered app with sessions and login forms, so you have to configure a lot to use it with an API. It's incredibly powerful but very daunting to figure out what you need to turn off, and how to configure things to work with an SPA.

Most tutorials I've come across for "Spring Boot + React auth" use the same shortcuts: `csrf.disable()`, put a JWT in `localStorage`, add an `Authorization` header to every request, done. It works, and it's easy to teach, but it's not robust enough for a real application. It ends up doing a disservice to the people trying to learn; I've had a couple people I mentor absolutely eviscerated in interviews for choices they copied from a online tutorial.

This post is where I've landed after **several** attempts at getting Spring security right. It's opinionated. You might disagree with some of it, and that's fine - but every choice here is pinned down by a test, so at least you'll know exactly what each piece is supposed to do.

## The project

All of the code comes from a project I've been building for a local deli:

[deli-project](https://github.com/ABaulderstone/deli-project)

It has three parts: a Spring Boot API, a React CRM where staff manage the catalogue, and an Astro storefront. The CRM lives on `crm.*` and the API on `api.*`, so they're different origins. That detail ends up mattering a lot.

I'm not going to go through every line - check out the repo for the full code. Want to know more about anything? Shoot me a message.

## My opinions, up front

1. **Tokens live in `HttpOnly` cookies**, not `localStorage`. JavaScript can't read them, so an XSS bug can't walk off with a session.
2. **Going stateless doesn't mean you can turn CSRF off.** If the browser sends your credentials automatically (and cookies do), you need CSRF protection.
3. **Access tokens are short and stateless. Refresh tokens are long and stateful.** The refresh token is where you want state.
4. **Deny by default.** A new endpoint should be locked until you open it, not the other way around.
5. **Test security over real HTTP**, against a running server, with real cookies.
6. **The frontend handles all of this in one place.** No component should ever know what a CSRF token is.

## The filter chain

Here's the whole security configuration, trimmed down a little:

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
            .csrf(csrf -> csrf
                    .csrfTokenRepository(csrfTokenRepository())
                    .csrfTokenRequestHandler(new CsrfTokenRequestAttributeHandler())
                    .sessionAuthenticationStrategy(new NullAuthenticatedSessionStrategy())
                    .ignoringRequestMatchers("/auth/login", "/auth/refresh"))
            .cors(cors -> cors.configurationSource(corsConfigurationSource()))
            .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .exceptionHandling(ex -> ex
                    .authenticationEntryPoint(authEntryPoint)
                    .accessDeniedHandler(accessDeniedHandler))
            .authorizeHttpRequests(auth -> auth
                    .requestMatchers("/auth/login", "/auth/forgot-password", "/auth/reset-password",
                            "/auth/confirm-recovery-email", "/auth/refresh", "/auth/logout")
                    .permitAll()
                    .requestMatchers(HttpMethod.GET, "/auth/csrf").permitAll()
                    // GET only, so a write endpoint added under /public can never become anonymous by accident
                    .requestMatchers(HttpMethod.GET, "/public/**").permitAll()
                    .requestMatchers("/error").permitAll()
                    .anyRequest().hasRole("EDITOR"))
            .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)
            .addFilterAfter(csrfCookieFilter, BasicAuthenticationFilter.class);
            // ... security headers

    return http.build();
}
```

If that looks like a wall of config, it is. That's my biggest gripe with Spring Security: the lambda DSL reads nicely once you know it, but nothing about it tells you **why** a line is there, or what breaks if you remove it. The CSRF block in particular is three lines that each fixed a real bug. We'll get to those.

## Testing over real HTTP

Before any of the interesting stuff, a word on how the tests work, because every section below leans on them.

There's no `@WithMockUser` and no `MockMvc` in the backend tests. Every integration test boots the app on a random port and sends real requests with RestAssured. A small `RequestBuilder` adds whatever credentials a test needs:

```java
public RequestBuilder withCsrf() {
    CsrfToken token = this.csrfTokenRepository.generateToken(new MockHttpServletRequest());
    requestSpecBuilder
            .addCookie("XSRF-TOKEN", token.getToken())
            .addHeader("X-XSRF-TOKEN", token.getToken());
    return this;
}

public RequestBuilder withJwt(User user) {
    String accessToken = this.jwtService.generateAccessToken(user);
    requestSpecBuilder.addCookie("access_token", accessToken);
    return this;
}

/** A validly signed JWT whose role claim is {@code role}, which need not be a real {@code Role}. */
public RequestBuilder withJwtForRole(String role) {
    requestSpecBuilder.addCookie("access_token", this.accessTokenFactory.createWithRole(role));
    return this;
}
```

So a test reads like `spec().withJwt(admin).withCsrf().build().post(...)`. It's a little slower than mocking the security context, but `@WithMockUser` skips the exact parts I want to test: the JWT filter, the cookies, the CSRF check and the error handlers. I don't test everything with Rest Assured but I want to ensure that I test a couple of workflows in any domain with it so that if I break auth I know fast.

## Deny by default

My first version of the config ended with `.anyRequest().authenticated()`. That's what most examples use, and it seems sensible - you're signed in, you can use the API.

The problem is that "authenticated" and "staff" aren't the same thing. The plan is for the storefront's build to get its own credential down the track, with a `SITE_BUILD` role. With `authenticated()`, that credential could read and write the whole catalogue. Nobody would notice until it mattered.

A validly signed JWT with a made-up role stands in for it in the tests:

```java
class DefaultAccessIT extends IntegrationTestSuite {

    private static final String NON_STAFF_ROLE = "SITE_BUILD";

    @Test
    void nonStaffPrincipal_listCategories_returns403() {
        spec().withJwtForRole(NON_STAFF_ROLE)
                .build()
                .when().get("/categories")
                .then()
                .statusCode(403)
                .body(matchesJsonSchemaInClasspath("schemas/problem-detail.json"))
                .body("type", endsWith("/problems/access-denied"));
    }

    @Test
    void nonStaffPrincipal_currentUser_returns403NotServerError() {
        spec().withJwtForRole(NON_STAFF_ROLE)
                .build()
                .when().get("/users/current")
                .then()
                .statusCode(403)
                .body(matchesJsonSchemaInClasspath("schemas/problem-detail.json"))
                .body("type", endsWith("/problems/access-denied"));
    }

    // ...
}
```

With `authenticated()` these got 200s, and `/users/current` threw a 500 because it assumed the principal was a real user. Swapping to `.anyRequest().hasRole("EDITOR")` fixed them all. `EDITOR` is the lowest staff role, and a role hierarchy means `ADMIN` and `MAINTAINER` have it too:

```java
@Bean
static RoleHierarchy roleHierarchy() {
    return RoleHierarchyImpl.withDefaultRolePrefix()
            .role("MAINTAINER").implies("ADMIN")
            .role("ADMIN").implies("EDITOR")
            .build();
}
```

Finer rules go on the endpoints as `@PreAuthorize` annotations, and I wrap those in my own annotations (`@CanManageCatalog`, `@CanManageUsers`) so the rule lives in one place instead of a magic string (something I've always disliked about @PreAuthorize)

## Errors happen before your controller advice

This one catches a lot of people. Spring Security runs as a chain of servlet **filters**, before the request ever reaches a controller. So your`@RestControllerAdvice` never sees an authentication failure. Instead you get Spring's default error response, which looks nothing like the rest of your API.

The fix is to give the filter chain its own `AuthenticationEntryPoint` (for 401s) and `AccessDeniedHandler` (for 403s) that write the same RFC 9457 problem details as everything else. And there's a detail in the access denied handler that the whole frontend ends up relying on:

```java
@Override
public void handle(HttpServletRequest request, HttpServletResponse response,
        AccessDeniedException accessDeniedException) throws IOException {
    // CSRF failures (missing or mismatched token) arrive here too, as AccessDeniedException
    // subclasses. Give them their own type so the client can tell them from a real denial.
    if (accessDeniedException instanceof CsrfException) {
        problems.write(problems.create(ProblemType.CSRF_TOKEN_INVALID,
                "Send the XSRF-TOKEN cookie value in the X-XSRF-TOKEN header. "
                        + "GET /auth/csrf issues a token."),
                request, response);
        return;
    }
    problems.write(problems.create(ProblemType.ACCESS_DENIED,
            "You do not have permission to access this resource"), request, response);
}
```

Out of the box, a bad CSRF token and "you're not allowed to do that" are both just a 403. A client can't tell them apart, so it can't safely retry either. A stale CSRF token is something the client can fix on its own; a permission denial isn't. These tests pin the difference:

```java
class CsrfProtectionIT extends IntegrationTestSuite {

    @Test
    void missingToken_returns403CsrfTokenInvalid() {
        spec().withJwt(createAdmin())
                .build()
                .body(Map.of("name", "Dairy"))
                .when().post("/categories")
                .then()
                .statusCode(403)
                .body("type", endsWith("/problems/csrf-token-invalid"));

        assertThat(getTestFixture().getCategoryFactory().repoEmpty()).isTrue();
    }

    @Test
    void headerNotMatchingCookie_returns403CsrfTokenInvalid() {
        spec().withJwt(createAdmin())
                .build()
                .cookie("XSRF-TOKEN", "the-cookie-value")
                .header("X-XSRF-TOKEN", "a-different-value")
                .body(Map.of("name", "Dairy"))
                .when().post("/categories")
                .then()
                .statusCode(403)
                .body("type", endsWith("/problems/csrf-token-invalid"));

        assertThat(getTestFixture().getCategoryFactory().repoEmpty()).isTrue();
    }

    @Test
    void validTokenButNoPermission_returns403AccessDenied() {
        // CSRF passes, authorization fails: must NOT look like a CSRF problem, or a client would retry it
        spec().withJwtForRole("SITE_BUILD").withCsrf()
                .build()
                .body(Map.of("name", "Dairy"))
                .when().post("/categories")
                .then()
                .statusCode(403)
                .body("type", endsWith("/problems/access-denied"));
    }
}
```

Notice the `repoEmpty()` checks. A status code on its own isn't enough - **check the database too**. A 403 that still created the category would be a much worse bug than a wrong status.

## Access tokens: short and stateless

When someone signs in, they get two cookies:

```java
public void setSession(HttpServletResponse response, String accessToken, String refreshToken) {
    add(response, build(ACCESS, accessToken, "/", Duration.ofMinutes(15)));
    add(response, build(REFRESH, refreshToken, "/", Duration.ofDays(7)));
}

private String build(String name, String value, String path, Duration maxAge) {
    return ResponseCookie.from(name, value)
            .httpOnly(true)
            .secure(properties.secure())
            .sameSite("Strict")
            .path(path)
            .maxAge(maxAge)
            .build()
            .toString();
}
```

Both are `HttpOnly`, `SameSite=Strict` and host-only (no `Domain`), so only `api.*` ever receives them.

The access token is a JWT that lasts 15 minutes. The `JwtAuthFilter` checks the signature, pulls out the user's id and role, and puts them in the security context. It never touches the database, which is the whole point of a JWT: the API can trust it without looking anything up.

The catch is that you **can't take a JWT back**. If someone is deactivated, their access token keeps working until it expires. That's the trade-off you make for stateless, and it's why the access token is short. Fifteen minutes is the longest a revoked user can hang around.

## Refresh tokens: long and stateful

The refresh token is where all the interesting decisions live. It lasts seven days, so it needs to be revocable, which means it lives in the database.

It's not a JWT at all, just 32 random bytes. We only store a SHA-256 hash, so a leaked database backup doesn't hand anyone a working session:

```java
public String issue(UUID userId) {
    String raw = TokenUtils.generateSecureToken();

    RefreshToken token = new RefreshToken();
    token.setUserId(userId);
    token.setTokenHash(TokenUtils.hash(raw));
    token.setExpiresAt(Instant.now().plus(REFRESH_TOKEN_TTL));
    repository.save(token);

    return raw;
}
```

The first test is the boring one, and that's fine:

```java
@Test
void issue_savesHashedTokenAndReturnsRawValue() {
    String raw = refreshTokenService.issue(userId);

    verify(repository).save(tokenCaptor.capture());
    RefreshToken saved = tokenCaptor.getValue();

    assertThat(raw).isNotBlank();
    assertThat(saved.getUserId()).isEqualTo(userId);
    assertThat(saved.getTokenHash()).isEqualTo(TokenUtils.hash(raw));
    assertThat(saved.getExpiresAt()).isAfter(Instant.now());
    assertThat(saved.getRevokedAt()).isNull();
}
```

### Rotation

Every time the CRM calls `POST /auth/refresh`, the old refresh token is revoked and a new one is issued. This is **refresh token rotation**, and the reason it's worth doing is what it lets you detect.

If a refresh token is only ever valid once, then seeing an old one again means one of two things: a bug, or someone has a copy of it. So the first version of my rule was simple - if a revoked token shows up, assume theft and revoke every session that user has.

```java
@Test
void validateAndRotate_rotatedOutsideGracePeriod_isReuseAndRevokesAllSessions() {
    revokedToken(RefreshTokenService.ROTATION_GRACE_PERIOD.plusSeconds(1), RevocationReason.ROTATED);

    assertThatThrownBy(() -> refreshTokenService.validateAndRotate(RAW))
            .isInstanceOf(TokenReuseDetectedException.class);

    verify(repository).revokeAllForUser(eq(userId), any(Instant.class), eq(RevocationReason.REUSE));
}
```

And then real life happened. Two things kept tripping it:

- **Two tabs.** Staff often have the CRM open in a couple of tabs. Leave them both for 15 minutes, come back, and both access tokens have expired. Both tabs refresh at the same moment, with the same cookie. One wins, the other presents a token that was revoked a few milliseconds ago - and gets everyone signed out for "theft".
- **A lost response.** The server rotates the token, but the response never makes it back (flaky wifi, a closed laptop lid). The browser still has the old cookie and tries it again.

Neither is an attack, so I added a 30 second grace window. Inside it, an old token just gets a 401 and nothing else is touched:

```java
@Test
void validateAndRotate_rotatedWithinGracePeriod_throwsInvalidTokenAndKeepsOtherSessions() {
    revokedToken(Duration.ofSeconds(5), RevocationReason.ROTATED);

    assertThatThrownBy(() -> refreshTokenService.validateAndRotate(RAW))
            .isInstanceOf(InvalidTokenException.class);

    verify(repository, never()).revokeAllForUser(any(), any(), any());
}
```

The grace window only makes sense for tokens that were **rotated**. A token from a session that ended on purpose (logout, password reset, an admin deactivating the account) should just be rejected, without nuking anything else. That's why every revocation records a reason, added in a migration:

```sql
ALTER TABLE refresh_tokens ADD revoked_reason NVARCHAR(20) NULL
ALTER TABLE refresh_tokens ADD CONSTRAINT ck_refresh_tokens_revoked_reason
    CHECK (revoked_reason IN ('ROTATED', 'LOGOUT', 'PASSWORD_RESET', 'REUSE', 'DEACTIVATED',
        'PASSWORD_CHANGED', 'SIGNED_OUT_ELSEWHERE'));
```

and expanded in another

A parameterised test covers every "deliberately ended" reason in one go:

```java
@ParameterizedTest
@EnumSource(value = RevocationReason.class, names = { "LOGOUT", "PASSWORD_RESET", "REUSE", "DEACTIVATED",
        "PASSWORD_CHANGED", "SIGNED_OUT_ELSEWHERE" })
void validateAndRotate_sessionAlreadyEnded_throwsInvalidTokenWithoutRevokingAgain(RevocationReason reason) {
    // well outside the grace window: these are never treated as theft
    revokedToken(Duration.ofHours(1), reason);

    assertThatThrownBy(() -> refreshTokenService.validateAndRotate(RAW))
            .isInstanceOf(InvalidTokenException.class);

    verify(repository, never()).revokeAllForUser(any(), any(), any());
}
```

There's one more case worth calling out. Rows revoked **before** the reason column existed have a `NULL` reason. I treat those as reuse, because that's how they behaved before the migration, and "safe" is the right default for anything you can't explain:

```java
@Test
void validateAndRotate_revokedBeforeReasonsExisted_isTreatedAsReuse() {
    revokedToken(Duration.ofSeconds(5), null);

    assertThatThrownBy(() -> refreshTokenService.validateAndRotate(RAW))
            .isInstanceOf(TokenReuseDetectedException.class);

    verify(repository).revokeAllForUser(eq(userId), any(Instant.class), eq(RevocationReason.REUSE));
}
```

### The race

The grace window handled tabs that refresh **one after the other**. It didn't handle two requests that land at exactly the same time. The original rotation code looked like this:

1. Find the token by its hash.
2. Check it isn't revoked.
3. Revoke it and issue a new one.

Two requests can both get through step 2 before either reaches step 3. Then **both** get a valid new refresh token, which defeats the point of rotation.

This is the kind of bug you can't reason your way out of with mocks, so it got a real integration test. Two threads wait on a latch, then fire the same refresh at the same moment:

```java
@RepeatedTest(5)
void concurrentRefreshes_exactlyOneWinsAndNothingIsRevoked() throws Exception {
    String refreshToken = loginRefreshToken();
    CountDownLatch start = new CountDownLatch(1);
    Callable<Response> attempt = () -> {
        start.await();
        return refresh(refreshToken);
    };

    ExecutorService pool = Executors.newFixedThreadPool(2);
    try {
        List<Future<Response>> futures = List.of(pool.submit(attempt), pool.submit(attempt));
        start.countDown();
        List<Response> responses = List.of(futures.get(0).get(30, TimeUnit.SECONDS),
                futures.get(1).get(30, TimeUnit.SECONDS));

        List<Response> winners = responses.stream().filter(r -> r.statusCode() == 200).toList();
        List<Response> losers = responses.stream().filter(r -> r.statusCode() != 200).toList();

        assertThat(winners).as("exactly one refresh succeeds").hasSize(1);
        assertThat(losers).singleElement().satisfies(loser -> {
            assertThat(loser.statusCode()).isEqualTo(401);
            assertThat(loser.jsonPath().getString("type")).endsWith("/problems/invalid-token");
        });

        // the loser revoked nothing: the winner's new token keeps the session alive
        String winnersToken = winners.get(0).getCookie("refresh_token");
        assertThat(refresh(winnersToken).statusCode()).isEqualTo(200);
    } finally {
        pool.shutdownNow();
    }
}
```

The nice thing about this test is that it doesn't need to control the timing. Whichever way the two requests interleave, the result has to be the same: one 200, one 401, and the session survives. `@RepeatedTest(5)` just gives the bad interleavings more chances to show up.

The fix is to let the database decide who wins. Revoking is a **conditional update** that only touches the row if it's still active, and it returns how many rows it changed:

```java
@Modifying
@Query("UPDATE RefreshToken t SET t.revokedAt = :revokedAt, t.revokedReason = :reason "
        + "WHERE t.id = :id AND t.revokedAt IS NULL")
int revokeIfActive(@Param("id") UUID id, @Param("revokedAt") Instant revokedAt,
        @Param("reason") RevocationReason reason);
```

If it returns 0, someone else got there first. Only one request can ever get a 1. With all of the rules in place, here's the finished method:

```java
@Transactional(dontRollbackOn = TokenReuseDetectedException.class)
public RotatedToken validateAndRotate(String rawToken) {
    RefreshToken token = repository.findByTokenHash(TokenUtils.hash(rawToken))
            .orElseThrow(() -> new InvalidTokenException("Refresh token not recognised"));

    Instant now = Instant.now();

    if (token.getRevokedAt() != null) {
        rejectRevoked(token, now); // grace window, deliberate endings, or reuse
    }

    if (token.getExpiresAt().isBefore(now)) {
        throw new InvalidTokenException("Refresh token expired");
    }

    int revoked = repository.revokeIfActive(token.getId(), now, RevocationReason.ROTATED);
    if (revoked == 0) {
        // a concurrent request with the same token rotated it between our read and our update
        throw new InvalidTokenException("Refresh token was just used");
    }

    return new RotatedToken(token.getUserId(), issue(token.getUserId()));
}
```

And a unit test for the losing side, so a refactor can't quietly turn "lost the race" into "theft":

```java
@Test
void validateAndRotate_concurrentRotationWonTheUpdate_throwsInvalidTokenAndRevokesNothingElse() {
    RefreshToken token = activeToken();
    // another request rotated the same token between our read and our conditional update
    when(repository.revokeIfActive(eq(token.getId()), any(Instant.class), eq(RevocationReason.ROTATED)))
            .thenReturn(0);

    assertThatThrownBy(() -> refreshTokenService.validateAndRotate(RAW))
            .isInstanceOf(InvalidTokenException.class);

    verify(repository, never()).save(any());
    verify(repository, never()).revokeAllForUser(any(), any(), any());
}
```

If you read my [transactions post](/blog/spring-transactional-gotchas/), have a look at that annotation. When we detect reuse we revoke every session **and then throw**. A runtime exception rolls back the transaction by default, which would quietly undo the revocation we just made - the one thing we really want to commit. `dontRollbackOn` keeps it.

### Testing the flow end to end

The unit tests cover the rules; `PostRefreshIT` checks they hold up over HTTP, with real logins. My favourite is the reuse case, because it checks the blast radius:

```java
@Test
void afterGracePeriod_returns401AndRevokesAllSessions() {
    User user = createUser();
    String original = login(user).getCookie("refresh_token");
    String rotated = rotate(original);
    String otherDevice = login(user).getCookie("refresh_token");
    backdateRevocation(original, Duration.ofMinutes(5));

    refresh(original).then().statusCode(401)
            .body("type", endsWith("/problems/token-reuse-detected"));

    // reuse detection ends every session for the user
    refresh(rotated).then().statusCode(401);
    refresh(otherDevice).then().statusCode(401);
}
```

And its opposite, logging out on one device:

```java
@Test
void afterLogout_returns401InvalidTokenAndKeepsOtherSessions() {
    User user = createUser();
    Response thisDevice = login(user);
    String otherDevice = login(user).getCookie("refresh_token");
    spec().withCsrf()
            .build()
            .cookie("refresh_token", thisDevice.getCookie("refresh_token"))
            .when().post("/auth/logout")
            .then().statusCode(200);

    // e.g. the logout response was lost and the old cookie is still around
    refresh(thisDevice.getCookie("refresh_token")).then().statusCode(401)
            .body("type", endsWith("/problems/invalid-token"));

    refresh(otherDevice).then().statusCode(200);
}
```

`backdateRevocation` is a tiny helper that rewrites `revoked_at` in the database. Rather than sleeping for 30 seconds in a test, move the data. Your CI pipeline will thank you.

## CSRF: stateless double submit

Here's the opinion I feel most strongly about. **If your credentials are in cookies, you need CSRF protection**, whether or not you have a server side session.

CSRF works because the browser attaches cookies to a request automatically, even when another site triggered it. `SessionCreationPolicy.STATELESS` doesn't change that at all. The `csrf.disable()` in all those tutorials is only safe because they put the token in a header, which the browser **doesn't** send automatically - and they paid for that by putting it somewhere JavaScript can read.

`SameSite=Strict` on the auth cookies does most of the work in modern browsers. CSRF tokens are the second lock on the door, and they cost very little once they're set up.

The pattern is **double submit**:

1. The API sets an `XSRF-TOKEN` cookie that JavaScript **can** read.
2. On every write, the CRM copies that value into an `X-XSRF-TOKEN` header.
3. The API checks the header matches the cookie.

Another site can make your browser send the cookie, but it can't read it, so it can't put the matching value in a header. No server state needed.

Spring has this built in with `CookieCsrfTokenRepository`. It took me three goes to get it working with a SPA.

### Problem 1: the cookie never showed up

Since Spring Security 6, the CSRF token is **deferred** - it's only generated if something asks for it. In a server rendered app, the template asks for it when it renders the form. A SPA has no template, so nothing ever asks, and the cookie is never written.

The fix is a tiny filter that asks for it on every request:

```java
@Component
public class CsrfCookieFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
            FilterChain filterChain) throws ServletException, IOException {
        CsrfToken csrfToken = (CsrfToken) request.getAttribute("_csrf");

        if (csrfToken != null) {
            csrfToken.getToken();
        }
        filterChain.doFilter(request, response);
    }
}
```

Yes, that `getToken()` call that throws away its result is the entire fix. It's not exactly self documenting.

Alongside it, `CsrfTokenRequestAttributeHandler` swaps out Spring 6's default handler, which expects the header to hold a masked version of the token (protection against an attack called BREACH). The CRM sends back exactly what's in the cookie, so the plain handler is what we want.

### Problem 2: the token kept changing

Next, writes started failing at random. By default Spring **rotates** the CSRF token when a user authenticates, which is sensible for session apps. In ours it meant the token could change under the CRM while it had requests in flight, and any request carrying the old value got a 403. `NullAuthenticatedSessionStrategy` turns that off.

`GetCsrfIT` pins the result - once you have a token, it stays put:

```java
@Test
void returns204AndKeepsTheExistingToken() {
    String token = spec().build().when().get("/auth/csrf").getCookie("XSRF-TOKEN");

    Response response = spec().build().cookie("XSRF-TOKEN", token).when().get("/auth/csrf");

    assertThat(response.statusCode()).isEqualTo(204);
    // no new cookie: the token is stable, so concurrent requests never race a rotation
    assertThat(response.headers().getValues("Set-Cookie"))
            .noneMatch(header -> header.startsWith("XSRF-TOKEN="));
}
```

That `/auth/csrf` endpoint is just a cheap, anonymous `GET` that returns 204. The filter does the real work; the endpoint gives the CRM something to call when it needs a token, including on logged out pages like forgot password. It also gets a test that the token it hands out actually works:

```java
@Test
void issuedToken_isAcceptedOnAnAnonymousWrite() {
    String token = spec().build().when().get("/auth/csrf").getCookie("XSRF-TOKEN");

    // logout is anonymous-friendly and CSRF-protected: a good probe for "the token works"
    spec()
            .build()
            .cookie("XSRF-TOKEN", token)
            .header("X-XSRF-TOKEN", token)
            .when().post("/auth/logout")
            .then()
            .statusCode(200);
}
```

### Problem 3: the CRM couldn't read the cookie

Locally everything worked, because cookies ignore ports - the CRM on `:5173` can read a cookie set by the API on `:8080`. In production, the cookie belongs to `api.*` and the CRM lives on `crm.*`, so JavaScript on the CRM can't see it.

The CSRF cookie needs its `Domain` widened to the parent domain. The auth cookies **must not** be widened - they stay host-only on `api.*`. So the domain comes from config, and only the CSRF cookie uses it:

```java
@Bean
public CsrfTokenRepository csrfTokenRepository() {
    CookieCsrfTokenRepository repository = CookieCsrfTokenRepository.withHttpOnlyFalse();
    repository.setCookieCustomizer(cookie -> {
        cookie.secure(cookieProperties.secure()).sameSite("Strict");
        if (cookieProperties.csrfDomain() != null) {
            cookie.domain(cookieProperties.csrfDomain());
        }
    });
    return repository;
}
```

Every other test sets the header directly with `withCsrf()`, so none of them would notice if the cookie itself were wrong. This test checks the actual `Set-Cookie` header the browser gets:

```java
@Test
void xsrfCookie_isScopedToParentDomainSecureStrictAndReadableByScript() {
    // no XSRF-TOKEN cookie sent, so CsrfCookieFilter makes the server issue one
    Response response = spec().withJwt(getTestFixture().getUserFactory().create())
            .build()
            .when().get("/users/current");

    assertThat(response.statusCode()).isEqualTo(200);
    List<String> attributes = SetCookieHeaders.attributes(response, "XSRF-TOKEN");
    assertThat(attributes)
            .contains("Domain=deli.test", "Secure", "SameSite=Strict")
            // the SPA must read it from JavaScript
            .doesNotContain("HttpOnly");
}
```

## The CRM's API client

So far that's a lot of moving parts, and almost all of them push work onto the frontend:

- Every write needs the CSRF header, and a token has to exist first.
- A stale CSRF token means: get a new one, retry.
- Every 15 minutes requests start returning 401, which means: refresh, retry.
- Several requests can 401 at once, but you only want one refresh.
- Several **tabs** can 401 at once, and the backend will (politely) reject all but one of them.
- If the refresh fails, the session is over, and every tab needs to know.

If that logic leaks into components or hooks, you end up with refresh code copy pasted across the app, and every new feature is a new chance to get it wrong. So all of it lives in one place: `createApiClient`. Here's what a feature's API file looks like:

```ts
export const getCategories = () => api.get<CategoryResponse[]>('/categories');

export const createCategory = (
  request: CreateCategoryRequest,
): Promise<Category> => api.post<CategoryResponse>('/categories', request);

export const deleteCategory = (id: string) =>
  api.delete<void>(`/categories/${id}`);
```

That's it. No tokens, no retries, no idea that auth exists. That's the goal.

### The whole client

Here's all of it, minus the imports and the small `localStorage` wrapper behind `RefreshMarker`. The rest of this section goes through it one piece at a time, test by test.

```ts
export const CSRF_COOKIE = 'XSRF-TOKEN';
export const CSRF_HEADER = 'X-XSRF-TOKEN';
const REFRESH_LOCK = 'deli-auth-refresh';
const UNSAFE_METHODS = new Set(['POST', 'PUT', 'PATCH', 'DELETE']);

type Method = 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE';

/** When this browser last renewed the session. Shared across tabs via localStorage. */
export interface RefreshMarker {
  get(): number;
  set(timestamp: number): void;
}

export interface ApiClientOptions {
  baseUrl: string;
  fetch?: typeof fetch;
  readCookie?: (name: string) => string | undefined;
  withLock?: WithLock;
  emitAuthEvent?: (event: AuthEvent) => void;
  refreshMarker?: RefreshMarker;
  now?: () => number;
}

export interface ApiClient {
  get<T>(path: string): Promise<T>;
  post<T>(path: string, body?: unknown): Promise<T>;
  put<T>(path: string, body?: unknown): Promise<T>;
  patch<T>(path: string, body?: unknown): Promise<T>;
  delete<T>(path: string): Promise<T>;
}

export function createApiClient(options: ApiClientOptions): ApiClient {
  const { baseUrl } = options;
  const doFetch: typeof fetch =
    options.fetch ?? ((input, init) => fetch(input, init));
  const read = options.readCookie ?? readCookie;
  const lock = options.withLock ?? withLock;
  const emit = options.emitAuthEvent ?? emitAuthEvent;
  const marker = options.refreshMarker ?? localStorageMarker();
  const now = options.now ?? Date.now;

  let csrfInFlight: Promise<void> | null = null;
  let renewalInFlight: Promise<void> | null = null;

  const send = async (
    method: Method,
    path: string,
    body?: unknown,
  ): Promise<Response> => {
    const headers: Record<string, string> = { Accept: 'application/json' };
    if (body !== undefined) headers['Content-Type'] = 'application/json';
    if (UNSAFE_METHODS.has(method)) {
      const token = read(CSRF_COOKIE);
      if (token) headers[CSRF_HEADER] = token;
    }
    try {
      return await doFetch(baseUrl + path, {
        method,
        headers,
        credentials: 'include',
        body: body === undefined ? undefined : JSON.stringify(body),
      });
    } catch (error) {
      throw ApiError.network(error);
    }
  };

  const fetchCsrfToken = (): Promise<void> => {
    csrfInFlight ??= (async () => {
      const response = await send('GET', '/auth/csrf');
      if (!response.ok) throw await toApiError(response);
    })().finally(() => {
      csrfInFlight = null;
    });
    return csrfInFlight;
  };

  const renewSession = (requestSentAt: number): Promise<void> => {
    renewalInFlight ??= lock(REFRESH_LOCK, async () => {
      // someone renewed after this request went out: the retry will carry the new cookie
      if (marker.get() > requestSentAt) return;

      const response = await send('POST', '/auth/refresh');
      if (response.ok) {
        marker.set(now());
        return;
      }
      if (response.status >= 500) throw await toApiError(response);
      // 400 (no refresh cookie) or 401 (expired, revoked, reused): the session is over
      emit('session-ended');
      throw new SessionExpiredError();
    }).finally(() => {
      renewalInFlight = null;
    });
    return renewalInFlight;
  };

  const parseBody = async <T>(response: Response): Promise<T> => {
    if (response.status === 204) return undefined as T;
    const text = await response.text();
    return (text ? JSON.parse(text) : undefined) as T;
  };

  const request = async <T>(
    method: Method,
    path: string,
    body?: unknown,
  ): Promise<T> => {
    const unsafe = UNSAFE_METHODS.has(method);
    if (unsafe && !read(CSRF_COOKIE)) await fetchCsrfToken();

    let sentAt = now();
    let response = await send(method, path, body);

    if (response.status === 403 && unsafe) {
      const error = await toApiError(response);
      if (error.type !== 'csrf-token-invalid') throw error; // a real denial: never retry
      await fetchCsrfToken();
      sentAt = now();
      response = await send(method, path, body);
    }

    if (response.status === 401 && !path.startsWith('/auth/')) {
      await renewSession(sentAt);
      response = await send(method, path, body);
    }

    if (!response.ok) throw await toApiError(response);
    return parseBody<T>(response);
  };

  return {
    get: (path) => request('GET', path),
    post: (path, body) => request('POST', path, body),
    put: (path, body) => request('PUT', path, body),
    patch: (path, body) => request('PATCH', path, body),
    delete: (path) => request('DELETE', path),
  };
}

export const api = createApiClient({
  baseUrl: import.meta.env.VITE_API_URL ?? '',
});
```

`request` is the whole story in under thirty lines: make sure there's a CSRF token, send, fix a stale token once, fix an expired session once, and give up with an `ApiError` if it still fails.

### Built for testing

Look at the top of `createApiClient`. Everything that touches the outside world (the network, cookies, cross-tab locks, `localStorage`, even the clock) comes in through `ApiClientOptions`, and falls back to the real thing when it isn't passed. The app uses the defaults (`api` at the bottom only passes `baseUrl`); the tests pass in fakes. It's the same dependency injection idea Spring is built on, just with function arguments instead of annotations.

The test file has a small fake server that queues responses per route and records every call:

```ts
beforeEach(() => {
  server = fakeServer();
  cookies = { 'XSRF-TOKEN': 'token-1' };
  clock = 1_000;
  emitAuthEvent = vi.fn();
  api = createApiClient({
    baseUrl: 'http://api.test',
    fetch: server.fetch,
    readCookie: (name) => cookies[name],
    withLock: withTabLock,
    emitAuthEvent,
    refreshMarker: marker,
    now: () => ++clock,
  });
});
```

`cookies` is a plain object, so a test can change the "browser's" cookies halfway through, like a real server response would.

### CSRF, handled

Writes send whatever is in the cookie **right now**. Never cache it - the backend or another tab can change it at any time:

```ts
it('reads the CSRF cookie fresh for every write', async () => {
  server.on('DELETE /categories/1', empty(204));

  await api.delete('/categories/1');
  cookies['XSRF-TOKEN'] = 'token-2';
  await api.delete('/categories/1');

  expect(server.calls.map((call) => call.headers['X-XSRF-TOKEN'])).toEqual([
    'token-1',
    'token-2',
  ]);
});
```

With no cookie yet, the client fetches one first - and three writes at once share a single fetch:

```ts
it('shares one token fetch between concurrent writes', async () => {
  delete cookies['XSRF-TOKEN'];
  server
    .on('GET /auth/csrf', () => {
      cookies['XSRF-TOKEN'] = 'fresh';
      return new Response(null, { status: 204 });
    })
    .on('POST /a', empty(204));

  await Promise.all([api.post('/a'), api.post('/a'), api.post('/a')]);

  expect(server.count('GET /auth/csrf')).toBe(1);
});
```

And this is where the separate problem type from earlier pays off. A `csrf-token-invalid` is retried once with a fresh token; an `access-denied` is never retried:

```ts
it('on 403 csrf-token-invalid, fetches a new token and retries once', async () => {
  server
    .on(
      'POST /categories',
      problem(403, 'csrf-token-invalid'),
      json(201, { ok: true }),
    )
    .on('GET /auth/csrf', () => {
      cookies['XSRF-TOKEN'] = 'token-2';
      return new Response(null, { status: 204 });
    });

  await expect(api.post('/categories', { name: 'Cheese' })).resolves.toEqual({
    ok: true,
  });

  expect(server.calls.map((call) => call.key)).toEqual([
    'POST /categories',
    'GET /auth/csrf',
    'POST /categories',
  ]);
  expect(server.calls[2].headers['X-XSRF-TOKEN']).toBe('token-2');
});

it('never retries a real permission denial', async () => {
  server.on('POST /categories', problem(403, 'access-denied'));

  await expect(api.post('/categories')).rejects.toMatchObject({
    type: 'access-denied',
  });
  expect(server.calls.map((call) => call.key)).toEqual(['POST /categories']);
});
```

You might be nervous about retrying a `POST`. It's safe here because both a 401 and a CSRF 403 are rejected by the filter chain **before any handler runs**. Nothing was written, so there's nothing to write twice.

### Refreshes, handled

The basic case: a 401 means refresh, then retry.

```ts
it('on 401, refreshes the session and retries', async () => {
  server
    .on(
      'GET /categories',
      problem(401, 'authentication-required'),
      json(200, []),
    )
    .on('POST /auth/refresh', empty(200));

  await expect(api.get('/categories')).resolves.toEqual([]);

  expect(server.calls.map((call) => call.key)).toEqual([
    'GET /categories',
    'POST /auth/refresh',
    'GET /categories',
  ]);
});
```

When a page loads the dashboard, it fires off several requests at once. After a coffee break they'll all 401 together, and we want **one** refresh, not five:

```ts
it('refreshes once for several requests that 401 together', async () => {
  let released = false;
  server
    .on('GET /categories', () =>
      released ? json(200, [])() : problem(401, 'authentication-required')(),
    )
    .on('POST /auth/refresh', () => {
      released = true;
      return new Response(null, { status: 200 });
    });

  await Promise.all([
    api.get('/categories'),
    api.get('/categories'),
    api.get('/categories'),
  ]);

  expect(server.count('POST /auth/refresh')).toBe(1);
});
```

Within a tab, that's a shared promise: the first 401 starts the refresh and everyone else awaits it. Across tabs it needs a bit more, because tabs don't share memory - but they **do** share cookies. Here's `renewSession` from the client again:

```ts
const renewSession = (requestSentAt: number): Promise<void> => {
  renewalInFlight ??= lock(REFRESH_LOCK, async () => {
    // someone renewed after this request went out: the retry will carry the new cookie
    if (marker.get() > requestSentAt) return;

    const response = await send('POST', '/auth/refresh');
    if (response.ok) {
      marker.set(now());
      return;
    }
    if (response.status >= 500) throw await toApiError(response);
    // 400 (no refresh cookie) or 401 (expired, revoked, reused): the session is over
    emit('session-ended');
    throw new SessionExpiredError();
  }).finally(() => {
    renewalInFlight = null;
  });
  return renewalInFlight;
};
```

1. `lock` uses the browser's Web Locks API, so only one tab can be refreshing at a time.
2. Every successful refresh writes a timestamp to `localStorage` (the `marker`).
3. When a tab gets the lock, it checks: has anyone refreshed **since my request was sent**? If so, the shared cookie jar already has a fresh access token. Skip the refresh and just retry.

That's what makes the backend's grace window a safety net rather than something we hit every day. Here's the test:

```ts
it('skips the refresh if the session was renewed after the request was sent (e.g. by another tab)', async () => {
  server.on(
    'GET /categories',
    () => {
      // another tab renews while this request is in flight
      marker.value = clock + 1;
      return problem(401, 'authentication-required')();
    },
    json(200, []),
  );

  await expect(api.get('/categories')).resolves.toEqual([]);

  expect(server.count('POST /auth/refresh')).toBe(0);
  expect(server.count('GET /categories')).toBe(2);
});
```

Injecting the clock is what makes this test possible. Without it you'd be fighting `Date.now()` and hoping.

### When it can't be fixed

Finally, the client has to know when to give up. A rejected refresh means the session is over: it emits `session-ended` (which a `BroadcastChannel` passes to every open tab, so they all head to sign in) and throws a `SessionExpiredError`.

```ts
it.each([400, 401])(
  'when the refresh is rejected (%i), ends the session',
  async (status) => {
    server
      .on('GET /categories', problem(401, 'authentication-required'))
      .on('POST /auth/refresh', problem(status, 'invalid-token'));

    const result = api.get('/categories');

    await expect(result).rejects.toBeInstanceOf(SessionExpiredError);
    expect(emitAuthEvent).toHaveBeenCalledExactlyOnceWith('session-ended');
    expect(server.count('GET /categories')).toBe(1); // no pointless retry
  },
);
```

But a 503 from the refresh endpoint **isn't** the end of the session - the server's just having a bad day. Signing someone out because of a deploy would be a pretty annoying bug:

```ts
it('treats a refresh server error as an error, not the end of the session', async () => {
  server
    .on('GET /categories', problem(401, 'authentication-required'))
    .on('POST /auth/refresh', problem(503, 'http-error'));

  await expect(api.get('/categories')).rejects.toMatchObject({ status: 503 });
  expect(emitAuthEvent).not.toHaveBeenCalled();
});
```

And two tests to make sure it can't get stuck. Each recovery happens **at most once** per request, and `/auth/*` endpoints never trigger a refresh - otherwise a wrong password on the login page would try to refresh a session that doesn't exist:

```ts
it("doesn't loop if the retry is still 401", async () => {
  server
    .on('GET /categories', problem(401, 'authentication-required'))
    .on('POST /auth/refresh', empty(200));

  await expect(api.get('/categories')).rejects.toMatchObject({ status: 401 });
  expect(server.count('POST /auth/refresh')).toBe(1);
  expect(server.count('GET /categories')).toBe(2);
});

it('never refreshes for /auth/* endpoints (e.g. wrong password on login)', async () => {
  server.on('POST /auth/login', problem(401, 'invalid-credentials'));

  await expect(api.post('/auth/login', {})).rejects.toMatchObject({
    type: 'invalid-credentials',
  });
  expect(server.count('POST /auth/refresh')).toBe(0);
});
```

## Is this overkill?

For a deli's CRM? Honestly, probably a bit. But none of it is exotic, and most of the complexity sits in two places - the refresh token service and the API client - with a test for every decision. Everywhere else, auth is invisible. A new feature is `api.post(...)` and nothing more.

Compare that with the `localStorage` approach. It's simpler on day one, but every XSS bug becomes a stolen session, and you still have to write the refresh and retry logic. You've just moved it somewhere less safe.

If I had to boil it down:

- Put tokens in `HttpOnly` cookies, and keep CSRF on.
- Short JWTs, rotating refresh tokens in the database, and record **why** each one was revoked.
- Deny by default, and give CSRF failures their own error type.
- Test it over real HTTP, and check the database, not just the status code.
- Hide all of it behind one client on the frontend, and inject everything so you can test the awkward cases.

Spring Security will still make you read the docs three times for every line. But once every line has a test explaining why it's there, it gets a lot less scary to touch.
