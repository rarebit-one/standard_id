# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.67.0] - 2026-12-09

### Changed

- **The request-time audience → profile binding now refuses an inactive profile.**
  `StandardId::AudienceVerification` (and so `StandardId::ResourceServer`, and the gem's own
  `/userinfo`, `/sessions` and `/step_up` when `oauth.endpoint_audiences` is set for them) used
  `AudienceProfileResolver.call`, which picks the first active matching profile and otherwise the
  first match, so a token for a bound audience kept working after the account's only matching
  profile was deactivated. The request is now refused with the usual `403 insufficient_scope`,
  as the built-in mint-time lookup already did. A profile without an `active?` method still
  counts as active. The check is on the account: a token issued for a deactivated profile keeps
  passing while the account holds another active profile of the same type. Several active
  matching profiles are still accepted at request time (the check is on the type, which they
  share); minting still refuses them. Controllers that declare no audience apply no binding, as
  before.
  **Upgrade note:** a host whose controllers rendered their own error for an inactive profile
  after the binding passed now gets the gem's 403 first. Use the new `reason` (below) in a
  `render_protected_resource_wrong_audience` or `handle_invalid_audience` override to keep a
  distinct audit or message, or set the deprecated escape hatch while you migrate.
- **Minting and refresh now refuse an inactive profile returned by a custom
  `oauth.audience_profile_resolver`** (`NoBoundProfileError`, `invalid_grant`), as they already
  refused nil. The request-time check refuses it too. Choosing the profile stays the host's
  responsibility; a profile without an `active?` method still counts as active.
- **`AudienceProfileResolver.call` prefers a matching profile without `active?` over an inactive
  one.** The built-in lookup used to fall back to the first match when no profile reported
  `active?` true, so an inactive match listed before a predicate-less one won and the request
  check refused an account that minting accepts. It now tries an `active?` profile, then a
  predicate-less one, then the first match.

### Added

- **`InvalidAudienceProfileError#reason`** (`:missing_profile` or `:inactive_profile`), also
  published as `reason` on `oauth.audience.mismatch`. For `:inactive_profile`,
  `actual_profile_type` is the inactive profile's type.
- **`AudienceProfileResolver.active_profile?(profile)`**, the activity rule shared by minting and
  the request check.

### Deprecated

- **`config.oauth.audience_binding_allow_inactive`** (default `false`): set it to `true` (or
  `"true"`; any other value stays strict) to restore the old request-time tolerance of an
  inactive profile. It does not affect minting. Assigning it logs a deprecation warning; it will
  be removed in a future release.

## [0.66.1] - 2026-11-25

### Fixed

- **`GET /userinfo` no longer 500s when the host's account model lacks an optional attribute.**
  The `name` and `email` claims (with `email_verified`, which depends on `email`) are now read only
  when the account responds to them, and omitted otherwise, as OIDC allows for every claim but
  `sub`. Previously an Account without `name` raised `NoMethodError` for every caller.
  `email_verified` is also omitted, rather than sent as `false`, when the account has no email.

## [0.66.0] - 2026-11-25

### Added

- **Per-endpoint accepted audiences** (`config.oauth.endpoint_audiences`). The gem's own bearer
  endpoints, `userinfo` (`GET /userinfo`), `sessions` (`GET /sessions`, `DELETE /sessions/:id`)
  and `step_up` (`POST /step_up`, `POST /step_up/verify`), can each be limited to a subset of
  the accepted audiences, e.g. `{ userinfo: %w[companion_kit admin_kit], ... }`, so a
  per-service or MCP token the API accepts elsewhere cannot read the account, list or revoke its
  sessions, or step up. A token with none of the endpoint's audiences gets the
  `StandardId::AudienceVerification` response, `403 insufficient_scope`, and the refusal publishes
  `oauth.audience.mismatch` (already auditable) with `token_audiences`, `required_audiences` and
  `endpoint`. An array `aud` passes when any entry matches, and the matched audience's
  `audience_profile_types` binding applies.
  Opt-in: an endpoint left out (or given `[]`) accepts any accepted audience, as before. An
  unknown key raises `StandardId::ConfigurationError` at boot. In production with more than one
  accepted audience, boot logs a warning naming the endpoints left open.
  `StandardId::Oauth::Audiences.endpoint(name)` returns an endpoint's list.

### Changed

- `GET /userinfo` verifies the access token in a `before_action` rather than inside the action.
  Responses are unchanged.

## [0.65.0] - 2026-11-25

### Added

