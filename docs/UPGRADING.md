# Upgrade Guide

## Table of contents

- [Unreleased](#unreleased)
- [To 3.17.1](#to-3171)
- [To 3.17.0](#to-3170)
  - [The bundle declares its own identity / access-key columns (REQ-SEC-006)](#the-bundle-declares-its-own-identity--access-key-columns-req-sec-006)
- [To 3.16.3](#to-3163)
- [To 3.16.2](#to-3162)
- [To 3.16.1](#to-3161)
- [To 3.16.0](#to-3160)
  - [Lock conflicts on the login are answered 409 (REQ-RUNTIME-003)](#lock-conflicts-on-the-login-are-answered-409-req-runtime-003)
- [To 3.15.0](#to-3150)
- [To 3.14.0](#to-3140)
  - [To 3.14.0](#to-3140-1)
- [To 3.13.1](#to-3131)
- [To 3.13.0](#to-3130)
- [To 3.13.0](#to-3130-1)
- [To 3.12.0](#to-3120)
- [To 3.11.0](#to-3110)
- [To 3.10.1](#to-3101)
- [To 3.10.0](#to-3100)
- [To 3.9.0](#to-390)
- [To 3.9.0](#to-390-1)
- [To 3.8.0](#to-380)
- [To 3.7.1](#to-371)
- [To 3.7.0](#to-370)
- [To 3.6.0](#to-360)
- [To 3.5.1](#to-351)
- [To 3.5.0](#to-350)
- [To 3.4.0](#to-340)
- [To 3.3.1](#to-331)
- [To 3.3.0](#to-330)
- [To 3.2.2](#to-322)
- [General Upgrade Process](#general-upgrade-process)
- [REQ-I18N-003 — Translation domain](#req-i18n-003--translation-domain)
- [Upgrade Instructions by Version](#upgrade-instructions-by-version)
  - [From 3.2.0 to 3.2.1](#from-320-to-321)
  - [From 3.1.4 to 3.2.0](#from-314-to-320)
  - [Upgrading to 3.1.3](#upgrading-to-313)
  - [Upgrading to 3.1.2](#upgrading-to-312)
  - [Upgrading to 3.1.1](#upgrading-to-311)
  - [Upgrading to 3.1.0](#upgrading-to-310)
  - [Upgrading to 3.0.0](#upgrading-to-300)
  - [Upgrading to 2.2.0](#upgrading-to-220)
  - [Upgrading to 2.1.0](#upgrading-to-210)
  - [Upgrading to 2.0.0](#upgrading-to-200)
  - [Upgrading to 1.0.0](#upgrading-to-100)
  - [Upgrading to 0.0.15](#upgrading-to-0015)
  - [Upgrading to 0.0.14](#upgrading-to-0014)
  - [Upgrading to 0.0.13](#upgrading-to-0013)
  - [Upgrading to 0.0.12](#upgrading-to-0012)
  - [Upgrading to 0.0.11](#upgrading-to-0011)
  - [Upgrading to 0.0.10](#upgrading-to-0010)
  - [Upgrading to 0.0.9](#upgrading-to-009)
  - [Upgrading to 0.0.8](#upgrading-to-008)
  - [Upgrading to 0.0.7](#upgrading-to-007)
  - [Upgrading to 0.0.6](#upgrading-to-006)
  - [Upgrading to 0.0.5](#upgrading-to-005)
  - [Upgrading to 0.0.4](#upgrading-to-004)
  - [Upgrading to 0.0.3](#upgrading-to-003)
  - [Upgrading to 0.0.2](#upgrading-to-002)
  - [Upgrading to 0.0.1 (Initial Release)](#upgrading-to-001-initial-release)
- [Troubleshooting Upgrades](#troubleshooting-upgrades)
  - [Common Issues](#common-issues)
  - [Getting Help](#getting-help)
- [Version Compatibility](#version-compatibility)
- [Additional Resources](#additional-resources)
- [Notes](#notes)

## Unreleased

## To 3.17.1

From **3.17.0**:

```bash
composer update nowo-tech/login-throttle-bundle
```

## To 3.17.0

From **3.16.3**:

```bash
composer update nowo-tech/login-throttle-bundle
```

### The bundle declares its own identity / access-key columns (REQ-SEC-006)

Nothing to do: the declaration is discovered by autoconfiguration, and a host that does not install
`nowo-tech/migrations-kit-bundle` is unaffected.

What you can **remove**: if you excused this bundle's key columns by hand so the uniform collation gate would pass,
those entries are now redundant — a declared exact-key column is exempt from the uniform gate by construction, and
`nowo:migrations:check-key-collations` checks it under its real owner (`nowo-tech/login-throttle-bundle`) instead of
yours. Delete them:

```diff
 nowo_migrations_kit:
     collation_check:
         ignore_columns:
-            'login_attempts.username': 'LoginThrottle throttle bucket (username)'
-            'login_attempts.ip_address': 'LoginThrottle throttle bucket (address)'
```

Prefixed tables included (`app_login_attempts.username`, …): the declaration resolves
`nowo_login_throttle.doctrine.table_prefix` itself. Keeping an entry is not an error, but it outlives the declaration
and goes on excusing a column nothing checks any more, so drop it.

If the gate now *fails* on one of those columns, it is telling the truth: the table never got the `ALTER` of
[To 3.11.0](#to-3110). Run it.

## To 3.16.3

From **3.16.1**:

```bash
composer update nowo-tech/login-throttle-bundle
```

## To 3.16.2

From **3.16.1**:

```bash
composer update nowo-tech/login-throttle-bundle
```

## To 3.16.1

From **3.16.0**:

```bash
composer update nowo-tech/login-throttle-bundle
```

## To 3.16.0

From **3.15.0**:

```bash
composer update nowo-tech/login-throttle-bundle
```

### Lock conflicts on the login are answered 409 (REQ-RUNTIME-003)

Minor version, no migration. Until now a lock conflict of the attempt store (`TransientStorageFailure`) went into your
login flow and ended as a 500 unless you mapped it yourself. The bundle now answers it on the login paths of the
firewalls it guards: **409 + `Retry-After: 1` + `CONFLICT_001`**, the same for every account, never a success.

- **You mapped `TransientStorageFailure` yourself** (a listener at priority above -64, which is any default listener):
  your answer wins, nothing changes. To keep full control, set `nowo_login_throttle.conflict_response.mode: host`: the
  bundle then registers no listener and the exception reaches you as before.
- **You want 503**: `nowo_login_throttle.conflict_response.status: 503` (or `nowo_transaction_doctrine.conflict_response.status`
  with NowoTransactionDoctrineBundle).
- **You catch `TransientStorageFailure`** around the login: it still works, `LoginThrottleStorageFailure` is one. A
  deadlock inside a transaction you left open is now a `LoginThrottleStorageFailure` too (it was the raw DBAL exception).
- `nowo-tech/transaction-doctrine` must be `^1.5`.

See [CONCURRENCY](CONCURRENCY.md).

## To 3.15.0

From **3.14.0**:

```bash
composer update nowo-tech/login-throttle-bundle
```

Target 3.15.0 (host application spec 239, load readiness). No configuration change, no migration, no BC break.

1. **Composer.** The bundle now requires `nowo-tech/transaction-contract` ^1.0 and `nowo-tech/transaction-doctrine`
   ^1.1 (small, no Symfony dependency).
2. **Attempts are decided one after the other per IP address** (`storage: database`). Each decision and each reset takes
   a lock of the IP address and runs in a short transaction of the bundle. Nothing to configure; see
   [HIGH-LOAD](HIGH-LOAD.md). The lock waits up to `attempt_lock_timeout` seconds (new option, default 3), then the
   request fails closed. An attempt a limit already refuses never takes the lock.
3. **Transient failures** (deadlock, lock wait timeout, lock not granted) while deciding an attempt are thrown as
   `Nowo\TransactionContract\TransientStorageFailure` instead of the DBAL exception (now its `previous`). If you
   caught `Doctrine\DBAL\Exception\RetryableException` around the login, catch `TransientStorageFailure` too. The
   request still ends before the password check.
4. **A transaction around the login.** If your application keeps a transaction open while Symfony authenticates
   (transaction-per-request middleware, `auto_commit: false`, a listener), the attempt is written inside it and is
   durable only when you commit: commit on failed logins too, or the failed attempts are not counted. Concurrent
   attempts now wait for that commit (see [HIGH-LOAD](HIGH-LOAD.md#inside-a-transaction-of-your-application)).
5. **`nowo:login-throttle:cleanup`** keeps the rows younger than the longest database `timeout`, whatever
   `--watch-period` says. A cron with a shorter period now deletes fewer rows (the ones a limiter still counts stay).
6. **Your own store** (`LoginAttemptStoreInterface`): nothing changes. Implement the new
   `LoginAttemptLockInterface` to get the same per-IP serialisation (the limiter then reads and writes through the
   store `withAttemptLock()` hands to the unit).
7. **Read replicas:** with DoctrineBundle `replicas:` the bundle pins its connection to the primary for each unit;
   nothing to do.
8. **MySQL / MariaDB:** the bundle's own unit runs at `READ COMMITTED`, which needs `binlog_format` `ROW` (the MySQL 8
   default) or `MIXED`. If your application authenticates inside a `REPEATABLE READ` transaction of its own, attempts of
   other IP addresses may wait for its commit (gap locks): see [HIGH-LOAD, Known issues](HIGH-LOAD.md#known-issues).
9. **Galera / multi-primary:** `GET_LOCK()` is local to each node; send the bundle's connection to one node to keep the
   exact threshold.

## To 3.14.0

From **3.13.1**:

```bash
composer update nowo-tech/login-throttle-bundle
```

### To 3.14.0

From **3.13.x**: `composer update nowo-tech/login-throttle-bundle`. Target 3.14.0. Nothing to do for a standard
install: same defaults, same table, same decisions. With no listener, the new events change nothing.

- **Custom store on `LoginAttemptRepositoryInterface`**: keeps working. The interface is deprecated (removed in 4.0):
  implement `Nowo\LoginThrottleBundle\Repository\LoginAttemptStoreInterface` instead, which drops `recordAttempt():
  LoginAttempt` and `getAttempts(): list<LoginAttempt>` for `recordAttemptView()`, `getAttemptViews()`,
  `findOldestAttemptAt()`, `countAttemptsWithoutUsername()` and `findOldestAttemptWithoutUsernameAt()`, and alias it:

  ```yaml
  services:
      Nowo\LoginThrottleBundle\Repository\LoginAttemptStoreInterface: '@App\Security\MyLoginAttemptStore'
  ```

  If you alias both interfaces to your own services, `LoginAttemptStoreInterface` wins. Decorators of either interface
  keep applying. Make sure your `clearAttempts()` deletes only the newest matching row and keeps the older ones
  counting for the IP (now a binding contract; extend `Nowo\LoginThrottleBundle\Testing\LoginAttemptStoreContractTestCase`
  to check it).
- **No bundle table**: with your own store aliased, `doctrine.register_mapping: false` now works with
  `storage: database`. Without one, the build fails as before (same message, now from a compiler pass).
- **Lockout notifications**: listen to `Nowo\LoginThrottleBundle\Event\LoginThrottledEvent` instead of checking
  `LoginFailureEvent` for `TooManyLoginAttemptsAuthenticationException` (that still works). Only `storage: database`
  dispatches it. Its `username` is what the client typed: resolve the account before acting, never mail the raw
  string, rate-limit notifications per account, and do not throw from the listener (USAGE, "Using the events safely").
- **Code that builds `DatabaseRateLimiter` / `DatabaseRateLimiterFactory` itself**: unchanged; pass an event dispatcher
  as the new last argument to get the events.

## To 3.13.1

From **3.13.0**:

```bash
composer update nowo-tech/login-throttle-bundle
```

Target 3.13.1. Nothing to do with the bundle's own stores. Only a **custom host store** (your own
`LoginAttemptRepositoryInterface`) can notice a difference:

- If it stores `''` for "no username", does not implement `LoginAttemptWithoutUsernameReaderInterface` and you set
  `max_count_attempts_without_username`, those attempts now count for that bound, so username-less requests from one
  IP are refused once the bound is reached, as intended. A store that implements the reader interface keeps counting
  with its own `countAttemptsWithoutUsername()`, which must treat `''` as no username itself.
- The IP-only status no longer reports "blocked" from `countAttempts($ip, null)` when the option is unset; only the
  per-IP cap (`countAttemptsByIp()`) decides, as the limiter does.

## To 3.13.0

From **3.12.0**:

```bash
composer update nowo-tech/login-throttle-bundle
```

## To 3.13.0

From **3.12.0**:

```bash
composer update nowo-tech/login-throttle-bundle
```

Nothing to do: the new option defaults to `null`, which keeps the 3.12.0 behaviour.

**New option `max_count_attempts_without_username`** (`storage: database`, at the root and per firewall). Until now a
request without a usable username (missing, blank or unusable username in every field the bundle recognises) was
bounded by `max_count_attempts_per_ip` alone, the same option that caps all accounts behind one IP, so tightening
one loosened nothing and tightened both. The new option bounds those requests separately:

```yaml
nowo_login_throttle:
    storage: database
    max_count_attempts: 3
    max_count_attempts_per_ip: 60              # generous: many people behind one office NAT
    max_count_attempts_without_username: 5     # tight: requests that carry no usable username
```

- It counts only the IP's attempts **without a username** within `timeout`; named attempts never count for it. The
  per-IP cap still applies on top. Like `max_count_attempts`, the attempt that reaches the bound is refused, so `5`
  lets 4 username-less attempts through per window.
- `null` (default) = the effective per-IP cap, i.e. 3.12.0 behaviour. A value above the effective per-IP cap
  (`max_count_attempts_per_ip`, or 5 × `max_count_attempts` when that is null) is a **configuration error**, not a
  silent clamp: the cap would make it unreachable. Classes built by hand (`ThrottleRules`, `DatabaseRateLimiter`)
  clamp it to 1 .. the per-IP cap instead.
- "Without a username" is a NULL username in the store. That includes failures a successful login cleared (3.11.0:
  they keep their row without the username), so on a busy shared IP those leftovers count against this bound too.
  Size it for that.
- **It is not a hard bound per address.** Requests are username-less only when no field the bundle recognises (`_username`, `username`, `email`, also nested under `login_form`) holds a username. A client that sends one of those fields is keyed on the passport identifier Symfony authenticates and never counts toward this bound, so an attacker can step around it on `form_login` with a custom `username_parameter`, on custom authenticators, and on `json_login` (a urlencoded body can carry `_username`): those requests just fall back to the 3.12.0 limits (`max_count_attempts` per identifier, the per-IP cap per address). The per-IP cap remains the only hard bound per address. This option tightens honest username-less traffic; for `json_login` and custom authenticators, `username_from_passport: true` is the setting to use.
- Honest `json_login` clients without `username_from_passport` send no recognised field, so their attempts are
  username-less: successful ones included (`reset()` clears nothing without a username, KF-L-M1), they count for this
  bound. Enable `username_from_passport` before you set a low value.
- **Login pages.** The IP-only status (`LoginThrottleStatusProvider::status()` / `LoginThrottleInfoService::getAttemptInfo()` without a username, e.g. on the login page before a username is typed) now reports this bound, so it can say "blocked" while named logins from the same address are still accepted. Do not disable the login form on that status alone: show it as a notice, or check the status again once the username is known.
- `storage: cache` ignores it: Symfony's `login_throttling` limiters have no username-less bucket to bound.

**Custom stores.** The bound reads the store through the new optional port
`LoginAttemptWithoutUsernameReaderInterface` (`countAttemptsWithoutUsername()`,
`findOldestAttemptWithoutUsernameAt()`), which `LoginAttemptRepository` implements. A host store that does not
implement it keeps working: the bundle then filters `getAttemptViews()` (or the deprecated `getAttempts()`) for rows
without a username itself. Nothing is read through it unless the option is set below the per-IP cap.

**Shared limiter IDs.** With multiple firewalls, a firewall that sets the option gets its own shared database limiter,
whose service ID ends in `_nu{n}` (after `_ip{n}` when that is set). If you reference generated IDs in
`security.yaml` by hand, re-run `nowo:login-throttle:configure-security` or update them.

## To 3.12.0

From **3.11.0**:

```bash
composer update nowo-tech/login-throttle-bundle
```

Nothing to do: the change is additive (REQ-ARCH-001 rule 1).

**New port.** `Nowo\LoginThrottleBundle\Repository\LoginAttemptRecorderInterface` —
`recordAttemptView(string $ipAddress, ?string $username): LoginAttemptView` — is the entity-free twin of
`LoginAttemptRepositoryInterface::recordAttempt()`, the write-side counterpart of the read twin
`LoginAttemptViewRepositoryInterface` (3.9). Your own `LoginAttemptRepositoryInterface` store can implement it; the
database limiter then records through it and never handles the Doctrine `LoginAttempt` entity. Nothing is registered
or aliased for you: alias the interface to your store yourself if you want to autowire it.

**Deprecated, still working.** `LoginAttemptRepositoryInterface::recordAttempt()` and
`LoginAttemptRepositoryInterface::getAttempts()` are marked `@deprecated` in their docblocks and will be removed in
4.0, when the twins replace them in the interface. Until then they are still declared, so a store implementing
`LoginAttemptRepositoryInterface` must keep implementing both, and the bundle still calls them as the fallback when a
store offers no twin. No runtime deprecation is triggered.

## To 3.11.0

From **3.10.1**, `storage: database` (REQ-SEC-006). The schema part is MySQL / MariaDB only; PostgreSQL and SQLite
need no `ALTER`. **Read the throttling-budget change below before upgrading: it is the only one that can let more
attempts through than 3.10.1 did.**

**What changes without any action.**
- With Symfony's `login_throttling`, the bucket is the identifier Symfony authenticates (`LAST_USERNAME`) whenever the
  request submitted a username field, not the first POST field: an extra `login_form[_username]` can no longer point
  the bucket (and its reset) at another account. `json_login` without `username_from_passport` stays IP-only.
- A successful login clears only the byte-identical username's attempts. The attempt the successful request itself
  recorded is deleted (Symfony's limiter consumes a token on every attempt), so successes never spend the per-IP
  budget, exactly as before 3.11.0. The earlier failures of that bucket keep their row without the username: they
  leave the username's bucket and keep counting for the IP until `timeout`, which bounds any confusion about which
  bucket a success clears. On a shared IP (office NAT, CGNAT) those leftover failures make
  `max_count_attempts_per_ip` the binding limit a little sooner; raise it if your site has many people behind one
  address.
- **A request without a usable username gets a larger budget.** Such a request (an unusable username, or
  `json_login` without `username_from_passport`) is now bounded by `max_count_attempts_per_ip` instead of
  `max_count_attempts`. Those are literally the same rows — an IP with no username has one bucket, and the smaller of
  the two limits simply won, which made `max_count_attempts_per_ip` dead configuration for that case. The bound is
  therefore **higher**: with the defaults (`max_count_attempts: 3`, `max_count_attempts_per_ip` = 5 × 3 = 15,
  `timeout: 600`) one address goes from 2 to 14 accepted attempts per 10-minute window — about 12 an hour before, 84
  now. Named buckets are untouched: `form_login` still allows 2 attempts per username per window.

  Why it changed: the old bound caused the same lockout as a shared IP's successful logins did. Three colleagues
  failing once each at 09:00 behind one office address made the fourth person's `json_login` unusable for ten
  minutes, with nothing they could do about it.

  **Do not pin `max_count_attempts_per_ip` to `max_count_attempts` to get the old bound back.** The per-IP cap
  counts every failed attempt from that address, named (username) or not: it blocks as soon as the IP's total in the
  `timeout` window reaches the cap, whichever account the failures were on. With `max_count_attempts_per_ip: 3`
  and `max_count_attempts: 3`, three failures on account A from one IP also lock out account B from that IP, so one
  user (or one attacker) can lock out everybody behind the same NAT or office egress. Keep the cap at a multiple of
  `max_count_attempts` (the default is 5×) and size it for the busiest minute of the shared addresses you expect.

  The trade-off: in 3.11.0 and 3.12.0 the username-less bound and the cap across all accounts are the same option,
  so a lower value tightens requests without a username but also makes shared IPs easier to lock out; a higher value
  does the opposite. Since 3.13.0, `max_count_attempts_without_username` bounds requests without a username
  separately (see [To 3.13.0](#to-3130)): keep the per-IP cap generous for shared IPs and set that option instead.

  For `json_login`, prefer `username_from_passport: true`: each identifier then gets its own `max_count_attempts`
  bucket and the cap keeps bounding the address.
- `ThrottleStatus::$maxAttempts` reports the per-IP cap for the IP bucket, and `LoginThrottleInfoService` now reads
  the same bucket as the limiter.
- Per-IP username counts fold case, accents and width (`bób`, `ｂob` count for `bob`), so spelling variants never add
  guesses; clearing stays exact. Usernames with control or format characters, non-ASCII spaces, invalid UTF-8 or more
than 255 characters are no longer recorded under a username: they are throttled on the IP bucket. Plain lower-case
ASCII usernames and emails behave exactly as before.

**Schema.** New schemas get a NO PAD binary collation on `username` and `ip_address` (`doctrine:migrations:diff` now
proposes the change). Existing tables keep the server's default collation (`utf8mb4_0900_ai_ci`,
`utf8mb4_uca1400_ai_ci`, `utf8mb4_unicode_ci`, …) until you run the `ALTER` below. The `ALTER` is recommended, not
required for safety: the `===` re-check already protects old tables, and neither column carries a unique key, so the
`ALTER` cannot fail on look-alike duplicates. Add your `table_prefix` to `login_attempts` if you configured one.

1. Detection, before the `ALTER` (read-only):

   ```sql
   -- current collation of the key columns
   SELECT COLUMN_NAME, COLLATION_NAME
     FROM information_schema.COLUMNS
    WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'login_attempts' AND COLUMN_NAME IN ('username', 'ip_address');

   -- usernames the current collation merges (grouped by the column's own collation, compared in bytes)
   SELECT MIN(HEX(username)) AS one_variant_hex, COUNT(DISTINCT CAST(username AS BINARY)) AS variants, COUNT(*) AS attempts
     FROM login_attempts
    WHERE username IS NOT NULL
    GROUP BY username
   HAVING COUNT(DISTINCT CAST(username AS BINARY)) > 1;

   -- the byte variants of one group
   SELECT HEX(username) AS username_hex, COUNT(*) AS attempts
     FROM login_attempts
    WHERE username = 'alice@example.com'
    GROUP BY HEX(username);

   -- the same for ip_address
   SELECT MIN(HEX(ip_address)) AS one_variant_hex, COUNT(DISTINCT CAST(ip_address AS BINARY)) AS variants
     FROM login_attempts
    GROUP BY ip_address
   HAVING COUNT(DISTINCT CAST(ip_address AS BINARY)) > 1;
   ```

   Groups with more than one variant are look-alikes the old collation counted (and cleared) together. Nothing has to
   be fixed by hand: the rows expire with `timeout` and `nowo:login-throttle:cleanup` removes them; you may also empty
   the table, which only holds throttle state.

2. The `ALTER`:

   ```sql
   -- MySQL 8.0.17+ (8.4 included)
   ALTER TABLE login_attempts
     MODIFY username VARCHAR(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_bin DEFAULT NULL,
     MODIFY ip_address VARCHAR(45) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_bin NOT NULL;

   -- MariaDB 10.2+ (11.4 included)
   ALTER TABLE login_attempts
     MODIFY username VARCHAR(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_nopad_bin DEFAULT NULL,
     MODIFY ip_address VARCHAR(45) CHARACTER SET utf8mb4 COLLATE utf8mb4_nopad_bin NOT NULL;

   -- MySQL 5.7 only: utf8mb4_bin is PAD SPACE (trailing spaces still compare equal); the re-check covers it
   ALTER TABLE login_attempts
     MODIFY username VARCHAR(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_bin DEFAULT NULL,
     MODIFY ip_address VARCHAR(45) CHARACTER SET utf8mb4 COLLATE utf8mb4_bin NOT NULL;
   ```

   Set the full `server_version` in your DBAL URL / configuration (e.g. `8.4.3` or `11.4.5-MariaDB`). With `8` or
   `8.0` DBAL picks the MySQL 5.7 platform, so the generated schema falls back to `utf8mb4_bin` and the bundle logs a
   warning.

## To 3.10.1

From **3.10.0**:

```bash
composer update nowo-tech/login-throttle-bundle
```

No configuration change. Inside your open transactions, the bundle's savepoint is now named
`nowo_login_throttle_insert_<random>` instead of `nowo_login_throttle_insert`.

## To 3.10.0

From **3.9.0**:

```bash
composer update nowo-tech/login-throttle-bundle
```

No configuration change.

- **Failed logins no longer flush your EntityManager.** `recordAttempt()` writes the row with a DBAL `INSERT` instead
  of `persist()` + `flush()` of the manager that maps `LoginAttempt` (your default manager in a standard install), so
  pending changes of your application are no longer committed by a failed login. Same table, same values; the
  returned `LoginAttempt` is not managed and has its id set, as before. Doctrine lifecycle events (`prePersist`,
  `postPersist`, `onFlush`, entity listeners) no longer fire for `LoginAttempt` rows. Inside a transaction you left open, the
  insert runs in a savepoint (rolled back alone if it fails).
- **The database limiter uses `LoginAttemptRepositoryInterface`.** If you alias that interface to your own store, the
  `storage: database` limiter now records and counts attempts through it (before 3.10 only `LoginThrottleInfoService`,
  the status provider and the cleanup command did). Hosts that keep the default alias see no change.
- **Closed EntityManager:** the bundle no longer resets a closed manager that also maps your entities; reset it in your
  own error handling. A manager that maps only the bundle's entities is still reset.

## To 3.9.0

From **3.8.0**:

```bash
composer update nowo-tech/login-throttle-bundle
```

## To 3.9.0

From **3.8.0** (target 3.9.0, DDD P2):

```bash
composer update nowo-tech/login-throttle-bundle
```

No configuration change is needed; the limiter keys and limits are unchanged. One security fix changes what a successful login without a username resets (see below).

- **Login page figures:** with `storage: database`, `LoginThrottleInfoService::getAttemptInfo()` now returns the
  limiter's figures. With a username, `current_attempts` counts the IP + username bucket (before: that username from
  every IP) and the username is trimmed and lower-cased; `is_blocked` / `remaining_attempts` also reflect the per-IP
  cap. Templates that show these values may display different (correct) numbers.
- **Security, successful logins without a username (KF-L-M1):** with `storage: database`, when the bundle reads no
  username (`json_login` without `username_from_passport`, custom authenticators, a custom `username_parameter`), a
  successful login no longer deletes the IP's attempts. Before, it deleted all of them, which let anyone with an
  account guess without limit. Users of such logins who failed a few times keep those failures until `timeout`
  passes, and a busy shared IP (office NAT) reaches the limit sooner. Enabling `username_from_passport: true` keys
  those logins per identifier again, and is recommended.
- **json_login:** to key `json_login` or custom-authenticator attempts on the submitted identifier instead of the IP
  only, set:

  ```yaml
  nowo_login_throttle:
      username_from_passport: true
  ```

  Each identifier then gets its own `max_count_attempts` bucket per IP, and the per-IP cap
  (`max_count_attempts_per_ip`, default 5 × `max_count_attempts`) still stops an IP that rotates identifiers. Without
  it, one IP shares a single `max_count_attempts` bucket, as before.

  **Budget change:** enabling it raises what one IP can try on json_login from `max_count_attempts` (one shared
  bucket) to the per-IP cap, i.e. **5 × `max_count_attempts` by default** (15 with the default 3), spread over
  several identifiers. If that is too much, set `max_count_attempts_per_ip` explicitly when you enable the option.
- **New ports:** prefer `LoginThrottleStatusProviderInterface` over `getAttemptInfo()` in new code. A custom
  `LoginAttemptRepositoryInterface` store can also implement `LoginAttemptViewRepositoryInterface` so the bundle
  never needs `LoginAttempt` entities from it.
- `DatabaseRateLimiter` has a new optional sixth constructor argument and `DatabaseRateLimiterFactory` a new optional fifth one (`$usernameFromPassport`, default `false`). The container's `DatabaseRateLimiterFactory` definition gets the `username_from_passport` value; if you build the factory yourself, pass it.

## To 3.8.0

From **3.7.1**:

```bash
composer update nowo-tech/login-throttle-bundle
```

**Database storage only:** two new indexes on the login attempts table, `idx_username_created_at (username,
created_at)` and `idx_ip_created_at (ip_address, created_at)` (prefixed when `doctrine.table_prefix` is set). Generate
and run a migration:

```bash
php bin/console doctrine:migrations:diff
php bin/console doctrine:migrations:migrate
```

Cache storage is not affected.

## To 3.7.1

From **3.7.0**:

```bash
composer update nowo-tech/login-throttle-bundle
```

## To 3.7.0

From **3.6.0**:

```bash
composer update nowo-tech/login-throttle-bundle
```

No breaking change: `doctrine.register_mapping` defaults to `true` (the entity stays mapped as before).

- Hosts with `storage: cache` on every firewall no longer need the `login_attempts` table: set
  `nowo_login_throttle.doctrine.register_mapping: auto` and drop the `login_attempts` table in a migration (for
  example the additive migration that only created it). With `auto` the entity is mapped again as soon as a firewall
  switches to `storage: database`.
- `register_mapping: false` while any firewall uses `storage: database` fails at container build
  (`InvalidArgumentException`).
- With the entity unmapped, `LoginAttemptRepository`, `LoginAttemptRepositoryInterface` and
  `DatabaseRateLimiterFactory` are not services: inject them as optional (`?LoginAttemptRepositoryInterface`,
  `@?…`) if your code uses them. See [CONFIGURATION](CONFIGURATION.md#optional-entity-mapping-cache-storage).

## To 3.6.0

From **3.5.1**:

```bash
composer update nowo-tech/login-throttle-bundle
```

No action required.

- New runtime dependency `psr/clock` (interface only). If you build `LoginAttemptRepository` or `DatabaseRateLimiter`
  by hand, the new last constructor argument (`?ClockInterface $clock = null`) is optional.
- Optional `nowo_login_throttle.doctrine.table_prefix`: setting it on an existing database renames `login_attempts`
  (and its indexes) — ship a migration that renames the table.

## To 3.5.1

No action. `cleanup()` (and the cleanup command) now deletes in batches of 1000; custom `LoginAttemptRepositoryInterface` implementations are unaffected.

## To 3.5.0

From **3.4.0** — boot() config generation restricted to dev CLI; Symfony >=7.4.

```bash
composer update nowo-tech/login-throttle-bundle
```

- **Symfony 7.4+ required** (was 7.0+). Symfony 8.x remains supported. Upgrade `symfony/*` to 7.4 before updating the bundle.
- The default `config/packages/nowo_login_throttle.yaml` is now only generated when the kernel boots from the CLI in the `dev` environment (e.g. `bin/console cache:clear`). Commit the file (or let the Flex recipe create it); it is no longer created on web/worker boots or in `prod`/`test`.

## To 3.4.0

From **3.3.1** — security - case-insensitive usernames, per-IP cap, correct limiter id for non-main firewalls.

```bash
composer update nowo-tech/login-throttle-bundle
```

- With `storage: database`, usernames are compared case-insensitively (trimmed + lower-cased).
- An IP that fails more than `5 × max_count_attempts` times within `timeout`, across any usernames, is now blocked. Shared-NAT setups may need to raise the new `max_count_attempts_per_ip` option.
- Single-firewall database storage on a non-`main` firewall now resolves to `nowo_login_throttle.database_rate_limiter.<fw>` (that setup used to break the container). If you hand-edited security.yaml with the base id, re-run the configure command.

## To 3.3.1

From **3.3.0** — dependency updates.

```bash
composer update nowo-tech/login-throttle-bundle
```

No breaking changes. No application upgrade steps.

## To 3.3.0

From **3.2.2** — cleanup command; Doctrine `SortDirection`.

```bash
composer update nowo-tech/login-throttle-bundle
php bin/console cache:clear
```

- Optional: schedule `nowo:login-throttle:cleanup` (try `--dry-run` first).
- Ensure `doctrine/orm` is `^3.7` (SortDirection).

## To 3.2.2

From **3.2.1** — REQ-CS-008 Igor FrankenPHP worker audit (igor-php require-dev, igor.json, make igor).

```bash
composer update nowo-tech/login-throttle-bundle
php bin/console cache:clear
```

- No application upgrade steps for require-dev Igor tooling (REQ-CS-008). Consumers do not pull `igor-php/igor-php` transitively.

This guide provides step-by-step instructions for upgrading the Login Throttle Bundle between versions.

## General Upgrade Process

1. **Backup your configuration**: Always backup your `config/packages/nowo_login_throttle.yaml` file before upgrading
2. **Check the changelog**: Review [CHANGELOG.md](CHANGELOG.md) for breaking changes in the target version
3. **Update composer**: Run `composer update nowo-tech/login-throttle-bundle`
4. **Update configuration**: Apply any configuration changes required for the new version
5. **Clear cache**: Run `php bin/console cache:clear`
6. **Test your application**: Verify that login throttling functionality works as expected

## REQ-I18N-003 — Translation domain

The translation domain is now `NowoLoginThrottleBundle` (files: `src/Resources/translations/NowoLoginThrottleBundle.{locale}.yaml`).

- Update `|trans(..., 'nowo_login_throttle')` / `->trans(..., 'nowo_login_throttle')` to use `'NowoLoginThrottleBundle'`.
- Rename application overrides from `translations/nowo_login_throttle.{locale}.yaml` to `translations/NowoLoginThrottleBundle.{locale}.yaml`.
- Message keys still use the `nowo_login_throttle.*` prefix inside those files.
- DI config root / alias `nowo_login_throttle` is unchanged.

## Upgrade Instructions by Version

### From 3.2.0 to 3.2.1

```bash
composer update nowo-tech/login-throttle-bundle
php bin/console cache:clear
```

No configuration changes.

#### Behaviour changes (database storage, worker runtimes)

- `LoginAttemptRepository::recordAttempt()` returns a **detached** `LoginAttempt` (its id is set), and `getAttempts()` returns detached entities. Code that modified these objects and relied on a later `flush()` to save the change must re-fetch them first.
- (Superseded in 3.10: only a manager dedicated to the bundle is reset.) When the EntityManager that maps `LoginAttempt` is closed, `recordAttempt()` and DQL helpers (`countAttempts*`, `clearAttempts`, `cleanup`, `getAttempts`) resolve a live manager through `ManagerRegistry` (including after `resetManager()` under Doctrine ORM 3's `ServiceEntityRepository` proxy).
- The default `config/packages/nowo_login_throttle.yaml` is no longer generated on boot when the target directory is not writable (read-only images).
- See [`FRANKENPHP-WORKER-AUDIT.md`](FRANKENPHP-WORKER-AUDIT.md) for the scenario B (no kernel reset) guarantee.

### From 3.1.4 to 3.2.0

```bash
composer update nowo-tech/login-throttle-bundle
php bin/console cache:clear
```

#### Behaviour changes (database storage)

- `DatabaseRateLimiter::reset()` now **deletes** `LoginAttempt` rows for the request IP + username (was previously a no-op). Successful logins clear the ban counter immediately.
- Username extraction also reads nested `login_form[_username|username|email]` (AuthKit-compatible). Apps that decorated the limiter only for this reason can drop that decorator after upgrading.
- Custom implementations of `LoginAttemptRepositoryInterface` must add `clearAttempts(string $ipAddress, ?string $username): int`.

### Upgrading to 3.1.3

No application upgrade steps.

```bash
composer update nowo-tech/login-throttle-bundle
php bin/console cache:clear
```

### Upgrading to 3.1.2

**Release Date**: 2026-08-18

#### What's New

- No application upgrade steps. **Demos only:** Hot Reload Bundle `^1.4` (FrankenPHP Mercure/`hot_reload`, `dev`/`test`).

#### Breaking Changes

None for application consumers of `nowo-tech/login-throttle-bundle`.

#### Migration Steps

1. **Update the bundle** (if you use Composer):
   ```bash
   composer update nowo-tech/login-throttle-bundle
   ```

### Upgrading to 3.1.1

**Release Date**: 2026-08-04

CI/coverage-only: additional unit tests for `boot()` early-return branches. **No configuration or API changes.**

```bash
composer update nowo-tech/login-throttle-bundle
```

### Upgrading to 3.1.0

**Release Date**: 2026-07-29

#### What's New

- **`LoginAttemptRepositoryInterface`** — inject the interface instead of the concrete repository.
- **FrankenPHP demo** — Symfony 8 demo runs on FrankenPHP (PHP 8.5); see [`DEMO-FRANKENPHP.md`](DEMO-FRANKENPHP.md).
- **Toolchain** — PHPStan 2 / Rector 2; empty PHPStan baseline; FrankenPHP PHPStan rules.

#### Breaking Changes (limited)

- Concrete classes under `src/` are now **`final`**. If you subclassed bundle classes, switch to composition or the new repository interface. Typical integrators (config + Twig only) are unaffected.

#### Upgrade Steps

1. **Update the bundle**:
   ```bash
   composer require nowo-tech/login-throttle-bundle:^3.1
   ```

2. **Prefer the repository interface** (optional but recommended):
   ```php
   use Nowo\LoginThrottleBundle\Repository\LoginAttemptRepositoryInterface;
   ```

3. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

4. **Test login throttling** on all configured firewalls.

### Upgrading to 3.0.0

**Release Date**: 2026-07-22

#### What's New

- **Standard Symfony translation domain** — Resources and Twig/PHP domain use `NowoLoginThrottleBundle` (REQ-I18N-003). See [`TRANSLATIONS.md`](TRANSLATIONS.md).

#### Breaking Changes

- **Translation domain** — `nowo_login_throttle` → `NowoLoginThrottleBundle` (file names and `trans()` domain argument).
- Message keys (`nowo_login_throttle.error.*`, etc.) and DI config alias `nowo_login_throttle` are **unchanged**.

#### Upgrade Steps

1. **Update the bundle**:
   ```bash
   composer require nowo-tech/login-throttle-bundle:^3.0
   ```

2. **Update Twig / PHP** domain arguments:
   ```twig
   {# before #}
   {{ 'nowo_login_throttle.error.account_blocked'|trans({...}, 'nowo_login_throttle') }}
   {# after #}
   {{ 'nowo_login_throttle.error.account_blocked'|trans({...}, 'NowoLoginThrottleBundle') }}
   ```

3. **Rename application overrides** (if any):
   ```bash
   # Example
   mv translations/nowo_login_throttle.en.yaml translations/NowoLoginThrottleBundle.en.yaml
   ```

4. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

5. **Verify translations**:
   ```bash
   php bin/console debug:translation en --domain=NowoLoginThrottleBundle
   ```

If you cannot migrate templates/overrides yet, stay on `nowo-tech/login-throttle-bundle` `^2.2`.

### Upgrading to 2.2.0

**Release Date**: 2026-07-16

#### What's New

- **Maintainer git hygiene** — CI and hooks enforce no Cursor co-author trailers ([`GITHUB_CI.md`](GITHUB_CI.md)).
- **Single demo** — Only `demo-symfony8` ships in the repository.
- **Code of Conduct** — Community standards in `CODE_OF_CONDUCT.md`.

#### Breaking Changes

None for application integrators — No changes to bundle configuration, public API, or runtime requirements (PHP 8.2+, Symfony 7.0+).

Contributors/maintainers cloning this repo should run `make setup-hooks` so local commits respect REQ-GIT-001.

#### Upgrade Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/login-throttle-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Test login throttling** on all configured firewalls.

If you previously used `demo/demo-symfony7` from this repository, switch to `demo/demo-symfony8`.

### Upgrading to 2.1.0

**Release Date**: 2026-07-09

#### What's New

- **GitHub Spec Kit** for maintainers — baseline spec under `specs/001-baseline/` and workflow docs in [`SPEC-KIT.md`](SPEC-KIT.md).
- **Demo Docker fixes** — `intl` extension in Symfony 7 and 8 demo images.

#### Breaking Changes

None — No changes to bundle configuration, public API, or runtime requirements.

#### Upgrade Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/login-throttle-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Test login throttling** on all configured firewalls.

### Upgrading to 2.0.0

**Release Date**: 2026-07-02

#### What's New

- **Modern stack baseline** — Aligns with Symfony 7 LTS and PHP 8.2+.
- **CI reliability** — Full test matrix on supported PHP/Symfony versions with enforced 100% coverage.
- **Leaner demos** — Symfony 7 and 8 demo applications only (`demo-symfony7`, `demo-symfony8`).

#### Breaking Changes

- **PHP 8.2+ required** — PHP 8.1 is no longer supported.
- **Symfony 7.0+ required** — Symfony 6.x is no longer supported. Symfony 8.x remains supported.
- **No configuration migration** — Existing `nowo_login_throttle.yaml` and `security.yaml` settings remain valid; only platform requirements change.

#### Upgrade Steps

1. **Upgrade PHP and Symfony** in your application before updating the bundle:
   ```bash
   php -v   # Must be >= 8.2
   composer show symfony/framework-bundle   # Must be >= 7.0
   ```

2. **Update the bundle**:
   ```bash
   composer require nowo-tech/login-throttle-bundle:^2.0
   ```

3. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

4. **Test login throttling** on all configured firewalls.

If you cannot upgrade to PHP 8.2 or Symfony 7 yet, stay on `nowo-tech/login-throttle-bundle` `^1.0`.

### Upgrading to 1.0.0

**Release Date**: 2025-07-02

#### What's New

- **First stable release** — The bundle API is declared stable. All `0.0.x` configuration remains valid; no migration is required for existing projects.
- **Symfony Flex recipe 1.0** — New installs via Flex get bundle registration and default configuration automatically.
- **Quality tooling** — PHPStan, Rector, and `make release-check` for maintainers and contributors.
- **Expanded demos** — Symfony 7.4 and 8.1 demo applications with Docker setup.
- **Documentation** — Clarified `watch_period` semantics, database cleanup workflow, and demo `security.yaml` setup.

#### Breaking Changes

None — This release marks API stability without removing or renaming configuration options from `0.0.15`.

#### Upgrade Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/login-throttle-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **(Optional) Refresh `security.yaml` service IDs** — If you use database storage and want human-readable limiter service names:
   ```bash
   php bin/console nowo:login-throttle:configure-security --force
   ```

4. **Test your application** — Verify login throttling on all configured firewalls.

#### Notes for `0.0.x` Users

- Composer constraint `^0.0` continues to resolve `1.0.0` (semver-compatible).
- To opt into the stable line explicitly, update your `composer.json`:
  ```json
  "nowo-tech/login-throttle-bundle": "^1.0"
  ```

### Upgrading to 0.0.15

**Release Date**: 2025-01-15

#### What's New

- **Human-Readable Rate Limiter Service Names**: Database rate limiter services now use descriptive names instead of MD5 hashes
  - Old format: `nowo_login_throttle.database_rate_limiter.shared_140eca5c8f17f7276926bf9f93b6d859`
  - New format: `nowo_login_throttle.database_rate_limiter.shared_3_600s_3600s` (3 attempts, 600s timeout, 3600s watch period)
  - Service names now clearly show the configuration values
  - Existing configurations will continue to work, but new configurations will use the new naming format

- **Countdown Timer Documentation**: Comprehensive guide for implementing real-time countdown timers
  - See `docs/TRANSLATIONS.md#countdown-timer-cuenta-regresiva` for complete implementation guide
  - Includes JavaScript examples and customization options

#### Breaking Changes

None - This is a minor release with improvements and documentation updates.

#### Upgrade Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/login-throttle-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Update service names (optional)**: If you have manually configured rate limiter service IDs in `security.yaml`, you can regenerate them using the new human-readable format:
   ```bash
   php bin/console nowo:login-throttle:configure-security --force
   ```
   
   This will update service IDs to the new descriptive format (e.g., `shared_3_600s_3600s` instead of hash-based names).

4. **No configuration changes required** - Existing configurations will continue to work as-is.

#### New Features Usage

**Using Human-Readable Service Names**:

When using database storage with multiple firewalls, the bundle automatically generates descriptive service IDs:

```yaml
# config/packages/security.yaml
security:
    firewalls:
        main:
            login_throttling:
                limiter: nowo_login_throttle.database_rate_limiter.shared_3_600s_3600s
```

The service name format is: `shared_{max_attempts}_{timeout}s_{watch_period}s`

**Implementing Countdown Timer**:

See `docs/TRANSLATIONS.md` for complete examples on implementing real-time countdown timers in your login templates.

### Upgrading to 0.0.14

**Release Date**: 2025-01-15

#### What's New

- **Test Suite Improvements**: All tests now pass successfully
  - Fixed compatibility issues with PHPUnit 10
  - Improved test reliability and error handling
  - Better mocking strategies for Doctrine ORM components

#### Breaking Changes

None - This is a patch release with test fixes and improvements.

#### Upgrade Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/login-throttle-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **No configuration changes required** - This release only includes test improvements.

### Upgrading to 0.0.13

**Release Date**: 2025-01-15

#### What's New

- **Extended Translation Support**: Added 20 additional language translations
  - The bundle now supports 24 languages total (English, Spanish, and 22 additional languages)
  - All new translations are automatically available in `src/Resources/translations/`
  - No configuration changes required - translations are loaded automatically based on Symfony's locale settings

#### Breaking Changes

None - This is a minor release with new translations and bug fixes.

#### Upgrade Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/login-throttle-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Verify translations** (optional):
   - Check that translations are available in `vendor/nowo-tech/login-throttle-bundle/src/Resources/translations/`
   - If you have custom translations, ensure they follow the same structure

#### New Features

- **24 Language Support**: The bundle now includes translations for:
  - English (en), Spanish (es), French (fr), German (de), Italian (it)
  - Portuguese (pt), Brazilian Portuguese (pt_BR), Dutch (nl), Polish (pl), Russian (ru)
  - Simplified Chinese (zh_CN), Traditional Chinese (zh_TW), Japanese (ja), Korean (ko)
  - Arabic (ar), Turkish (tr), Czech (cs), Swedish (sv), Norwegian (no)
  - Danish (da), Finnish (fi), Greek (el), Hungarian (hu), Romanian (ro)

- **Automatic Translation Loading**: Translations are automatically loaded based on your Symfony application's locale configuration

### Upgrading to 0.0.12

**Release Date**: 2025-01-15

#### What's New

- **Release Workflow Improvements**: Better error handling for release synchronization
- **PHPUnit 10 Compatibility**: Full compatibility with PHPUnit 10.x test framework
- **Demo Enhancements**: Added development tools (Web Profiler, Debug Bundle, phpMyAdmin)
- **Translation Fixes**: Improved translation file structure

#### Breaking Changes

None - This is a patch release with bug fixes and improvements.

#### Upgrade Steps

1. **Update composer**:
   ```bash
   composer update nowo-tech/login-throttle-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

No configuration changes required. This release only includes bug fixes, test improvements, and demo enhancements.

### Upgrading to 0.0.11

**Release Date**: 2025-01-15

#### What's New

- **Workflow Fixes**: Fixed critical JavaScript syntax errors in GitHub Actions workflows
- **Release Reliability**: Improved release creation and synchronization workflows
- **Better Error Handling**: Enhanced workflow error handling and logging

#### Breaking Changes

None - This is a patch release with workflow fixes and improvements.

#### Upgrade Steps

1. **Update composer**:
   ```bash
   composer update nowo-tech/login-throttle-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

No configuration changes required. This release only includes workflow fixes and improvements.

### Upgrading to 0.0.10

**Release Date**: 2025-01-15

#### What's New

- **Symfony 7 Compatibility**: Fixed compatibility issues with Symfony 7.x rate limiter component
- **Configuration Fixes**: Improved handling of empty firewalls configuration
- **Test Suite Improvements**: Enhanced test reliability and compatibility

#### Breaking Changes

None - This is a patch release with bug fixes and compatibility improvements.

#### Upgrade Steps

1. **Update composer**:
   ```bash
   composer update nowo-tech/login-throttle-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

No configuration changes required. This release only includes compatibility fixes and test improvements.

### Upgrading to 0.0.9

**Release Date**: 2025-01-15

#### What's New

- **Workflow Improvements**: Fixed tag fetching and JavaScript syntax errors in GitHub Actions workflows
- **Admin Firewall Fix**: Fixed access denied error after failed login attempts in admin firewall
- **Translation Support**: Enhanced translation display with proper parameter handling and default values
- **Service Improvements**: Better error handling when repository is not available

#### Breaking Changes

None - This is a patch release with bug fixes and improvements.

#### Upgrade Steps

1. **Update composer**:
   ```bash
   composer update nowo-tech/login-throttle-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **If using admin firewall**, verify your `config/packages/security.yaml` has `failure_path` configured:
   ```yaml
   admin:
       form_login:
           login_path: admin_login
           check_path: admin_login
           default_target_path: admin_home
           failure_path: admin_login  # Add this if missing
   ```

4. **If using translations**, ensure your `config/packages/framework.yaml` has translator enabled:
   ```yaml
   framework:
       translator:
           enabled: true
           fallbacks:
               - en
   ```

No other configuration changes required. This release focuses on bug fixes and translation improvements.

### Upgrading to 0.0.8

**Release Date**: 2025-01-15

#### What's New

- **Workflow Fixes**: Fixed critical YAML syntax errors that prevented GitHub Actions workflows from executing. Release workflows now work correctly.

#### Breaking Changes

None - This is a patch release with critical bug fixes.

#### Upgrade Steps

1. **Update composer**:
   ```bash
   composer update nowo-tech/login-throttle-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

No configuration changes required. This release only includes workflow fixes.

### Upgrading to 0.0.7

**Release Date**: 2025-01-15

#### What's New

- **Workflow Fixes**: Fixed YAML syntax errors in GitHub Actions workflows that were preventing proper execution.

- **Entity Improvements**: Added explicit column name mappings to the `LoginAttempt` entity for better database compatibility.

#### Breaking Changes

None - This is a patch release with bug fixes and improvements.

#### Upgrade Steps

1. **Update composer**:
   ```bash
   composer update nowo-tech/login-throttle-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Update database schema** (if needed):
   ```bash
   php bin/console doctrine:schema:update --force
   ```
   Or run migrations if you're using Doctrine Migrations.

No configuration changes required. This release only includes bug fixes and improvements.

### Upgrading to 0.0.6

**Release Date**: 2025-01-15

#### What's New

- **Enhanced Release Management**: GitHub Actions workflows now automatically ensure all releases include CHANGELOG notes. The `sync-releases.yml` workflow will automatically update existing releases that are missing changelog content.

- **Improved Release Workflows**: Both `release.yml` and `sync-releases.yml` workflows have been enhanced to:
  - Check if releases already exist before creating
  - Update existing releases with CHANGELOG if missing
  - Provide better reporting on what actions were taken

#### Breaking Changes

None - This is a patch release with workflow improvements only.

#### Upgrade Steps

1. **Update composer**:
   ```bash
   composer update nowo-tech/login-throttle-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

No configuration changes required. This release only improves GitHub Actions workflows for release management.

**Note**: If you run the `sync-releases.yml` workflow manually or it runs automatically, it will update any existing releases that are missing CHANGELOG notes.

### Upgrading to 0.0.5

**Release Date**: 2025-01-15

#### What's New

- **Enhanced Test Coverage**: Complete test suite now covers all classes including Entity, RateLimiter, and Factory classes, ensuring 100% code coverage.

- **Improved Release Workflows**: Better reliability and error handling in automated release management workflows.

#### Breaking Changes

None - This is a patch release with test improvements and workflow enhancements.

#### Upgrade Steps

1. **Update composer**:
   ```bash
   composer update nowo-tech/login-throttle-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

No configuration changes required. This release only improves test coverage and workflow reliability.

### Upgrading to 0.0.4

**Release Date**: 2025-01-15

#### What's New

- **Internationalization (i18n) Support**: The bundle now includes translation files for Spanish and English. Messages for login attempt information are automatically translated based on your application's locale.

- **Login Attempt Information Display**: When login fails, users now see helpful information including:
  - Current number of attempts
  - Remaining attempts before blocking
  - Whether the account is blocked
  - When they can try again (if blocked)

- **Smart Tracking Detection**: The system automatically detects whether throttling is tracked by IP address or by email/username, and displays appropriate messages.

- **Enhanced Repository Methods**: New methods for more granular control over attempt counting.

- **Automated Release Management**: New GitHub Actions workflow (`sync-releases.yml`) that automatically detects and creates releases for tags that don't have releases. This ensures all tags are properly documented with releases.

#### Breaking Changes

None - This is a minor release with new features. All existing functionality remains backward compatible.

#### Upgrade Steps

1. **Update composer**:
   ```bash
   composer update nowo-tech/login-throttle-bundle
   ```

2. **Install translation component (if not already installed)**:
   ```bash
   composer require symfony/translation
   ```
   
   > **Note**: The translation component is optional but recommended for i18n support. The bundle will work without it, but messages will not be translated.

3. **Configure translator in `config/packages/framework.yaml`** (if not already configured):
   ```yaml
   framework:
       translator:
           default_path: '%kernel.project_dir%/translations'
           fallbacks:
               - en
   ```

4. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

5. **Update your login templates (optional)**:
   
   If you want to display attempt information in your login templates, inject the `LoginThrottleInfoService` in your controller:
   
   ```php
   use Nowo\LoginThrottleBundle\Service\LoginThrottleInfoService;
   
   public function login(AuthenticationUtils $authenticationUtils, Request $request, LoginThrottleInfoService $throttleInfoService): Response
   {
       $error = $authenticationUtils->getLastAuthenticationError();
       $attemptInfo = null;
       
       if ($error) {
           $attemptInfo = $throttleInfoService->getAttemptInfo('main', $request);
       }
       
       return $this->render('security/login.html.twig', [
           'error' => $error,
           'attempt_info' => $attemptInfo,
       ]);
   }
   ```
   
   Then in your template, use the translations:
   
   ```twig
   {% if error and attempt_info %}
       {% if attempt_info.is_blocked %}
           ⚠️ {{ 'nowo_login_throttle.error.account_blocked'|trans({'%max_attempts%': attempt_info.max_attempts}, 'NowoLoginThrottleBundle') }}
       {% else %}
           📊 {% if attempt_info.tracking_type == 'username' %}
               {{ 'nowo_login_throttle.info.attempts_count_by_email'|trans({'%current%': attempt_info.current_attempts, '%max%': attempt_info.max_attempts}, 'NowoLoginThrottleBundle') }}
           {% else %}
               {{ 'nowo_login_throttle.info.attempts_count_by_ip'|trans({'%current%': attempt_info.current_attempts, '%max%': attempt_info.max_attempts}, 'NowoLoginThrottleBundle') }}
           {% endif %}
       {% endif %}
   {% endif %}
   ```

6. **Test your application**: Verify that login throttling works correctly and that attempt information is displayed when appropriate.

#### New Features Usage

**Using LoginThrottleInfoService in Controllers**:

```php
use Nowo\LoginThrottleBundle\Service\LoginThrottleInfoService;

class SecurityController extends AbstractController
{
    public function login(
        AuthenticationUtils $authenticationUtils,
        Request $request,
        LoginThrottleInfoService $throttleInfoService
    ): Response {
        $error = $authenticationUtils->getLastAuthenticationError();
        $attemptInfo = $error ? $throttleInfoService->getAttemptInfo('main', $request) : null;
        
        return $this->render('security/login.html.twig', [
            'error' => $error,
            'attempt_info' => $attemptInfo,
        ]);
    }
}
```

**Available Translation Keys**:

- `nowo_login_throttle.error.account_blocked` - Account blocked message
- `nowo_login_throttle.error.retry_after` - Retry after time message
- `nowo_login_throttle.info.attempts_count_by_ip` - Attempts count by IP
- `nowo_login_throttle.info.attempts_count_by_email` - Attempts count by email
- `nowo_login_throttle.info.remaining_attempts` - Remaining attempts message
- `nowo_login_throttle.info.last_attempt_warning` - Last attempt warning

**Adding Custom Translations**:

You can override translations by creating your own translation files in `translations/` directory with the same keys.

### Upgrading to 0.0.3

**Release Date**: 2025-12-30

#### What's New

- **Demo Project Improvements**:
  - Navigation links between different firewall login pages
  - Automatic fixtures loading on project startup
  - Improved database setup with `doctrine:schema:update`
  - Better error handling and informative messages

#### Breaking Changes

None - This is a patch release with demo improvements only.

#### Upgrade Steps

1. **Update composer**:
   ```bash
   composer update nowo-tech/login-throttle-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

No configuration changes required. This release only improves the demo project.

### Upgrading to 0.0.2

**Release Date**: 2025-12-30

#### What's New

- **Demo Project Improvements**:
  - Added `bin/console` file for Symfony demo project
  - Updated `docker-compose.yml` to properly load `.env` file
  - Updated `composer.json` to use Symfony ^7.4 (fixes security advisories)
  - Fixed `doctrine.yaml` configuration (removed invalid options)
  - Improved `Makefile` to handle `bin/console` existence checks

#### Breaking Changes

None - This is a patch release with demo improvements only.

### Upgrading to 0.0.1 (Initial Release)

**Release Date**: 2025-12-30

#### What's New

- Initial release of Login Throttle Bundle
- Native Symfony `login_throttling` integration
- Pre-configured settings with sensible defaults
- Automatic configuration file generation
- Command to automatically configure `security.yaml`
- Support for custom rate limiters
- Configuration options compatible with `anyx/login-gate-bundle`
- **Multiple Firewalls Support**: Configure independent throttling settings for each firewall
- **Database Storage Support**: Store login attempts in database instead of cache for auditing

#### Breaking Changes

N/A - This is the initial release.

#### Configuration

Basic configuration example:

```yaml
nowo_login_throttle:
    enabled: true
    max_count_attempts: 3
    timeout: 600
    watch_period: 3600
    firewall: 'main'
    rate_limiter: null
    cache_pool: 'cache.rate_limiter'
    lock_factory: null
```

#### Upgrade Steps

1. **Install the bundle**:
   ```bash
   composer require nowo-tech/login-throttle-bundle
   ```

2. **Register the bundle** in `config/bundles.php`:
   ```php
   return [
       // ...
       Nowo\LoginThrottleBundle\NowoLoginThrottleBundle::class => ['all' => true],
   ];
   ```

3. **Configure the bundle** (configuration file is automatically generated):
   ```yaml
   # config/packages/nowo_login_throttle.yaml
   nowo_login_throttle:
       enabled: true
       max_count_attempts: 3
       timeout: 600
       firewall: 'main'
   ```

4. **Configure security.yaml**:
   ```bash
   php bin/console nowo:login-throttle:configure-security
   ```

5. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

6. **Verify installation**:
   ```bash
   php bin/console debug:config nowo_login_throttle
   ```

#### Migration from anyx/login-gate-bundle

If you're migrating from `anyx/login-gate-bundle`:

1. **Remove the old bundle**:
   ```bash
   composer remove anyx/login-gate-bundle
   ```

2. **Install the new bundle**:
   ```bash
   composer require nowo-tech/login-throttle-bundle
   ```

3. **Update configuration**:
   - Rename `config/packages/login_gate.yaml` to `config/packages/nowo_login_throttle.yaml`
   - Update the configuration alias from `login_gate` to `nowo_login_throttle`
   - Map the old options to new options:
     ```yaml
     # Old (anyx/login-gate-bundle)
     login_gate:
         storages: ['orm']
         options:
             max_count_attempts: 3
             timeout: 600
             watch_period: 3600
     
     # New (nowo-tech/login-throttle-bundle)
     nowo_login_throttle:
         enabled: true
         max_count_attempts: 3
         timeout: 600
         watch_period: 3600
         firewall: 'main'
     ```

4. **Remove old code**:
   - Remove any `BruteForceChecker` usage from your controllers
   - Remove event listeners for `security.brute_force_attempt` if you had any
   - Remove any custom username resolvers (Symfony handles this automatically)

5. **Configure security.yaml**:
   ```bash
   php bin/console nowo:login-throttle:configure-security
   ```

6. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

7. **Test the application**: Verify that login throttling works correctly

## Troubleshooting Upgrades

### Common Issues

#### Issue: "Unrecognized option" error after upgrade

**Solution**: Clear Symfony cache and update composer dependencies:
```bash
php bin/console cache:clear
composer update nowo-tech/login-throttle-bundle
```

#### Issue: Configuration validation errors

**Solution**: Check your configuration against the latest documentation:
```bash
php bin/console debug:config nowo_login_throttle
```

#### Issue: Services not found after upgrade

**Solution**: Clear cache and rebuild container:
```bash
php bin/console cache:clear
php bin/console cache:warmup
```

#### Issue: Login throttling not working after migration

**Solution**: 
1. Verify `security.yaml` has `login_throttling` configured:
   ```bash
   php bin/console debug:config security
   ```
2. Run the configure command:
   ```bash
   php bin/console nowo:login-throttle:configure-security
   ```
3. Clear cache:
   ```bash
   php bin/console cache:clear
   ```

#### Issue: Fatal error "Class Symfony\Component\HttpFoundation\RateLimiter\RateLimit not found" when using database storage

**Affected Versions**: v0.0.1 (initial release, before bug fix)

**Solution**: 
This bug was fixed in v0.0.1 (updated release). Update to the latest version:
```bash
composer update nowo-tech/login-throttle-bundle
```

**What was fixed**: The `DatabaseRateLimiter` class was using an incorrect namespace for `RateLimit`. The correct namespace is `Symfony\Component\RateLimiter\RateLimit` (not `Symfony\Component\HttpFoundation\RateLimiter\RateLimit`).

**Note**: This only affects users who have configured `storage: 'database'`. Users with `storage: 'cache'` (default) are not affected.

### Getting Help

If you encounter issues during upgrade:

1. Check the [CHANGELOG.md](CHANGELOG.md) for known issues
2. Review the [CONFIGURATION.md](CONFIGURATION.md) for configuration examples
3. Open an issue on [GitHub](https://github.com/nowo-tech/LoginThrottleBundle/issues)

## Version Compatibility

| Bundle Version | Symfony Version | PHP Version | Features |
|---------------|-----------------|-------------|----------|
| 3.1.0         | 7.0, 8.0, 8.1   | 8.2, 8.3, 8.4, 8.5 | FrankenPHP demo; `LoginAttemptRepositoryInterface`; classes `final`; PHPStan 2 |
| 3.0.0         | 7.0, 8.0, 8.1   | 8.2, 8.3, 8.4, 8.5 | Translation domain `NowoLoginThrottleBundle` (REQ-I18N-003); DI alias unchanged |
| 2.2.0         | 7.0, 8.0, 8.1   | 8.2, 8.3, 8.4, 8.5 | Single Symfony 8 demo; REQ-GIT-001 / GITHUB_CI; Code of Conduct; no integrator API changes |
| 2.1.0         | 7.0, 8.0, 8.1   | 8.2, 8.3, 8.4, 8.5 | Spec Kit baseline; demo Docker intl fix; no integrator changes |
| 2.0.0         | 7.0, 8.0, 8.1   | 8.2, 8.3, 8.4, 8.5 | Raised minimum PHP/Symfony; removed Symfony 6 demo; 100% CI coverage; no config changes |
| 1.0.0         | 6.0, 7.0, 8.0, 8.1 | 8.1, 8.2, 8.3, 8.4, 8.5 | Stable API; Flex recipe 1.0; PHPStan/Rector; expanded demos; documentation clarifications |
| 0.0.15        | 6.0, 7.0, 8.0   | 8.1, 8.2, 8.3, 8.4, 8.5 | Human-readable DB limiter service names, countdown timer docs, demo countdown UI |
| 0.0.8         | 6.0, 7.0, 8.0   | 8.1, 8.2, 8.3, 8.4, 8.5 | Single & Multiple firewalls, Cache & Database storage, i18n support, Attempt info display, 100% test coverage, Enhanced release workflows, Fixed workflow execution |
| 0.0.7         | 6.0, 7.0, 8.0   | 8.1, 8.2, 8.3, 8.4, 8.5 | Single & Multiple firewalls, Cache & Database storage, i18n support, Attempt info display, 100% test coverage, Enhanced release workflows, Fixed workflow syntax |
| 0.0.6         | 6.0, 7.0, 8.0   | 8.1, 8.2, 8.3, 8.4, 8.5 | Single & Multiple firewalls, Cache & Database storage, i18n support, Attempt info display, 100% test coverage, Enhanced release workflows |
| 0.0.5         | 6.0, 7.0, 8.0   | 8.1, 8.2, 8.3, 8.4, 8.5 | Single & Multiple firewalls, Cache & Database storage, i18n support, Attempt info display, 100% test coverage |
| 0.0.4         | 6.0, 7.0, 8.0   | 8.1, 8.2, 8.3, 8.4, 8.5 | Single & Multiple firewalls, Cache & Database storage, i18n support, Attempt info display |
| 0.0.3         | 6.0, 7.0, 8.0   | 8.1, 8.2, 8.3, 8.4, 8.5 | Single & Multiple firewalls, Cache & Database storage, Improved demo |
| 0.0.2         | 6.0, 7.0, 8.0   | 8.1, 8.2, 8.3, 8.4, 8.5 | Single & Multiple firewalls, Cache & Database storage |
| 0.0.1         | 6.0, 7.0, 8.0   | 8.1, 8.2, 8.3, 8.4, 8.5 | Single & Multiple firewalls, Cache & Database storage |

## Additional Resources

- [CHANGELOG.md](CHANGELOG.md) - Complete version history
- [CONFIGURATION.md](CONFIGURATION.md) - Detailed configuration guide
- [SERVICES.md](SERVICES.md) - Service configuration examples for different deployment scenarios
- [CONTRIBUTING.md](CONTRIBUTING.md) - Contribution guidelines

## Notes

- Always test upgrades in a development environment first
- Keep backups of your configuration files
- Review breaking changes in the changelog before upgrading
- The bundle maintains backward compatibility within major versions (1.x.x)
- Symfony's native `login_throttling` requires Symfony 5.2 or higher