- **Declared events are now published.** These names were in the event catalogue (several in
  `SECURITY_EVENTS`) but nothing published them (rarebit-one/rarebit-sre#596). Payloads carry ids,
  provider names and reasons, never a password, code, token or secret. The README event table
  lists each payload.
  - `authentication.password.failed`: a password checked against an existing password credential
    did not match, at the web login, the OAuth password grant and the `c.email_password` login,
    before `authentication.attempt.failed`. Not for a login that names no credential.
  - `account.status_changed`: any committed change to `AccountStatus`'s status, after
    `account.activated` / `account.deactivated`.
  - `session.refreshed`: an OAuth token grant reused the device's active `DeviceSession`
    (`session.session_type_resolver` returning `:device`) and moved its expiry forward. Published
    after the grant commits; a raising subscriber is reported, not raised.
  - `oauth.token.refreshed`: a `refresh_token` grant rotated its token. Published inside the
    rotation transaction after `oauth.token.issued`, so a raising subscriber rolls it back as
    one on `oauth.token.issued` does.
  - `oauth.authorization.requested` (`/authorize` received a request for an active client),
    `oauth.authorization.granted` (a code or implicit token was issued; for a consent-gated
    client, after approval; not for a social `connection`) and `oauth.authorization.denied` (Deny
    on the consent screen).
  - `social.auth.started` (the browser is sent to the provider, from `POST /login` with a
    `connection` or `/authorize?connection=`) and `social.auth.callback_received` (the provider's answer reached
    the web or API callback, with the provider's `error` when it sent one).
  - `identifier.verification.started` / `identifier.verification.failed`: a code to prove an
    address was issued, or a wrong code was sent for a live one, in `/verify_email`,
    `/verify_phone` and the `c.email_password` sign-up code.
  - `credential.client_secret.created` (any committed client secret: `create_client_secret!`,
    rotation, dynamic registration) and `credential.client_secret.rotated`
    (`rotate_client_secret!`, after its `created`). Ids only: the record is left out because
    it still holds the plaintext secret just after create.
- **`Events.auditable` gains `oauth.authorization.granted` and `oauth.authorization.denied`.**

### Changed

- **More audit rows for apps that subscribe through `Events.auditable`.** Its Regexps already
  matched four of the newly published events, so they are audited from this release:
  `authentication.password.failed` (one more row per wrong password for an existing account, next
  to `authentication.attempt.failed`), `account.status_changed` (one more row per activation or
  deactivation), and `social.auth.started` / `social.auth.callback_received` (two more rows per
  social sign-in; `started` also for abandoned ones, and starting one needs no authentication:
  `POST /login` with a `connection` is rate-limited per IP, `/authorize?connection=` is not). Add to that one row per
  authorization grant or consent denial. `session.refreshed`, `oauth.token.refreshed` (one per
  refresh), `oauth.authorization.requested` and `identifier.verification.*` are published but
  not auditable.

### Removed

- **`identifier.linked` (`StandardId::Events::IDENTIFIER_LINKED`).** Core never attaches an
  existing identifier to an account: an identifier is created with its account
  (`identifier.created`), and a social sign-in that links one publishes `social.account.linked`.
  The constant was never published, so a subscriber to it received nothing; referencing the
  constant now raises `NameError`.

## [0.64.1] - 2026-11-25

### Fixed

- **Errors the `network_wrapper` passes through now survive a provider's error mapping.** An error
  the wrapper lets out unchanged (one raised after the block returned, a programming error, or one
  listed in `config.network_wrapper_passthrough_errors`) was still turned into an `OAuthError` by
  `StandardId::Providers::Base#rescue_to_oauth_error`, which wraps every plugin sign-in call (code
  exchange, JWKS, tokeninfo, userinfo). The sign-in failed as a handled 400 `invalid_request` such as
  "Failed to fetch Google JWKS: no circuit registered for :oauth_google", which named the circuit and
  never reached the error tracker. `StandardId::NetworkWrapper` now marks such errors
  (`StandardId::NetworkWrapper.passed_through?`) and `rescue_to_oauth_error` re-raises them
  unchanged. The request's own errors (timeouts, refused connections) and refusals that become
  `ProviderUnavailableError` map as before.

## [0.64.0] - 2026-11-25

### Added

- **`config.network_wrapper_passthrough_errors`.** Errors the host's `network_wrapper` raises
  that mean its own setup is wrong, not that the provider is down, reach the caller unchanged
  instead of becoming `ProviderUnavailableError`. An example is `StandardCircuit::UnknownCircuit`
  for a circuit that was never registered. Without the setting, such a misconfiguration shows
  users "temporarily unavailable" and never reaches the error tracker. Entries are classes or
  class-name Strings; a String is resolved when a wrapper error is handled, so it may name a
  class from a gem that isn't loaded, and a name that resolves to nothing is ignored. Defaults
  to `[]`, so nothing changes unless you set it.
- **`Retry-After` for a refused provider call.** `ProviderUnavailableError` now has
  `retry_after` (Integer seconds, or nil). `NetworkWrapper` fills it in from the wrapper's
  error: a `retry_after` that is a `Time` (seconds until then) or a number of seconds, or else
  `cool_off_time` in seconds, as Stoplight's `RedLight` provides. It is duck-typed and assumes
  no breaker library. The API's 503 `temporarily_unavailable` responses, such as
  `/api/oauth/callback/:provider`, then send a `Retry-After` header. Errors that say nothing
  get no header, as before.

## [0.63.0] - 2026-11-24

### Added

- **Built-in step-up e-mail.** Under built-in delivery (`c.step_up.delivery = :built_in` and
  `c.passwordless.delivery = :built_in`), a step-up code (realm `c.step_up.realm`) now goes out as
  `PasswordlessMailer#step_up_email` ("Confirm it's you"). It tells the user they are confirming a
  sensitive action in a session that is already signed in, gives the code and its expiry, and says
  what to do if it wasn't them. Copy is under `standard_id.passwordless_mailer.step_up_email.*`.
  It replaces the generic `verification_email` that step-up codes used in 0.62; sign-in and
  verification e-mails are unchanged, and `c.step_up.delivery = :custom` still sends nothing
  built-in. See the Migration Guide, "Built-in step-up e-mail".
- **Minted vs accepted audiences (opt-in).** `c.oauth.mintable_audiences` lists the audiences
  this app may issue tokens for (every `/oauth/token` grant, including the authorization-code
  exchange and `client_credentials`, plus `TokenMinter` and the API step-up re-mint);
  `c.oauth.accepted_audiences` lists the audiences `Api::TokenManager` accepts at decode time.
  Each defaults to `c.oauth.allowed_audiences` when unset, so hosts that set neither see no
  change. An identity provider can now mint per-service tokens (e.g. `aud=harness`) without
  also accepting them on its own API. The production boot warning now checks the effective
  accepted list. `StandardId::Oauth::Audiences.mintable` / `.accepted` return the effective
  lists. See the README, "Token Audiences: Minted vs Accepted", and the Migration Guide.
  (rarebit-one/rarebit-ops#494)
- **`StandardId::ProviderUnavailableError`** (an `OAuthError`: `temporarily_unavailable`, HTTP
  503) and **`StandardId::NetworkWrapper.run(provider:) { ... }`**. When the host's
  `config.network_wrapper` refuses a request itself, such as an open circuit that never ran it,
  or a breaker that turns the request's failure into its own error, StandardId now raises
  `ProviderUnavailableError` with the wrapper's error as `cause`. Plugins can then map an outage
  without knowing the host's circuit-breaker library.
  - Google and Apple sign-in already turned any error into an `OAuthError` (`rescue_to_oauth_error`),
    so they failed, but with the wrapper's message (circuit names, host internals) in the flash
    and the API's `error_description`, and the API answered 400 `invalid_request`. They now show
    "Google is temporarily unavailable", and the API answers 503 `temporarily_unavailable`.
  - The paths that really returned a 500 are for the plugins that own them to fix with this
    error (Apple's `revoke` / `exchange_authorization_code`, Void-Which-Binds sign-in); the
    companion plugin changes detect it, so they keep working on older standard_id.
  - Some errors still reach the caller unchanged:
    - an error the request raises (a timeout, a refused connection) that the wrapper re-raises
    - a `StandardId::OAuthError` the wrapper raises on purpose
    - an error the wrapper raises after the request went through (a failing tracer: the request
      may have spent a single-use code, so "try again" would be wrong)
    - a programming error in the wrapper (`NetworkWrapper::PROGRAMMING_ERRORS`: `NameError`,
      including `NoMethodError`, `TypeError`, `ArgumentError`), so the error tracker sees it
  - `HttpClient` runs every request through `NetworkWrapper`; a plugin with its own HTTP code can
    call it to get the same wrapper and error. A host that rescued its breaker's error (e.g.
    `Stoplight::Error::RedLight`) around a StandardId provider call now finds it as
    `error.cause`. Nothing changes without a `network_wrapper`, or for a wrapper that calls the
    block. See the Migration Guide, "Provider calls refused by `network_wrapper`".

### Fixed

- **OAuth protocol routes now send `Retry-After`.** `Api::Oauth::BaseController` renders OAuth
  errors with its own handler and, unlike `Api::BaseController`, dropped the `Retry-After` header
  for an error carrying a positive `retry_after`. Every `/api/oauth/*` route (`token`, `revoke`,
  `introspect`, `register`, `callback/:provider`) now sends it under the same condition, through
  one shared helper; body, status and error codes are unchanged. No error the gem raises on those
  routes carries `retry_after` today, so the gem's own responses are unchanged. A response does
  change where an error with a positive `retry_after` reaches an OAuth route from host code, for
  example a `StandardId::RateLimitExceededError` (from `StandardId::RateLimiter.hit!`) or a
  `StandardId::RetryDelayError` raised in `c.social.before_account` / `before_mint`, a
  social-auth subscriber, or a provider plugin: it now gets the header.

### Documentation

- README and Migration Guide now say plainly that implicit-flow tokens (`response_type=token`)
  carry no `auth_time` and so always step up (use the authorization code flow with PKCE), and
  that refreshed tokens keep the original sign-in's `auth_time`, so an API step-up stays recent
  for `within:` but never past that one access token's lifetime: a refresh brings back the old
  sign-in time.

## [0.62.0] - 2026-11-23

### Added

- **Step-up authentication (opt-in).** `require_recent_authentication!(within:)` in
  `WebAuthentication` and `ApiAuthentication` lets an action run only when the session (or the
  bearer token's new OIDC `auth_time` claim) proved the account's identity recently. Otherwise
  the web guard redirects to `/step_up`, and the API guard answers RFC 9470's
  `insufficient_user_authentication` 401 with `max_age`. The step-up re-proves identity with a
  fresh `StandardId::Otp` code in its own realm (`c.step_up.realm`, default `"step_up"`), sent to
  the account's verified e-mail or phone, plus the password where the account has one. It stamps
  the session, or (API, `POST /step_up` then `/step_up/verify`) returns a fresh access token.
  Publishes `authentication.step_up.started`, `.succeeded` and `.failed`. Sign-ins stamp the new
  `Session#authenticated_at`, never remember-me. `auth_time` is carried through `/authorize`, the
  authorization-code grant and every refresh (`RefreshToken#authenticated_at`).
  `TokenMinter.mint(authenticated_at:)` sets it for a direct mint; while step-up is on, no custom
  claim can. `c.step_up.token_profile_resolver` names the profile the API step-up re-mints for when
  an account may hold several of the audience's bound type. Needs migration
  `20261123000000_add_authenticated_at_to_standard_id_sessions` and `c.step_up.enabled = true`;
  until then no routes are drawn, no claim is minted, and the guard raises a
  `ConfigurationError`. See README, "Step-up authentication".
- **Password pepper (opt-in).** `c.password.pepper` hashes new passwords as
  bcrypt(HMAC-SHA256(pepper, password)), so the digests cannot be cracked from
  a database dump alone. Verification tries the current pepper, then
  `c.password.previous_peppers`, then no pepper (`c.password.accept_unpeppered_passwords`,
  default `true`), so turning it on or rotating it locks nobody out. A login
  that matched anything but the current pepper re-hashes through
  `PasswordCredential#rehash_password`: it publishes `credential.password.rehashed`
  (new payload key `pepper_changed`), not `credential.password.changed`, and
  voids that user's remember-me cookies and reset links, as a cost change does.
  Logins for unknown addresses pay one dummy bcrypt comparison per candidate
  pepper, matching a wrong password. With no pepper set (the default) nothing
  changes. **Losing the pepper forces every password hashed under it to be
  reset.** See README, "Password pepper".
- **`StandardId::Passwordless.issued_code(event)`** hands a `PASSWORDLESS_CODE_GENERATED`
  subscriber the raw one-time code without putting it in the event payload, so delivery works
  with `c.events.publish_records = false`. It returns the published record's code when there is
  one; otherwise the code of the challenge being published right now, only for that event and a
  matching `code_challenge_id`, and only while the publish runs (thread- or fiber-local through
  `ActiveSupport::IsolatedExecutionState`). It returns `nil` after the publish, in another
  thread, or in a job that received the payload, so a subscriber that defers delivery must read
  the code first and pass the string on. The payload still never holds the code, so audit,
  logging and breadcrumb subscribers cannot serialise it. `event[:code_challenge].code` keeps
  working while records are published (the default). See `docs/MIGRATION_GUIDE.md`.

### Changed

- **HMAC-signed JWTs verify under `config.previous_secret_key_bases`.** For HS256/384/512,
  `JwtService.decode` tries the current `secret_key_base`, then each previous secret in order,
  and moves on only when the signature doesn't match: an expired token, or one with the wrong
  issuer or audience, is refused at once, as before. New tokens are still signed under the current
  secret only, so refreshing an old-secret refresh token returns tokens under the new one. New
  public `JwtService.symmetric_verification_keys` (current secret first, then previous ones; `[]`
  for an asymmetric algorithm) lets a `JwtService.verify` caller pass
  `key: JwtService.symmetric_verification_keys` for the same window. RS*/ES* keys keep rotating
  through `oauth.previous_signing_keys`, and HS tokens are still refused when the configured
  algorithm is asymmetric. Nothing changes unless previous secrets are listed.
- **Session tokens and RFC 7592 registration access tokens used under a previous
  `secret_key_base` are re-keyed to the current one.** After a successful
  `Session.authenticate_by_token`, web session-cookie load or Action Cable authentication, a
  session whose `lookup_hash` (or HMAC `token_digest`) is still under a previous secret is
  rewritten in one conditional `UPDATE` (new `StandardId::KeyedDigest.rekey`), so the old secret
  stays needed only for credentials not used since the rotation, rather than for the longest
  session lifetime (or forever, for registration access tokens). The `UPDATE` only applies while
  the row still holds the values just read, skips callbacks, `updated_at` and events, runs in a
  savepoint inside an open transaction, and never fails authentication: an error is logged (model,
  id and error class only) and the token still authenticates. With no previous secrets listed,
  nothing is hashed or written. One-time codes, authorization codes and JWTs are not re-keyed.

### Fixed

- **The built-in passwordless mailer delivers with `c.events.publish_records = false`.** With
  records off it found no code, sent nothing and reported `"failed"`; it now reads the code
  through `issued_code` and reports `"sent"`. `StandardId::Testing::OtpHelpers`
  (`capture_otp_code`, `capture_otp_codes`) also work with records off.

## [0.61.0] - 2026-11-23

### Added

- **standard_health contributions.** StandardId registers an `ActiveSupport.on_load(:standard_health)`
  hook that offers `StandardId::Checks::Migrations` as the non-critical `standard_id_migrations`
  default check and declares two env vars under `standard_id`: `APP_ENVIRONMENT` (recommended;
  it decides StandardId's production-only guards) and `STANDARD_ID_BYPASS_CODE` (forbidden in
  production). There is no dependency on standard_health: without a standard_health that runs the
  hook, nothing happens. Apps that already `register_check :standard_id_migrations` by hand are
  unaffected (`register_default_checks` skips a registered name); opt out with
  `c.register_default_checks standard_id_migrations: false`.
- **`config.network_wrapper`**, a callable `->(provider:, &block)` that wraps every outbound
  connection `StandardId::HttpClient` makes (social token, userinfo and JWKS calls), e.g. in a
  circuit breaker: `->(provider:, &b) { StandardCircuit.run(:"oauth_#{provider}", &b) }`. `nil`
  (default) runs the request directly. `HttpClient.post_form`, `.get_with_bearer` and the private
  `start_connection` that plugins call for a JWKS take an optional `provider:` keyword (default
  `:standard_id`), so existing callers keep working, including those that pass
  `post_form`'s form as bare keywords (`post_form(url, id_token: token)`). The boot-time callable check rejects a
  wrapper with an unknown keyword, a positional argument, or (for a lambda) no `&block`.
- **`StandardId::Events.auditable`**, the frozen list of event patterns worth an audit row, for
  `StandardId::Events.auditable.each { |pattern| config.subscribe_to(pattern) }` in standard_audit
  (one pattern per call, which every standard_audit version accepts). It keeps what the apps
  subscribe to today (authentication, account, social and passwordless events; session created,
  revoked and expired) and adds the password and client-secret lifecycle, refresh-token reuse,
  token revocation, audience mismatches and OAuth client registration changes.
- **`config.error_reporter`**, an optional callable `(error, context)` for the errors StandardId
  handles and carries on from (an event subscriber that raised after its change committed).
  `context` carries `source: "standard_id"`, `handled: true` and what failed (`event:` or
  `action:`). `nil` (default) keeps `Rails.error.report(error, handled: true, source:
  "standard_id")`. All four report sites go through the new `StandardId::ErrorReporting.report`.
  A reporter that raises is logged and the error falls back to that default report, so the flow
  it was reporting from still carries on.

## [0.60.0] - 2026-11-22

### Security

- **One-time codes are stored as an HMAC, not in plaintext.** `standard_id_code_challenges.code`
  held every passwordless and `StandardId::Otp` code, so anyone who could read the table (a
  replica, a backup, a SQL console, audit rows that serialised the record) could sign in with any
  active code. New challenges store only `code_digest`, an HMAC-SHA256 of the code keyed on
  `secret_key_base` (a plain SHA256 of a 6-digit code is reversed by hashing a million
  candidates), and `VerificationService` compares it in constant time; a request with no
  challenge runs the same comparison, so timing still doesn't reveal one. **Install and run the
  new migration** `20261122000000_add_code_digest_to_standard_id_code_challenges`
  (`bin/rails standard_id:install:migrations && bin/rails db:migrate`), which adds the nullable
  `code_digest` column and drops `NOT NULL` from `code`, both metadata-only on PostgreSQL. Until
  it has run the gem keeps writing plaintext as before, so deploying the gem first breaks nothing.
  Codes issued before the migration keep verifying against the plaintext column until they
  expire (`passwordless.code_ttl`). **`CodeChallenge#code` now returns the raw code only on the
  record the engine just created** (the one in `PASSWORDLESS_CODE_GENERATED`'s `code_challenge:`
  and behind `Otp.issue(delivery: :manual).code`), so delivery subscribers that read
  `event[:code_challenge].code` are unaffected; a challenge loaded from the database returns
  `nil` (or a pre-migration row's plaintext). Host specs that read `CodeChallenge.last.code` must
  capture the code as it is issued with the new `StandardId::Testing::OtpHelpers#capture_otp_code`
  (or `#capture_otp_codes`); challenges created with `create!(code: "123456")` still verify with
  that code. `CodeChallenge#serializable_hash` / `#as_json` leave out `code` and `code_digest`. A
  later release drops the plaintext `code` column and its fallback. See `docs/MIGRATION_GUIDE.md`.

### Added

- **`config.previous_secret_key_bases` (default `[]`) for rotating `secret_key_base`.** Session
  tokens, one-time code digests, authorization codes and RFC 7592 registration access tokens are
  all keyed on `secret_key_base`, so rotating it signed everyone out. Secrets listed here are
  still accepted on read while everything new is written under the current one.
  `Session.by_token` checks every candidate in one indexed query (`lookup_hash IN (...)`), and with
  nothing listed does the same work as before. Rails' own derived secrets (encrypted cookies,
  message verifiers) need Rails' rotations as well, and HS256-signed JWTs are not covered: see the
  README, "Rotating `secret_key_base`". The shared helper is `StandardId::KeyedDigest`.

- **Passwords are re-hashed on login when the bcrypt cost has changed (on by default).** Stored
  digests were never upgraded, so raising `BCrypt::Engine.cost` only reached passwords set
  afterwards. `StandardId::PasswordCredential#rehash_password` now re-hashes the password at the
  cost `has_secure_password` uses when the stored digest was made at another one, after every
  successful password login: `sign_in_account` (web), the OAuth password grant, and the email +
  password API's `Authentication.call` and `Verification.verify!`. The write is a single `UPDATE`
  conditional on the row still holding the digest the password was checked against, so a reset
  that lands first wins and the rehash is skipped; where the login re-checks the digest under a
  lock (the email + password API) the rehash runs after that check, inside the lock. A failed rehash is reported (`Rails.error`, `StandardId.logger`) and never fails the
  login. Publishes the new `credential.password.rehashed` (`credential`, `account`,
  `previous_cost`, `cost`) after commit. All digests are at the default cost today, so this is a
  no-op until a host raises it. When it does, each user's first login afterwards replaces their
  digest, which is the fingerprint of the `:remember_me` and `:password_reset` tokens: their
  remember-me cookies on other browsers stop working and unused reset links are voided (the
  login's own remember-me cookie is minted after the rehash). Turn it off with
  `c.password.rehash_on_login = false`.

- **Opt-in "your password was changed" email.** Set `c.password.changed_notice_delivery =
  :built_in` (default `:custom`: the engine sends nothing) to have
  `StandardId::AccountNoticeMailer#password_changed` email the credential's e-mail identifier
  whenever its password is changed or reset, telling the owner what to do if it wasn't them. Copy is
  under `standard_id.account_notice_mailer.password_changed.*`. Delivered by the new
  `Events::Subscribers::PasswordChangedNoticeSubscriber` on `credential.password.changed`. Off by
  default so upgrading sends no new mail. A host that already sends its own notice from a
  `credential.password.reset_completed` subscriber should leave it off, or the owner gets two.

### Fixed

- **`credential.password.changed` is now published.** It was defined and documented but nothing
  published it. `StandardId::PasswordCredential` now publishes it after commit whenever an update
  assigns a new password through `password=`. That includes both reset flows, which set
  `reason: :password_reset`, and host code (`reason: :changed`). Writing `password_digest`
  directly, as a re-hash of the same password does, does not publish it. The check runs at
  commit against the digest in the row, so a password change that survives a rolled-back
  savepoint, or a rolled-back save that is retried, still publishes once it commits. The payload
  carries `credential_id` explicitly, so the built-in notice still finds its recipient under
  `events.publish_records = false`. The documented `changed_by` payload field, which was never
  sent, is replaced by `reason`. A subscriber that raises is reported and does not fail the save.

## [0.59.0] - 2026-11-03

### Added

- **E-mail addresses must end in an ICANN-registered TLD (on by default).** A sign-in code sent to
  `jaryl@rarebit.ome` was accepted by the ESP and bounced hours later on the missing MX, so the user
  just never got a code: every format check in use (`EmailIdentifier::EMAIL_FORMAT`, Truemail's
  `:regex`, `URI::MailTo::EMAIL_REGEXP`) accepts any run of letters as a TLD. The new
  `StandardId::EmailDomain.registered_tld?(email_or_domain)` checks the domain against the ICANN
  section of the Public Suffix List, offline (no DNS), including punycode IDN TLDs such as
  `xn--p1ai`. It is applied (a) when a passwordless code is requested on an `email` connection, web
  and API, before the code is generated or any delivery event fires, and before the host's
  `passwordless.username_validator` (which still runs after), failing with "rarebit.ome isn't a
  valid e-mail domain. Check the address."; and (b) when a `StandardId::EmailIdentifier`'s value is
  set or changed (error `:unregistered_tld`). Existing identifier rows are never re-checked. The
  special-use TLDs (`test`, `example`, `invalid`, `localhost`, `local`) still pass, since
  they are never delegated and apps use them on purpose for bot accounts and fixtures; change the
  list with `c.email.allowed_special_use_tlds`. Turn the check off with
  `c.email.require_registered_tld = false`. Host e-mail validators should call
  `StandardId::EmailDomain.allowed?` (the gem's rule) so every path agrees;
  `StandardId::EmailDomain.registered_tld?` is the strict ICANN-only predicate. `public_suffix`
  (`>= 5.0, < 8`) is now an explicit dependency.
- **The login-verify page shows where the code went.** The built-in ERB view names the address and
  links back to the login page ("Use a different e-mail"), and the Inertia props for
  `login_verify/show` gain `identifier`, `channel` and `login_path` so host front ends can do the
  same.

## [0.58.1] - 2026-10-30

### Fixed

- **Inline scripts in the engine's web views now carry the CSP nonce.** The mobile callback
  bounce, the login page and the login-verify page each ran an un-nonced inline `<script>`, which a
  host enforcing a nonce-based `script-src` (no `'unsafe-inline'`) blocks. On the mobile callback
  that strands the user on "Returning to your app…" instead of returning them to the app. Hosts
  without a nonce generator render an empty `nonce` attribute, which changes nothing.

## [0.58.0] - 2026-10-28

### Security

- **`SOCIAL_AUTH_COMPLETED` no longer publishes the provider's raw OAuth tokens (DBP-028).** The
  `tokens:` key (access_token, refresh_token, id_token) is gone from the payload by default. An audit
  subscriber that copies the whole payload (`standard_audit` subscribed to `standard_id.social.*`)
  wrote the id_token to append-only rows, because `standard_audit` redacts `access_token` and
  `refresh_token` but not `id_token`. A host that needs the tokens gets `provider_tokens:` in the
  `social.before_account` / `before_mint` hooks, or can set the new
  `config.events.publish_provider_tokens = true` to restore `event[:tokens]`. Rows already written
  are not touched.

### Changed

- **Migration `20261028100000_remove_redundant_standard_id_indexes` (DBP-009).** Drops 11 indexes the
  gem's own migrations created that no query needs, which cuts write amplification on sessions, refresh
  tokens and authorization codes. Eight are redundant: another index leads with the same columns, or
  `lookup_hash` is already unique, or (on `client_applications`) the index exactly duplicates the one
  `t.references` created. The other three are the never-queried GIN `metadata` indexes on sessions,
  authorization_codes and client_applications (PostgreSQL only). No unique index is touched.
  `CONCURRENTLY` on PostgreSQL and idempotent; `down` rebuilds them. Run
  `bin/rails standard_id:install:migrations && bin/rails db:migrate`.

## [0.57.0] - 2026-10-28

### Added

- **Migration `20261028000000_add_value_lookup_indexes_to_standard_id_tables`.** Adds a
  `[type, value]` index on `standard_id_identifiers`, which serves the `find_by(value:)` lookup behind
  every sign-in, OTP start, social login and password reset (the only index containing `value` led
  with `account_id`, so each lookup was a sequential scan). Also adds a partial
  `client_application_id` index on `standard_id_refresh_tokens` for `PurgeStaleDynamicClientsJob`.
  Both are built `CONCURRENTLY` on PostgreSQL and are idempotent. Run
  `bin/rails standard_id:install:migrations && bin/rails db:migrate`.

## [0.56.1] - 2026-10-27

### Fixed

- **`credential.password.created` from the API email + password sign-up now carries a usable
  credential chain.** `EmailPassword::Registration` created the `Credential` row with
  `Credential.create!`, but `PasswordCredential`'s `has_one :credential, touch: true` had already
  read (and cached) the association as `nil` in `after_create`. A subscriber walking
  `event[:credential].credential.identifier.account` got `nil`; it now gets the account, with the
  whole chain loaded in memory, so strict-loading hosts never load it lazily.
  `Web::SignupForm` was unaffected (it builds the chain with nested attributes); it now has the
  same regression spec.

## [0.56.0] - 2026-10-26

### Added

- **`c.events.log_login_identifiers` (default `false`).** `LoggingSubscriber` now redacts the submitted
  email/login in `AUTHENTICATION_ATTEMPT_STARTED` (debug) and `AUTHENTICATION_FAILED` (warn) log lines by
  default: email-shaped values are logged as `lo***@domain`; everything else as `lo***`. Set
  `c.events.log_login_identifiers = true` to restore the previous behaviour (full value logged) for apps
  that need it for debugging.

- **Boot-time warning when `verify_issuer: false` is combined with a configured `issuer`.** The existing
  warning fires when `issuer` is blank; this companion fires when `issuer` is set but `verify_issuer` is
  explicitly `false`, reminding operators it is a migration flag to remove once all in-flight tokens have
  expired.

### Fixed

- **Inertia history is now cleared on sign-out** for hosts that set `use_inertia = true`.
  `Web::LogoutController#create` and the current-session branch of
  `Web::SessionsController#destroy` now pass `inertia: { clear_history: true }` on
  the redirect, which stores a session flag that the next Inertia render consumes
  (`clearHistory: true` in the page JSON). Without this, the old history-encryption
  key remained in `sessionStorage` and `Back` could still decrypt pages viewed while
  signed in. Hosts without `use_inertia` are unaffected.

  Rolling this out requires a release followed by a `/rollout-gem` to all five
  consumers (fundbright-web, nutripod-web, jumpdrive-web, luminality-web,
  sidekick-web).

## [0.55.1] - 2026-10-23

### Fixed

- **`credential.password.reset_completed` from `POST /auth/password/reset` carries a
  loaded credential again.** The reset's row lock dropped the preloaded
  `credential → identifier → account`, so under strict loading a subscriber that walked
  `event[:credential].credential.identifier` raised, silently, since the publish is
  rescued. The chain is now preloaded again before the event is published.
- **A `reset_completed` subscriber that raises is now reported via `Rails.error`**
  (`handled: true, source: "standard_id"`) as well as logged, on both the API reset and
  the web reset form, so it reaches the host's error tracker. The reset still succeeds.

## [0.55.0] - 2026-10-22

### Added

- **Email + password API, opt-in (`c.email_password.enabled`).** `POST /auth/register`,
  `/auth/verify-email`, `/auth/verify-email/resend`, `/auth/login`,
  `/auth/password/forgot` and `/auth/password/reset` under the API mount, for JSON
  clients. Sign-up creates an unverified account and emails a 6-digit code;
  verification needs the code and the sign-up password and returns the usual token
  response, refreshable through `/oauth/token`. Login answers a distinct `unverified`
  only to the right password. Resend and forgot always answer `202`. A reset verifies
  the address and revokes every session and refresh token. Re-submitting a pending
  sign-up never changes its password. Errors are stable `StandardId::EmailPasswordError`
  codes, with an `error_renderer` hook for hosts that keep their own envelope. Short
  limits reuse `c.rate_limits`, plus new daily per-address caps
  (`rate_limits.email_password_*`). The operations behind it
  (`StandardId::EmailPassword::*`) are public. Migration
  **`20261022000000_add_signup_source_to_standard_id_identifiers`** adds the
  nullable `signup_source` column that marks these sign-ups; run it before enabling
  the API. See the README and `docs/MIGRATION_GUIDE.md`.
- **`c.email_password.reveal_existing_accounts`** (default `true`: `409
  account_exists` / `social_account`). `false` answers sign-up for a registered address
  like a new one and emails the owner (`AccountNoticeMailer#existing_account`).
- **`StandardId::PurgeUnverifiedEmailSignupsJob`** removes sign-ups made through the
  email + password API (`signup_source` `"email_password"`; never the web sign-up form's) left unverified for `c.email_password.unverified_purge_after` (3 days), skipping any
  account showing use. Schedule it yourself (`docs/OPERATIONS.md`).
- **`StandardId::EmailPassword.discard_pending_credentials!`**, for a
  `social.account.linked` subscriber: drops a stranger's pending password from an
  account its owner has just proven with a provider.
- **`StandardId::AccessRevocation.revoke_all!(account, reason:, issued_before: nil)`**
  revokes every session and every refresh token, including sessionless ones; the web
  password reset now uses it.
- **`login_method_policy` flow `:api_email_password`.**
- **`Identifier#verify!(defer_event: true)`** publishes
  `IDENTIFIER_VERIFICATION_SUCCEEDED` after the enclosing transaction commits (and not
  at all if it rolls back). The default is unchanged.

### Changed

- **`SESSION_REVOKED` timing on a web password reset** (from 0.54.1, now documented):
  the events publish inside the reset's transaction, before it commits. Each is
  rescued, so a subscriber cannot roll the reset back, but one that reads the rows
  must do so after commit (from a job, say).
- **`passwordless.bypass_code` applies to the web email/phone verification pages**
  (from 0.54.1, which routed them through `Otp.verify`). It is never accepted in
  production, which raises.

## [0.54.1] - 2026-10-22

### Security

- **Web email/phone verification now counts attempts.** `Web::VerifyEmail::ConfirmController`
  and `Web::VerifyPhone::ConfirmController` looked the code up with
  `CodeChallenge.active.find_by(code:)`, so the only brake on guessing was the per-IP
  rate limit. `PATCH` now goes through `StandardId::Otp.verify`, which counts failed
  attempts and burns the challenge at `passwordless.max_attempts_per_challenge`.
  `GET` no longer checks the code at all (it answered valid/invalid without counting an
  attempt); a wrong code is reported on submit. Because `Otp.verify` honours
  `passwordless.bypass_code`, that code now also verifies an email or phone through these
  pages where it is allowed (never in production, which raises).
- **Web password reset revokes refresh tokens.** `Web::ResetPasswordConfirmForm` ran
  `account.sessions.destroy_all`, and `Session has_many :refresh_tokens, dependent:
  :nullify` left every refresh token active and detached. It now revokes all sessions
  (`Session.revoke_all_for!`, reason `"password_reset"`, one `SESSION_REVOKED` each)
  and every remaining refresh token for the account, and publishes the documented
  `credential.password.reset_completed` event, which the gem never emitted before (a
  raising subscriber is logged, not surfaced, since the reset has already happened).
  Sessions are revoked, no longer deleted.

## [0.54.0] - 2026-10-22

### Added

- **`PasswordlessFlow#start_passwordless_login(username:, connection:, return_to:)`.**
  Sends the code and stores the signed hand-off the WebEngine's `login_verify` page
  requires, so a host controller (a sign-up or invite form) can start a passwordless
  login and redirect to `standard_id_web.login_verify_path` without copying the
  gem's `message_verifier(:otp)` / `session[:standard_id_otp_payload]` internals.
  Nothing is stored when the code cannot be sent. The gem's own login controllers
  now use the same code. (rarebit-one/rarebit-sre#479)
- **`c.mailer_parent_class`** (default `"ActionMailer::Base"`). The class
  StandardId's mailers inherit from; set it to `"ApplicationMailer"` so built-in OTP
  and password-reset mail uses the host's layout, helpers, `default_url_options`
  and locale handling. With a host parent the gem no longer sets its placeholder
  `default from:` or `layout "mailer"`, so the parent's apply. A value that is
  not an `ActionMailer::Base` subclass raises `StandardId::ConfigurationError`
  naming the setting.
  (rarebit-one/rarebit-sre#479)

## [0.53.0] - 2026-10-22

### Added

- **`StandardId::Testing::RequestHelpers#sign_in_as(account, scope: nil)`.** Signs an
  account in for the following requests in a request spec: it creates a real
  `BrowserSession` and writes the encrypted `session_token` cookie a real sign-in
  writes, built with the host's own cookie jar, so no test-only route is added to
  the app. `scope:` also writes `standard_id_scopes` into the Rails session cookie
  (cookie session store only; any other store raises `ArgumentError`, before
  anything is created). Like a real sign-in it always replaces the Rails session
  cookie, so a later `sign_in_as` never inherits an earlier one's scopes or any
  other session data (flash, CSRF token). Replaces per-app controller
  stubs and `/test/set-session` routes.
- **`RequestHelpers#bearer_headers_for(account, **jwt_options)`:** `build_jwt` plus
  `bearer_auth_header` in one call.

### Changed

- **"Production" follows `APP_ENVIRONMENT`, failing closed.** The new
  `StandardId::AppEnvironment.production?` decides every production check in the
  gem: the bypass-code guard (when `passwordless.production_env_detector` is
  unset), the provider-misconfiguration `:raise` mode, and the empty
  `allowed_audiences` boot warning. It reads `APP_ENVIRONMENT` when set (only
  `staging`, `preview`, `development` and `test` are non-production; any other
  value is production), else `Rails.env.production?`. A staging box with
  `RAILS_ENV=production` and `APP_ENVIRONMENT=staging` is therefore no longer
  treated as production, and `-> { AppEnv.production? }` detectors can be
  deleted. Same convention as standard_audit, standard_health and
  standard_singpass.
- **`rails g standard_id:install` writes a minimal initializer.** It holds only
  `account_class_name`, plus commented `issuer` and `c.preset :inertia_web` lines,
  instead of several hundred lines of commented defaults that apps then kept
  verbatim. `--with-reference` writes
  the annotated initializer as before. Existing initializers are not touched.

## [0.52.0] - 2026-10-22

### Added

- **`c.preset :inertia_web`.** Applies the settings an Inertia app with
  passwordless or social sign-in flips: `use_inertia` and `alias_current_user`
  true; `web.signup`, `web.password_login` and `web.password_reset` false;
  `oauth.discovery_endpoint_base = :request`. Each setting is hand-set in four
  of the five estate apps, though the full bundle matches only two of them. A
  preset fills only settings the host has not assigned (via
  `Scope#assigned?`), so explicit assignments win in either order; an unknown
  name raises `ArgumentError`. The public defaults are unchanged.
  Presets live in `StandardId::Config::Presets`.

## [0.51.2] - 2026-10-21

### Fixed

- **`claim_resolvers` and `custom_claims` may declare `profile:`.** The grant flows (and `TokenMinter`) have always passed the bound profile as `profile:` in the resolver context, but the boot-time `Config::CallableValidator` rejected the keyword, so a resolver could not actually use it — including the explicit `TokenMinter.mint(profile:)` added in 0.51.0.

## [0.51.1] - 2026-10-20

### Added

- **`TokenMinter.mint(requested_scopes:)`**: what `OAUTH_TOKEN_ISSUED` reports as `requested_scopes` for a direct mint, for a caller whose audit trail records the permissions it granted (carried in a host claim such as `permissions`) rather than the OAuth scope words. Default unchanged (the scope words); an Array or space-delimited String; the token is never affected. Lets sidekick-web move its staff/test mint sites onto `TokenMinter` without its `auth.oauth.token.issued` audit rows losing the grant (rarebit-sre#478).

## [0.51.0] - 2026-10-20

### Added

- **Dynamic-client lifecycle events**: `oauth.client.registered`, `oauth.client.updated` and `oauth.client.deregistered` (`StandardId::Events::OAUTH_CLIENT_*`, in `OAUTH_EVENTS` and `SECURITY_EVENTS`), published by `Oauth::ClientRegistration` once the change has committed, with the client, its registered metadata, the owner by `owner_type` / `owner_id` (never the record, so no lazy load under strict loading) and, on registration and update, the RFC 7591 document as sent. A raising subscriber is logged and never fails the registration, whose one-time secrets are already committed. Consumers can move their registration audit off the owner row's `after_create_commit` and gain update/deregistration rows.
- **`protected_resources` entries can say what `aud` their tokens carry and which origin they live on.** `audience: :resource` binds the resource's tokens to its absolute URL (`resource`, RFC 8707 style) instead of the key, or a String names that `aud`; `origin: ->(request:) { ... }` builds `resource`, the metadata URL and the challenge's `resource_metadata` on a public origin other than `request.base_url` (a rewriting proxy). The key stays the resource's name for `protected_resource`, `audience_scopes` and the realm. `StandardId::ResourceServer` checks the per-request audience, so a host whose audience is a URL (jumpdrive-web) can serve its RFC 9728 document from the gem. `verify_audience` accepts a zero-argument callable for an audience known only per request.
- **`TokenMinter.mint(profile:)`**: mint for a specific profile of the account instead of the strict audience → profile lookup, which refuses an account holding several active profiles of the bound type. The profile must belong to the account, be active, and be of the bound type when the audience has a binding (`InvalidGrantError` otherwise); claim resolvers receive it as `profile:` and `OAUTH_TOKEN_ISSUED` reports its id. For hosts that choose the profile themselves (sidekick-web's Slack and trigger mints).
- **`TokenMinter.mint(audit_errors: :report)`**: an `OAUTH_TOKEN_ISSUED` subscriber that raises no longer costs the caller a token that is already signed; the error is logged and returned as the new `Result#audit_error`. The default stays `:raise`, like every grant. `OAUTH_TOKEN_ISSUING`, whose subscribers are the account-status and locking guards, always raises. `AudienceProfileResolver.profile_type_for` is now public.
- **`StandardId::RequestRefused`** (`status:`, `body:`, `headers:`): raised from a host hook, the API engine renders the host's own JSON response verbatim after the usual refusal cleanup — for refusals a client must tell apart from an OAuth error (a region block, a pending deletion) in the host's error envelope.
- **`c.social.before_account`**: runs on the API social callback once the provider has vouched for the user and before the account is found or created, with `provider:`, `social_info:`, `provider_tokens:`, `params:` and `request:`. Raising refuses with no account row and no account events.
- **`c.social.completion_before_mint`** (default false): the API social callback publishes `SOCIAL_AUTH_COMPLETED` after `before_mint` and before the mint, then reloads the account, for a host whose completion subscriber creates what the mint depends on (an invitation's profile). With these three and `before_mint`, sidekick-web can delete its subclass of `Api::Oauth::Callback::ProvidersController` (rarebit-sre#478).
- `TokenMinter` details: `Result#audit_error` is optional when building a `Result` by hand (host stubs keep working); `audit_errors: nil` raises `ArgumentError` like any unknown mode; a reported audit error is logged at `error` with its first backtrace line; an explicit `profile:` documents that `oauth.audience_profile_resolver` is not consulted; the bound-audience rule lives in one place (`TokenGrantFlow#profile_bound_audience`).
- `before_account` and `before_mint` both receive `audience:` and `scopes:`.
- **An `audience_profile_types` binding keyed by the resource name still applies under `audience: :resource`.** The binding is looked up under the matched `aud` first and, in a `StandardId::ResourceServer`, falls back to the resource's name, so switching a resource to URL audiences no longer silently drops a binding configured as `"mcp" => [...]`.
- **Dynamic-client lifecycle events wait for the outermost transaction** (`ActiveRecord.after_all_transactions_commit`): a host that wraps `ClientRegistration` in its own transaction and rolls it back no longer gets an event for a client that never existed.
- `StandardId::ResourceServer` resolves a resource's `origin:` callable once per request.

## [0.50.0] - 2026-10-20

### Changed

- **`AudienceResolver`: the client's registered `metadata["audience"]` now outranks the `audience` parameter.** The registered default is set by the server (`dynamic_registration_attributes`) or an operator; letting the request's `audience` beat it meant an openly registered client could ask `/authorize` for another allowed audience, which every consumer's shim had prevented by stripping the parameter. New order: `audience_resolver` hook → registered default → `audience` param → RFC 8707 `resource`. Hosts that set `audience_resolver` to return the registered default are unaffected; a client with no registered default behaves as before.

### Added

- **`c.oauth.authorize_scope_resolver`**: normalise the requested scope at `/authorize` once the client and audience are known and before `audience_scopes` is enforced — collapse a hierarchy, narrow to what the audience consumes, append a default. Callable `(scope:, audience:, client:, request:)` returning a String, Array or nil (unchanged); the answer is what the code is issued with and what consent shows. Validated at boot.

## [0.49.1] - 2026-10-20

### Fixed

- **Dynamic registration refuses non-https redirect URIs** (`invalid_redirect_uri`): https, or http only on a loopback host (RFC 8252 §7.3), and at most 10 entries — the rules every consumer's own registration operation enforced and the gem's model (which also serves operator-registered clients) does not. Applies to RFC 7592 updates too.
- **A refused registration no longer leaves an owner row behind**: the `dynamic_registration_owner` callable now runs inside the registration transaction, so a host creating a per-registration owner record gets it rolled back when the client is invalid.
- **`StandardId::ResourceServer`'s scope check defers to the auth layer**: with no session (the action skipped `verify_access_token!`, e.g. a 405 responder) it no longer raises `NotAuthenticatedError` itself, matching `AudienceVerification`.

## [0.49.0] - 2026-10-20

### Added

- **Dynamic client registration pins what the client may not choose, and RFC 7592 manages it.** `c.oauth.dynamic_registration_attributes` (Hash or callable `(metadata:, request:)`) pins `scopes`, `metadata` (e.g. `"audience" => "mcp"`, which `/authorize` now reads), `access_token_lifetime`, `authorization_code_lifetime`, `require_consent` and `description` on every registered client; with no `scopes` pinned, a pinned audience's `audience_scopes` vocabulary is the client's scope. `c.oauth.dynamic_registration_auth_methods` allowlists `token_endpoint_auth_method`. `dynamic_registration_owner` may now take `(metadata:, request:)`. Migration **`20261020120000`** adds `registration_access_token_digest` to client applications; once run, registration returns a one-time `registration_access_token` + `registration_client_uri`, and `GET`/`PUT`/`DELETE /oauth/register/:client_id` (RFC 7592) read, update (client-shaped members only) and deregister (deactivate + revoke refresh tokens) the client, authenticated by that token and throttled separately (`c.rate_limits.dynamic_registration_management_per_ip`, 60/hour). **`StandardId::PurgeStaleDynamicClientsJob`** (also in `CleanupAllJob`, `standard_id:cleanup:dynamic_clients`, and scheduled daily by the install generator) deletes deregistered clients and never-authorized ones after a grace window. Replaces the per-app `RegisterDynamicClient` operation (and sidekick's RFC 7592 update/delete/purge) every consumer carried.
- **RFC 9728 protected-resource metadata and `StandardId::ResourceServer`.** `c.oauth.protected_resources = { "mcp" => { path: "/mcp" } }` declares the resources a host serves, keyed by audience; `standard_id_protected_resource_routes` serves their documents at `/.well-known/oauth-protected-resource(/<path>)` (also under the engine mount), built by `StandardId::Oauth::ProtectedResourceDocument` with `scopes_supported` from `audience_scopes`, `authorization_servers` from the issuer, and any other member from the entry. `include StandardId::ResourceServer` + `protected_resource "mcp", scopes: %w[mcp]` is the bearer check a resource server needs: token verification, audience verification, optional scope requirement, and RFC 6750 `401 invalid_token` / `403 insufficient_scope` responses whose `WWW-Authenticate` challenge carries the `resource_metadata` pointer the MCP authorization spec requires. Replaces the protected-resource controller and the hand-rolled 401 every consumer carried. A request with no credential gets the RFC 6750 §3.1 form (realm + `resource_metadata`, no error code); `metadata_url` raises `ConfigurationError` for an unconfigured audience instead of naming a bare URL; `resource` is computed, never configured.

- **`/authorize` resolves the audience server-side** (`StandardId::Oauth::AudienceResolver`): `c.oauth.audience_resolver` (callable) when set, else the `audience` param, else the RFC 8707 **`resource`** param mapped through the new **`c.oauth.resource_audiences`** hash, else the client's registered default `metadata["audience"]`. The result is bound to the authorization code as before. `resource` is now a permitted parameter on both authorize flows and accepted at the token endpoint. A dynamically registered client whose registration stamps `metadata["audience"]` therefore gets its `aud` with no audience-injecting shim in front of the endpoint — the shim every consumer carried (sidekick-web #1126 → nutripod-web #949 → luminality-web #821 → fundbright-web #809).
- **`c.oauth.audience_scopes` is enforced at `/authorize`**: a scope outside the resolved audience's vocabulary is refused with `invalid_scope` before anything is issued (unconfigured audiences and empty scopes pass through, as before). This is the one behaviour change for a consumer that already configures `audience_scopes`: a client requesting a scope outside its audience's vocabulary now gets `invalid_scope` where it used to get a code. The check is only as strong as `allowed_audiences` at the token endpoint, since a client-supplied `audience` still outranks the registered default.
- **`StandardId::InvalidTargetError`** (`invalid_target`, RFC 8707 §2): raised at `/authorize` when `c.oauth.resource_audiences` is configured and the `resource` parameter is not in it. With no mapping configured the parameter is ignored, so a host relying on the client's registered default still gets it when MCP clients send `resource` on every request.
- `c.oauth.audience_resolver` and `c.oauth.audience_scope_resolver` are now checked at boot by `Config::CallableValidator` (an unsupported keyword fails at boot, not at request time). The audience resolver must return a String, Symbol or nil; anything else raises `StandardId::ConfigurationError`.

### Added

- **`StandardId::TokenMinter.mint(account:, audience:, grant_type:, scopes:, client_id:, claims:, expires_in:, refresh_token:, request:)`**: mint a token for an account the host already authenticated, through the same pipeline as `/oauth/token` (`Oauth::DirectMintFlow`, not reachable from the endpoint): audience validation, audience → profile binding, `scope_claims` / `claim_resolvers` / `custom_claims`, the AccountStatus / AccountLocking guards, `OAUTH_TOKEN_ISSUING` / `OAUTH_TOKEN_ISSUED`, optional refresh token (bound to `client_id`'s application) and session persistence when a request is passed. Replaces the hand-rolled `JwtService.encode` mint sites that re-derive the initializer's claim resolvers (sidekick-web has nine).
- **`c.social.before_mint`** (callable): runs on the API social callback after the account is found or created and before the token is minted, with any subset of `account:`, `provider:`, `social_info:`, `provider_tokens:`, `params:`, `request:`. Raising refuses the sign-in through the callback's existing cleanup. Replaces the host subclass of `Api::Oauth::Callback::ProvidersController` that reordered those steps by copying the method body (sidekick-web, re-synced on 6 of the last 10 bumps).

## [0.48.1] - 2026-10-20

### Added

- **`StandardId::RetryDelayError`** (an `InvalidRequestError`, with `retry_after` seconds) is what the OTP resend cooldown (`passwordless.retry_delay`) now raises, and **`Otp.issue` reports it as `error_code: :cooldown`** instead of the generic `:invalid_request`. A host that wraps `Otp.issue` can tell "a usable code was issued moments ago" apart from a real failure and keep its own cooldown copy — which is what fundbright-web needed before it could drop its advisory lock around `Otp.issue` now that the cooldown check is atomic (0.48.0). Every existing `rescue StandardId::InvalidRequestError` keeps working.

## [0.48.0] - 2026-10-20

### Added

- **Refresh tokens are bound to their `ClientApplication`**, and the `refresh_token` grant refuses a token whose application has been deactivated or deleted. Migration `20261020000000_add_client_application_id_to_standard_id_refresh_tokens` adds the nullable column; each grant records the application its `client_id` resolved to (authorization_code, client_credentials, any grant whose `client_id` names one) and every rotation copies it to the successor. The refusal is the same 400 `invalid_grant` / "Refresh token is no longer valid" every other dead token gets, so a leaked token learns nothing from it. Deactivation suspends (reactivating the application restores its tokens, with one deliberate exception: a replayed, already-rotated token still trips reuse detection and revokes its family, suspended or not); deletion is final. A row minted before the migration ran is bound lazily on its next rotation by `client_id`, and refused meanwhile if an application with that `client_id` exists and is inactive. A token whose `client_id` is not a registered application (social sign-in refreshes as the provider's name) is untouched. `/oauth/introspect` reports a refresh token bound to a gone or deactivated application as inactive. Replaces the host-side prepend sidekick-web carried as `config/initializers/standard_id_refresh_client_guard.rb` (core-platform-brain#490), which can be deleted once this is installed. `ClientApplication#refresh_tokens` is the new association; there is deliberately no foreign key, so a deleted application stays detectable from the token's side.
- **`c.inactive_account_status`** (symbol, default `:inactive`): the enum key `StandardId::AccountStatus` declares for a deactivated account, and so its stored value and predicate. A host whose status column already says `"suspended"` sets `:suspended` and adopts the concern — `suspended?`, the `suspended` scope, `deactivate!`, and the OAUTH_TOKEN_ISSUING / SESSION_CREATING / SESSION_VALIDATING guard (which then raises `AccountDeactivatedError, "Account is suspended"`) — without renaming a database enum value under running processes. `inactive?` stays as an alias; `:active` itself is refused with a `ConfigurationError` at include time. `activate!` / `deactivate!` stamp `activated_at` / `deactivated_at` only when the columns exist. Replaces the hand-rolled subscriber fundbright-web carries in its initializer (fundbright/delivery-ops#438).
- **`c.oauth.introspection_liveness`** (callable, default nil) and **`c.oauth.introspection_claims`** (array, default `[]`): `/oauth/introspect` runs the host's own liveness check after the gem's (signature, expiry, refresh-token row, parent session, bound ClientApplication) and renders the bare `{"active": false}` on a falsy answer or an exception (logged); and echoes the named extra claims (`profile_type`, `gid`, …) on an active response, standard members winning. Lets sidekick-web delete its app-owned RFC 7662 controller (187 lines + spec), which existed to re-check the token's profile row and return those two claims.
- **`ClientApplication.live`**: the scope form of `#active?` (`active` AND no `deactivated_at`), now what `RefreshToken#client_application_live?` queries, so there is one definition of a live application.
- **Lib-level OTP start limits**: `c.rate_limits.otp_start_per_target` (default 5 per 15 minutes, keyed per realm + channel + address) and `c.rate_limits.otp_start_per_ip` (per hour, default 0 = off) are enforced inside `Passwordless::BaseStrategy#start!`, so they hold for a host that drives `generate_passwordless_otp`, `StandardId::Otp.issue` or the strategy from its own controllers, operations or jobs — paths the engine's controller-level limits never see. Counted on the same store as those (`StandardId::RateLimiter::STORE`, which `RateLimitHandling::RATE_LIMIT_STORE` now aliases). A tripped limit raises the new `StandardId::RateLimitExceededError` (an `InvalidRequestError`; 429 `rate_limit_exceeded` with `Retry-After` from the API error handler, a flash on the web login page, `error_code: :rate_limited` from `Otp.issue`). Raise it alongside any controller per-target limit you raise, or it becomes the binding one. The per-target default equals the API's existing per-target limit, so an API caller sees no change; the per-IP limit is opt-in because the right ceiling depends on how many real users share an address.

### Changed

- **The OTP resend cooldown is atomic.** `BaseStrategy#start!` now runs the `retry_delay` check and the challenge insert in one transaction, serialised per (realm, channel, address) with a PostgreSQL transaction-scoped advisory lock (a no-op on other adapters). Two concurrent starts for one address used to both pass the check and both issue, and creating the second code invalidated the first, so the user held a dead one (fundbright delivery-ops#345; fundbright-web wraps `Otp.issue` in its own advisory lock for this and can stop). `PASSWORDLESS_CODE_REQUESTED` is published once that transaction has committed (still before `PASSWORDLESS_CODE_GENERATED`), so a subscriber's own writes cannot be rolled back with a failed insert; the flip side is that a subscriber which raises now leaves the user with an invalidated previous code and no new one delivered, so subscribers to this event should not raise.

### Fixed

- **The mobile bounce (`POST /auth/callback_mobile/:provider`) no longer corrupts every relayed key after the first.** Its page wrote the redirect URL into a JS string with `j()`, which ERB then HTML-escaped, so the browser navigated to `?code=…&amp;state=…` and each later key (`state`, `user`, `id_token`, …) arrived as `amp;<key>`. The URL is now emitted with `to_json`.
- **The mobile bounce relays `error`.** Apple posts `error=user_cancelled_authorize` (and no code) when the user backs out; the app now receives it, so it can tell a cancel from a failure.

### Upgrade

- Run `bin/rails standard_id:install:migrations && bin/rails db:migrate`. Until the column exists the gem neither writes nor reads the binding, and the boot-time migration check names it. Deactivated applications are refused by `client_id` lookup even before the migration; deleted ones need the column. Tokens minted before the migration whose application had **already been deleted** cannot be told from a provider-named token and keep rotating, unbound, until `refresh_token_lifetime` expires them; revoke their sessions by hand if that is too long.

## [0.47.0] - 2026-10-19

### Added

- **`c.oauth.disabled_grant_types`** (array, default `[]`): grant types the token endpoint refuses even though the engine implements them. A disabled grant answers exactly like an unknown one — 400 `unsupported_grant_type`, "Unsupported grant_type: <name>" — before the flow's parameters are read, so a caller cannot distinguish "disabled" from "never implemented", and both discovery documents drop it from `grant_types_supported`. Hosts that routed email+password sign-in through their own API and closed the resource-owner password grant with a `prepend` on `PasswordFlow` / `TokensController` (luminality-web `config/initializers/standard_id_password_grant.rb`) can replace the patch with `c.oauth.disabled_grant_types = %w[password]`.
- **`c.oauth.password_grant_requires_verified_identifier`** (boolean, default `false`): when on, `grant_type=password` refuses a credential whose identifier is unverified with the same 400 `invalid_grant` / "Invalid username or password" it gives a wrong password, and publishes `AUTHENTICATION_FAILED` with `error_code: "identifier_unverified"`. Until now the grant minted tokens for a sign-up that never confirmed its email, bypassing verification the host enforces on its other login paths. Off by default so an upgrade changes nothing; turn it on wherever the grant stays enabled.

### Changed

- `PasswordFlow#emit_authentication_failed` takes optional `error_code:` / `error_message:` (defaults unchanged) so the verified-identifier refusal can be told apart in audit subscribers.
- `StandardId::Oauth::GrantTypes` (`.disabled`, `.disabled?(name)`) is the single reader of `oauth.disabled_grant_types`, used by both the token endpoint and the discovery documents so they cannot normalise the list differently (#375).

## [0.46.0] - 2026-10-05

### Added

- **Callback `iss` for providers (RFC 9207).** The web and API social callbacks pass the request's `iss` parameter to `get_user_info` as `callback_iss:` when it is a String, so a provider can refuse an authorization-server mix-up without hooking the callback controller itself. On the API callback, `iss` is no longer forwarded to `SOCIAL_AUTH_COMPLETED` subscribers as `original_request_params`, like the other OAuth-flow params.
- **Core-managed PKCE: `Providers::Base.supports_pkce?`** (default `false`). For a provider that returns `true`, `/login?connection=<provider>` generates a fresh verifier per sign-in, stores it with the state and nonce in the encrypted pending-requests cookie, and passes `code_challenge:` / `code_challenge_method: "S256"` to `authorization_url`. The web callback passes the stored verifier to `get_user_info` as `code_verifier:`, and refuses a callback whose stored request has none. The API callback never passes a verifier (it has no server-held flow state; a client-supplied `code_verifier` is not forwarded), and the API social login grant refuses a PKCE provider. `build_authorization_url` emits `code_challenge` / `code_challenge_method` when `options` carries them; `Providers::Base.pkce_s256_challenge(verifier)` computes the S256 challenge. Providers that do not opt in see no change: both new kwargs reach them only through `**options`, and nil values are not passed. See the README, "Callback `iss` and core-managed PKCE".

### Fixed

- **Social-link races are classified correctly under MySQL/InnoDB `REPEATABLE READ`.** When a concurrent login committed a rival `(provider, sub)` or `(identifier, provider)` row after this login's lookup, the re-read that decides who won ran inside the link transaction as a plain `SELECT`. Under `REPEATABLE READ` that read the transaction's earlier snapshot, missed the rival, and re-raised the `RecordNotUnique`: a 500 with no `SOCIAL_LINK_BLOCKED` instead of a retryable `invalid_grant` (or adopting a same-account rival). `SocialAuthentication#classify_social_link_race!` now uses locking reads (`SELECT ... FOR UPDATE`), which always see the latest committed row. PostgreSQL (`READ COMMITTED`) already saw the rival and behaves as before; on SQLite the lock is a no-op.
- **A refused request's new account is reclaimed when the login it was kept for fails too.** Since 0.45.0, `AccountCleanup.destroy_newly_created!` keeps a refused request's new account when a concurrent login (B) has already signed in to it. If B then failed as well, B revoked its own session or refresh token but, not having created the account, removed nothing, so the account and its identifier were left behind with no way in and blocked a later signup for that address. The kept account now remembers the session and refresh-token ids it was kept for (in `StandardId.cache_store`, for one hour), and the social callbacks and `handle_authentication_denied` call the new **`AccountCleanup.reclaim_for_failed_adopter!`** with what the failing login issued. The account is removed, under the same row lock, only when one of those credentials was among the remembered ones and nothing else is signed in to it; if another login still is, the account is kept for that one instead. A login that succeeded, or any other later sign-in, never triggers the removal. This needs a cache store shared by all processes (e.g. Solid Cache or Redis); with a per-process store or `:null_store` nothing is remembered and the account is kept, as in 0.45.0.
- **`SOCIAL_ACCOUNT_LINKED` is no longer published for a link that was never recorded.** When `SocialAuthentication#record_social_identity!` found a `(provider, sub)` row that was then removed (for example by a concurrent account cleanup) before `classify_social_link_race!` re-read it, it returned without inserting: the provider backfill committed and `SOCIAL_ACCOUNT_LINKED` was published, yet no `(provider, sub)` row existed, so later logins were not matched by subject. The `sub` is free at that point, so the login now goes on to insert the row (any rival that commits meanwhile is classified as before), and the event is published only for a row that was inserted or adopted. Under MySQL/InnoDB `REPEATABLE READ` the uniqueness validations of that insert read the transaction's snapshot, which still holds the removed row, and raised `RecordInvalid`; when the locking re-read finds no rival, the insert is now retried once without validations (every other validation passed, and unique indexes back both uniqueness rules).

## [0.45.0] - 2026-10-04

Two opt-in hooks that the org-IdP provider plugin (`standard_id-void_which_binds`) needs. With neither configured, behaviour is unchanged.

### Added

- **`Providers::Base.trusted_for_linking?`** (default `false` for every provider, including Google and Apple). When a provider returns exactly `true`, the `:strict` link_strategy may link its login to an existing account that was created through **another** provider, when the emails match. Every 0.44 (L1-01) guard still applies, and one more is added for this path:
  - the provider must report `email_verified` as `true` / `"true"` (`:email_unverified` otherwise);
  - the existing email identifier must itself be verified, closing pre-account hijacking (`:link_required` otherwise);
  - the identifier must not be linked to a different `sub` from that provider (`:subject_mismatch`);
  - a stored `(provider, sub)` match still wins over any email match.

  Only an organisation's own IdP, whose email claims the organisation provisions and verifies (e.g. moneta's broker-local directory), should return `true`. A public IdP must not: anyone who controls an address there could take over the matching account here. See the README, "Trusted linking for the organisation's own IdP".
- **`c.login_method_policy`**: a callable consulted in every flow that establishes a new authentication, after the credential is proven and before any session, token or cookie is created. It receives any subset of `account:`, `auth_method:` (`:password`, `:passwordless`, `:social`, `:remember_me`, `:unspecified`), `provider:`, `request:` and `flow:`. Return truthy to allow, `false`/`nil` to refuse, or raise `StandardId::LoginMethodDenied` with a message. Default `nil` (allow all). Covered flows:
  - web: `/login` password, `/signup`, `/login_verify` passwordless, the social callback, remember-me re-authentication, and host calls to `session_manager.sign_in_account`;
  - API: the `password`, `passwordless_otp` and `refresh_token` token grants, the `/api/oauth/callback/:provider` social callback, and host calls to `Api::TokenManager#create_device_session` / `#create_service_session`.

  The `refresh_token` grant is checked with the method of the **original** sign-in (flow `:oauth_refresh_token`; see below). `authorization_code`, the implicit flow and `client_credentials` derive from an earlier authentication (or have no account) and are not gated. A refusal redirects to `/login` with the message as the alert on the web, returns `403 access_denied` on the API, signs out silently for remember-me, and removes an account that the same request had just created. A refused `refresh_token` grant answers `400 invalid_grant` ("Refresh token is no longer valid", the same as any dead refresh token, so the presenter learns nothing) and revokes the token family. The table and the full contract are in the README under "Restricting sign-in methods".
- **Authentication lineage** (`StandardId::AuthLineage`). The sign-in method and provider are recorded and carried along: web sign-in → `BrowserSession#metadata` (`auth_method`, `auth_provider`) → the authorization code minted from it (`metadata`) → the refresh token → every rotated successor. Migration **`20261004000000_add_auth_method_to_standard_id_refresh_tokens`** adds the two nullable `auth_method` / `auth_provider` string columns to `standard_id_refresh_tokens`. There is no default, index or backfill, so on PostgreSQL the change is metadata-only and safe under StrongMigrations. Until the migration has run the gem does not write the columns. `Web::TokenManager#create_browser_session` and `Oauth::AuthorizationFlow.new` take an optional `auth_lineage:`.
- **`StandardId::LoginMethodDenied`** (subclass of `AuthenticationDenied`, so existing web handling covers it; `oauth_error_code` `:access_denied`, `http_status` `:forbidden`) and the event **`authentication.method.denied`** (`AUTHENTICATION_METHOD_DENIED`; payload `account`, `auth_method`, `provider`, `flow`, `error_message`). The event is in `SECURITY_EVENTS`, so audit trails that record `standard_id.authentication.*` pick it up.
- `Web::SessionManager#sign_in_account` takes optional `auth_method:`, `provider:` and `flow:`. `Api::TokenManager#create_device_session` and `#create_service_session` take optional `auth_method:` and `provider:`. Host code that signs accounts in itself should pass `auth_method:`; without it a configured policy sees `:unspecified`.
- `StandardId::AccountCleanup.destroy_newly_created!`, extracted from `LifecycleHooks#destroy_newly_created_account` so the API grants can share it.

### Changed

- **A refused social login no longer leaves its provider link behind.** On the web and API callbacks, the `(provider, sub)` row and any provider backfilled onto a `NULL`-provider email identifier are written only once the login is accepted, in one transaction. When the login-method policy, `before_sign_in`, a scope/profile check or anything later refuses the sign-in, nothing is written. On the web the write shares a transaction with the final redirect, so a redirect that raises (e.g. an `after_sign_in` URL on a host that is not allowed) rolls the link back too. Links that existed beforehand are kept.
- **`social.account.linked` is published only after the link is written.** It was published as soon as an email match was found, so a refused login left an audit record of a link that never existed. A login that matches an existing link by `sub` still publishes it at match time. Because the link has already committed when it is published, a subscriber that raises no longer fails the login: the error is logged and reported to `Rails.error` (`handled: true`). Put guards on events that fire before anything is written.
- **A refused request's new account is removed only if nothing else is using it.** `AccountCleanup.destroy_newly_created!` now locks the account row and keeps the account when it has an active session or refresh token (the refusing request revokes its own first); it returns `true` when it removed the account. The social callbacks take the same lock before writing a link and fail when the account is gone. So a concurrent login for the same email either signs in first and the account is kept, or fails with a retryable error (web: `/login` with an alert; API: `400 invalid_grant`) and a retry creates a fresh account. It never signs in to, or links to, an account that is being removed. The API callback now revokes the refresh token (and its session) the grant persisted even when the grant raised after writing them (`TokenGrantFlow#issued_refresh_token`).
- When two logins race to create the same `(provider, sub)` row and the winner belongs to a different account, the loser now fails with `invalid_grant` instead of signing in to one account while the subject is linked to another. The link is now written with an explicit find-then-insert (no longer `find_or_create_by!`), and every way the race surfaces is classified: a rival row found by the SELECT, a uniqueness-validation `RecordInvalid` (rival committed after the SELECT), or a unique-index `RecordNotUnique` (rival committed after validation). A rival for the same account is adopted. Any other `RecordInvalid` still propagates. The refusal raises `StandardId::SocialLinkConflictError` (a subclass of `InvalidGrantError`, so clients still see a retryable `invalid_grant`) and publishes `SOCIAL_LINK_BLOCKED` with the new reason **`:subject_conflict`**, after the link transaction has rolled back. The web callback no longer reports it as `SOCIAL_AUTH_FAILED`, which is for infrastructure failures. When instead the `(identifier, provider)` index wins (a concurrent login linked the same identifier to the provider under another sub), the reason is `:subject_mismatch`.

### Upgrade notes

1. Run `bin/rails standard_id:install:migrations && bin/rails db:migrate` (one new migration: two nullable columns on `standard_id_refresh_tokens`).
2. Nothing changes until you set `c.login_method_policy` or a provider plugin returns `trusted_for_linking? == true`.
3. **Before enabling a restrictive policy (e.g. `standard_id-void_which_binds`' `require_for_staff`), update host code that signs accounts in itself.** Calls to `session_manager.sign_in_account(account)` and `Api::TokenManager#create_device_session` / `#create_service_session` without `auth_method:` reach the policy as `:unspecified`. A staff policy treats that as "not via the org IdP" and refuses: the call raises `StandardId::LoginMethodDenied`, which is an `AuthenticationDenied`. Pass the real method (e.g. `auth_method: :password`, or `:social` with `provider:`) and rescue `StandardId::AuthenticationDenied`. Known call sites without it: nutripod-web (`ApplicationController`, `Inertia::ApplicationController`, `InviteAcceptancesController`, `Auth::SessionActions`) and fundbright-web (`OrganisationInvitationsController`, `PlatformInvitationsController`, `Widget::OffersController`, `Auth::SessionActions`).
4. **Expect existing OAuth clients to re-authenticate once a restrictive policy is on.** Refresh tokens minted before 0.45 (or before the migration) carry no method and are checked as `:unspecified`, so such a policy refuses them (`invalid_grant`) and revokes their family. This fails closed by design. Existing browser sessions are not re-checked; revoke them if they must end.

### Fixed

- **Remember-me restore raised `ArgumentError` (500).** `SessionManager#load_session_from_remember_token` passed `remember_me: true` to `Web::TokenManager#create_browser_session`, which has no such keyword, so every request carrying a valid remember-me cookie and no live session failed. The restored session now records its lineage as `auth_method: "remember_me"`, the method the login-method policy checked, so refresh tokens derived from it are re-checked as `:remember_me`.
- **The OAuth `password` grant failed for every existing user.** `PasswordFlow` preloaded `credential: :account`, but `Credential` reaches the account through its identifier and has no such association. Any request that found a credential raised `ActiveRecord::AssociationNotFoundError` (500). A wrong password for an existing login also returned 500 (`false.account`) instead of `400 invalid_grant`. Both have existed since the grant was added. The grant had no request-level coverage; `spec/requests/standard_id/api/oauth/password_grant_spec.rb` now covers it.

## [0.44.0] - 2026-10-02

**Security fix (L1-01): social login could take over an existing account by email.** Behaviour change and a new migration; see **Upgrade notes**.

### Security

- **Social logins are now matched on the provider's stable subject id (`sub`), and linking to an existing account requires a provider-verified email.** `SocialAuthentication#find_or_create_account_from_social` used to look up `EmailIdentifier.find_by(value: email)` and sign the login in to that account. It never looked at `sub`, and `email_verified` only decided whether a *new* identifier was marked verified. Under `link_strategy: :trust_provider`, or under the default `:strict` for any email identifier with a `NULL` provider (every identifier created before migration `20260311000000` added the column, and every identifier the gem creates outside social login: password signup, passwordless, `find_or_create_by_verified_email!`), a provider token that merely *claimed* an address, verified or not, signed in as that address's account. Both the web callback (`Web::Auth::Callback::ProvidersController`) and the API callback (`Api::Oauth::Callback::ProvidersController` → `Oauth::SocialFlow`) went through this method; `SocialFlow` and `SocialLoginGrant` themselves do no account lookup. Resolution is now:
  1. `(provider, sub)` matches a `StandardId::SocialIdentity` → that account, whatever email the provider now reports.
  2. The email matches an existing identifier → link only if the `link_strategy` allows it, the identifier is not already linked to a **different** `sub` from the same provider, and the provider reports `email_verified` as `true` or `"true"` (Apple and Google's tokeninfo send the string). This holds under `:trust_provider` too. A successful link stores the `sub`.
  3. Otherwise a new account is created exactly as before (an unverified provider email still creates an unverified identifier), and the `sub` is stored.

  Each refusal emits `SOCIAL_LINK_BLOCKED` and raises `StandardId::SocialLinkError` instead of creating a duplicate account. The web callback already turns that error into a redirect to `/login` with an alert; the API callback returns `403 access_denied`.

### Added

- **`standard_id_social_identities`** (migration `20261002000000_create_standard_id_social_identities`) and the `StandardId::SocialIdentity` model: `account_id`, `identifier_id` (the email identifier the link was made through), `provider`, `subject`, unique on `(provider, subject)` and on `(identifier_id, provider)`. Both foreign keys are `ON DELETE CASCADE`, so deleting an identifier or account needs no new step.
- `StandardId::SocialLinkError#reason`: `:link_required` (the strict strategy refused, as before), `:email_unverified` or `:subject_mismatch`. `SOCIAL_LINK_BLOCKED` carries the same `reason`. The constructor's new `reason:` keyword is optional and defaults to `:link_required`, so code that builds the error itself is unaffected.

### Changed

- `email_verified` is read strictly: only `true` or `"true"` (any case) count. Google's OAuth2 v2 userinfo key `verified_email` is accepted when `email_verified` is absent, because standard_id-google ≤ 0.5.0 returns that endpoint's JSON unchanged on its code and access-token paths.

### Upgrade notes

1. **Install and run the migration**: `bin/rails standard_id:install:migrations && bin/rails db:migrate`. It creates one new, empty table; nothing existing is rewritten and nothing is backfilled. Existing social users get their row on their next login (on a verified email). Until it has run, the gem logs a warning once per process, skips subject matching, and still enforces the verified-email requirement; the boot-time missing-migration check and `StandardId::Checks::Migrations` also report it.
2. **Upgrade standard_id-google to 0.6.0** alongside this release if you use it. Its code-exchange and access-token paths read Google's v2 userinfo endpoint, which returns `id` / `verified_email` rather than `sub` / `email_verified`, so on ≤ 0.5.0 those logins carry no `sub` (they still work, matched by verified email every time). 0.6.0 adds `sub` and `email_verified`. standard_id-apple already returns both from the verified ID token.
3. **Expect refusals where a link used to go through silently.** A social login whose provider reports the email as unverified can no longer attach to an existing account (it previously did under `:trust_provider`, or for a `NULL`-provider identifier). Google and Apple report `email_verified: true` for the address on almost every account, so this should be rare; subscribe to `SOCIAL_LINK_BLOCKED` and read `reason` to see it. A host that builds custom copy from `SocialLinkError` may want per-`reason` messages.
4. `link_strategy` keeps its meaning (`:strict` default, `:trust_provider`); no config change is needed.


## [0.43.2] - 2026-09-25

### Fixed

- **`CleanupExpiredSessionsJob` failed on every run once an expired session had a refresh token** (sidekick-web SIDEKICK-WEB-3K / cron monitor SIDEKICK-WEB-3M: `PG::ForeignKeyViolation … violates foreign key constraint "fk_rails_db44ba6f6e" on table "standard_id_refresh_tokens"`). `standard_id_refresh_tokens.session_id` references `standard_id_sessions` with no `ON DELETE` action, and `Session.where(...).delete_all` skipped the model's `dependent: :nullify`. This affected every host that schedules the job, directly or through `CleanupAllJob`, and nothing was ever cleaned up. Now, per batch of 1,000 (`batch_size:`), in one transaction, with the candidate rows re-checked under `FOR UPDATE SKIP LOCKED`:
  - **An expired session that still has a live refresh token (unrevoked, unexpired) is kept.** Refresh tokens deliberately outlive their session's expiry: `RefreshTokenFlow#validate_parent_session!` checks revocation, not expiry, since 0.35.x, so `refresh_token_lifetime` alone decides how long a client stays signed in (jumpdrive-web runs 1-day browser sessions against 30-day refresh tokens). Deleting such a session would detach its token and lose "revoking this session ends its access". Revoking the token, as `Session#destroy` does, would sign the client out early. The session is collected on a later run, once its tokens are dead, so at most `refresh_token_lifetime` after it would otherwise have gone.
  - **Dead refresh tokens (revoked or expired) of the sessions being deleted are detached** (`session_id` → `NULL`, as `dependent: :nullify` does) rather than deleted. `CleanupExpiredRefreshTokensJob` removes them on its own window, and until then a replayed revoked token still triggers reuse detection.
  - A host whose copy of the migration added `on_delete: :nullify` to that FK (sidekick-web's `db/schema.rb` shows one, although its production constraint evidently has none) no longer has live tokens silently detached from their sessions either.
- The other cleanup jobs had no such hazard. Nothing references `standard_id_authorization_codes` or `standard_id_code_challenges`, and the only foreign key into `standard_id_refresh_tokens` is its own `previous_token_id`, which is `ON DELETE SET NULL`. `standard_id_refresh_tokens.session_id` is the only foreign key into `standard_id_sessions`, in the gem, standard_id-provider and all five apps.

### Changed

- **Requires Rails 8.1** (`rails >= 8.1`, was `>= 8.0`; #344, merged since 0.43.1). All five consumer apps already run Rails 8.1.3.1, and 8.0 was never tested in CI.

### Upgrade notes

Bump only. The first run after upgrading deletes, in batches, the backlog of expired sessions the job never managed to remove.

## [0.43.1] - 2026-09-24

Fixes found while shipping 0.43.0. **Take this instead of 0.43.0** — hosts on `c.passwordless.delivery = :built_in` with the WebEngine mounted (jumpdrive-web, nutripod-web) would otherwise email email-verification codes as "your sign-in code".

### Fixed

- **Verification codes no longer use the sign-in email.** The built-in `PasswordlessDeliverySubscriber` sent `PasswordlessMailer#otp_email` ("Your sign-in code" / "Use the following code to sign in") for every realm, which 0.43.0 made reachable from WebEngine `verify_email/start` (realm `"verification"`). Only the `"authentication"` realm gets `otp_email` now. Every other realm — `verify_email`, `Otp.issue` contact verification, step-up — gets the new **`PasswordlessMailer#verification_email`** ("Your verification code" / "Use the following code to complete your verification"). Both emails state the challenge's actual expiry (the new `expires_in_minutes` param) instead of assuming `code_ttl`. There is still no built-in SMS delivery.
- **The WebEngine `verify_email` / `verify_phone` start 422 now gives the real reason.** The response body used to be a fixed `"invalid email"` / `"invalid phone"`; it now matches the flash: the format error, the host `username_validator`'s message, or the retry cooldown ("Please wait N seconds before requesting another code").
- **`PASSWORDLESS_CODE_SENT` no longer claims `delivery_status: "sent"` for codes the engine never delivered.** It was emitted as `"sent"` after every non-manual issue, including when delivery belonged to a host subscriber, or to none at all (`Otp.issue(delivery: :custom)` with no subscriber). It is still emitted in the same cases (so audit trails that record `standard_id.passwordless.*` keep their row), but `delivery_status` is now:
  - `"sent"` — the built-in mailer enqueued the email (`deliver_later` returned a job);
  - `"failed"` — the built-in mailer was responsible but did not enqueue it: the enqueue raised (the subscriber logs the error) or Active Job refused it (`deliver_later` returned `false`);
  - `"delegated"` — a host `PASSWORDLESS_CODE_GENERATED` subscriber is responsible (global `:custom`, `Otp.issue(delivery: :custom)`, or SMS), so the engine cannot confirm a send.

  Never emitted for `Otp.issue(delivery: :manual)`, as before. None of the five apps subscribes to `PASSWORDLESS_CODE_SENT` or reads `delivery_status`. fundbright-web, luminality-web and nutripod-web audit `standard_id.passwordless.*`, and jumpdrive-web audits all `standard_id.*`, so their stored `passwordless.code.sent` rows will now carry `"delegated"` (fundbright-web, luminality-web) or `"sent"` / `"failed"` (jumpdrive-web, nutripod-web) instead of a blanket `"sent"`.

### Added

- **i18n for the built-in OTP emails** (`config/locales/en.yml`): `standard_id.passwordless_mailer.{otp_email,verification_email}.{subject,greeting,intro,expiry,ignore,footer}`. Override any key in the host's locale files. The gem ships only `en`; in any other `I18n.locale` a key the host has not translated falls back to the English copy (no "translation missing", with or without I18n fallbacks enabled). An **assigned** `c.passwordless.mailer_subject` still wins for the sign-in subject (jumpdrive-web sets one), and its unassigned default equals the i18n default, so nothing changes for a host that overrides neither.
- `PasswordlessDeliverySubscriber.handles?(payload)` — whether the built-in mailer delivers a given `PASSWORDLESS_CODE_GENERATED` payload.
- `CodeChallenge#built_in_delivered` — a transient flag (not persisted) the built-in subscriber sets once it has enqueued the email.

### Upgrade notes

Nothing is required. A host that overrides `app/views/standard_id/passwordless_mailer/otp_email.*` (luminality-web, via its React email build) keeps its sign-in template. With `:built_in` delivery, verification-realm codes now render the gem's `verification_email` template unless the host overrides that one too. luminality-web calls `PasswordlessMailer.with(...).otp_email` directly for its own verification flow; that call is unchanged.

## [0.43.0] - 2026-09-24

**Breaking minor.** Removes everything 0.42 deprecated. Every consumer cleared those warnings in its Phase 3 adoption, so for the five apps the upgrade is a version bump — see **Upgrade notes**.

### Upgrade notes

If your app boots on 0.42 with no `StandardId` deprecation warning, **you need change nothing**. Checked against `origin/main` of fundbright-web, jumpdrive-web, luminality-web, nutripod-web and sidekick-web: none assigns a removed setting, uses the singular scope `profile_type:`, calls `Otp.issue(delivery: :custom)`, defines `Providers::Base.setup` or references a `DEPRECATOR` constant. What remains is comments (jumpdrive-web and luminality-web's initializers still carry the old commented-out `# c.passwordless_*_sender` lines; jumpdrive-web the commented `# c.rate_limits.password_login_per_*` lines) — worth deleting, harmless to keep.

| Removed | What to do instead |
|---|---|
| `c.passwordless_email_sender`, `c.passwordless_sms_sender` | A `StandardId::Events::PASSWORDLESS_CODE_GENERATED` subscriber (skip when `event[:skip_sender]`), with `c.passwordless.delivery = :custom` (the default) — as fundbright-web already does. |
| `c.passwordless.enabled` | `c.web.passwordless_login` (it had no effect since 0.8). |
| `c.oauth.client_id`, `c.oauth.client_secret` | Delete — never read. |
| `c.rate_limits.password_login_per_ip`, `password_login_per_email` | `c.rate_limits.login_per_ip`, `login_per_email`. `RateLimitHandling.login_per_ip` / `.login_per_email` now read only these. |
| Scope config `profile_type: "X"` | `profile_types: ["X"]`. |
| `Providers::Base.setup` (called with a warning when a provider defined it) | Initialize in the plugin's Railtie; `setup` is no longer called. standard_id-apple 0.6, standard_id-google 0.5 and standard_id-provider define none. |
| `StandardId::ScopeConfig::DEPRECATOR`, `StandardId::ProviderRegistry::DEPRECATOR` | `StandardId.deprecator` (still registered as `Rails.application.deprecators[:standard_id]`). |

Assigning a removed setting now raises `StandardId::ConfigurationError` **at boot**, with the replacement in the message (`StandardId.config.oauth.client_id was removed in StandardId 0.43: …`), rather than the generic "Unknown field" — and, for the two base-scope senders written through the top-level config, rather than being silently stored and ignored. Reading `StandardId.config.passwordless_email_sender` still returns `nil`, so a host spec asserting it is unset (fundbright-web's `spec/lib/otp_delivery_spec.rb`) keeps passing. A scope still using `profile_type:` raises at boot too (`ScopeConfig.validate_all!`, run by the engine): ignoring the key would have left the scope with no profile requirement at all.

`ignored_columns` for `ClientApplication#refresh_token_lifetime` is **kept**. All five apps have merged the column-drop migration, but it only runs with each app's next production deploy, and ignoring an absent column is harmless. It goes in a later minor.

`ostruct` was already dropped from the runtime dependencies in 0.42 (nothing in `app/` or `lib/` uses `OpenStruct`); it stays a development dependency for the specs.

### Changed

- **`StandardId::Otp.issue(delivery: :custom)` no longer needs a sender callback.** It hard-required `passwordless_email_sender` / `passwordless_sms_sender` (raising `ConfigurationError` without one) even after 0.42 deprecated them. It now publishes `PASSWORDLESS_CODE_GENERATED` like the other modes, with `delivery: :custom` in the payload; the engine's `PasswordlessDeliverySubscriber` skips such events even when `c.passwordless.delivery` is `:built_in`, so the host's own subscriber is the only one that delivers. Nothing is sent unless the host subscribes. The YARD docs and README table, which still said `:custom` "calls `passwordless_email_sender`", are fixed.
- **`PASSWORDLESS_CODE_GENERATED` payload gains `delivery:`** — the `Otp.issue` mode (`:built_in` / `:custom` / `:manual`), `nil` when the code was not issued through `Otp.issue` (sign-in). `skip_sender` is unchanged.
- **WebEngine `verify_email` / `verify_phone` start actions issue their code through `Otp.issue`** (realm `"verification"`, 10-minute expiry as before), so delivery goes through the event — the built-in mailer under `delivery: :built_in`, the host subscriber otherwise. They used to call the sender callbacks directly and sent nothing without them. They now also get the strategy's format validation, `username_validator`, retry-delay cooldown and previous-code invalidation; a rejected target renders 422.
- The passwordless strategies no longer have a `sender_callback`.

### Added

- **`StandardId::CleanupAllJob`** runs the four cleanup jobs inline — one recurring entry, so the schedule can carry one cron monitor (the gem's jobs carry none). A failure in one does not skip the rest; the first error is re-raised afterwards so the run still fails its check-in. Subclass it to attach a Sentry cron monitor — README *Scheduled Maintenance* has the snippet. This is jumpdrive-web's `StandardIdCleanupJob`, upstreamed: jumpdrive-web can make its job a subclass (keeping its monitor); the other four apps can collapse their four entries into one if they want a monitor.
- **`ConfigSchema::Scope#assigned?(field)`** — true only when the host assigned the field (even to `nil`). `key?` is true for every declared field, since defaults are written at config build, so it could not tell a provider field set in the initializer from one falling back to ENV.
- **`ConfigSchema::Scope#refresh_defaults!`** re-resolves the default of every unassigned field — including provider ENV fallbacks, which are otherwise read once at boot.
- **`StandardId::Testing::ConfigHelpers#with_provider_env`** (`require "standard_id/testing"`; also `StandardId::Testing.with_provider_env`): sets ENV variables, re-resolves unassigned fields, runs the block and restores both, so a host can test "set `APPLE_CLIENT_ID` → provider enabled". The provider round-trip helper now restores a never-assigned field via `assigned?`.
- `ConfigSchema` DSL `removed :name, "hint"` for settings taken out of the schema.

### Documentation

- README Sentry span snippet: `finish` now guards `set_span(parent)` (`Scope#set_span` raises `ArgumentError` on `nil`) and says why a missing parent means no span.
- README: ENV-fallback resolution timing, `assigned?` and `with_provider_env`; the passwordless-delivery section shows the `skip_sender` guard and every payload key.
- `docs/MIGRATION_GUIDE.md`: a 0.42 → 0.43 section.

## [0.42.0] - 2026-09-24

### Upgrade

- **Hosts can delete their `StandardId::* .strict_loading_by_default = false` block** (fundbright-web, luminality-web, nutripod-web `config/initializers/strict_loading.rb`; sidekick-web's StandardId lines in the same file). Every gem model now works under `strict_loading_by_default = true` + `:raise` through every gem flow; see Fixed. Keep an exemption only if *your own* code lazily traverses a gem association (e.g. `identifier.account` in a host controller) — prefer `includes` there instead.
- **sidekick-web:** replace `config/initializers/standard_id_tracing.rb` with the README's Sentry subscriber for `StandardId::Instrumentation` (see Added).
- **Every host but fundbright-web:** schedule the cleanup jobs you are missing (README *Scheduled Maintenance*).
- **Watch for deprecation warnings** (now routed through `Rails.application.deprecators`, so they follow each app's `config.active_support.deprecation`): fundbright-web's `passwordless_email_sender` is the one live use among consumers — see Deprecated.
- **Hosts with `APPLE_*` / `GOOGLE_*` variables in their environment:** those now enable the provider even if never assigned — see the ENV-fallback entry under Changed.

### Added

- **`ActiveSupport::Notifications` instrumentation of the token endpoint** (`StandardId::Instrumentation`): `authenticate.standard_id` around every token grant's `authenticate!`, `audience_profile_binding.standard_id` around audience→profile binding, and `audience_profile_resolve.standard_id` around `AudienceProfileResolver.resolve!` (nested inside the binding event). Block events with `flow` / `grant_type` / `audience` payloads; `StandardId::Instrumentation::PATTERN` subscribes to all three and to none of the `standard_id.*` domain events. The README has a drop-in Sentry span subscriber. **sidekick-web can delete `config/initializers/standard_id_tracing.rb`** (which prepends Sentry spans onto the private `RefreshTokenFlow#authenticate!`, `TokenGrantFlow#enforce_audience_profile_binding!` and `AudienceProfileResolver.resolve!`) in favour of that subscriber; span ops stay `standard_id.authenticate` / `.audience_profile_binding` / `.audience_profile_resolve` (the prepend used `standard_id.refresh_token_flow.authenticate` etc. — update any saved Sentry queries).
- **`rails g standard_id:install` schedules all four cleanup jobs** in `config/recurring.yml` (Solid Queue, under `production:`, hourly and staggered) when that file exists; idempotent, `--skip-recurring` to opt out. The post-install checklist now lists all four jobs (it named two). A new README *Scheduled Maintenance* table lists every job, its grace windows and the recommended cadence, with a paste-ready snippet. Only fundbright-web schedules all four today; **luminality-web, nutripod-web, sidekick-web and jumpdrive-web should add the missing ones** (paste the README snippet). No engine-side `schedule_cleanup_jobs` switch: Solid Queue reads a single schedule file, so an engine cannot register recurring tasks cleanly.
- **Missing-migration guard.** `StandardId::MigrationCheck` compares the gem's `db/migrate` to the host's migration files **by name** (surviving `install:migrations`' re-timestamping) and, optionally, to `schema_migrations`. A boot check (`config.missing_migrations`: `:warn` by default in development/test, `:ignore` elsewhere, `:raise` opt-in; file-system only, never touches the database) catches gem migrations that were never copied — the way fundbright-web, luminality-web and nutripod-web ran for months without `20260416180511`. `StandardId::Checks::Migrations` is a standard_health-compatible, non-critical check (one directory scan + one `schema_migrations` read, `:ok` memoized per process). `config.ignored_migrations` skips a deliberately superseded/deferred one. Two built-in exceptions: `SUPERSEDED_BY` treats `20260414200000` (plain 4-column code_challenges index) as satisfied when `20260416180511` (its partial, concurrent replacement) is installed, so fundbright-web and luminality-web, which skipped it on purpose, are not flagged; `DEFERRED_UPGRADE_STEPS` reports `20260915000000` (the column drop hosts hold until 0.41.1+ is deployed) as a pending upgrade step (`severity: :info`: info log at boot, `:ok` with `pending_upgrade_steps` in the health check), never as an error. Checked against every consumer's `origin/main`: no errors, only that pending step.
- **Provider-plugin helpers on `StandardId::Providers::Base`** (protected class methods, stable signatures): `rescue_to_oauth_error`, `verify_nonce!`, `build_authorization_url` and `extract_tokens`. standard_id-apple and standard_id-google each carry private copies of all four and can drop them in their next releases. `verify_nonce!` compares in constant time and — unlike the plugin copies — never puts the expected nonce in its error message.
- **`StandardId::Providers.plugin_railtie(:name, klass)`** defines the Railtie that registers a provider plugin, replacing the near-identical `railtie.rb` and `if defined?(Rails)` guard every plugin carries.
- **Provider enablement:** `Providers::Base.enabled?`, `configuration_errors`, `configured?`, `enabling_config_field` and `required_config_fields`; `StandardId.enabled_social_providers` and `StandardId.social_provider_enabled?(name)`. Plugins mark fields `required: true` in `config_schema`. Use `StandardId.social_provider_enabled?(:google)` instead of `StandardId.config.google_client_id.present?` (sidekick-web's `Bootstrap::SetupController` and `InvitationAcceptanceController`).
- **Boot-time provider validation.** Once every plugin has registered, an enabled provider missing required fields is logged as a warning; `c.social.provider_misconfiguration = :raise` raises `StandardId::ConfigurationError` in production instead (still a warning elsewhere). This is the two-stage Apple credential check sidekick-web rebuilds by hand in `config/initializers/standard_health.rb`; it applies to a provider once its plugin declares its required fields.
- **ENV defaults for provider config fields.** A field the host never assigns falls back to the ENV variable named after it, upper-cased (`GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `APPLE_CLIENT_ID`, `APPLE_MOBILE_CLIENT_ID`, `APPLE_PRIVATE_KEY`, `APPLE_KEY_ID`, `APPLE_TEAM_ID`) — the scheme sidekick-web runs in production and the install template already used. Plugins can rename a field's variable with `env: "NAME"` or opt out with `env: false`. Explicit configuration, even `nil`, always wins.
- **`Providers::Base.flow_for(params)`** resolves the API callback flow (`:web` / `:mobile`).
- **Inertia prop `enabled_social_providers`** (`string[]`), and `social_providers` now carries `<name>_enabled` for every registered provider. `google_enabled` / `apple_enabled` are still always present.
- **`StandardId::Testing` provider examples:** `it_behaves_like "a registered StandardId provider", :google` and the `be_a_registered_standard_id_provider.with_config_fields(...)` matcher, replacing the duplicated `spec/initializers/standard_id_provider_*_spec.rb` in sidekick-web and luminality-web. Loaded by `require "standard_id/testing"` under RSpec.

### Changed

- **`ScopeConfig#allow_registration` is now enforced** (it was documented "reserved for future use" and never read). Passwordless sign-in may create an account iff the global switch allows it **and** the active scope's `allow_registration` is not `false` — a scope can only restrict:
  - WebEngine `login_verify`: `web.passwordless_registration && scope.allow_registration`.
  - Host controllers using `StandardId::PasswordlessFlow#verify_passwordless_otp`: the caller's `allow_registration:` (default `true`) `&&` the scope from `LifecycleHooks#current_scope_config`, when the controller includes it.
  - The Inertia `enabled_mechanisms.passwordless_registration` prop reports the effective per-request value.
  - With no active scope nothing changes. Consumers checked: nutripod-web (`storefront: allow_registration: true`, passes `true`) and fundbright-web (all scopes `false`, already passes `false`) see no behaviour change.
  - Not applied to the API OAuth `passwordless_otp` grant (no scope is resolved on API token requests — `scope_resolver` is a WebEngine concept and host resolvers may assume a browser session), nor to password signup / social account creation, which have their own switches (`web.signup`, provider config).
- `ScopeConfig#allow_registration?` and `ScopeConfig.registration_allowed?(global, scope_config)` added; an explicit `allow_registration: nil` now means the default (`true`).
- **`primary_key_type` / `foreign_key_type` are no longer monkey-patched onto every `ActiveRecord::Migration`.** They moved to `StandardId::MigrationHelpers`, which the gem's migrations now `include` explicitly. Host copies installed before this release (which call the helpers without the include) keep working: a migration class defined from a file whose name is a StandardId migration (with or without the `.standard_id` suffix) gets the module automatically. A host's **own** migration that happened to call `primary_key_type` without defining it will now raise `NameError` — define it in that migration (Active Storage's copies define their own and are unaffected). The engine's `config/initializers/migration_helpers.rb` is gone.
- **`ostruct` is no longer a runtime dependency** — nothing in `app/` or `lib/` uses it; it is now a development dependency for the specs' `OpenStruct` doubles. On Ruby 4 `ostruct` is a bundled gem, so a host using `OpenStruct` must list it in its own Gemfile — fundbright-web, luminality-web and nutripod-web already do; sidekick-web and jumpdrive-web don't use it.
- Gemspec summary (and README/AGENTS) say Rails 8, matching `rails >= 8.0`, instead of "Rails 7/8".
- **No more hard-coded provider names in the host.** Inertia `auth_page_props`, the built-in ERB login/signup views and the API callback (`connection == "apple"`) now go through `ProviderRegistry` and provider capability methods.
- **Behaviour change — ENV fallback:** an app that has `APPLE_CLIENT_ID` (etc.) in its environment but never assigned `apple_client_id` now has that provider enabled. If that variable means something else in your app, assign the field explicitly (`c.social.apple_client_id = nil`).

### Deprecated

Runtime warnings only, all through `StandardId.deprecator` — everything below still works exactly as before. Config settings are removed in v2.0; `Providers::Base.setup` stops being called in 1.0.

- **`StandardId.deprecator`**, registered as `Rails.application.deprecators[:standard_id]`, so StandardId warnings follow the host's `config.active_support.deprecation` behaviour (`:raise` in test, `:log`/`:notify` elsewhere) and `Rails.application.deprecators.silence`. `ScopeConfig::DEPRECATOR` and `ProviderRegistry::DEPRECATOR` are now aliases of it; the former previously was a private, unregistered instance that only ever printed to stderr. Schema fields can declare `deprecated: "message"`; assigning a non-nil value warns (pointing at the assigning line), reads never do.
- **`oauth.client_id` / `oauth.client_secret`** — never read. OAuth clients are `ClientApplication` / `ClientSecretCredential` records. Delete the lines.
- **`passwordless.enabled`** — no effect since 0.8. Use `web.passwordless_login`.
- **`rate_limits.password_login_per_ip` / `password_login_per_email`** — use `rate_limits.login_per_ip` / `login_per_email` (same values; they also govern passwordless OTP sends).
- **Scope config `profile_type:` (singular)** — already warned; now through the registered deprecator. Use `profile_types: [...]`.
- **`passwordless_email_sender` / `passwordless_sms_sender`** — deprecated since 0.1.7 in docs, now at runtime. Deliver from a `StandardId::Events::PASSWORDLESS_CODE_GENERATED` subscriber (skip when `event[:skip_sender]`), which runs synchronously inside the request — so fundbright-web's `I18n.locale` capture for `AuthMailer` works unchanged — and leave `passwordless.delivery = :custom` so the engine's built-in mailer stays out of the way. Callers of `Otp.issue(delivery: :custom)` switch to the default `delivery: :built_in`, which then defers to that subscriber. Note: the WebEngine `verify_email` / `verify_phone` start actions still call the senders directly and emit no event, so a host relying on them should keep the sender until that is addressed.
- **`Providers::Base.setup`** is removed from the base class (no known plugin overrode it). A provider that still defines `setup` keeps having it called on `register`, with a deprecation warning (through the shared `StandardId.deprecator`); it will stop being called in 1.0.

### Fixed

- **Gem flows no longer lazy-load under strict loading, so gem models run strict.** The dummy app previously exempted `Identifier`, `Session`, `Credential`, `PasswordCredential`, `ClientSecretCredential` and `AuthorizationCode`; that list is gone and the whole suite runs with every gem model strict. Fixed reads:
  - `AuthorizationCode.lookup` preloads `:account` (read by the token exchange's `OAUTH_CODE_CONSUMED` event and `token_account` — Sentry FUNDBRIGHT-WEB-X).
  - Client-secret authentication (`TokenGrantFlow#validate_client_secret!`) preloads `:client_application` (read by the client-credentials `AUTHENTICATION_SUCCEEDED` event and `token_client`).
  - The social-login identifier lookup and `PasswordResetDeliveryJob` preload `:account`.
  - `Session.revoke_sessions!` without an `account:` (the OAuth revocation endpoint), `Session#revoke!`'s `SESSION_REVOKED` event and `Identifier#mark_account_verified!` (after-commit callback on `verify!`) preload `:account` onto the already-loaded record via the new `StandardId::ApplicationRecord.preload_associations` — they receive records they did not query, so no `includes` could reach them.
  - **One declared exemption:** `Credentiable`'s `has_one :credential` (on `PasswordCredential` and `ClientSecretCredential`) is declared `strict_loading: false`. Its `touch: true` makes Rails read the association from inside its own save/destroy callbacks (`Builder::HasOne.touch_record`), which no call site can preload; without it every credential save raised. It is a one-row read, never an N+1.

- **Hosts running StrongMigrations no longer have to hand-wrap `20260416180511_add_partial_indexes_for_active_session_and_challenge_lookups`.** Its partial `standard_id_code_challenges (realm, channel, target, created_at) WHERE used_at IS NULL` index trips StrongMigrations' "non-unique index with more than three columns" check, so fundbright, luminality and nutripod each had to wrap it in `safety_assured` when installing it. The shape is deliberate (three equality predicates plus the `ORDER BY created_at` column, partial, built CONCURRENTLY), so the migration now asserts that one `add_index` safe itself when StrongMigrations is loaded — the same pattern `20260924000000` uses. Hosts that already installed a hand-wrapped copy need do nothing.

### Documentation

- **0.41.1 upgrade note, added after the fact:** because 0.41.1 lists `refresh_token_lifetime` in `StandardId::ClientApplication.ignored_columns`, any host code that still *assigns* it (dynamic client registration, seeds, rake tasks, factories/specs) now raises `ActiveModel::UnknownAttributeError`. Remove those writes when upgrading — the value was never honoured; refresh-token lifetime is the global `oauth.refresh_token_lifetime`.

## [0.41.1] - 2026-09-24

Bug-fix release. Four of these were found in sidekick-web, which has been carrying host-side prepend patches for three of them; the dummy app now runs with `strict_loading_by_default` so this class of bug fails in the gem's own suite first.

### Upgrade

Read this before bumping — the order matters if you have not yet deployed 0.41.0's migration:

1. **Deploy 0.41.1 first, WITHOUT running `20260915000000_remove_refresh_token_lifetime_from_standard_id_client_applications`.** 0.41.1 ignores the column (see Fixed), so running processes stop reading and writing it.
2. **Run `20260915000000` in a later deploy.** With strong_migrations it still needs wrapping: `safety_assured { remove_column ... }` inside the copied migration's `up` — the column is already ignored, which is the condition strong_migrations asks you to confirm. Hosts that already ran it under 0.41.0 have nothing to do here.
3. **Install and run the new `20260924000000_add_unique_active_device_index_to_standard_id_sessions`** (`bin/rails standard_id:install:migrations`). It is idempotent, builds CONCURRENTLY on Postgres, and needs no `safety_assured` in the host: the one raw-SQL step (detaching duplicate rows) asserts itself safe to StrongMigrations when that gem is loaded. It detaches any existing duplicate active device rows before building the index (see Fixed); nothing is revoked.
4. **Hosts carrying the sidekick-web prepend patches can delete them:** `config/initializers/standard_id_refresh_token_strict_loading.rb`, `standard_id_rotation_leeway.rb` and `standard_id_device_session_upsert.rb` (and their specs). The upsert patch's signature guard will keep passing, so it will not remind you — remove it deliberately.

### Fixed

- **Signing in again after signing out no longer resurrects the revoked device session.** `OauthSessionPersistence.upsert_device_session!` looked the device's row up with a bare `find_by(account:, device_id:)`. Sign-out (`/oauth/revoke` under the default `:account` `revocation_scope`) revokes every active `DeviceSession`, so the next sign-in reused the revoked row, every refresh token minted afterwards pointed at a revoked parent, and `RefreshTokenFlow#validate_parent_session!` refused the very first refresh. The client was sent back to sign-in each time its access token expired, on every device, forever — sidekick-web's companion app, where the audit trail showed dozens of sign-ins a day and not one successful refresh.

  Only rows with `revoked_at: nil` are now reused (newest first); a revoked row stays as history and the sign-in gets a new one. Expiry is deliberately still not part of eligibility — an expired-but-unrevoked row is reused with its `expires_at` bumped, as before. The insert runs inside a savepoint, and on `ActiveRecord::RecordNotUnique` the row that won a concurrent first sign-in is reused rather than failing the token request.

  **New migration `20260924000000`**: a partial unique index on `standard_id_sessions (account_id, device_id) WHERE revoked_at IS NULL AND device_id IS NOT NULL`, so "one active session per device" is a database invariant rather than a property of the account row lock. Before building it, each duplicated group of active rows keeps its newest row as-is and has `:detached:<id>` appended to the others' `device_id`. Detached rows stay active — their refresh tokens keep working until they expire or are revoked — they are just no longer the row a new sign-in reuses. `down` drops the index and leaves the detached suffixes in place (strip `:detached:<id>` to recover the original).

- **The refresh-token reuse leeway no longer 500s under strict loading.** When `refresh_token_reuse_leeway` graces a replayed token, `graced_successor_for` loaded the successor without its `:session`, and `validate_parent_session!` then read it lazily — `StrictLoadingViolationError` on exactly the retry the leeway exists to rescue (sidekick-web SIDEKICK-WEB-3E). The successor is now `eager_load(:session)`ed like the primary lookup. The existing grace specs used session-less tokens, where a nil foreign key never queries; the new ones link the family to a `DeviceSession`.

- **Two graced retries racing to rotate the same successor no longer log the client out.** Two retries of one lost response can both pass `graced_successor_for` while the successor is untouched, then race to rotate it. The loser landed in `handle_concurrent_reuse!` and revoked the family, killing the token the winner had just issued. A request served from a graced successor that loses the rotation race now gets `invalid_grant` **without** revoking anything; the client keeps the winner's response. A request presenting its token directly and losing the race still revokes the family, and a later replay of the superseded token still finds a used successor and revokes as before — the leeway is not widened.

- **A lifecycle hook rejecting a brand-new account no longer 500s under strict loading.** `LifecycleHooks#destroy_newly_created_account` read `account.sessions` / `account.identifiers` lazily, so a `before_sign_in` / `after_sign_in` rejection of a just-created signup raised `StrictLoadingViolationError` instead of redirecting to login, and left the orphaned account behind. The cleanup now reads each association through `.strict_loading(false)`.

- **`StandardId::ClientApplication` ignores the dropped `refresh_token_lifetime` column.** 0.41.0 removed the column without ignoring it first, so on a rolling deploy processes still on the old code named it in every INSERT/UPDATE once the migration ran. `self.ignored_columns += %w[refresh_token_lifetime]` makes the deploy-then-drop order in **Upgrade** safe. It will be removed in a future minor.

- **The documented per-challenge OTP attempt ceiling was wrong.** `passwordless.max_attempts_per_challenge` is unset by default and falls back to `max_attempts` (default `3`), so an untouched install burns a challenge after 3 wrong codes — but the install generator template, the schema comment and the 0.16.0 entry below all said `5`. They now say `3`, and a spec pins the template's value to the runtime default. The literal `5` in the resolver is a real last resort (both settings nil or zero, since a zero ceiling would burn every challenge on its first wrong code) and is now named `StandardId::Passwordless::FALLBACK_MAX_ATTEMPTS_PER_CHALLENGE`. No behaviour change.

### Changed

- **The dummy app runs with `strict_loading_by_default = true`** and `:raise`, as every consumer does. `spec/dummy/config/initializers/strict_loading.rb` exempts the gem models hosts exempt (`Identifier`, `Session`, `Credential`, `PasswordCredential`, `ClientSecretCredential`, `AuthorizationCode`); `RefreshToken`, `ClientApplication`, `ClientGrant`, `CodeChallenge` and `Account` stay strict. `STRICT_LOADING=full bundle exec rspec` drops the exemptions to show the remaining backlog. Test-suite only; no runtime change.

## [0.41.0] - 2026-09-15

### Added

- **Per-audience scope vocabulary hook.** An app can now declare, per audience, the set of scopes a client targeting that audience may request and be granted — the mechanism sidekick-web needs to express its per-audience MCP scope vocabularies (`mcp`, `mcp:read`, `mcp:eval:run`, …) through the gem instead of hard-coding a single flat `scopes_supported` list shared by every audience. This is the scope-side counterpart to the existing `audience_profile_types` binding: that binds an audience to a required profile, this binds an audience to a grantable scope vocabulary, and the two are configured and read the same way on purpose.

  `c.oauth.audience_scopes` is a static `audience => Array<String>` map; `c.oauth.audience_scope_resolver` is an optional callable `->(audience:, client:, configured_scopes:) { … }` for apps that compute the vocabulary dynamically (per-client entitlements), filtered by arity like every other gem callable and returning `nil` to fall back to the static map. `StandardId::Oauth::AudienceScopeResolver` reads them and exposes `scopes_for`, `configured_for?`, `permits?`, `filter` (narrow a grant to the vocabulary), `disallowed`, and `assert!` (fail-closed, raising `InvalidScopeError` / RFC 6749 `invalid_scope`, naming only the client's offending scopes so the endpoint is not a vocabulary-enumeration oracle).

  An **unconfigured** audience fails **open** everywhere — `filter`/`assert!` pass requested scopes through unchanged — exactly like `audience_profile_types` skips its check when unmapped, so an app that does not model per-audience vocabularies sees no behaviour change. The resolver ships ahead of any mint-/registration-time wiring so the hook API can be settled in review first, mirroring how `AudienceProfileResolver#resolve!` shipped before its strict path was wired.

### Removed

- **The per-client `refresh_token_lifetime` column is dropped** (`standard_id_client_applications`), resolving the #765 asymmetry. It was never honoured: `TokenLifetimeResolver.refresh_token_lifetime` resolves the refresh-token lifetime **globally** from `oauth.refresh_token_lifetime` and has no per-client branch, so the column advertised a knob that did nothing. Refresh-token lifetime is a global policy by design — a client's re-authorization cadence is governed by **revocation**, not by a per-client lifetime (see the 0.39.x linked-session reasoning: "Revocation is the property the estate wants; lifetime remains `refresh_token_lifetime`'s job, which already exists and is already configured per host"). Access- and authorization-code lifetimes remain per-client.

  **Migration:** consumers pick up `20260915000000_remove_refresh_token_lifetime_from_standard_id_client_applications` (idempotent, reversible). The global `oauth.refresh_token_lifetime` config is unchanged and continues to govern refresh-token lifetime for every client.

## [0.40.0] - 2026-09-05

### Fixed

- **`sign_in_account` now supersedes a nil memoised earlier in the same request.** With the `session_resolved` / `account_resolved` memo introduced in the entry below, a guard or shared prop that read `current_account` before the sign-in action ran would have kept returning nil for the rest of that request. Sign-in now memoises the new session and resets the account memo, so the next `current_account` re-derives the account through `load_current_account` — `config.account_scope` and `strict_loading!(false)` apply exactly as on an ordinary authenticated request (caught in review of #326 and #327).

- **An anonymous request no longer queries the session table on every `current_account` call, and no longer writes an empty Rails session.** `Web::SessionManager#current_session` memoised with `Current.session ||= …`, which never memoises a nil answer, so a visitor with no session paid the `BrowserSession.by_token(nil)` lookup on every read — shared props, guards, locale selection, nav helpers — five or six times per page. On one consumer's marketing homepage that was ~6 session-table queries per anonymous request and the app's single largest query by total time (fundbright/delivery-ops#598). Worse, the "no session" branch called `clear_session!`, whose `session.delete` loads the Rack session, and Rack persists every loaded session: a new empty session row and a `Set-Cookie` on every anonymous response, which is what stops a CDN from caching a public page.

  Two new `Current` attributes, `session_resolved` and `account_resolved`, record that the question was answered (nil included) for the rest of the request. `load_session_from_session_token` returns without a query when there is no token, and only falls back to `session[:session_token]` when the Rails session is already loaded or its cookie is actually present on the request (`request.session_options[:key]`) — so a bare GET never allocates one. `load_session_from_remember_token` returns early without a `remember_token` cookie. `clear_session!` only touches the Rails session when it is loaded, and the no-session branch only clears at all when there is stale state to clear (a `session_token`/`remember_token` cookie, or session keys). Hosts that include `StandardId::CurrentAttributes` get the new attributes automatically; a host that hand-rolls `Current` must add them.

## [0.39.0] - 2026-08-10

### Added

- **A refresh whose RESPONSE never arrived no longer costs the user their session.** Rotation assumes the client receives the new token. When it does not — a timeout, a dead radio, the process dying between our `COMMIT` and the client's write — the server has rotated and the client still holds the previous token. Its next refresh presents an already-rotated token, which is indistinguishable from an attacker replaying a stolen one.

  Treating both as an attack costs a healthy session, and the cost is total: `revoke_family!` also kills the **successor the client never received**, so the session cannot be recovered by retrying — every attempt re-presents the same dead token against an already-revoked family. `spec/lib/standard_id/refresh_rotation_lost_response_spec.rb` pins that behaviour before the fix, because it is the part that surprises.

  `config.oauth.refresh_token_reuse_leeway` (default **`0` — off**) allows a replayed token to rotate from its successor instead, but ONLY while that successor is untouched: it must still be active and never itself have been rotated. A **used** successor proves the legitimate client received it, so anything presented afterwards is a genuine replay and the family dies exactly as before. The value is clamped to `RefreshTokenFlow::MAX_REUSE_LEEWAY_SECONDS` (120).

- **`OAUTH_REFRESH_TOKEN_REUSE_GRACED`** is published when the leeway fires. Graced replays are the quiet half of the feature: without an event, the only evidence the leeway is load-bearing is an absence of complaints.

### Notes for hosts

- **Default-off means this release is inert on upgrade for every consumer.** Existing reuse-detection specs pass unchanged. A host opts in explicitly.

- **Enabling it is a deliberate security narrowing, and worth understanding before you do.** It does not claim to distinguish an attacker from an unlucky client — the server cannot. It bounds the damage. An attacker replaying inside the window gets a session, but the real client still holds the successor, and the moment it refreshes, that token is revoked-and-reused: the family dies and the user re-authenticates. Exposure is one refresh interval, against the current guarantee that the *honest* client loses its session.

- **Re-delivering the successor — the ideal, idempotent answer — is not possible here.** Only its digest is stored, by design, so the token string is unrecoverable. Rotating from it is the closest safe equivalent; the unused successor is retired rather than left live.

## [0.38.0] - 2026-08-06

### Added

- **Event payloads now carry record identifiers alongside the records — the emitter half of rarebit-one/rarebit-ops#296.** This gem publishes whole ActiveRecord objects on the notification bus (`account:`, `current_account:`, `session:`, `code_challenge:`), and a record serialises with **all** its attributes. That is how `account.password_digest`, `session.token_digest`, `session.lookup_hash` and the plaintext passwordless OTP in `code_challenge.code` reached append-only audit rows across the estate.

  `standard_audit` 0.11.0 closed its own write path with `dereference_record_metadata`, but it could only ever protect `audit_logs`. Every host subscriber receives the same payload and may put the record into Sentry context, a structured log, or a table of its own — all outside that gem's reach. Curating at the emitter is the only fix that closes the class.

  `config.events.publish_record_identifiers` (default **`true`**) adds `<key>_id` and `<key>_gid` beside every record-valued key and **removes nothing**.

- **`config.events.publish_records` (default `true`) is the opt-out** for hosts ready to stop receiving the records themselves.

### Notes for hosts

- **This release is additive on purpose — no consumer changes behaviour today.** All five consumers configure an `actor_extractor` reading `payload[:actor] || payload[:current_account] || payload[:account]` and calling `to_global_id` on the result, so swapping records for identifiers in one step would break actor attribution in five apps simultaneously.

  The migration path is per-host and provable: point your subscribers at the new `_gid` keys, confirm in staging that nothing depends on the records, then set `publish_records` to `false`. The intended end state is for that to default to `false` in a later major, and for the records to go away in the one after.

- **Both `_id` and `_gid` are published.** A GlobalID carries the class, and `account_id` alone cannot tell an `Account` from anything else sharing a primary key. The audit gems key on the GID.

- **`to_global_id` is rescued.** It raises on an unpersisted record, and publishing sits on the authentication path — an event must never fail because of metadata this method adds to it.

## [0.37.0] - 2026-08-05

### Fixed

- **`refresh_tokens.session_id` is finally populated, and the cause was statement ordering, not a missing feature.** Every refresh token in every consuming app had a nil `session_id`, so every session→refresh revocation cascade — the gem's own `Session#revoke!`, `Session.revoke_sessions!`, and each app's equivalent — matched **zero rows**, and 0.35.0's parent-session check had no parent to consult. Measured in production: jumpdrive 15 tokens / 0 linked; nutripod 238 / 0, with **177 live at the time of measurement**.

  `generate_token_response` created the refresh token one statement *before* `maybe_persist_session_for_token!` ran, inside the same transaction — so when `persist_refresh_token!` wrote `session_id`, there was no session yet to point at. The link was nil **by construction**, not by omission. Swapping the two statements is the fix; `refresh_token_session_id` now returns the session the same grant just materialised.

  See rarebit-one/rarebit-ops#304.

### Changed

- **BEHAVIOUR NARROWED — `validate_parent_session!` now refuses only on a REVOKED parent, no longer on an expired one.** This is a deliberate relaxation of what 0.35.0 shipped, and hosts should read it before upgrading.

  `Session#active?` is `!revoked? && !expired?`, so the original `return if session.active?` also refused a refresh whose parent had merely aged out. That was harmless while nothing was linked — with no parent, neither branch could fire. The moment linkage above becomes real, an expiry branch silently becomes a **lifetime policy**, and a badly-scaled one: an app running an 86400s `browser_session_lifetime` against a 2592000s `refresh_token_lifetime` would see its session-backed clients drop from monthly to **daily** re-authorization, as a side effect of a security fix that was never about login frequency.

  Revocation is the property the estate wants: an operator revokes a session and access ends. Lifetime remains `refresh_token_lifetime`'s job, which already exists and is already configured per host. Keeping them separate is what lets linkage ship without renegotiating anyone's login cadence.

- **`ServiceSession` is carved out of linkage on purpose.** Machine credentials keep their own lifecycle, matching the exclusion the `:account` revocation scope already makes, so a human's browser logout cannot kill a running CLI or MCP agent sharing the account.

### Notes for hosts

**This release does not retroactively repair your app.** Linkage happens only where the host materialises a session at token-issue time via `config.session.session_type_resolver`. A host with no resolver configured keeps nil `session_id` and is unchanged in every respect. The gem now makes the property *achievable and automatic*; enabling it per app is separate work.

Existing rows cannot be linked retroactively — there is no record of which session issued them.

## [0.36.2] - 2026-08-04

**The third release in one chain, and the last of it.** 0.36.0 made the account guards bite on live sessions; 0.36.1 repaired the 500 that exposed on `ApiEngine`; this repairs 0.36.1's own overreach onto the OAuth token endpoint. That reads like flailing, so state it plainly: 0.36.0 was a correct behaviour change, and each follow-up is a narrower blast radius of the same root cause — an exception pair that no controller in the ancestry had ever had to answer for, meeting two route families with two different wire contracts. 0.36.1 fixed the first family and, by rescuing on the shared parent, silently annexed the second. 0.36.2 draws the line between them. Nothing here reverts 0.36.0 or 0.36.1; resource-endpoint behaviour is byte-identical to 0.36.1.

### Fixed

- **`POST /api/oauth/token` answers `400 invalid_grant` again — not `401 invalid_token` — when the account behind the grant is deactivated or locked.** 0.36.1 registered `rescue_from StandardId::AccountDeactivatedError` / `AccountLockedError` on `StandardId::Api::BaseController`, rendering RFC 6750 §3.1's bearer challenge. That is right for a bearer-**protected resource** (`/api/v1/sessions`, `/api/v1/userinfo`): the caller presented an access token and must be told to discard it. But `StandardId::Api::Oauth::BaseController` re-rescues only `OAuthError`, so both account errors fell through to the inherited bearer handler on every OAuth protocol route as well. The token endpoint is not a protected resource — the client is *obtaining* a credential, not presenting one — so there is no token to challenge, and RFC 6749 §5.2 requires a token-endpoint error object instead. A `401` carrying `WWW-Authenticate: Bearer …` is not a legal answer to a grant request, and a conformant client has no defined way to interpret it.

  `StandardId::Api::Oauth::BaseController` now rescues both errors itself. Rails resolves `rescue_from` handlers most-recently-registered-first and a subclass registers after its parent, so the OAuth handler wins on OAuth routes while `Api::BaseController`'s `401` continues to govern every other API route — unchanged. Specs now pin **both** contracts side by side (`spec/requests/standard_id/api/account_error_response_shape_spec.rb`), since the whole defect was one shape applied to two contracts; the file carries the negative control for each half.

- **Why `invalid_grant`, and why it is rendered explicitly.** RFC 6749 §5.2 enumerates six codes. `invalid_grant` — the grant is "invalid, expired, revoked, … or was issued to another client" — is what an authorization code or refresh token belonging to a disabled account has become: the resource owner's authorization no longer stands and no retry will succeed. `unauthorized_client` was the alternative and is wrong on **subject**: it says the *client* is not permitted to use this grant type, a property of client registration that has not changed. The client is fine; the account behind the grant is not. Mapping account state onto a client-scoped code would send well-behaved clients off to audit a registration that is correct.

  The handler renders that code and status literally rather than routing through `handle_oauth_error`. Both account errors are bare `StandardError`s with no `oauth_error_code` / `http_status`, so `handle_oauth_error`'s `respond_to?` fallbacks would yield `invalid_request` / `400`. The status is right by luck; the code is not — §5.2 reserves `invalid_request` for a **malformed** request, and this request is perfectly well-formed. Worse, the fallback path uses `exception.message`, which would put `"Account is deactivated"` / `"Account has been locked"` straight into `error_description`. Depending on a default that is wrong in two of three fields is a coincidence, not reuse.

- **The `error_description` discloses nothing about account state.** Both errors render the same generic sentence — `"The provided authorization grant is invalid, expired or revoked"` — because whoever presents a grant may not be its legitimate holder, which is the exact scenario the account guard exists for. Telling the presenter of a leaked refresh token that the account is suspended is a disclosure, and returning distinguishable text for "deactivated" versus "locked" is a smaller one. `AccountLockedError#lock_reason` is operator-authored text for logs and admin screens and is surfaced in neither the body nor any header; a spec pins that across both. The specific reason belongs in the host's `ACCOUNT_LOCKED` / `ACCOUNT_DEACTIVATED` subscriber, server-side.

### Documentation

- **README: never guard a `rescue_from` with a `rescue_handlers` check.** This release exists partly because a consumer's own token-endpoint shim was written as `rescue_from X unless StandardId::Api::BaseController.rescue_handlers.any? { … }` — defensive-looking, and a trap. When 0.36.1 registered a handler for that class on the gem superclass, the guard stopped matching, the host's block never registered, and the gem's `401` silently replaced the host's `400` with no error, no deprecation, and nothing in the host's diff. The two failure modes compounded: the gem shipped the wrong shape *and* disabled the shim that would have corrected it. The README now says to register unconditionally — a later registration already outranks the gem's, which is what the guard was groping for. The hazard is the gem's to warn about, since only the gem can create it.

## [0.36.1] - 2026-08-04

**A follow-up to 0.36.0's own regression, released the same day.** 0.36.0 is correct and stays — read its entry first for why `SESSION_VALIDATING` had to start carrying `account:`. This release repairs the fallout of that fix on the gem's own API routes. Two releases land together because the second is only reachable *because* of the first.

### Fixed

- **`StandardId::Api::BaseController` now answers `401` — not `500` — when the authenticated account is deactivated or locked.** 0.36.0 made `AccountStatus` / `AccountLocking` fire on a live authenticated request for the first time, which is the intended behaviour. But `AccountDeactivatedError` and `AccountLockedError` are bare `StandardError` subclasses, under neither `InvalidSessionError` nor `OAuthError`, and the API base controller rescued only those three families. So the very change that started refusing a disabled account's bearer token turned every route under `ApiEngine` — `/api/v1/sessions`, `/api/v1/userinfo`, all of it — into an unhandled exception for that account. Every consumer mounting `ApiEngine` inherited it. Before 0.36.0 the guard was inert on that path, so the hole existed but was unreachable; the release is what exposed it.

  Observed independently in two consumers during the 0.36.0 rollout: `luminality-web`, which has an app-side handler on `Api::ErrorHandling` and so saw only the *gem-owned* routes fail, and `sidekick-web`, which has none and saw its whole API tree fail.

  A 500 is not a refusal. It carries no `WWW-Authenticate`, tells the client nothing about discarding a token that will never work again, and pages the on-call for a routine account state. Both errors now render the established bearer shape — `401`, `{ "error": "invalid_token", "error_description": … }`, plus the matching `WWW-Authenticate` challenge — via the same `render_bearer_unauthorized!` the other credential failures use. No new response shape was invented.

  **Why `invalid_token`.** RFC 6750 §3.1 defines exactly three codes. `invalid_token` covers a token "expired, revoked, malformed, or **invalid for other reasons**", and a token whose subject account has been disabled is invalid for one of those other reasons; it also carries the right client instruction — discard the token and re-authenticate — which is precisely correct here, since no retry with this token can ever succeed. `insufficient_scope` (403) would be wrong twice over: nothing about this is a scope failure, and 403 invites a client to keep the token and retry. `invalid_request` (400) would be wrong because the request is perfectly well-formed.

  `AccountLockedError#lock_reason` is **not** surfaced. It is operator-authored text meant for logs and admin screens, and `WWW-Authenticate` is a quoted string that arbitrary text would break as well as leak. A spec pins that the reason appears in neither the body nor the header.

### Unchanged, deliberately — two decisions worth knowing about

- **The `WebEngine`'s own routes (`/sessions`, `/account`, `/logout`) get no gem-side handler, and this is not an oversight.** `StandardId::Web::BaseController` descends from the **host's** `ApplicationController`, so the `rescue_from StandardId::AccountDeactivatedError` the README has always told hosts to write already covers those routes. A gem handler there would not add safety, it would remove it: Rails scans `rescue_handlers` most-recently-registered-first, and a subclass registers after its parent, so anything the gem registered on `Web::BaseController` would outrank and silently override the host's — replacing a host's "your account has been deactivated" page with whatever the gem chose. `Api::BaseController` has no such escape hatch; descending from `ActionController::API`, there is nowhere in its ancestry for a host to put a handler, which is exactly why only that side is rescued in the gem.

  **Hosts must therefore still carry their own `ApplicationController` handler for these two errors.** If you do not have one, a deactivated or locked account hitting a web route — yours or the engine's — is an unhandled exception. That was true before 0.36.0 for the sign-in path and remains true; 0.36.0 simply widened the set of requests that can reach it from "sign-in and token mint" to "any authenticated request". The README's account sections now spell out which routes the engine answers for and which it does not.

- **`AccountDeactivatedError` / `AccountLockedError` still descend from `StandardError`, not from `InvalidSessionError`.** Reparenting them was considered as the broader fix — it would make every consumer's existing `rescue_from StandardId::InvalidSessionError` catch them automatically, with no consumer change at all — and rejected on two grounds. First, they mean something genuinely different: an `InvalidSessionError` says the credential is no good and the remedy is to sign in again, while these say the credential is fine and the account is disabled, where signing in again will not help and the user needs to be told so. Consumers who deliberately distinguish the two would lose that distinction silently. Second, and decisively, it would hijack handlers hosts have already written: `Web::BaseController` registers `rescue_from NotAuthenticatedError, InvalidSessionError, with: :redirect_unauthenticated_to_login`, so under the reparented hierarchy a host's `rescue_from AccountDeactivatedError` — registered *earlier*, on the parent — would lose to the gem's subclass registration, and every consumer following the README would start bouncing disabled users to `/login` instead of to their account-disabled page. A patch release that quietly re-routes a documented UX is not a patch. The narrow fix leaves both hierarchies and both sets of host handlers exactly as they were.

### Testing

`spec/requests/standard_id/live_session_account_guard_spec.rb` gains three API examples (401 shape for deactivated, 401 shape for locked, and `lock_reason` non-disclosure) and two web examples pinning the delegate-to-host design above. Proven by negative control: with the two `rescue_from` lines deleted from `Api::BaseController`, the three API examples fail with the raw error escaping the request; restored, the file is 14/14 and the suite 2097/2097.

Relates to rarebit-one/rarebit-ops#306.

## [0.36.0] - 2026-08-04

### Security

- **`SESSION_VALIDATING` now carries the `account:` its subscribers guard on, so `AccountStatus` and `AccountLocking` finally stop a LIVE authenticated request.** Both concerns subscribe to `OAUTH_TOKEN_ISSUING`, `SESSION_CREATING` and `SESSION_VALIDATING` and branch on `event[:account]&.inactive?` / `&.locked?`. Neither publisher of `SESSION_VALIDATING` ever sent an `account:` — `Web::AuthenticationGuard#emit_session_validating` and `Api::AuthenticationGuard#emit_session_validating` both published `session:` alone. `Events#enrich_payload` injects `:current_account`, a *different* key, so `event[:account]` was `nil` and that leg of both guards never fired.

  That it was an omission rather than a design is plain from the sibling emitters in the same two files: `emit_session_validated` and `emit_session_expired` each pass `account:`. Only the *validating* hook — the one that runs before the request is allowed to proceed, and therefore the only one of the three that can stop it — left it out.

  **Upgrade implication — expect previously-working sessions and tokens to start failing. That is the fix.** Three shapes were getting through and now do not:

  1. **API bearer tokens, the big one.** `AccountStatusSubscriber` / `AccountLockingSubscriber` revoke `account.sessions.active` on `deactivate!` / `lock!`, but an access token is a stateless JWT with no `Session` row — revoking sessions does nothing to it. Until its `exp`, `SESSION_VALIDATING` was the only thing that could refuse it, and it was inert. Any client holding an access token minted before the account went bad kept working; it now gets `AccountDeactivatedError` / `AccountLockedError` on the next request.
  2. **A status change that skips the callbacks** — `update_all`, `update_column`, a data migration, direct SQL, an admin bulk action. No `ACCOUNT_DEACTIVATED` / `ACCOUNT_LOCKED` event fires, so no session revocation happens, and the browser session stayed live until it expired.
  3. **A session minted after the account went bad by a path that emits no `SESSION_CREATING`.** `Web::SessionManager#load_session_from_remember_token` calls `create_browser_session` directly and publishes nothing, so remember-me re-auth walked straight past the sign-in guard.

  Hosts that lock or deactivate accounts should expect support traffic from users whose sessions used to survive. `sidekick-web`'s `LockAccountModal` copy — *"The user will be immediately locked out / All active sessions will be terminated"* — is now true rather than aspirational.

  **No new query on either hot path.** The web guard reads the `:account` association only when it is already loaded (`SessionManager` loads the session with `eager_load(:account)`) and otherwise falls back to a single indexed `find_by` — it must never lazily touch the association, because several consumers run `strict_loading_by_default` and this emitter is on the path of *every* authenticated request, where a `StrictLoadingViolationError` would turn an inert guard into a 500. It also runs *before* the blank/expired/revoked checks, so it handles a nil session. The API guard threads its `SessionManager` through to reuse the memoized, strict-loading-cleared `#current_account` that `emit_session_validated` resolves anyway.

  The spec that let this survive for so long asserted enforcement by publishing `SESSION_VALIDATING` **by hand** with the very key the real publisher omitted — proof that the subscriber reacts to a correctly-shaped payload, not that any caller produces one. Those examples now drive the real guards over real HTTP requests (`spec/requests/standard_id/live_session_account_guard_spec.rb`), and were confirmed to fail with the `account:` key removed.

  Tracked in rarebit-one/rarebit-ops#306.

### Added

- **`POST /oauth/revoke` logs a warning when `revocation_scope: :grant` resolves a presented `jti` to no `RefreshToken`.** Under `:grant`, presenting an access token is a deliberate no-op that still answers 200 (RFC 7009 §2.2) — correct, because access tokens are stateless and never persisted, but until now completely silent. A client that only ever presents access tokens looked like it was revoking when it was not. As `:grant` is adopted across the estate, post-flip no-ops need to be visible. Emitted via `StandardId.logger&.warn`, consistent with the existing `revocation_scope` fallback warning. No behaviour change. Relates to rarebit-one/rarebit-ops#304.

## [0.35.0] - 2026-07-31

### Security

- **A refresh token is now refused when its parent session is revoked or expired.** `Oauth::RefreshTokenFlow` validated the `RefreshToken` row only — found, not revoked, not expired — and never consulted the session it belongs to.

  So "revoking a session ends that session's access" was not a property of the gem. It was an emergent consequence of every caller reaching for `Session#revoke!` (a transaction that ALSO does `refresh_tokens.active.update_all(revoked_at:)`) rather than the obvious-looking `session.update!(revoked_at: ...)`, which revokes the session row and leaves its refresh tokens live. Two apps wrote the second form independently and shipped it (rarebit-one/nutripod-web#1100, luminalityai/luminality-web#1048), because the natural spec asserts the session's own `revoked_at` — exactly the half that does work.

  On the device path that meant a refresh-token holder kept minting access tokens after the user had explicitly signed that device out. Checking the parent in the flow makes the property true by construction: it now holds however the session was revoked — `revoke!`, a bare `update!`, a bulk `update_all`, a DBA, a data fix — and covers session expiry too.

  **Unaffected:** refresh tokens with no session (`session_id` nil) — the machine-to-machine shape, including `client_credentials`. There is no parent to outlive, so nothing is checked. No configuration flag was added because no flow in the gem legitimately needs a refresh to outlive its session; every token that carries a `session_id` was minted against that session, and rotation carries the same `session_id` forward.

  The refusal reuses the existing `invalid_grant` / `"Refresh token is no longer valid"` response verbatim (RFC 6749 §5.2). A distinct error would be an oracle — it would tell a holder that the token itself is still good and only the session was pulled.

  The parent session is fetched by `eager_load` in the same query as the token row, so the hot `/oauth/token` path gains no extra round trip.

  Tracked in rarebit-one/rarebit-ops#297.

- **`POST /oauth/introspect` reports the same refresh token as `active: false`.** The RFC 7662 endpoint (off by default, behind `config.oauth.introspection_enabled`) checked the `RefreshToken` row and not its session, so it had the identical gap. Left alone it would have reported `active: true` for a token `/oauth/token` now refuses — introspection contradicting the endpoint it describes. Access tokens are unchanged and still introspect as active until their `exp`; that documented limit is unaffected, because they are stateless and carry no `sid`.

## [0.34.0] - 2026-07-31

### Added

- **`config.verify_issuer`** — decouples MINTING an `iss` claim from REQUIRING one. `nil` (default) follows `config.issuer`, which is the historic behaviour and changes nothing. Set `false` to stamp `iss` on new tokens without yet verifying it.

  This exists because the two were one switch, which made adopting an issuer a flag day: every token already in flight was minted without an `iss`, so setting `config.issuer` rejected all of them at once — every access token and, far worse, every refresh token. An app that had never configured an issuer had no safe single step, which is where `nutripod-web` was stuck (rarebit-one/nutripod-web#1111) and why it could not retire its hand-rolled discovery controller with the rest of the estate.

  Migration: set `issuer` with `verify_issuer = false`, wait out `refresh_token_lifetime` (the long pole — access tokens are short), then remove the override. Setting `true` with no issuer raises at boot rather than silently verifying against `nil` and accepting anything.

## [0.33.0] - 2026-07-30

### Added

- **RFC 7662 token introspection** — `POST /oauth/introspect`, behind
  `config.oauth.introspection_enabled` (default **false**). When off the
  endpoint returns 404 and `introspection_endpoint` is not advertised in either
  discovery document, mirroring how `dynamic_registration_enabled` gates
  `/oauth/register`.

  Confidential clients only: `client_id` + `client_secret`, via HTTP Basic or
  the form body (RFC 6749 §2.3.1 — never both). Every failure mode renders
  `{"active": false}` with **no other members**, per RFC 7662 §2.2.

  Throttled per IP via `config.rate_limits.introspection_per_ip` (default 30 per
  15 minutes).

  Two properties are load-bearing and deliberately not what you would reach for:

  - **The rate limit renders `{"active": false}` / 200, never 429.** A 429
    distinguishes "you are throttled" from "that token is not valid", which turns
    the limiter into a token-validity oracle — an attacker probes until throttled
    and then reads the *status code* to classify tokens. This opts out of
    `RateLimitHandling.rate_limit`'s wrapper by passing an explicit `with:`. The
    reason is commented at the call site, because it reads like a bug otherwise.
  - **The limit keys on `request.remote_ip`** — not Rack's `request.ip`, which
    resolves the forwarding chain against Rack's own trusted-proxy list rather
    than `config.action_dispatch.trusted_proxies` and therefore collapses every
    caller behind a CDN into one bucket. And never on the `Authorization` header
    or `client_id`: `rate_limit` is a `before_action` that runs *before* client
    authentication, so a header-derived key is attacker-controlled and a caller
    could mint a fresh bucket per request by rotating it.

  **Know this limit before building an authorization gate on it.** Access tokens
  are stateless — never persisted, carrying no `sid` — so **a revoked session's
  access token introspects as `active: true` until its `exp`**. Introspection
  answers "did we mint this, and is it unexpired?", not "is it still honoured?".
  The only mitigation is a short access-token lifetime. Refresh tokens *are*
  persisted (as `SHA256(jti)`) and are checked against the row, so a revoked or
  expired refresh token introspects as inactive immediately, and is reported with
  `token_type: "refresh_token"`. Both halves are asserted by specs, the access-token
  one deliberately, so nobody later "corrects" the documentation to overclaim.

- `config.oauth.introspection_enabled` and
  `config.rate_limits.introspection_per_ip`, both documented inline in the
  install template.


- `StandardId::ProviderRegistry.declare_config_schemas!`,
  `.declare_config_schema(provider_class)` and `.provider_classes` — public
  entry points for the above. Useful if you define a provider somewhere the
  boot-time sweep cannot see it (e.g. under `app/`, autoloaded) and need to
  declare its fields yourself.

- **`config.association_strict_loading`** — a supported way to opt the gem's own
  associations out of an app-wide `strict_loading_by_default = true`.

  Two consuming apps were reaching into Rails internals to do this:

  ```ruby
  Account.reflect_on_association(assoc)&.options&.[]=(:strict_loading, false)
  ```

  both with a comment asking for exactly this hook. They could not simply
  re-declare the associations: they are declared inside
  `StandardId::AccountAssociations`, and `credentials` is a `has_many :through`,
  where re-declaration risks ordering breakage. Passing `strict_loading:` at
  declaration time is the supported Rails API, and unlike re-declaration it
  works for the `:through` association.

  Covers `Account#identifiers`, `#credentials`, `#sessions`, `#refresh_tokens`,
  `#client_applications`, plus `Session#refresh_tokens` and
  `Identifier#credentials`.

  **Tri-state, and `nil` is not `false`:**

  | value | effect |
  |---|---|
  | `nil` (default) | no `strict_loading:` option is declared at all — the associations inherit the owner's setting, exactly as before |
  | `false` | opt out; may lazy-load even with strict loading on app-wide |
  | `true` | opt in; strict loading enforced even if off app-wide |

  That distinction is load-bearing rather than stylistic. Rails checks
  `reflection.options.key?(:strict_loading)` *before* consulting the owner
  (`Association#violates_strict_loading?`), so declaring `strict_loading: nil`
  would put the key in the options hash and make `reflection.strict_loading?`
  return `false` — silently disabling strict loading on every gem association in
  every app that never asked for it. The option is therefore omitted entirely
  when unconfigured, and a spec asserts the key's absence.

  **Set it in `config/initializers/standard_id.rb`, not in an
  `after_initialize` block.** The associations read it when your `Account` class
  body runs. StandardId raises a `ConfigurationError` at boot naming the ordering
  problem if a declaration disagrees with the configured value — otherwise a
  too-late assignment fails silently, surfacing as an
  `ActiveRecord::StrictLoadingViolationError` deep inside a request or a quiet
  N+1 in production.

- **`StandardId::Session.revoke_all_for!(account, reason:)`** — bulk session
  revocation that cascades to refresh tokens, promoted from the private
  `RevocationsController#revoke_sessions!` where it had lived since the RFC 7009
  endpoint was built.

  Consuming apps that bulk-revoked with a bare
  `Session.where(account:).update_all(revoked_at:)` were silently skipping the
  refresh-token cascade that `Session#revoke!` performs, leaving the holder of a
  refresh token able to keep minting access tokens after a password reset or
  account deactivation — and skipping the `session.revoked` event, so
  audit-trail and account-locking subscribers never learned. This gives them a
  supported API instead of a local re-implementation.

  Two set-based UPDATEs (one per table) rather than `sessions.each(&:revoke!)`,
  which is O(N) UPDATEs plus O(N) cascades — these call sites are admin bulk
  actions and password resets.

  ```ruby
  result = StandardId::Session.revoke_all_for!(account, reason: "password_reset")
  result.sessions_revoked       # => 3
  result.refresh_tokens_revoked # => 5
  ```

  Honours the current scope, so callers narrow as they need:
  `StandardId::DeviceSession.active.revoke_all_for!(account, reason: "logout")`.
  Accepts an account record or a bare id.

  **Events: one `SESSION_REVOKED` per revoked session, never a single
  aggregate** — subscribers must not need a second code path for bulk
  revocation. Because `update_all` skips callbacks, each event is re-emitted
  explicitly after the transaction commits, and each is individually rescued: a
  raising subscriber must not short-circuit the loop and leave later sessions
  without their event, which would permanently desync audit consumers from the
  DB. Callers emit their own aggregate from the returned counts.

- **`StandardId::Session.revoke_sessions!(sessions, account:, reason:)`** — the
  same set-based core over an explicit collection, for callers that have already
  selected the sessions (e.g. the tokens of a single authorization grant).


- **`config.oauth.discovery_endpoint_base`** — where the advertised endpoints
  actually live.

  | value | meaning |
  |---|---|
  | `nil` (default) | the issuer — byte-identical to 0.32.0 |
  | `:request` | `request.base_url` + the detected mount path |
  | `"https://…"` | verbatim |
  | `->(request:) { … }` | for a proxy that rewrites `base_url`, or an app mounting `ApiEngine` more than once (e.g. under host constraints) where no single detected path is right |

  Request-derived is **opt-in, not the default**, on purpose: defaulting to it
  would silently rewrite the document of every app whose issuer host differs from
  the host serving the request — the split-host setup a separate issuer exists to
  express.

  Inside the mount the mount path needs no configuring or detecting: Rails sets
  `SCRIPT_NAME` to the mount prefix, so `request.script_name` *is* the mount
  path, exactly.

- **`standard_id_well_known_routes at: "<mount path>"`** — a routes-file mapper
  helper that serves the documents at the **origin root**.

  RFC 8615 clients probe the origin root, which is outside every engine mount, so
  the gem could not draw those routes itself — this has to live in the host's
  routes file.

  For each metadata document it draws **both** the bare root form and the RFC
  8414 §3.1 **path-inserted** form:

  ```
  /.well-known/oauth-authorization-server
  /.well-known/oauth-authorization-server/api/v1
  ```

  The second looks redundant and is not. §3.1 inserts the well-known segment
  *before* a path-carrying issuer's path rather than appending to it, and that is
  the URL Claude Code actually requests in production. Without it the client 404s,
  falls back to issuer-relative defaults — hitting the engine's own `/authorize`
  rather than a host audience shim — and every subsequent authenticated request
  401s, a long way from the cause. It is drawn for you rather than documented as
  an extra step.

  `only:` / `except:` select among `:oauth_authorization_server`,
  `:openid_configuration`, `:jwks` — `only: :jwks` for an app that keeps its own
  metadata controller but wants the gem's JWKS at the root. `extra_paths:` adds
  further path-inserted suffixes. `path_inserted: false` draws only the bare root
  forms. No path-inserted JWKS is drawn: it is a concrete file path, not a
  document whose location §3.1 relocates.

- **`config.oauth.discovery_metadata_overrides`** — the members that cannot be
  derived: an authorization endpoint pointing at a host-owned audience-injecting
  shim (needed by all five apps, and the original reason they each wrote a
  controller), a scope list deliberately narrower than what the server can mint,
  an auth-method list that must mirror the host's dynamic-registration policy.

  Values are static or callable; a callable receives
  `{ origin:, endpoint_base:, issuer:, request: }` with `origin` carrying no
  path. A **`nil` value removes the member** rather than emitting `null` — real
  apps omit `scopes_supported` entirely, and a typed RFC 8414 member set to null
  is worse than either alternative.

  **Setting `issuer` raises `StandardId::ConfigurationError`**, naming
  `discovery_endpoint_base` as the thing you probably wanted. It is refused
  rather than ignored because an issuer diverging from what the token service
  stamps yields a document that validates against nothing, failing far from its
  cause.

  See `docs/MIGRATION_GUIDE.md` for how to retire a hand-rolled controller.

### Fixed

- **The discovery documents no longer ignore the `ApiEngine` mount prefix.**

  `Oauth::DiscoveryDocument` derived every endpoint from the issuer
  (`base = issuer.to_s.chomp("/")`). An app mounting `ApiEngine` under a prefix
  its issuer does not carry — `/api`, `/api/v1` — therefore advertised
  `<issuer>/oauth/token` while the endpoint actually lived at
  `<origin>/api/oauth/token`. **Every advertised endpoint 404'd.** Both documents
  were affected; the OIDC one had the identical bug.

  All five consuming apps hand-rolled a replacement controller because of it.

  `issuer` and the endpoint base are now separate values, and stay separate.
  `issuer` is a stable security identifier (RFC 8414 §2) that clients match
  byte-for-byte against both their discovery URL and the `iss` claim of issued
  tokens: it is never derived from the request and cannot be overridden.


- `Session.revoke_sessions!` no longer aborts the revocation loop when logging
  itself fails. The rescue around each `SESSION_REVOKED` publish exists so a
  failing subscriber cannot short-circuit the loop and leave later sessions
  without their event — but it logged via `StandardId.logger.error`, and
  `StandardId.logger` is a *memoized* `config.logger || Rails.logger`, so
  whatever the first reader in the process saw is what every later caller gets,
  including a value that is not a logger at all. In that case the rescue raised
  from inside itself and the guarantee evaporated. It now checks the logger
  responds to `error` first.

- **Provider plugin config fields are now declared before host initializers
  run**, so `config.social.google_client_id = ...` works in a plain
  `config/initializers/standard_id.rb` — the way the install template, this
  README, and both plugin READMEs all said it did.

  It did not. `social.google_client_id` is not in the core schema; the plugin
  declares it via `Providers::Google.config_schema`, which reached
  `ConfigSchema.add_field` only through `ProviderRegistry.register`, called from
  the plugin Railtie's `config.after_initialize` — long after
  `:load_config_initializers`. The host's write therefore hit
  `ConfigSchema::Scope#[]=` → `validate!` against a schema that did not yet know
  the field and raised `StandardId::ConfigurationError: Unknown field
  'google_client_id' for scope 'social'`, with nothing in the message to suggest
  the cause was boot ordering. Every consuming app that used a provider plugin
  independently rediscovered the same
  `Rails.application.config.after_initialize { ... }` workaround, and the three
  documented forms disagreed with each other — two of them raised.

  A new core Engine initializer, `standard_id.provider_config_schemas`, runs
  `before: :load_config_initializers` and declares the fields of every loaded
  provider class. **No plugin release is required**: provider classes are
  required at gem-require time, so they are already loaded at that point.

  Only *field declaration* moved earlier. Full `ProviderRegistry.register` —
  which also runs `validate_provider!` and the provider's `setup` — stays in
  `after_initialize`, where host configuration is complete.

  **Existing `after_initialize` wrappers keep working verbatim.**
  `add_field` is retroactive: `Scope#validate!` and `Scope#[]` both consult the
  schema live, the latter falling back to the field's declared default for an
  unwritten key, so declaring a field late is indistinguishable from declaring
  it early. There is nothing to migrate.

  The dummy app now loads a stand-in provider at application-require time and
  writes its fields from an ordinary initializer, so a regression stops the app
  booting rather than failing one assertion.

### Documentation

- The install template's social-login section now states that these fields come
  from the plugin gems, that omitting the gem is what makes them raise, and that
  the `after_initialize` workaround is no longer needed. Documenting "requires
  0.33.0" alone would have been wrong: uncommenting a line without the provider
  gem in the Gemfile still raises.

## [0.32.0] - 2026-07-28

### Changed

- **Session token digests now default to HMAC-SHA256 instead of BCrypt.**
  `Session#token_digest` was a BCrypt hash at bcrypt-ruby's default cost 12.
  BCrypt's cost factor exists to make brute-force of a *low-entropy* secret
  expensive; session tokens are `SecureRandom.urlsafe_base64(32)` — 256 bits —
  so guessing one is infeasible at any hash speed, and the stretching bought
  nothing while costing real CPU on every authenticated request.

  The cost was measured in a consuming app, and it is not small: **~181 ms per
  verify**, paid per *request* rather than per session creation, which collapsed
  API throughput **19.7×** versus the same requests authenticated by JWT (5.07
  vs 99.95 rps at concurrency 1). Every endpoint in that mix shifted by the same
  ~185 ms. Note this is CPU, not lock contention — bcrypt releases the GVL, so
  four concurrent verifies complete in 3.87× less wall time than four serial
  ones; it saturates cores rather than serializing requests.

  The new digest is HMAC-SHA256 under `secret_key_base`, domain-separated from
  `lookup_hash` by both construction and a versioned prefix so the two values
  can never coincide. This aligns session tokens with how the gem already
  handles comparable credentials: `RefreshToken` digests with SHA256, and
  `Session#lookup_hash` is SHA256.

  **Nothing is stranded.** Existing rows are never rewritten and no token
  rotation is needed. `Session#authenticate_token` reads the scheme off the
  *stored* digest — BCrypt digests are self-identifying by their `$2<x>$`
  prefix — so old and new digests verify side by side indefinitely. Sessions
  issued before upgrading keep working at their old cost until they expire or
  are re-issued; sessions issued after are fast.

  **Consumer impact — read this if you verify token digests yourself.** If you
  authenticate opaque session tokens through `Session.authenticate_by_token` or
  `Session#authenticate_token` (the API added in 0.30), there is nothing to do.

  If you still hand-roll the pre-0.30 pattern —

  ```ruby
  BCrypt::Password.new(session.token_digest) == token
  ```

  — **this release breaks you**, and loudly: a newly-created session's digest is
  a 64-character HMAC, so `BCrypt::Password.new` raises
  `BCrypt::Errors::InvalidHash` (or, if you rescue that, rejects every new
  session). That pattern was the only option before 0.30, so it is worth
  grepping for. Two ways out, either fine:

  1. **Switch to the gem's verifier** (recommended, and correct on both
     schemes): `StandardId::Session.api_compatible.active.authenticate_by_token(token)`,
     or `session.authenticate_token(token)` if you already hold the row.
  2. **Stay on BCrypt for now** by setting `config.session.token_digest_cost`
     to your preferred cost. New sessions keep being BCrypt-digested and your
     existing code keeps working, so you can migrate callers on your own
     schedule. You can flip it back at any time — the scheme is read off each
     stored digest, so mixing the two is always safe.

  **If you want BCrypt anyway**, set `config.session.token_digest_cost` to the
  cost you want; that setting now opts *in* to BCrypt rather than merely tuning
  it. Its previous meaning is preserved for anyone who set it deliberately, and
  changing it remains safe in both directions because the scheme is read off the
  stored digest, not off configuration.

## [0.31.0] - 2026-07-27

### Fixed

- **`EmailIdentifier` now rejects dot-atom violations in the local part.**
  `URI::MailTo::EMAIL_REGEXP` models the local part as one flat character class
  that happens to include `.`, so it accepted dot placements RFC 5322 forbids in
  an unquoted local part — a leading dot, a trailing dot, and consecutive dots.
  `a..b@example.com` passed it. Email service providers do not accept these:
  Postmark rejects them at *send* time with `InvalidEmailRequestError`, so a
  typo accepted at sign-up only surfaced much later as a failed delivery job,
  long after the user could have corrected it. The domain pattern is
  `URI::MailTo`'s own, unchanged; only the local part is stricter.

  **Consumer impact.** Addresses your app previously accepted may now be
  rejected at the identifier layer. The validation is scoped to a *changed*
  value, so rows created under the looser rule keep saving until someone edits
  the address — an existing account will not be locked out of a flow that merely
  stamps `verified_at`. Check any test fixtures or seeds using addresses with
  doubled or edge dots.

## [0.30.0] - 2026-07-26

### Added

- **`config.oauth.strict_redirect_uri_matching`** (default `false`). RFC 6749
  §4.1.3 requires a `redirect_uri` that was present at `/authorize` to be
  repeated, identically, at `/token`; the token endpoint previously only
  compared the values when the client bothered to send one, so omitting the
  parameter skipped the check entirely. Strictness is opt-in so the flip is
  deliberate. While it is off, a code minted **with** a `redirect_uri` that is
  redeemed **without** one logs a warning naming the `client_id` — watch for
  it, then set the flag to `true`. Codes minted without a `redirect_uri` are
  unaffected either way, and a *mismatched* value has always been (and remains)
  rejected.

- **`config.oauth.revocation_scope`** (default `:account`, the existing
  behaviour). `POST /oauth/revoke` bulk-revoked **every** active `DeviceSession`
  for the token's subject regardless of which token was presented, so one
  client's logout signed the account out everywhere. Setting it to `:grant`
  narrows revocation to the authorization grant behind the presented token
  (RFC 7009 §2.1): the refresh-token family its `jti` resolves to, plus that
  grant's `Session` when one is linked. A stateless access token resolves to no
  stored artifact and therefore revokes nothing under `:grant` (still `200`,
  per RFC 7009 §2.2) — present the refresh token. An unrecognised value logs a
  warning and falls back to `:account`. `ServiceSession`s remain untouched
  under both settings. The `OAUTH_TOKEN_REVOKED` event payload gains a
  `refresh_tokens_revoked` count alongside `sessions_revoked` (additive).

- **`Session.authenticate_by_token`** / **`Session#authenticate_token`**.
  `Session.by_token` matches only the SHA256 `lookup_hash` — an index key, not
  a credential — so every consumer hand-rolled the mandatory BCrypt verify
  against `token_digest` (and the `BCrypt::Errors::InvalidHash` rescue). The
  new entry point does the lookup and a constant-time digest comparison
  (`ActiveSupport::SecurityUtils.secure_compare`), honours the current scope
  (`Session.api_compatible.active.authenticate_by_token(token)`) and returns
  `nil` rather than raising for blank, unknown, mismatched, or malformed-digest
  tokens.

### Fixed

- `CHANGELOG.md` is now included in the published gem. The gemspec's file glob
  omitted it, so every release to date shipped without one even though the file
  has always existed in the repo — the only gem in the `standard_*` family
  missing it. No code change; `lib/`, `app/`, `config/`, and `db/` are unaffected.

## [0.29.1] - 2026-07-16

### Fixed

- **Signing in during an OAuth flow returned a 500 when `use_inertia` is on.**
  With `config.use_inertia = true`, the WebEngine's auth pages are Inertia
  components, so their form submits are Inertia XHRs. The three
  post-authentication redirects — passwordless OTP verify, password login, and
  signup — used a plain `redirect_to` to send the user on to whatever was
  stashed in `session[:return_to_after_authenticating]`. When that destination
  is a *non*-Inertia controller (the ApiEngine's `/api/authorize` in an OAuth
  round-trip), the Inertia client follows the redirect with the `X-Inertia`
  header still attached, and `inertia_rails`' middleware raises
  `NoMethodError: undefined method 'inertia_configuration'` — a 500 that broke
  MCP/OAuth sign-in outright.

  The root asymmetry: `inertia_rails` mixes its controller module in via
  `on_load(:action_controller_base)`, so `Web::BaseController`
  (`ActionController::Base`) gets `inertia_configuration` while
  `Api::BaseController` (`ActionController::API`) never does.

  All three sites now route through a shared `redirect_after_authentication`
  helper on `Web::BaseController`, which uses the existing
  `InertiaSupport#redirect_with_inertia` — already used for social login and
  signup — to emit a 409 + `X-Inertia-Location` so the browser performs a real
  page visit. Note this is keyed on the *request* being Inertia, not on the
  destination being cross-origin: the destination in the OAuth case is
  same-origin, so an external-only check would not have fixed it.

  The flash notice is now written before redirecting so it survives the
  Inertia branch (which cannot carry `redirect_to`'s `notice:` option).

- **Post-auth redirects to allow-listed deep links raised
  `UnsafeRedirectError`.** `safe_destination?` admits configured non-HTTP
  schemes (e.g. `myapp://`), but `redirect_to` rejects them without
  `allow_other_host:`. Now passed conditionally — mirroring
  `ProvidersController` — so Rails' same-origin backstop still applies to
  everything else. `safe_destination?` itself is unchanged.

## [0.29.0] - 2026-07-15

### Fixed

- **A rate-limited GET no longer drives an unbounded redirect loop.** The shared
  rate-limit handler bounced every tripped action to `request.path`. That is
  safe for a POST/PATCH (its sibling GET is a different action), but v0.28.0
  shipped the first rate-limited GETs — the email/phone verification-code
  *confirm* `#show` actions — so a tripped GET redirected to *itself*: the
  browser followed the redirect, re-incremented the counter, and got redirected
  again, an unbounded loop the victim's browser drives that also permanently
  resets the window. The handler now renders a terminal `429 Too Many Requests`
  on GET/HEAD (no redirect), and keeps the existing same-path redirect for
  non-GET web actions. API responses are unchanged.
- **The `Retry-After` header now reflects the tripped limit's real window.** It
  was hardcoded to 15 minutes, which was 4x too short for every 1-hour limit
  (`verification_start_per_ip`, `password_reset_start_per_ip`, `signup_per_ip`,
  `api_passwordless_start_per_ip`, `dynamic_registration_per_ip`). Each
  `rate_limit` declaration's `within:` is now threaded to the handler (captured
  in the per-limit `with:` closure the instant that limit trips, since
  `ActionController::TooManyRequests` carries no window and a controller may
  declare several limits with different windows), so `Retry-After` matches the
  window that actually fired. A hand-rolled `raise` that bypasses the macro
  falls back to 15 minutes.
- **Blank per-target rate-limit keys no longer collapse into one shared bucket.**
  Five per-target limiters interpolated a param that can be blank, yielding a
  stable key like `"reset-password:"` — a single global bucket (Rails'
  `.compact` does not drop a non-nil empty string), so blank-target spam from
  one source throttled every legitimate user. Affected: web login (by email),
  API passwordless start (by target), email/phone verification start (by
  target), and password-reset start (by email). Each now falls the key back to
  the remote IP when the target is blank, keeping blank spam bounded per-IP
  without poisoning real targets' buckets — mirroring the existing per-audience
  token limiter's "only count well-formed values" shape.

### Added

- **Mechanism-agnostic login rate-limit config: `rate_limits.login_per_ip`
  (default 20) and `rate_limits.login_per_email` (default 5).** The login
  `#create` action branches password OR passwordless, so on a passwordless app
  the existing `password_login_per_*` fields actually govern the OTP-send limit
  — a misnomer that led four consumer apps to write false config comments. The
  new names describe the action, not a mechanism. When unset they inherit the
  deprecated `password_login_*` values, so existing behaviour is unchanged; when
  set they win.

### Deprecated

- **`rate_limits.password_login_per_ip` / `rate_limits.password_login_per_email`
  are deprecated in favour of `login_per_ip` / `login_per_email`.** They remain
  fully honoured (the config schema rejects unknown fields at boot, so a host
  still setting the old names keeps working); the login controller reads the new
  alias and falls back to the deprecated field when the alias is left at its
  default. Follows the `max_attempts` → `max_attempts_per_challenge` alias
  precedent.

## [0.28.0] - 2026-07-12

### Added

- **Rate limiting on the last unprotected auth surfaces.** The web
  password-reset request (`reset_password/start`), password signup, and the
  email/phone code-*confirmation* endpoints now carry Rails-native
  `rate_limit`s, closing email-flooding, account-enumeration,
  account-creation-spam, and distributed code-guessing gaps. New config keys:
  `rate_limits.password_reset_start_per_ip` (10/hr),
  `rate_limits.password_reset_start_per_target` (3/15min), and
  `rate_limits.signup_per_ip` (10/hr); the confirm endpoints reuse
  `otp_verify_per_ip`. All use the existing `RateLimitStore` + centralized 429
  handler.
- **The `passwordless.retry_delay` OTP-resend cooldown is now enforced.**
  Previously the setting existed but did nothing. A resend for the same target
  within the window (default 30s) is rejected with an `InvalidRequestError`;
  the already-issued code stays valid. Set `retry_delay = 0` to disable.

## [0.27.0] - 2026-07-03

### Added

- **Loopback redirect URIs match on any port for public PKCE clients (RFC 8252
  §7.3).** Native apps receive the authorization response on an ephemeral
  local listener whose port cannot be known at registration time. When a
  public client with `require_pkce` presents a redirect URI whose scheme is
  `http` and whose host is a loopback literal (`127.0.0.1`, `::1`, or
  `localhost`), and a registered redirect URI is likewise a loopback URI, the
  comparison now ignores the port — host and path must still match exactly, so
  `127.0.0.1` and `localhost` do not cross-match (RFC 8252 §8.3 recommends the
  IP literals over `localhost`). Confidential clients and non-loopback URIs
  keep strict scheme+host+port+path matching. Registration-time validation is
  unchanged. Token exchange is unaffected: the redirect URI presented at the
  token endpoint is still compared byte-for-byte against the value stored when
  the code was issued.

## [0.26.4] - 2026-06-22

### Fixed

- **WebEngine controller redirects no longer drop the mount prefix on non-root
  mounts.** Isolated-engine `_path` helpers are mount-relative, and
  `redirect_to` / `redirect_with_inertia` (unlike `form_with` / `url_for` view
  URL generation) do not prepend the mount's `SCRIPT_NAME`. So when the engine
  was mounted at a non-root path (e.g. `mount StandardId::WebEngine => "/auth"`),
  redirects produced prefix-less paths that 404'd — most visibly `POST
  /auth/login` redirecting to `/login_verify` instead of `/auth/login_verify`,
  breaking passwordless login. Form actions were never affected. All affected
  redirects (`login` → `login_verify`; `login_verify` / reset-password →
  `login`; session revoke → `sessions`; account update → `account`; and the
  `after_sign_in` denial bounce) now prepend `request.script_name` via a new
  `engine_path` helper (a no-op for root mounts). Regression test added to
  `spec/integration/multi_mount_spec.rb`.

## [0.26.3] - 2026-06-15

### Fixed

- **Unauthenticated access to a protected web page no longer 500s.** The web
  authentication guard (`require_browser_session!`) raises
  `NotAuthenticatedError` / `InvalidSessionError` (for missing / expired /
  revoked sessions) rather than redirecting. The API base controller rescued
  these, but the web base controller did not — so an unauthenticated request to
  a protected web page (e.g. `/sessions`) surfaced as a 500 instead of bouncing
  to login. The web base controller now rescues both and redirects to the login
  page, preserving the original destination.

## [0.26.2] - 2026-06-15

### Security

- **OTP codes and password-reset tokens no longer leak into the logs.** The
  built-in mailers (`PasswordlessMailer`, `PasswordResetMailer`) pass the OTP
  code / reset URL as mailer params, which `deliver_later` serializes as the
  delivery job's arguments — and ActiveJob's log subscriber prints job arguments
  in plaintext on enqueue/perform (e.g. `params: {email:…, otp_code: "03158369"}`).
  StandardId's mailers now deliver via `StandardId::SecureMailDeliveryJob`
  (`ActionMailer::MailDeliveryJob` with `log_arguments = false`), so the
  arguments are kept out of the log stream. Delivery behaviour is unchanged.

## [0.26.1] - 2026-06-15

### Fixed

- **Passwordless `login_verify` OTP input now respects
  `config.passwordless.code_length`.** The built-in ERB verification-code field
  hardcoded `maxlength: 6`, so apps configuring a longer code (e.g.
  `code_length = 8`) rendered a field that truncated input to 6 characters —
  users could not enter the full code. The input now derives `maxlength` from
  `StandardId::Passwordless.otp_code_length` (the same clamped 4..10 value the
  OTP generator uses), exposed to views via a new
  `StandardId::ApplicationHelper#otp_code_length` helper, so the form and the
  generated code stay in sync end-to-end.
- **WebEngine rate-limit responses no longer 500 on hosts without a root
  route.** When a web auth action (login, login_verify, email/phone verification
  start) hit its rate limit, the handler redirected to
  `request.referer || main_app.root_path`. That raised — and returned a 500
  error page instead of the intended graceful response — for any host app that
  doesn't define a `root` route (e.g. an API/control-plane that only mounts the
  engine), and also for cross-origin `Referer` headers (Rails' open-redirect
  guard). The handler now redirects back to the rate-limited form's own path
  (`request.path`), which is always a valid same-origin GET. The ApiEngine
  responses (JSON `429`) are unchanged.
- **OAuth/OIDC metadata no longer advertises a `jwks_uri` under symmetric
  signing.** With the default HS256 (and HS384/HS512) there are no public keys
  to publish, so the JWKS endpoint deliberately returns 404 — but the
  authorization-server and openid-configuration documents advertised `jwks_uri`
  unconditionally, pointing clients at a dead URL. `jwks_uri` is now emitted only
  when signing is asymmetric (RS*/ES*). RFC 8414 makes it optional; HS-signed
  tokens are verified with the shared secret, not JWKS.
- **Sign-out / unauthenticated requests no longer leave a non-HttpOnly
  `session_token` cookie.** `clear_session!` assigned
  `cookies.encrypted[:session_token] = nil`, which wrote a fresh encrypted blob
  through the cookie jar's default options (no `HttpOnly`) on every
  unauthenticated request. It now uses `cookies.delete(:session_token)` to remove
  the cookie cleanly. The token-bearing sign-in write was already `httponly: true`
  and is unchanged, so this is a hygiene/consistency fix, not a token exposure.

## [0.26.0] - 2026-06-15

### Added

- **`config.passwordless.production_env_detector`** — an optional callable that
  decides whether the current deploy counts as "production" for the bypass-code
  guard. When `nil` (default) the gem falls back to `Rails.env.production?`, so
  existing consumers are unchanged. Apps that distinguish a physical deploy
  environment from `RAILS_ENV` (e.g. a staging box still running
  `RAILS_ENV=production`) can supply `-> { AppEnv.production? }` to permit a
  `bypass_code` on staging while it stays refused on real production. The guard
  in `Passwordless::VerificationService` (which also backs `Otp.verify`) now
  defers to this detector instead of checking `Rails.env.production?` directly.

## [0.25.0] - 2026-06-13

### Changed

- **Browser session cookie now persists across browser restarts.** The
  encrypted `session_token` cookie is written with an explicit `expires` tied
  to the `BrowserSession#expires_at` (previously a bare session cookie that was
  cleared on full browser close, logging users out well before their session
  actually expired). The cookie is also hardened with `httponly: true`,
  `same_site: :lax`, and `secure` following `request.ssl?`. Combined with a
  host-configured `session.browser_session_lifetime`, this lets a "remember me
  for N days" session survive closing and reopening the browser. Applies to
  both the sign-in and remember-token re-auth paths.

## [0.24.0] - 2026-06-13

### Added

- **Public-client (PKCE) support at `POST /oauth/token` for the
  `authorization_code` grant.** Public clients (native/SPA/MCP clients per
  RFC 8252 / OAuth 2.1) can now exchange an authorization code for tokens
  using PKCE alone, with no `client_secret`. Confidential clients still
  authenticate with a secret exactly as before (regression-safe). The flow
  looks up the `ClientApplication` by `client_id`, validates a secret only
  for confidential clients, rejects a public client that sends a
  `client_secret` (`invalid_client`), and **fails closed** when a public
  client's authorization code carries no `code_challenge` — PKCE is the
  client's only authentication factor, so a code minted without one is
  rejected with `invalid_grant`. `"none"` is now advertised in
  `token_endpoint_auth_methods_supported` in both discovery documents.
- **`oauth.dynamic_registration_default_auth_method` config** (default
  `"none"`). Controls the `token_endpoint_auth_method` applied to clients
  created via RFC 7591 Dynamic Client Registration when the request omits
  one — i.e. whether self-registered clients default to public (PKCE-only)
  or confidential (secret-bearing). Validated at use against
  `none` / `client_secret_basic` / `client_secret_post`; an out-of-range
  value raises `ConfigurationError`. Default preserves existing behaviour.

### Fixed

- **Consent screen now completes for Inertia-rendered hosts.** When a host
  renders the OAuth consent screen via Inertia (`use_inertia`), the
  approve/deny decision arrives as an Inertia XHR, which cannot follow a 302
  to the external client `redirect_uri` — the browser would hang on the
  consent screen. `ConsentController` now emits an Inertia-Location
  (`409` + `X-Inertia-Location`) for Inertia requests so the client performs a
  hard navigation to the callback, while plain (ERB) form posts keep the
  ordinary redirect. No effect on non-Inertia hosts.

## [0.23.0] - 2026-06-12

### Added

- **Per-audience rate limits at `POST /oauth/token`** — new
  `rate_limits.api_token_per_audience_per_ip` config (Hash of
  audience => max requests per IP per 15 minutes, default `{}`). Lets hosts
  tighten the cap for higher-risk audiences (e.g. a public mobile app) while
  internal/partner audiences keep the global `api_token_per_ip` ceiling. A
  request must pass both its audience cap and the global cap. Implemented as
  an explicit `before_action` counter rather than the Rails `rate_limit`
  DSL: the DSL counts every request reaching the action, and a `by:` block
  returning `nil` does not exempt a request — it collapses into a shared
  bucket keyed without the discriminator, so one audience's rule would
  throttle every other audience's traffic. Only requests that actually
  target a configured audience increment that audience's per-IP counter.
  Exceeding the cap renders the standard `rate_limit_exceeded` JSON error
  with `Retry-After`.

### Fixed

- **`SOCIAL_AUTH_FAILED` is now emitted on the API (mobile) callback path
  too.** Since 0.16.0 the event fired only from the web callback
  (`Web::Auth::Callback::ProvidersController`); on
  `POST /api/oauth/callback/:provider` an infrastructure-level provider
  failure (`StandardId::OAuthError` from the provider call) fell through to
  the standard `handle_oauth_error` JSON response without emitting, so host
  apps observing provider outages via the event were blind on the API flow
  (and had to monkey-patch `get_user_info_from_provider` to compensate).
  The rescue is scoped to the provider call: `OAuthError` subclasses raised
  later in the flow (`SocialLinkError`, `InvalidRequestError`, ...) are
  policy/client errors and still do not emit. The JSON error response is
  unchanged.

## [0.22.0] - 2026-06-11

### Added

- **RFC 7591 Dynamic Client Registration** behind a default-off toggle. New
  endpoint `POST /oauth/register`
  (`Api::Oauth::RegistrationsController` -> `StandardId::Oauth::ClientRegistration`)
  lets clients self-register OAuth client applications.
  - **Rate limited.** Throttled by IP via
    `rate_limits.dynamic_registration_per_ip` (default 10/hour) so an enabled
    deployment can't be flooded with client rows.
  - **Default off.** Gated on `oauth.dynamic_registration_enabled` (default
    `false`). While off, the endpoint returns **404** (fully absent, not just a
    guarded 403) and the discovery documents do **not** advertise a
    `registration_endpoint`. An open, unauthenticated registration endpoint is
    state-mutating attack surface, so it is strictly opt-in.
  - **Owner resolver.** When enabled, set
    `oauth.dynamic_registration_owner` to a callable resolving the polymorphic
    owner for registered clients (e.g. `-> { Organization.default }`). If the
    toggle is on but the resolver is nil/returns nil, registration raises a
    clear `StandardId::ConfigurationError` rather than silently failing model
    validation.
  - **Metadata -> ClientApplication mapping** (RFC 7591 §2): `redirect_uris`
    (REQUIRED — empty/invalid yields `invalid_redirect_uri`), `client_name` ->
    `name` (a name is generated when absent), `scope` (default
    `"openid profile email"`). `grant_types` is whitelisted to
    `authorization_code`/`refresh_token` and `response_types` to `code` (others
    rejected as `invalid_client_metadata`). `token_endpoint_auth_method` `none`
    -> **public** client; `client_secret_basic`/`client_secret_post` ->
    **confidential** (a one-time `client_secret` is generated and returned with
    `client_secret_expires_at: 0`). Default auth method is `none` (public).
  - **Forced security defaults.** All registered clients are forced onto
    `require_pkce: true` + `code_challenge_methods: "S256"` (the model also
    validates this for public clients). Registered clients default to
    `require_consent: true` — they get the HTML consent screen shipped in
    0.21.0 rather than the old `require_consent: false` workaround.
  - **Discovery advertisement.** Both `/.well-known/openid-configuration` and
    `/.well-known/oauth-authorization-server` advertise
    `registration_endpoint` **only when** `oauth.dynamic_registration_enabled`
    is true (the flag is now read from config and passed into
    `DiscoveryDocument.build`).
  - Responses follow RFC 7591 §3.2.1 (HTTP 201) on success and §3.2.2 (HTTP
    400, `invalid_redirect_uri` / `invalid_client_metadata`) on error. No
    migration required — all `ClientApplication` columns already exist.

## [0.21.1] - 2026-06-11

### Fixed

- **ERB login view now respects the `web.signup` and `web.password_reset`
  toggles.** The packaged login view rendered an unconditional "Sign up" link
  (both the passwordless and password branches) and a "Forgot password?" link
  (password branch), so an app with `web.signup = false` or
  `web.password_reset = false` showed links to routes that 404. The links are
  now gated on their respective toggles. No effect on apps that leave the
  toggles at their defaults.

## [0.21.0] - 2026-06-11

### Added

- **RFC 8414 OAuth 2.0 Authorization Server Metadata** — new endpoint
  `/.well-known/oauth-authorization-server` (`Api::WellKnown::OauthAuthorizationServerController`),
  serving the same document as `/.well-known/openid-configuration`. Both
  controllers now render a single shared builder,
  `StandardId::Oauth::DiscoveryDocument.build(issuer, registration_enabled: false)`,
  so the OIDC and OAuth metadata documents cannot drift.
  - **Mount caveat:** the ApiEngine is consumer-mounted at a sub-path (e.g.
    `/auth/api`), so the gem can only serve this at
    `/auth/api/.well-known/oauth-authorization-server`. A strict RFC 8414 client
    that derives a *root-anchored* URL from a path-carrying issuer
    (`<host>/.well-known/oauth-authorization-server/auth/api`) lands outside any
    engine mount; hosts needing the root-anchored form must add their own root
    route — the gem cannot. The `registration_endpoint` is intentionally NOT
    emitted yet; the `registration_enabled:` kwarg is a seam for Phase 2 (DCR).
- **PKCE advertisement** — both discovery documents now advertise
  `code_challenge_methods_supported: ["S256"]` (always on; PKCE is always
  enforced).
- **HTML consent view for the authorization-code flow** — an authenticated,
  interactive (HTML) `/authorize` for a client with `require_consent` enabled
  and no prior grant is now handed off to a new WebEngine consent screen
  (`GET/POST /consent`, asset-free ERB; Inertia consumers receive props for
  their own component) instead of dead-ending. On approve, a `ClientGrant` is
  recorded and the authorization code is issued by re-running the same
  authorization-code flow (so `redirect_uri` and PKCE are revalidated, not
  duplicated); on deny, the user is redirected back with `error=access_denied`
  (+ `state`). Repeat authorizations with a matching grant skip consent. The
  API authorize endpoint carries the original `/authorize` params to the
  consent screen through a signed, expiring payload
  (`StandardId::Oauth::ConsentPayload`, mirroring the OTP `message_verifier`
  pattern). New table `standard_id_client_grants` (one row per account+client).
  JSON / non-interactive / implicit / social-login flows are unaffected.

### Changed

- **`audience` is now OPTIONAL at the authorization-code `/authorize`** — moved
  from `expect_params` to `permit_params` in
  `AuthorizationCodeAuthorizationFlow`. Token-time validation already no-ops on a
  blank audience (or when no `allowed_audiences` are configured), so omitting it
  is safe and lets standards-compliant clients (e.g. MCP) authorize without it.
  `client_credentials` still REQUIRES `audience` (unchanged). This is a
  relaxation, not a break.
- **Passwordless-aware ERB login view** — the gem's ERB login view now selects
  its form using the same passwordless-first precedence the controller's
  `#create` uses: passwordless-only renders an asset-free email-only form (no
  external `tailwindcss.com` logo, no Tailwind-utility dependence, so it renders
  under a minimal element-CSS layout); password mode renders the existing form
  unchanged (password consumers are unaffected); neither-enabled renders a "No
  login method is enabled" message instead of a 500. Social login still renders
  in both modes when configured.

### Migration notes

- Run the new `CreateStandardIdClientGrants` migration (adds
  `standard_id_client_grants`). No existing columns change.

## [0.20.1] - 2026-05-24

### Added

- **`after_sign_in` hook context now includes `:redirect_uri`** — the caller-supplied destination (from the form param for password/signup flows, from the OAuth state cookie for social flows, from `session[:return_to_after_authenticating]` for passwordless OTP). Host hooks that always return a default path (e.g. `PostLoginRedirect.new(account).path`) silently shadowed the caller's `redirect_uri` because `redirect_override` wins in the destination chain. Hooks can now return `nil` when `context[:redirect_uri]` is present so the originator's URL is honoured — required for OAuth/SSO flows where the host bounces through `/login?redirect_uri=/oauth/authorize?…` and expects the handshake to complete back to the originating consumer (e.g. external API clients hitting `/api/v1/authorize`).
- **All four sign-in flows now forward the caller's redirect_uri into the hook context**: password login, signup, social callback, AND passwordless OTP verify (`web/login_verify_controller.rb`). Previously only the first three were covered; passwordless users initiating OAuth from a consumer landed on the host default page.

### Fixed

- **Cancel-at-provider preserves `redirect_uri`** — `handle_callback_error` (provider returns `?error=access_denied`) now extracts the state and forwards `redirect_uri` to `login_path`, symmetric with the `SocialLinkError`/`OAuthError` rescue paths. Previously a user who cancelled at the provider lost the OAuth handshake context entirely.
- **Open-redirect / 500 mitigation in social callback** — when the host hook defers (returns nil), the social callback validates the originator-supplied destination via `safe_destination?` (same-origin paths or `allowed_redirect_url_prefixes` matches only; rejects protocol-relative and arbitrary cross-host URLs). On failure, falls back to `/` instead of feeding the unsafe value into `redirect_to`. Closes a class of phishing vectors that opened when host hooks started deferring instead of always returning an internal path.
- **`params[:redirect_uri]` Array/Hash type safety** — login, signup, login_verify, and logout controllers now use a `string_param` helper that returns nil for non-String shapes (e.g. `redirect_uri[]=a&redirect_uri[]=b`), preventing a self-DoS 500 from `redirect_to <Array>`. Covers all `params[:redirect_uri]` read sites: form re-renders (`show`/error branches), session writes (`handle_passwordless_login`), state encoding (`signup_controller#encode_state`), and direct redirects (`logout`). Also normalizes empty-string values via `.presence` consistently across the context and destination chain.
- **Open-redirect validation extended to password, signup, logout, AND passwordless verify** — `safe_destination?` and `safe_post_signin_default` are now promoted to `Web::BaseController` and applied to the destination chain for password login, password signup, logout, and passwordless OTP verify (was previously social callback only). `safe_destination?` accepts same-origin absolute URLs (compares against `request.base_url`) so legitimate `store_location_for_redirect` round-trips still work. Cross-host URLs not in `allowed_redirect_url_prefixes`, protocol-relative URLs (`//evil.com/`), and same-origin-looking-but-cross-host URLs (e.g. `http://evil.com:80/`) fall back to `after_authentication_url` / `safe_post_signin_default` instead of redirecting to an attacker-controlled target. Closes a residual open-redirect in passwordless verify where a malicious String redirect_uri passed `string_param` (which only blocks Array/Hash) and got stashed in `session[:return_to_after_authenticating]`, then served unfiltered.
- **Scope-level `after_sign_in_path` no longer shadows caller's redirect_uri** — when the host hook returns nil AND `context[:redirect_uri]` is present, `LifecycleHooks#invoke_after_sign_in` now returns nil (the documented "defer to originator" signal) instead of `scope_config&.after_sign_in_path`. Hosts that configure both a scope path AND OAuth/SSO flows previously had the scope path silently win and break the handshake.
- **Defensive nil-guard on `state_data['redirect_uri']`** in the social callback — uses `state_data&.dig("redirect_uri").presence` consistent with the rescue paths.

## [0.20.0] - 2026-05-21

### Changed (BREAKING — behavior)

- **OAuth token grants now fail closed when the requested audience has a configured profile binding but the account has no matching active profile.** Previously, `TokenGrantFlow` only validated `aud ∈ allowed_audiences`; if `c.oauth.audience_profile_types[aud]` was set but the account lacked a matching profile, the mint silently succeeded with profile-derived claims (e.g. `gid`) resolving to `nil`. The new behavior raises `StandardId::NoBoundProfileError` (a subclass of `InvalidGrantError`), which the standard OAuth error handler renders as RFC 6749 `invalid_grant` (HTTP 400). Decode-time enforcement via `AudienceVerification` is unchanged.
- **`AudienceProfileResolver` now exposes a strict `.resolve!(account:, audience:)` method** used by `TokenGrantFlow`. It returns the uniquely matching active profile, or raises `NoBoundProfileError` (no match) / `AmbiguousProfileError` (multiple matches). The legacy `.call(account:, audience:)` is unchanged — it still returns the "first active else first match" profile and is used by the decode-time `AudienceVerification` concern, where back-compat tolerance is intentional.

### Added

- `StandardId::NoBoundProfileError` and `StandardId::AmbiguousProfileError` — both subclass `InvalidGrantError` so existing OAuth error handlers map them to `invalid_grant`. Exposed readers (`audience`, `expected_profile_types`, `profile_ids`) are for audit logging only; do **not** interpolate them into client-facing responses.
- **`OAUTH_TOKEN_ISSUED` event payload now includes** `profile_id`, `audience`, `jti`, and `requested_scopes` (in addition to the existing `grant_type`, `client_id`, `account`, `expires_in`). Without these, downstream subscribers (SIEM, audit log, anomaly detection) could not correlate a successful mint to the entity it authorized, the resource server it targeted, the specific token for revocation, or the scopes the client requested. Existing subscribers are unaffected — payload additions are backward-compatible.
- `claim_resolvers_context` now exposes the pre-resolved `profile` (when a binding matched), so host-app claim resolvers can use it directly via keyword filtering instead of re-querying.

### Migration notes

Host apps with **multiple active profiles of the same type for a single account** will see previously-silent mints now fail with `AmbiguousProfileError`. Two options:

1. **Recommended:** Treat duplicates as a data-integrity bug and deactivate the superfluous profiles. The previous "pick the first arbitrary active match" behavior was non-deterministic across reloads and unsafe to rely on.
2. **Temporary:** Configure a custom `c.oauth.audience_profile_resolver` callable that applies your own selection rule. The strict path delegates to it when set.

An explicit per-grant `profile_id` parameter is intentionally out of scope for this release; the grant-parameter contract for profile selection will be designed separately once host apps have migrated off duplicate profiles.

## [0.19.0] - 2026-05-19

### Added

- **`Api::Oauth::Callback::ProvidersController` now forwards non-OAuth request params** to `SOCIAL_AUTH_COMPLETED` subscribers as `original_request_params`. Previously the API (mobile) flow always passed an empty hash, blocking host-app attribution tracking for mobile signups. Reserved OAuth/Rails keys (`id_token`, `code`, `scope`, `scopes`, `audience`, `redirect_uri`, `flow`, `state`, `nonce`, `provider`, `controller`, `action`, `format`, `authenticity_token`, `utf8`, `_method`) are stripped; everything else is treated as opaque host-supplied data and forwarded through. Mirrors the web flow's existing `state_data` pass-through contract.

## [0.18.0] - 2026-05-19

### Changed

- Relaxed `jwt` dependency constraint from `~> 2.7` to `>= 2.7, < 4`, allowing consumers to satisfy the GHSA security advisory for `jwt` 2.x by upgrading to `jwt` 3.x. Existing 2.x users are unaffected. Consuming apps that bump to `jwt` 3.x should verify their own JWT encode/decode call sites against the [jwt 3.0 release notes](https://github.com/jwt/ruby-jwt/blob/main/CHANGELOG.md) — `JWT.encode` / `JWT.decode` calls inside `StandardId::JwtService` already pass an explicit algorithm and are 3.x-compatible.

## [0.17.1] - 2026-05-07

### Fixed

- **`Otp.issue(delivery: :manual)` no longer double-delivers when `c.passwordless.delivery == :built_in`.** Previously, `BaseStrategy#start!` emitted `PASSWORDLESS_CODE_GENERATED` unconditionally and `PasswordlessDeliverySubscriber` gated only on the global delivery config — so callers who passed `delivery: :manual` and delivered the code themselves (custom widget/verification/step-up flows) silently received a duplicate email from the bundled mailer on top of their own. `skip_sender` is now forwarded into the event payload, and the subscriber short-circuits when it sees the flag. Manual callers get exactly one delivery again, in line with the documented contract for `:manual`. (#206)

## [0.17.0] - 2026-04-29

### Changed

- Release workflow migrated to the shared `rarebit-one/.github` reusable workflow (`reusable-gem-release.yml@v1`); `.github/workflows/release.yml` is now a thin shim. CI workflow remains bespoke pending unrelated open PRs that touch it.
- **Widened Rails constraint to `>= 8.0`** — gemspec now allows Rails 9+ when available. Aligns with the org-wide policy of supporting Rails 8 and up with no upper bound.
- Replaced the vendored `StandardConfig` schema/manager (~430 LOC across `lib/standard_config/`) with `ActiveSupport::OrderedOptions` plus a small internal `StandardId::ConfigSchema` helper (~200 LOC). No public API change for consumers using `StandardId.configure { |c| ... }` or `StandardId.config.foo`. The top-level `StandardConfig` constant has been removed — it was internal-only and shipped under standard_id's lib path, but its name implied a separate gem and risked namespace collisions.

### Added

- **Rails edge CI canary** — a non-blocking `test (rails-edge)` job runs the spec suite against `rails/rails@main` on every PR. Failures surface upstream breakage during development rather than at a host app's `bundle update` after a Rails 9 release. Allowed to fail (`continue-on-error: true`) so it never blocks merges.

### Fixed

- **Weekly maintenance concurrency guard** — added a `concurrency:` block to `weekly-maintenance.yml` so a manual `workflow_dispatch` during an in-flight scheduled run no longer spawns a parallel job. `cancel-in-progress: false` lets the running job finish rather than orphan a half-open PR. Follow-up to #199.

### Removed

- **BREAKING:** Dropped support for Ruby < 4.0. `required_ruby_version` is now `>= 4.0`. Hosts must upgrade to Ruby 4.0+ before bundling this version. CI tests all four published 4.0.x patches.

## [0.16.1] - 2026-04-19

### Performance

- **API authentication guard reuses `session_manager.current_account`** — `Api::AuthenticationGuard` previously ran its own `find_by(id: api_session.account_id)` twice per bearer-authenticated request (once each for `SESSION_VALIDATED` and `SESSION_EXPIRED`), on top of the session_manager's already-memoized `current_account`. The guard now threads `session_manager` through to the event emitters and delegates account resolution to it. Eliminates 1-2 redundant queries per API request. (#188)
- **`RefreshToken#revoke_family!` uses a recursive CTE** — family chain traversal was a Ruby loop doing `.pluck(:id)` per generation (O(depth) queries). Now a single recursive CTE collects every ancestor and descendant in one round trip. `UNION` (not `UNION ALL`) deduplicates against the full accumulator to prevent infinite loops on cyclic data. Supported by PostgreSQL, SQLite 3.8+, and MySQL 8+. (#188)
- **`Api::SessionsController#serialize_session` drops redundant `respond_to?` guards** — all `Session` subclasses share the STI table, so per-field `respond_to?` checks were defensive overhead with no missing method to defend against. Direct column access is both cheaper and clearer. (#188)

### Added

- **`config.session.token_digest_cost`** — opt-in BCrypt cost factor for session `token_digest`. Default `nil` preserves current behavior (bcrypt-ruby's built-in default — cost 12 in production). Since session tokens are 256-bit random (`SecureRandom.urlsafe_base64(32)`), any cost `>= 10` is well beyond brute-force, and setting `10` saves ~200ms of CPU per session creation. Clamped to `BCrypt::Engine::MIN_COST..MAX_COST`. (#188)
- **Current request details mirrored into `Rails.event` context** — host apps observing structured logs/events see the same `request_id`, `remote_ip`, and `user_agent` values that StandardId records on sessions, without needing to duplicate the wiring. (#187)

## [0.16.0] - 2026-04-19

### Security

- **OTP verification race-condition fix and per-challenge brute-force defenses** — `VerificationService.verify` now wraps the challenge lookup, failed-attempt increment, and consumption in a single `SELECT ... FOR UPDATE` transaction, closing the TOCTOU window between "find active challenge" and "mark it used." Failed-attempt counting is now atomic and scoped to the specific challenge (previously a loose read-modify-write on the account). Events are deferred to post-commit so observers never see rolled-back state. New `config.passwordless.max_attempts_per_challenge` (unset by default, so the effective ceiling is `max_attempts`' default of `3`; `5` is only a last-resort fallback when both are unset or zero) supersedes the now-deprecated account-wide `max_attempts` (kept as a fallback for existing installs). (#169)
- **JWT audience enforcement at decode time** — `JwtService.decode` now accepts an `allowed_audiences:` kwarg and raises `StandardId::InvalidAudienceError` on mismatch. `Api::TokenManager#verify_jwt_token` threads `config.oauth.allowed_audiences` through automatically, so cross-audience JWT replay is now blocked even on controllers that forget to include the `AudienceVerification` concern. Production emits a warning when `allowed_audiences` is unset. (#170, #174)
- **Web flow polish** — password-reset delivery moved to an async job with a constant-time success response (closes enumeration timing leak); OAuth `redirect_uri` validation tightened to exact scheme+host+port+path match at both registration and authorize time (blocks query-string piggyback); engine logs a warning when the host app has no `secret_key_base` configured so encrypted session cookies can't silently fall back to plaintext. New `reset_password` config scope with `:delivery` (`:custom` default, `:built_in` opt-in) and mailer-sender/subject knobs. `CREDENTIAL_PASSWORD_RESET_INITIATED` event now fires from the job. (#171)
- **Per-client PKCE enforcement at the authorize endpoint** — honors the existing `require_pkce` column on `ClientApplication`. Requests missing `code_challenge` are rejected with `invalid_request` when the client requires PKCE. Per-client `code_challenge_methods` replaces the global S256-only hardcode (case-insensitive). New validation blocks public clients from opting out (`public_clients_must_require_pkce`). (#175)
- **Hardened GitHub Actions workflows** — minimal `permissions:` blocks added to every workflow; third-party actions pinned to commit SHAs. (#185)

### Added

- **Typed identifier accessors on `AccountAssociations`** — `account.email_identifier`, `account.phone_number_identifier`, `account.username_identifier` replace the manual `identifiers.detect { |i| i.type == "…" }` pattern used by consuming apps. Uses loaded-association detection to stay N+1-safe. (#180)
- **`SOCIAL_AUTH_FAILED` event** — emitted when social provider callbacks catch `StandardId::OAuthError` from an infrastructure failure (DNS, SSL, timeout). Policy/link errors (`SocialLinkError`) emit their existing `SOCIAL_LINK_BLOCKED` event instead. Enables host apps to observe provider outages without monkey-patching. (#180)
- **Idempotent event subscriptions** in `AccountStatus` / `AccountLocking` — guarded with a module-level flag so re-including a concern (e.g., Rails reload) no longer accumulates duplicate subscribers. (#180)
- **Errors module eager-loaded from all engines** — `StandardId::SocialLinkError` and the full error hierarchy are available at engine load time, so `rescue_from StandardId::SocialLinkError` at controller class-body time resolves as a constant instead of needing a string literal. (#180)
- **`bin/dev`** — dummy-app boot script for contributors; provisions the SQLite dev DB via `rake app:db:setup` if absent and execs `spec/dummy/Procfile.dev` through overmind/hivemind/foreman. (#173)
- **Boot-time config validators** — new `StandardId::Config::CallableValidator` and `StandardId::Config::ScopeClaimsValidator` raise `StandardId::ConfigurationError` at engine `after_initialize` if lifecycle callables have wrong arity or if `scope_claims` entries reference claims without a matching resolver. Surfaces typos at deploy time instead of at callback time. (#173)
- **Cleanup rake tasks** — `standard_id:cleanup:{sessions,refresh_tokens,authorization_codes,code_challenges,all}` honoring `GRACE_DAYS` env var, plus `docs/OPERATIONS.md` with scheduling examples for SolidQueue recurring, sidekiq-cron, whenever, and cron. (#173)

### Performance

- **`first_sign_in?` uses `.exists?` instead of `.count`** on the `LifecycleHooks` hot path — removes a full count on every login. (#172)
- **Bulk session revocation uses `update_all`** in `Api::OAuth::RevocationsController` — one SQL UPDATE instead of O(N) per-row UPDATEs across sessions + cascaded refresh_tokens. `SESSION_REVOKED` event emission preserved per-session. (#172)
- **Partial indexes on hot active-row lookups** — `standard_id_sessions(expires_at) WHERE revoked_at IS NULL`, same for `refresh_tokens`, and `code_challenges(realm, channel, target, created_at) WHERE used_at IS NULL`. Dropped the unused Postgres GIN index on `code_challenges.metadata`. Migration uses `algorithm: :concurrently` with `disable_ddl_transaction!` on Postgres. (#172)
- **Isolate `SESSION_REVOKED` subscriber failures during bulk revoke** — a failing subscriber no longer aborts the revocation loop. (#172)

### Deprecated

- **`config.passwordless.max_attempts`** — use `max_attempts_per_challenge` instead. The old key is still read as a fallback when the new one is unset, so existing installs keep working. Planned for removal in 2.0. (#169)

### Changed

- **OTP code format now allows leading zeros** — `StandardId::Passwordless.generate_otp_code` (new consolidated generator, replacing the inline generators in `VerifyEmail::StartController`, `VerifyPhone::StartController`, and `BaseStrategy`) produces codes in the range `[0, 10**n)` zero-padded to the configured length, so values like `"000123"` are now valid. The previous generators produced integers in `[10**(n-1), 10**n)`, which never had leading zeros. Entropy is unchanged; host apps that stored or displayed codes as integers should treat them as strings. (#169)

### Chore

- Deleted stale top-level `test_authorization_flows.rb` scaffolding. (#173)

## [0.15.0] - 2026-04-18

### Added

- **`StandardId::Otp` public primitive** — New realm-parameterized module (`Otp.issue` / `Otp.verify`) that wraps the hardened passwordless `VerificationService`. Enables OTP flows outside authentication (e.g. contact-verification widgets) without reimplementing enumeration defense, atomic failed-attempt tracking, or the `bypass_code` E2E hook. Supports `:built_in`, `:custom`, and `:manual` delivery modes. (#181)
- **`JwtService.sign` / `.verify` primitives** — Low-level JWT encode/decode that don't consult config, useful for HS256 service-to-service tokens and similar use cases. Existing `encode` / `decode` / `decode_session` methods unchanged — use those for OAuth flows. Typed error hierarchy under `StandardId::InvalidTokenError` (`ExpiredTokenError`, `InvalidSignatureError`, `InvalidAlgorithmError`, `InvalidAudienceTokenError`). (#177)
- **`session_type_resolver` callback** — New `config.session.session_type_resolver` decides whether web/API/OAuth sign-ins produce a `BrowserSession`, `DeviceSession`, or `ServiceSession`. Default mirrors current selection. OAuth token grants can now optionally persist a session row (opt-in via the resolver). (#182)
- **`audience_profile_types` map + audience-aware claim resolvers** — New `config.oauth.audience_profile_types` maps each audience to an allowed profile type (or array), enforced automatically in `AudienceVerification`. `claim_resolvers` now receive `audience:` in their context (via `CallableParameterFilter`), so resolvers can branch per audience. New `OAUTH_AUDIENCE_MISMATCH` event and `InvalidAudienceProfileError`. (#179)
- **Multi-profile-type scopes + per-scope `authorizer` + `scope_resolver` callback** — Scope config accepts `profile_types:` (plural array) in addition to legacy `profile_type:` singular (deprecated but still works). Each scope may declare an `authorizer:` callable for role-based / wildcard logic that runs after the profile-type check. New `config.scope_resolver` detaches scope resolution from the URL convention — apps using alternate URL schemes (e.g. `control_plane` param) no longer need to override `current_scope_config`. (#178)
- **Cleanup jobs for authorization codes + code challenges** — `CleanupExpiredAuthorizationCodesJob` and `CleanupExpiredCodeChallengesJob` with dual grace windows (7-day for expired, 1-day for consumed/used — replay-forensics only). Full `standard_id:cleanup:{sessions,refresh_tokens,authorization_codes,code_challenges,all}` rake task set. (#183)
- **Multi-step install generator** — `rails g standard_id:install` now writes the initializer with grouped sections, appends `mount StandardId::WebEngine` / `ApiEngine` to `config/routes.rb`, auto-runs `rake standard_id:install:migrations`, and prints a post-install checklist pointing at `AccountAssociations`, `WebAuthentication`/`ApiAuthentication`, and cleanup jobs. Flags: `--skip-initializer`, `--skip-routes`, `--skip-migrations`. Idempotent on re-run. (#176)

### Deprecated

- **`ScopeConfig#profile_type` singular** — Use `profile_types:` (plural) instead. Singular still accepted, emits an `ActiveSupport::Deprecation` warning. Planned for removal in 2.0. (#178)

## [0.14.4] - 2026-04-14

### Fixed

- **Prevent OTP race condition with multiple active challenges** — When a user requests a new OTP before the previous one expires, multiple active challenges could accumulate. The verification lookup returned an arbitrary match, causing valid codes to be rejected. Now invalidates existing active challenges when creating a new one, with ordered lookup as a defensive fallback. Adds composite index on `code_challenges` for the new query pattern. (#165)

### Changed

- Bump puma from 7.2.0 to 8.0.0 (#162)
- Group all Dependabot updates including majors (#163)

## [0.14.3] - 2026-04-02

### Fixed

- **Guard `apply_skips!` against unloaded `ControllerPolicy`** — When `skip_host_authorization` is called from a Rails initializer, `ControllerPolicy` may not be autoloaded yet by Zeitwerk, causing a `NameError`. The method now checks `defined?` before accessing the constant. Controllers that register later still receive skips via the `apply_to_controller` callback and the `to_prepare` re-run. (#160)

## [0.14.2] - 2026-04-02

### Fixed

- **Lowercase controller name in Inertia component name generation** — `inertia_component_name` produced PascalCase names like `"standard_id/Login/show"` because `.demodulize` preserves class casing. Adding `.underscore` produces `"standard_id/login/show"` which matches the lowercase page file conventions used by consuming apps. (#158)

## [0.14.1] - 2026-03-28

### Fixed

- **Preserve TLS SNI hostname in SSRF-protected connections** — The SSRF protection layer now preserves the original hostname for TLS Server Name Indication (SNI), preventing certificate verification failures when connecting through resolved IP addresses. (#154)

## [0.14.0] - 2026-03-26

### Added

- **Configurable `username_validator` for passwordless flows** — New `config.passwordless.username_validator` callable that runs before OTP generation to validate the recipient address (e.g. via truemail). Returns nil/false to proceed, or an error message string to reject with `InvalidRequestError`. Follows the same pattern as `account_factory` and `before_sign_in` hooks. (#150)
- **Integration tests for multi-mount WebEngine with scope defaults (RAR-93)** — Comprehensive integration tests verifying multiple WebEngine mounts with independent scopes, session tracking, and lifecycle hooks. (#149)

## [0.13.0] - 2026-03-26

### Added

- **Scope-aware lifecycle hooks (RAR-95, RAR-96)** — Named authentication scopes with profile-type gating. `ScopeConfig` and `StandardId.scope_for(name)` define scopes; lifecycle hooks receive scope context. Built-in profile validation runs before custom `before_sign_in` hooks, raising `AuthenticationDenied` when required profile is missing. Configurable `profile_resolver` and per-scope `no_profile_message`. (#145)
- **Multi-scope session tracking (RAR-97)** — `sign_in_account` accepts `scope_name:` and accumulates scopes in `session[:standard_id_scopes]`. New `current_scope_names` helper exposed to controllers and views. Scopes preserved across session fixation reset, cleared on logout. OAuth callback scope preserved via `state_data`. (#146)
- **Reusable `PasswordlessFlow` concern (RAR-94)** — Public concern wrapping `PasswordlessStrategy` with `generate_passwordless_otp(username:)` and `verify_passwordless_otp(username:)`. YARD documentation added to `WebAuthentication`, `LifecycleHooks`, and `PasswordlessFlow` for host app adoption. `handle_authentication_denied` falls back gracefully when WebEngine is not mounted. (#147)

## [0.12.0] - 2026-03-25

### Added

- CI-driven gem publishing via GitHub Actions trusted publisher

## [0.11.0] - 2026-03-25

### Added

- **Pre-authentication lifecycle hook (RAR-73)** — `before_sign_in` callback for pre-session gating. Supports `AuthenticationDenied` rejection before session creation across all auth paths. (#137)
- Test coverage thresholds with SimpleCov (RAR-27) (#136)

## [0.10.0] - 2026-03-24

### Security

- **Rate limiting on all auth endpoints (RAR-51, RAR-60, RAR-56)** — Add Rails 8 built-in `rate_limit` to password login, OTP verification, email/phone verification code generation, API passwordless, and API token endpoints. Configurable limits via `rate_limits` config scope. Includes `RateLimitStore` for lazy cache resolution and `RateLimitHandling` concern for graceful 429 responses with `Retry-After` header. (#129)

### Added

- **Post-authentication lifecycle hooks (RAR-73)** — `after_sign_in` and `after_account_created` configurable callbacks. Support redirect overrides, `AuthenticationDenied` rejection, and `first_sign_in?` detection across all auth paths (password, passwordless, social, signup). (#131)
- **Passwordless account factory callback (RAR-71)** — `passwordless.account_factory` config callable receives `identifier:`, `params:`, `request:` and replaces default `find_or_create_account!` logic. Runs inside transaction for rollback protection. Eliminates monkey-patching in host apps. (#130)
- **Passwordless registration flow in WebEngine (RAR-74)** — `web.passwordless_registration` config enables automatic account creation during passwordless login. Fires `PASSWORDLESS_ACCOUNT_CREATED` event. Challenge preserved on rejection for retry. (#131)
- **Extensible JWT session struct (RAR-68)** — Session struct gains `claims` field with full decoded JWT payload. New `oauth.custom_claims` config callable for encoding custom claims into access tokens. Reserved JWT keys protected from override. (#132)
- **Built-in OTP email delivery (RAR-63)** — `PasswordlessMailer` with HTML + text templates. `passwordless.delivery` config (`:custom` default / `:built_in`), `mailer_from`, `mailer_subject`. Eliminates ~15 lines of event subscriber boilerplate per host app. (#133)
- **Reusable OTP verification API (RAR-45)** — `StandardId::Passwordless.verify` public method for host apps with custom controllers. Result object with `error_code` symbols (`:invalid_code`, `:expired`, `:max_attempts`, `:not_found`, `:blank_code`, `:account_not_found`, `:server_error`). (#134)
- `find_existing_account` method on passwordless strategies for account lookup without creation
- `RateLimitStore` lazy-resolving cache wrapper for rate limiting infrastructure

## [0.9.0] - 2026-03-10

### Security

- **Database-backed refresh token revocation with rotation and reuse detection (RAR-49)** — Refresh tokens are now stored in the database with token digest, expiry, and revocation tracking. Each refresh rotates the token (old one revoked, new one issued). Reuse of a rotated token triggers family-wide revocation and emits `OAUTH_REFRESH_TOKEN_REUSE_DETECTED` event.
- **Enforce PKCE S256 only, reject plain method (RAR-50)** — The insecure PKCE `plain` method is no longer accepted. Only `S256` is supported, per OAuth 2.1 best practices.
- **Hash PKCE code_challenge at storage time (RAR-58)** — The `code_challenge` column now stores a SHA256 hex digest instead of the raw challenge value, for defense-in-depth against database compromise.
- **Secure password strength defaults (RAR-59)** — `require_special_chars`, `require_uppercase`, and `require_numbers` now default to `true`. Apps that intentionally want weaker passwords must explicitly set `false`.

### Added

- `StandardId::RefreshToken` model with token digest, expiry, revocation, and family chain tracking
- `StandardId::CleanupExpiredRefreshTokensJob` for periodic cleanup of expired/revoked refresh tokens
- `StandardId::PasswordStrength` concern for config-driven password complexity validation
- `OAUTH_REFRESH_TOKEN_REUSE_DETECTED` security event
- Session `revoke!` now cascades revocation to associated refresh tokens
- Session `before_destroy` revokes active refresh tokens before deletion

### Changed

- **Breaking**: PKCE `plain` method no longer accepted — clients must use `S256`
- **Breaking**: Password complexity defaults changed from `false` to `true`
- Refresh tokens now include `jti` claim for database lookup; legacy tokens without `jti` are handled gracefully during migration period

### Migration Required

```bash
rails standard_id:install:migrations
rails db:migrate
```

## [0.8.1] - 2026-03-24

### Security

- **Fix social login account takeover via implicit email linking (RAR-46)** — When a social login returned an email matching an existing identifier from a different provider, the system granted access without verification. Now validates provider ownership with a configurable `link_strategy` (`:strict` default blocks cross-provider linking, `:trust_provider` preserves legacy behavior)
- Add SSRF protection to `HttpClient` — resolve hostnames before connecting and reject private/loopback IP ranges; fix DNS rebinding by pinning connections to resolved IPs; validate URL scheme (http/https only)
- Add session fixation protection — call `reset_session` before creating authenticated browser sessions on both login and remember-me flows
- Filter sensitive OAuth parameters (`code_verifier`, `code_challenge`, `client_secret`, `id_token`, `refresh_token`, `access_token`, `state`, `nonce`, `authorization_code`) from Rails logs via engine initializer

### Added

- `StandardId::SocialLinkError` exception with `email` and `provider_name` attributes for host apps to build custom error responses
- `social.link_strategy` config option (`:strict` or `:trust_provider`)
- `SOCIAL_LINK_BLOCKED` event in both `SOCIAL_EVENTS` and `SECURITY_EVENTS`
- `provider` column on `standard_id_identifiers` table (nullable, backfilled on social re-login)
- `SsrfError` exception class for blocked internal requests

### Migration Required

```bash
rails standard_id:install:migrations
rails db:migrate
```

## [0.8.0] - 2026-03-23

### Added

- Post-authentication lifecycle hooks: `after_sign_in` and `after_account_created` config callbacks for host apps to run custom logic after authentication events (#118)
- `StandardId::AuthenticationDenied` exception for rejecting sign-ins from hooks, with automatic session revocation and redirect
- Configurable auth mechanism toggles for WebEngine via `config.web.*` scope — selectively enable/disable password login, passwordless OTP, social login, signup, password reset, email/phone verification, and session management (#119)
- `WebMechanismGate` concern with `requires_web_mechanism` class method for controller-level enforcement
- `first_sign_in?` helper in `LifecycleHooks` concern using active session count

### Fixed

- Orphaned accounts when `after_sign_in` raises `AuthenticationDenied` during signup or social login — newly created accounts are now cleaned up atomically (#120)
- Race condition in social login: `RecordNotUnique` on concurrent requests is now rescued with retry
- `first_sign_in?` now only counts active sessions (excludes expired/revoked)
- Hardcoded `connection: "email"` in passwordless verify now uses `@otp_data[:connection]`
- `enforce_web_mechanism!` validates mechanism names with `respond_to?` for actionable errors on typos
- Removed obsolete brakeman ignore entries, added ignores for hook-controlled redirects

### Deprecated

- `passwordless.enabled` config field — use `web.passwordless_login` instead

## [0.7.1] - 2026-03-20

### Added

- Configurable `bypass_code` for E2E testing of passwordless verification flows (#113)

## [0.7.0] - 2026-03-19

### Added

- `POST /oauth/revoke` endpoint for RFC 7009-compliant token revocation (#108)
- `GET /.well-known/openid-configuration` endpoint for OIDC discovery (#109)
- `GET /api/sessions` and `DELETE /api/sessions/:id` endpoints for mobile session management (#110)
- `OAUTH_TOKEN_REVOKED` event published on successful token revocation

## [0.6.0] - 2026-03-19

### Added

- `Account.find_or_create_by_verified_email!` class method for race-safe account creation with verified email identifiers (#107)
- Publishes `ACCOUNT_CREATING` and `ACCOUNT_CREATED` lifecycle events during account creation
- Auto-sets `email` column on Account if it exists and isn't already provided

### Changed

- Social OAuth callback now only accepts `scope` (singular) parameter per OAuth 2.0 spec; the `scopes` (plural) fallback has been removed (#106)

## [0.5.2] - 2026-03-17

### Added

- Configurable `sentry_context` lambda for host apps to supply extra Sentry user context fields (email, username, etc.) without overriding the concern method (#98)

### Fixed

- Rescue `ArgumentError` in `skip_host_authorization` when controllers inherit ActionPolicy but haven't called `verify_authorized` (#98)
- Guard `sentry_context` lambda against nil returns, non-Hash returns, and non-callable config values (#98)
- Base Sentry context keys (`id`, `session_id`) cannot be overridden by the lambda (#98)

## [0.5.1] - 2026-03-17

### Fixed

- Use `skip_verify_authorized` for ActionPolicy framework in `skip_host_authorization`, with `respond_to?` guard for API controllers that don't include ActionPolicy (#96)
- Guard `SentryContext` against sessions without `id` method (#95)

### Changed

- Bump production dependencies (#94)

## [0.5.0] - 2026-03-13

### Added

- Engine scope context to events for richer event payloads (#91)
- Nonce parameter support through authorization code flow (#89)

### Changed

- Automate GitHub Releases from CHANGELOG.md on tag push (#90)

## [0.4.0] - 2026-03-12

### Added

- Controller auth-skip declarations and `StandardId.skip_host_authorization` for authorization gem integration (RAR-64) (#85)
- `StandardId::PasswordlessVerificationService` for custom passwordless login UIs (RAR-65) (#84)
- `StandardId::Testing` support package for host app test suites (RAR-66) (#74)

### Fixed

- Thread-safe class-level memoization in `JwtService` and `PasswordFlow` (#87)

## [0.3.2] - 2026-03-11

### Added

- Optional `SentryContext` concern for enriching Sentry error reports with auth context (#76)
- Optional `current_user` alias for `current_account` (#75)
- `account_scope` configuration for eager-loading account associations (#77)

### Fixed

- Normalize IPv6 localhost (`::1`) to `127.0.0.1` for consistent IP handling (#79)

### Changed

- Add repo hygiene files: CONTRIBUTING, SECURITY, CODE_OF_CONDUCT (#78)

## [0.3.1] - 2026-03-11

### Added

- Bearer token extraction concern for flexible JWT authentication (RAR-48)
- JWT audience (`aud`) verification on token decode (RAR-48)
- Expired session cleanup job with configurable grace period (RAR-62)
- Boot-time warning when JWT issuer is not configured (RAR-54)

### Fixed

- Social login now checks provider `email_verified` field before marking emails as verified (RAR-47)
- Prevent user enumeration via timing side-channel on password login with dummy bcrypt comparison (RAR-53)
- Replace database error leak in signup with generic message to prevent account enumeration (RAR-61)
- Remove `account` attribute from `AccountLockedError` to prevent sensitive data exposure (RAR-57)
- Add HTTP client timeouts (5s open, 10s read) to prevent resource exhaustion from slow OAuth providers (RAR-52)
- Cap token lifetimes at 24h (access) and 90d (refresh) with log warnings on clamping (RAR-55)

## [0.3.0] - 2026-03-10

### Added

- Passwordless OTP login flow for WebEngine (RAR-44)
- Audit logging documentation for integration with `standard_audit` gem

### Fixed

- Disable `strict_loading` on `current_account` in session managers

### Changed

- Upgrade to Ruby 4.0.1
- Standardize GitHub Actions workflows and lefthook git hooks
- Bump dependencies: sqlite3, puma, brakeman, rspec-rails, shoulda-matchers

## [0.2.9] - 2025-12-02

### Fixed

- Add `alg` and `use` fields to JWKS endpoint response

## [0.2.8] - 2025-11-28

### Added

- Signing key rotation with zero-downtime support (CORE-164)

## [0.2.7] - 2025-11-20

### Added

- Basic auth support for client secret authentication
- Redirect to `login_page` when not logged in

## [0.2.6] - 2025-11-15

### Added

- JWKS endpoint for JWT public key exposure (SWE-701)

## [0.2.5] - 2025-11-10

### Added

- Store `aud` on refresh tokens and expose via `current_session`

## [0.2.4] - 2025-11-05

### Added

- Refresh token support for social OAuth flow

## [0.2.3] - 2025-10-30

### Added

- Scope parameter support in social provider token exchange (SWE-697)

## [0.2.2] - 2025-10-25

### Added

- Action Cable authentication support

## [0.2.1] - 2025-10-20

### Added

- Login params support in OAuth sign-in flow

## [0.2.0] - 2025-10-15

### Added

- Account activation/deactivation with event-driven side effects
- Account locking/unlocking for administrative security
- Configurable session expiration
- Event-driven architecture replacing single callbacks

### Changed

- Refactor social provider to prepare for plugin architecture
- Extract Apple and Google providers into separate gems (`standard_id-apple`, `standard_id-google`)
- Make gem thread-safe for multi-threaded servers
- Ensure event payloads are audit-ready for external subscribers

## [0.1.7] - 2025-09-15

### Added

- Event-driven architecture for extensibility and observability

## [0.1.6] - 2025-09-01

### Added

- Inertia.js support for React/Vue/Svelte frontends

## [0.1.5] - 2025-08-15

### Added

- Apple Sign In integration
- Social login callback support
- Server-side authorization code flow for mobile

### Fixed

- Social callback no longer always required

## [0.1.4] - 2025-08-01

### Added

- Google OAuth integration
- Configurable custom scopes and claims

## [0.1.3] - 2025-07-15

### Added

- JWT scope validation in API authentication
- Configurable OAuth token expiration

## [0.1.2] - 2025-07-01

### Fixed

- Client credential flow bugs

## [0.1.1] - 2025-06-15

### Changed

- Initial version bump after core setup

## [0.1.0] - 2025-06-01

### Added

- Core authentication engine with web and API dual-mount architecture
- Cookie-based web sessions with CSRF protection
- JWT-based API authentication
- OAuth 2.0 authorization code flow with PKCE support
- Implicit, client credentials, and password grant flows
- Refresh token flow
- Passwordless authentication via email/SMS OTP
- STI-based session management (Browser, Device, Service)
- STI-based identifiers (Email, Phone, Username)
- Client application management with secret rotation
- Configuration system with schema DSL
- Install generator
