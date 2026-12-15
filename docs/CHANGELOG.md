# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Table of contents

- [[Unreleased]](#unreleased)
- [[3.17.1] - 2026-12-13](#3171---2026-12-13)
- [[3.17.0] - 2026-11-23](#3170---2026-11-23)
- [[3.16.3] - 2026-11-21](#3163---2026-11-21)
- [[3.16.2] - 2026-11-21](#3162---2026-11-21)
- [[3.16.1] - 2026-11-19](#3161---2026-11-19)
- [[3.16.0] - 2026-11-18](#3160---2026-11-18)
- [[3.15.0] - 2026-11-15](#3150---2026-11-15)
- [[3.14.0] - 2026-11-14](#3140---2026-11-14)
- [[3.13.1] - 2026-11-14](#3131---2026-11-14)
- [[3.13.0] - 2026-11-14](#3130---2026-11-14)
- [[3.12.0] - 2026-11-13](#3120---2026-11-13)
- [[3.11.0] - 2026-11-13](#3110---2026-11-13)
- [[3.10.1] - 2026-11-10](#3101---2026-11-10)
- [[3.10.0] - 2026-11-10](#3100---2026-11-10)
- [[3.9.0] - 2026-11-10](#390---2026-11-10)
- [[3.8.0] - 2026-10-28](#380---2026-10-28)
- [[3.7.1] - 2026-10-27](#371---2026-10-27)
- [[3.7.0] - 2026-10-23](#370---2026-10-23)
- [[3.6.0] - 2026-10-21](#360---2026-10-21)
- [[3.5.1] - 2026-10-15](#351---2026-10-15)
- [[3.5.0] - 2026-10-13](#350---2026-10-13)
- [[3.4.0] - 2026-10-13](#340---2026-10-13)
- [[3.3.1] - 2026-10-09](#331---2026-10-09)
- [[3.3.0] - 2026-09-28](#330---2026-09-28)
- [[3.2.2] - 2026-09-27](#322---2026-09-27)
- [[3.2.1] - 2026-09-24](#321---2026-09-24)
- [[3.2.0] - 2026-08-29](#320---2026-08-29)
- [[3.1.4] - 2026-08-24](#314---2026-08-24)
- [[3.1.3] - 2026-08-19](#313---2026-08-19)
- [[3.1.2] - 2026-08-18](#312---2026-08-18)
- [[3.1.1] - 2026-08-04](#311---2026-08-04)
- [[3.1.0] - 2026-07-29](#310---2026-07-29)
- [[3.0.0] - 2026-07-22](#300---2026-07-22)
- [[2.2.0] - 2026-07-16](#220---2026-07-16)
- [[2.1.0] - 2026-07-09](#210---2026-07-09)
- [[2.0.0] - 2026-07-02](#200---2026-07-02)
- [[1.0.0] - 2025-07-02](#100---2025-07-02)
- [[0.0.15] - 2025-01-15](#0015---2025-01-15)
- [[0.0.14] - 2025-01-15](#0014---2025-01-15)
- [[0.0.13] - 2025-01-15](#0013---2025-01-15)
- [[0.0.12] - 2025-01-15](#0012---2025-01-15)
- [[0.0.11] - 2025-01-15](#0011---2025-01-15)
- [[0.0.10] - 2025-01-15](#0010---2025-01-15)
- [[0.0.9] - 2025-01-15](#009---2025-01-15)
- [[0.0.8] - 2025-01-15](#008---2025-01-15)
- [[0.0.7] - 2025-01-15](#007---2025-01-15)
- [[0.0.6] - 2025-01-15](#006---2025-01-15)
- [[0.0.5] - 2025-01-15](#005---2025-01-15)
- [[0.0.4] - 2025-01-15](#004---2025-01-15)
- [[0.0.3] - 2025-12-30](#003---2025-12-30)
- [[0.0.2] - 2025-12-30](#002---2025-12-30)
- [[0.0.1] - 2025-12-30](#001---2025-12-30)

## [Unreleased]

### Documentation

- **Runtime settings (REQ-RUNTIME-004).** `docs/CONFIGURATION.md` documents that no option is DB-capable: every option is a security control, compile-time wiring or bootstrap. Documentation only; no code, no behaviour change.

## [3.17.1] - 2026-12-13

### Changed

- Dependency updates (2026-12) and the code/test fixes the new tool versions require; no runtime change.
- PHP 8.6: `composer.json` allows PHP below 8.7 (was below 8.6). CI adds a forward-compatibility workflow with a
  PHP 8.6 cell and a Symfony 8.2 cell (stable Symfony 8.2.0).
- Demo: Symfony 8.2.

## [3.17.0] - 2026-11-23

### Added

- REQ-SEC-006: the bundle now declares its own identity / access-key columns, so the knowledge that `username` and
  `ip_address` of the attempts table are throttle *keys* lives here instead of in each host.
  `Nowo\LoginThrottleBundle\Doctrine\LoginThrottleExactKeyColumns` implements
  `Nowo\MigrationsKitContracts\Collation\ExactKeyColumnsInterface` (new runtime dependency
  `nowo-tech/migrations-kit-contracts` ^1.0, interfaces and value objects only), and MigrationsKit's
  `nowo:migrations:check-key-collations` discovers it by autoconfiguration: a host registers **nothing**, and a host
  that excused those two columns by hand in `nowo_migrations_kit.collation_check.ignore_columns` can now delete those
  entries (see UPGRADING). The table name is resolved from `nowo_login_throttle.doctrine.table_prefix`, never a
  literal, and the columns are declared *inactive* (reported as skipped, never as a failure) when the `LoginAttempt`
  entity is not mapped, so a `storage: cache` host is not told about a table it does not have. The declaration is
  built on every call and memoises nothing (REQ-RUNTIME-002).
- Tests: the bundle's own REQ-SEC-006 gate over its own declaration, on MySQL 8.4 and MariaDB 11.4 in CI
  (`tests/Doctrine/ExactKeyColumnsMySqlTest.php`, `ExactKeyColumnsMariaDbTest.php`, extending MigrationsKit's
  `ExactKeyColumnsTestCase`). The schema is created by the schema tool with the bundle's own prefix and collation
  listeners under a non-empty table prefix, so a key column left on the server default fails this bundle's pipeline,
  and the declaration is proved to follow the configured table name.

## [3.16.3] - 2026-11-21

### Tests

- Tests only: the collation listener test builds its MySQL / MariaDB platforms without a server on DBAL 3 too. DBAL 3's schema tool reads the current database from the server (`SELECT DATABASE()`), which connected and failed with `SQLSTATE[HY000] [2002]` in the DBAL 3 load-readiness jobs; the test connections now answer it themselves (`NoServerConnection`). No source change.

## [3.16.2] - 2026-11-21

Not tagged: its release CI failed on a test-only issue. Its changes ship in 3.16.3.

### Changed

- Requires `nowo-tech/transaction-doctrine` ^1.8.1 (fixes GHSA-9wh3-m3m5-jffx and GHSA-65w2-9r4h-848g).
- Demo: runs in UiKit's demo platform shell (`@NowoUiKit/demo_platform/layout.html.twig`, UiKit ^2.60): the demo declares itself in `templates/base.html.twig` (one aside item per firewall, sign-in and user menu from the shell), the pages use the page header and section cards, the flashes are plain text in the shell's flash region (a failed sign-in is its error flash, the attempts and the countdown are a "Throttle status" card), the demo's own masthead is gone, and a Playwright e2e (`make test-e2e`: demo-platform rules, axe, firewall flows) is added.

### Fixed

- Schema: the collation of the key columns (`username`, `ip_address`) is now applied on `postGenerateSchema`, once the schema tool has added every foreign key, instead of replacing the `login_attempts` table on `postGenerateSchemaTable` (audit XI). On DBAL 4.5+ `ExactCollationListener` replaced the table with `setClassTable()`, and ORM 3.7–3.8's schema tool then added the foreign keys that start on that table to the replaced object, so on MySQL / MariaDB they were lost from the generated schema, with their indexes (the table has no foreign key today, so nothing was lost yet; a host association onto it would have been). On DBAL 4.5+ the tables are now rebuilt with their table editor and swapped into a new schema (`GenerateSchemaEventArgs::setSchema()`), which keeps every foreign key and index; on older DBAL (and ORM versions without `setSchema()`) the column options are set in place. Managers that do not map the bundle entities are skipped, the exact collations are unchanged, and `ExactCollationListener::postGenerateSchemaTable()` stays as a deprecated no-op (the constructor's registry argument is unused but kept).

[3.16.2]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.16.2

[3.17.1]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.17.1
[3.17.0]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.17.0
[3.16.3]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.16.3

## [3.16.1] - 2026-11-19

### Changed

- CI: new `deps-floor` job (as in BreadcrumbKit). It checks that the demo lock installs every nowo-tech requirement of the bundle (`.scripts/check-demo-lock.py`), then downgrades nowo-tech/transaction-* to the lowest versions composer.json allows (`composer update 'nowo-tech/transaction-*' --prefer-lowest`) and runs PHPStan and the tests there, so a call to a newer API than the constraint allows fails the pull request.

### Fixed

- composer.json now requires nowo-tech/transaction-doctrine ^1.6, which 3.16.0 already needed: with 1.5, an answer built by transaction-doctrine's responder (`map_transient_failures`, or a host that leaves the answer to it) has no `X-Conflict-Code` header, although 3.16.0 documents `CONFLICT_001` on every conflict answer (no class not found; found by the new `deps-floor` job).
- Demo: `demo/symfony8/composer.lock` now installs nowo-tech/transaction-doctrine 1.6.0. The locks of 3.15.0 and 3.16.0 did not install nowo-tech/transaction-doctrine or nowo-tech/transaction-contract, which the bundle already required (^1.5): the demo installs from its lock, so it failed with class not found (`ConflictResponsePolicy`). The bundle's composer.json constraint was already right; hosts are not affected.

[3.16.1]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.16.1

## [3.16.0] - 2026-11-18

### Added

- Conflict answer (REQ-RUNTIME-003 rule 6): a lock conflict of the attempt store (the lock of the IP address not granted within `attempt_lock_timeout`, a deadlock, a lock wait timeout, a serialization failure) on a login of a guarded firewall is answered **409 + `Retry-After: 1` + `CONFLICT_001`** by the bundle instead of a 500. It fails closed (never a success or a redirect; the attempt counts as a refusal, never as an allow) and is identical whatever the account (existing, unknown, locked, no username): the answer is built from a fresh failure, so nothing of the request, the username, the IP address or the storage error reaches the body.
- `nowo_login_throttle.conflict_response.mode` (`bundle` default, or `host` to leave the exception to the application) and `conflict_response.status` (`409` or `503`; null follows `nowo_transaction_doctrine.conflict_response.status` when NowoTransactionDoctrineBundle is registered, else 409). JSON, XHR and `/api/` requests get `{"error", "code", "message"}`, other requests the platform's "try again" page.
- `Nowo\LoginThrottleBundle\Transaction\LoginThrottleStorageFailure` (a `TransientStorageFailure`, so existing catch blocks keep working) and `EventSubscriber\StorageFailureSubscriber`.
- `docs/CONCURRENCY.md`: write paths, conflict codes, host options, residual risks.
- CI: Load readiness also runs on MariaDB 11.4 (DBAL 4 and 3).

### Fixed

- The login is ended and the commit mark removed by a listener above every renderer (priority 128, both `conflict_response` modes): a right password plus a reset conflict no longer leaves the user logged in with `mode: host`, a host `kernel.exception` listener, or transaction-doctrine's `map_transient_failures` responder, and that responder answers `CONFLICT_001` whatever the host committed (audit TJ-2).
- A conflict in the reset after a right password no longer leaves the login completed: the token is cleared and the session invalidated before the 409.
- Every conflict answer carries `X-Conflict-Code: CONFLICT_001` (HTML and JSON, 409 and 503), and the answer never depends on a commit mark of the request (transaction-doctrine 1.6), so it cannot become an account-existence oracle.
- Only failures raised while authenticating are answered by the bundle; the plain reads that refuse an attempt are classified like the locked unit.

### Changed

- `nowo-tech/transaction-doctrine` requires `^1.5` (conflict codes).
- Every transient failure of the attempt store now leaves `AttemptLockRunner` (and so the limiter and the repository) as `LoginThrottleStorageFailure`, with the original failure as `previous`; a deadlock or lock wait timeout inside a transaction the host left open is converted too (it was a raw DBAL exception).

### Documentation

- `docs/HIGH-LOAD.md` links to `docs/CONCURRENCY.md` and describes the 3.16 answer.
- Spec Kit baseline brought up to date for 3.9–3.15 (REQ-SPECKIT-001/003): `code-inventory.md` maps 54/54 files, and `spec.md` gains FR-ORM-005…008, FR-LIMIT-003/004 and FR-SVC-002.
- README: the test count and coverage figures in "Tests and coverage" now match CI.

[3.16.0]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.16.0

## [3.15.0] - 2026-11-15

Load readiness (Beacon spec 239): with `storage: database`, concurrent logins are decided one after the other per IP
address, so the lockout starts at exactly the configured attempt and no race lets an attempt through past it. See
[HIGH-LOAD](HIGH-LOAD.md) and [UPGRADING](UPGRADING.md#to-3150).

### Added

- **`LoginAttemptLockInterface`** (`withAttemptLock(string $ipAddress, callable $unit)`), implemented by
  `LoginAttemptRepository`: each decision of `DatabaseRateLimiter::consume()` (read the counts, record, read them again)
  and each `reset()` runs as one unit under a lock of the IP address (MySQL / MariaDB `GET_LOCK()`, PostgreSQL advisory
  transaction lock, SQLite write lock), in one transaction of the bundle's runner (`Transaction\AttemptLockRunner`, on
  nowo-tech/transaction-doctrine's DBAL runner). Events follow the unit. A host store may implement the interface too.
- Option **`attempt_lock_timeout`** (seconds, default 3): how long an attempt waits for the lock of its IP address
  before the login fails closed.
- **`docs/HIGH-LOAD.md`**: units, locks, the races measured on 3.14.0, transactions of the host, failing closed.
- CI job **Load readiness**: concurrent PHP processes on MySQL 8.4 and PostgreSQL 16, DBAL 4 and DBAL 3
  (`tests/Database`, `--fail-on-skipped`). PhpStanFrankenPhp 1.4 with its load-readiness flags.

### Fixed

- **Under-count inside a transaction of the host.** An attempt recorded inside a transaction the application left open
  was invisible to the next attempt of the same IP address until the commit, so both were let through (one attempt
  past the threshold per open transaction). The next attempt now waits for that commit (PostgreSQL always; MySQL /
  MariaDB when it runs inside a transaction too).
- **Under-count on MySQL / MariaDB `REPEATABLE READ`.** Inside a transaction of the host that had already read, the
  counts came from its snapshot and missed every attempt committed since, so the attempt was let through past the
  threshold. The counts are now locking reads there.
- **A successful login in the middle of a failed attempt's decision** deleted the failure's own row, which then read a
  count of 0 and was let through. Resets now wait for the decisions of their IP address.
- **Parallel attempts around the threshold** could all be refused (attempts below the threshold included) and more rows
  than attempts up to the lockout were recorded; exactly `max - 1` attempts now reach the password check, for the
  username bucket, the per-IP cap and the bound without a username.
- **Under-count on MySQL / MariaDB between an attempt outside any transaction and one a host transaction recorded but
  had not committed yet** (both let through). The bundle's own MySQL unit is now READ COMMITTED with locking reads: it
  waits for that commit, then counts the attempt, without gap locks on other IP addresses (audit QU-M2).
- **`nowo:login-throttle:cleanup`** never deletes rows a database limiter still counts: the age threshold is at least the
  longest database `timeout` (a shorter `--watch-period` / `watch_period` cleared lockouts in progress).

### Known issues

- Inside a transaction of the host the attempt is part of that transaction: a rollback (or no commit) discards it;
  PostgreSQL REPEATABLE READ / SERIALIZABLE transactions read their snapshot (a fail-closed guard is planned for
  3.15.x); on MySQL / MariaDB at REPEATABLE READ the locking reads take gap locks that can make attempts of other IP
  addresses wait for the host's commit. An opt-in isolated connection is planned for 3.16. See HIGH-LOAD.

### Changed

- An attempt that a limit already refuses is refused **without** taking the lock of its IP address (no unit, nothing
  recorded, same answer and event), so a flood from a locked-out IP address never queues on the lock holding a worker
  and a connection per request (audit QU-M1).
- With DoctrineBundle `replicas:` the bundle pins its connection to the primary before each unit, and a `RELEASE_LOCK`
  that reports a lock this session did not hold is a failed release: the connection is closed outside a transaction
  of the host (audit QU-L1).

- A transient storage failure while deciding an attempt (deadlock, lock wait timeout, the IP address lock not granted
  within 10 s) is thrown as `Nowo\TransactionContract\TransientStorageFailure` (the DBAL exception is its `previous`).
  It still fails closed: the request ends before the password check, as any storage failure did.
- Requires `nowo-tech/transaction-contract` ^1.0 and `nowo-tech/transaction-doctrine` ^1.1, and declares
  `doctrine/dbal` ^3.8.2 || ^4.0 (already required through doctrine/orm).

[3.15.0]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.15.0

## [3.14.0] - 2026-11-14

Target 3.14.0 (minor: new public API, no change for existing hosts).

### Added

- `Repository\LoginAttemptStoreInterface` (REQ-ARCH-001 rules 1 and 3): the whole login attempt store without any
  Doctrine type. It extends the entity-free twins (`LoginAttemptRecorderInterface`,
  `LoginAttemptViewRepositoryInterface`, `LoginAttemptWithoutUsernameReaderInterface`) and adds the counts, checks and
  deletions. `LoginAttemptRepository` implements it. Alias (or decorate) it and the database limiter, the status
  provider, the info service and the cleanup command use your store, as does `DatabaseRateLimiterFactory` while the
  entity is mapped (with `register_mapping: false` the factory is not registered). When both this interface and
  `LoginAttemptRepositoryInterface` are provided by the host, this one wins. Decorators of either port apply, as in
  3.13.1, and a port aliased to a service that does not exist fails the build.
- `clearAttempts()` contract made binding for host stores: delete only the newest matching row and keep the older ones
  counting for the IP with a NULL username (the 3.11.0 rule the per-IP cap relies on).
- `Testing\LoginAttemptStoreContractTestCase`: an abstract PHPUnit test case hosts extend to check their store against
  that contract (PHPUnit is needed only in the host's dev dependencies).
- `doctrine.register_mapping: false` with `storage: database` is accepted when the host aliases
  `LoginAttemptStoreInterface` (or the deprecated `LoginAttemptRepositoryInterface`) to its own store: no
  `login_attempts` table in the host schema. Without such a store the build still fails with the same message, now
  raised by the `AttemptStorePass` compiler pass instead of the extension.
- `Event\LoginThrottledEvent` (REQ-ARCH-001 rule 4): dispatched by the database limiter for every refused attempt,
  with scalars only (IP, normalised username, scope `username` / `ip` / `without_username`, limit, retry time,
  `lockoutStarted`, firewall name). When `lockoutStarted` is true the event follows the write of that attempt; refusals
  while the bucket is locked write nothing. The username is client-typed personal data: see "Using the events safely"
  in USAGE.
- `Event\LoginAttemptsClearedEvent`: dispatched after a successful login cleared the IP + username bucket (never for a
  login without a usable username).
- Optional last constructor argument `?Psr\EventDispatcher\EventDispatcherInterface $eventDispatcher` on
  `DatabaseRateLimiter` and `DatabaseRateLimiterFactory`; the bundle wires `event_dispatcher`.
- `psr/event-dispatcher` in `require` (already installed through Symfony).

### Deprecated

- `Repository\LoginAttemptRepositoryInterface`: implement `LoginAttemptStoreInterface` instead. Existing stores keep
  working unchanged; removed in 4.0.

### Changed

- `DatabaseRateLimiter`, `DatabaseRateLimiterFactory`, `ThrottleRules`, `LoginThrottleStatusProvider`,
  `LoginThrottleInfoService::setRepository()` and `CleanupLoginAttemptsCommand` accept
  `LoginAttemptStoreInterface|LoginAttemptRepositoryInterface` (widened parameter types; callers are unaffected).

[3.14.0]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.14.0

## [3.13.1] - 2026-11-14

Target 3.13.1.

### Fixed

- `ThrottleRules::status()` (and so `LoginThrottleStatusProvider` and `LoginThrottleInfoService`)
  applies the bound for attempts without a usable username only when `max_count_attempts_without_username` is set
  below the per-IP cap, as the limiter does. A host store whose `countAttempts($ip, null)` returned more than
  `countAttemptsByIp($ip)` could make the IP-only status report "blocked" while the limiter still accepted. The
  bundle's own stores always gave the same answer, so nothing changes for them.
- With `max_count_attempts_without_username` set, a host store without `LoginAttemptWithoutUsernameReaderInterface`
  that stores `''` instead of null for "no username" now has those attempts counted. Before, the bound counted none of
  them and so never refused (the per-IP cap still applied). The bundle's own stores never write `''`.

[3.13.1]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.13.1

## [3.13.0] - 2026-11-14

Target 3.13.0.

### Added

- `max_count_attempts_without_username` (`int|null`, default `null`; root and per firewall, `storage: database`): a
  separate bound for login attempts without a usable username (missing, blank or unusable username in every field the
  bundle recognises). It counts only the IP's attempts without a username within `timeout`, so a shared
  IP (office NAT, CGNAT) can keep a generous `max_count_attempts_per_ip` for named logins while username-less requests
  get a tight bound. The per-IP cap still applies on top. `null` keeps the previous behaviour (the bound is the per-IP
  cap), so defaults do not change. A value above the effective per-IP cap is a configuration error. Ignored with
  `storage: cache` (Symfony's limiter has no username-less bucket). Named attempts, the `username_from_passport`
  identifier path and `reset()` (still a no-op without a username, KF-L-M1) are unchanged. It tightens honest
  username-less traffic, not every client: one that sends `_username`, `username` or `email` is keyed on the passport
  identifier and falls back to the 3.12.0 limits, so the per-IP cap remains the only hard bound per address. The IP-only
  status (login page before a username is typed) reports this bound and can say "blocked" while named logins are
  accepted; do not disable the login form on it alone.
- `LoginAttemptWithoutUsernameReaderInterface` (`countAttemptsWithoutUsername()`, `findOldestAttemptWithoutUsernameAt()`),
  implemented by `LoginAttemptRepository`. Optional for host stores: without it the bundle filters the store's
  attempt views (or `getAttempts()`) itself.
- `DatabaseRateLimiter`, `DatabaseRateLimiterFactory` and `ThrottleRules` take an optional trailing
  `?int $maxAttemptsWithoutUsername` argument; `ThrottleRules` gains `maxAttemptsWithoutUsername()`,
  `boundsAttemptsWithoutUsername()`, `countBucket()` and `retryAfterWithoutUsername()`. Shared multi-firewall limiter
  service IDs get a `_nu{n}` suffix when the option is set.

### Changed

- Tooling: `rector.php` now skips three Rector rules, each limited to the named files and with the reason written beside
  it, so `composer rector-dry` (and with it `make release-check`) passes on `main` again.
  `LocallyCalledStaticMethodToNonStaticRector` is skipped in `src/Repository/LoginAttemptRepository.php` (`isExact()`) and
  `tests/Doctrine/ExactCollationListenerTest.php` (`collationOf()`, `charsetOf()`): they are pure functions and
  intentionally `static`. `RemoveNullArgOnNullDefaultParamRector` is skipped in `tests/Repository/LoginAttemptRepositoryTest.php`
  (the explicit `null` documents the IP-only bucket). `DirnameDirConcatStringToDirectStringPathRector` is skipped in
  `tests/Doctrine/ExactCollationListenerTest.php` (keeps one path style in the fixture-path array). Do not apply those hunks;
  no production or test code changed.

### Documentation

- `max_count_attempts_per_ip` (UPGRADING "To 3.11.0", CONFIGURATION): the 3.11.0 note no longer suggests pinning it to
  `max_count_attempts`. The cap counts every failed attempt from the IP, named or not, so that pin lets failures on one
  account lock out other accounts behind the same IP (NAT, offices). Keep a multiple (default 5×).
- UPGRADING "To 3.11.0" and CONFIGURATION: the username-less bound now points to `max_count_attempts_without_username`
  instead of saying there is no separate setting.

[3.13.0]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.13.0

## [3.12.0] - 2026-11-13

### Added

- `LoginAttemptRecorderInterface` (REQ-ARCH-001 rule 1): the entity-free twin of
  `LoginAttemptRepositoryInterface::recordAttempt()`. `recordAttemptView(string $ipAddress, ?string $username)`
  returns the readonly `LoginAttemptView` of the recorded row instead of the Doctrine `LoginAttempt` entity.
  `LoginAttemptRepository` implements it, and the database limiter records through it whenever the configured store
  implements it, so with a store that offers both twins no Doctrine type crosses the port in either direction.

### Deprecated

- `LoginAttemptRepositoryInterface::recordAttempt()` (use `LoginAttemptRecorderInterface::recordAttemptView()`) and
  `LoginAttemptRepositoryInterface::getAttempts()` (use `LoginAttemptViewRepositoryInterface::getAttemptViews()`).
  Documentation only: no runtime deprecation is triggered, both methods keep their signatures and stay part of
  `LoginAttemptRepositoryInterface` until 4.0, so every existing store remains valid.

[3.12.0]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.12.0

## [3.11.0] - 2026-11-13

Identifiers are matched byte for byte, so a look-alike account (`alicé@` for `alice@`) can no longer clear or inflate
another account's login attempts (REQ-SEC-006), and the bucket a request is throttled on is the identifier Symfony
authenticates.

> **Throttling budget change — read before upgrading.** A request **without a usable username** (`json_login` without
> `username_from_passport`, or an identifier the bundle refuses) is now bounded by `max_count_attempts_per_ip`
> instead of `max_count_attempts`. They are the same rows, so the smaller limit silently won and the cap was dead
> configuration for that case — but the bound is **higher**: with the defaults one address goes from 2 to 14 accepted
> attempts per 10-minute window (about 12 an hour before, 84 now). Named buckets are unchanged (`form_login`: 2 per
> username per window). Set `max_count_attempts_per_ip: 3` to keep the 3.10.1 bound, or
> `username_from_passport: true` to give each identifier its own bucket. See
> [UPGRADING](https://github.com/nowo-tech/LoginThrottleBundle/blob/main/docs/UPGRADING.md).

### Security

- **A successful login no longer clears a look-alike account's failed attempts (REQ-SEC-006).** On a successful
  login, `DatabaseRateLimiter::reset()` ran `DELETE … WHERE ip_address = :ip AND username = :username`. On the default
  MySQL / MariaDB collations `alicé@`, `Alice@` and (PAD SPACE) `alice@ ` equal `alice@`, so an attacker who owns a
  look-alike account could brute-force `alice@`, log in successfully as the look-alike from the same IP, and wipe
  Alice's attempts, which also emptied the per-IP counter. Affects 3.2.0 to 3.10.1 with `storage: database` on MySQL /
  MariaDB. `clearAttempts()` now selects the rows, keeps the byte-identical ones (`===`) and clears them by primary
  key. Lower-casing still happens before, so `Bob` and `bob` are one account (a successful `Bob` login clears `bob`).
- **The bucket is the identifier Symfony authenticates.** With `login_throttling`, the limiter keys `consume()` and
  `reset()` on the passport identifier Symfony stores as `LAST_USERNAME` whenever the request submitted a username
  field, instead of the first POST field. Before, `_username=attacker` plus `login_form[_username]=victim` made the
  attacker's own successful login reset the victim's counter (unlimited guesses from one IP). Affects 3.2.0 to 3.10.1.
  The POST fields still decide when the limiter is called without that attribute.
- **A request without a usable username is bounded by the per-IP cap** (`max_count_attempts_per_ip`, 5 ×
  `max_count_attempts` by default) instead of `max_count_attempts` — the budget of one address rises from 2 to 14
  attempts per 10-minute window with the defaults. Those are the same rows either way, so the smaller limit won and
  the cap was dead configuration for that case; the old bound also locked out a whole office address after a few
  colleagues' failures. Named buckets are unchanged. `max_count_attempts_per_ip: 3` restores the old bound,
  `username_from_passport: true` gives each identifier its own bucket. `ThrottleStatus::$maxAttempts` reports the cap
  for the IP bucket.
- **A successful login clears its bucket without spending the per-IP budget.** Symfony's limiter consumes a token on
  every attempt, successful ones included, so `reset()` deletes the attempt the successful request itself recorded.
  The earlier failures of that bucket keep their row and lose the username, so the next failure starts a fresh
  per-username window while they still count against `max_count_attempts_per_ip` until `timeout`, which bounds any
  confusion about which bucket a success clears. No schema change.
- **`LoginThrottleInfoService` reads the same bucket as the limiter** (the authenticated identifier when Symfony put
  it on the request). The figures are display-only; with `username_from_passport: true` a request without a username
  field still reports the IP bucket.
- **Spelling variants share one budget.** Per-IP username counts (`countAttempts()`, `getAttempts()` with an IP, and
  so `isBlocked()` / retry-after) compare a folded skeleton (NFKD, accents removed, case folded) over the IP's
  attempts, which the per-IP cap bounds: `bób`, `ｂob` or `bo` + U+0301 + `b` never get a fresh budget against `bob`.
  Clearing stays byte-exact. `countAttemptsByUsername()` (across IPs, not used by the limiter) stays exact. Requires
  `symfony/polyfill-intl-normalizer` (added) when `ext-intl` is missing.
- **NO PAD binary collation on `username` and `ip_address`** in the generated schema: `utf8mb4_0900_bin` on MySQL
  8.0.17+, `utf8mb4_nopad_bin` on MariaDB, `utf8mb4_bin` (PAD SPACE) only for MySQL 5.7 / 8.0.0-8.0.16 or a `server_version` without the
  patch number, with a logged warning. Existing tables keep their collation until the `ALTER` of UPGRADING; the
  re-check protects them meanwhile.
- **Unusable usernames are refused, not cleaned.** `UsernameNormalizer::normalize()` returns `null` for invalid UTF-8,
  control characters (`\n`, `\t`, …), format characters (ZWSP, BOM, bidi marks), non-ASCII spaces (NBSP) and values
  longer than 255 characters. Such a request is throttled on the stricter IP bucket and its successful login clears
  nothing. The first non-blank username field decides: an unusable `_username` no longer falls through to a later
  field such as `email`. The documented normalisation is unchanged otherwise: edge ASCII spaces trimmed, then lower-cased.

### Changed

- Demo uses the UiKit base style and FormKit forms (REQ-DEMO-014/015).

### Documentation

- `DATABASE_STORAGE.md`: the hand-written DDL and the demo migration give `username`, `ip_address` **and the table
  default** a binary collation (`utf8mb4_0900_bin` on MySQL >= 8.0.17, `utf8mb4_nopad_bin` on MariaDB, `utf8mb4_bin`
  on MySQL 5.7 only — binary but PAD SPACE), so a column added later cannot inherit a folding default.
- `DATABASE_STORAGE.md`: the per-IP cap counts the client IP Symfony reports. Without correct `trusted_proxies` /
  `trusted_headers` every visitor behind the proxy shares one bucket, and the cap then locks all of them out.

[3.11.0]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.11.0

## [3.10.1] - 2026-11-10

Savepoints are unique per recorded attempt, so a host savepoint with the same name is never replaced. See [UPGRADING](https://github.com/nowo-tech/LoginThrottleBundle/blob/v3.10.1/docs/UPGRADING.md#to-3101).

### Fixed

- **Savepoint name unique per call (audit KY-D-I1).** Inside a host transaction the attempt's savepoint was always
  `nowo_login_throttle_insert`; on MySQL / MariaDB a second `SAVEPOINT` with an existing name replaces the first, so a
  host savepoint of that name was lost. The name now carries a random suffix per call.

[3.10.1]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.10.1

## [3.10.0] - 2026-11-10

Database limiter: login attempts are written with a DBAL insert (savepoint inside a host transaction) and never flush the host's entity manager; the limiter now honours a host LoginAttemptRepositoryInterface. See [UPGRADING](https://github.com/nowo-tech/LoginThrottleBundle/blob/v3.10.0/docs/UPGRADING.md#to-3100).

### Security

- **A failed login no longer commits the host's pending changes (rule 6).** `LoginAttemptRepository::recordAttempt()`
  used to `persist()` the attempt and `flush()` the EntityManager of `LoginAttempt`, which is the host's default
  manager in a standard install. Every login attempt recorded by the database limiter (`storage: database`, at
  `CheckPassportEvent`) therefore wrote whatever the host had left unflushed in that manager at that moment, e.g.
  entities changed by a listener or an earlier sub-request. The attempt is now written with one DBAL `INSERT` on that
  manager's connection (in a savepoint of the host's transaction when one is open, so a failed insert never aborts
  it); the host's unit of work is untouched. The returned attempt still carries its id. Affects `>= 0.0.1, < 3.10.0`
  with `storage: database`.

### Fixed

- The database rate limiter is wired to `LoginAttemptRepositoryInterface` instead of the concrete
  `LoginAttemptRepository`, so a host store aliased to the port drives the limiter as documented.
- A closed EntityManager is reset only when it maps the bundle's entities alone (a dedicated manager). A closed manager
  shared with the host is left for the host to reset; DQL reads and the DBAL insert keep working through it.

[3.10.0]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.10.0

## [3.9.0] - 2026-11-10

Target: 3.9.0 (DDD P2). See [UPGRADING](UPGRADING.md#to-390).

### Added

- `LoginThrottleStatusProviderInterface` (default `LoginThrottleStatusProvider`): `status(firewall, ip, ?username)`
  returns a readonly `Throttle\ThrottleStatus` computed with the database limiter's own rules, without a `Request`.
- `Throttle\ThrottleRules` and `Throttle\UsernameNormalizer`: one implementation of the limits, the per-IP cap, the
  retry time and the username extraction, shared by `DatabaseRateLimiter`, the status provider and
  `LoginThrottleInfoService`.
- `LoginAttemptViewRepositoryInterface` (`getAttemptViews()` → readonly `LoginAttemptView` DTOs,
  `findOldestAttemptAt()`), implemented by `LoginAttemptRepository`; used instead of the entity-returning
  `getAttempts()` when the store implements it.
- `username_from_passport` (default `false`): with `storage: database`, requests without username POST fields
  (`json_login`, custom authenticators) are keyed on the passport identifier Symfony stores on the request, like
  `form_login`, instead of the IP only.
- `max_attempts_per_ip` in the `nowo_login_throttle.firewalls` parameter.

### Security

- **Successful logins no longer reopen an IP's budget** (KF-L-M1, affects 3.2.0–3.8.0 with `storage: database`).
  When the bundle reads no username (`json_login`, custom authenticators, a custom `username_parameter`), attempts
  are keyed by IP only, and `reset()` deleted all of them on a successful login, including the rows the per-IP cap
  counts. Anyone with a valid account could alternate guesses against another account with logins into their own
  and guess without limit from one IP. `reset()` now does nothing when there is no username; those attempts decay
  with `timeout`, like Symfony's global login limiter. Logins with a username still clear only their IP + username
  rows.

### Fixed

- `LoginThrottleInfoService::getAttemptInfo()` (database storage) now reports what the limiter enforces: the
  IP + username bucket with a trimmed, lower-cased username (it counted the raw username across every IP), and the
  per-IP cap (`max_count_attempts_per_ip`) in `is_blocked` / `remaining_attempts`. Same array shape.

### Documentation

- USAGE: new section "Using it from a DDD / hexagonal application" (where the bundle sits in a hexagonal host, the ports, events and DTOs to build an anti-corruption layer on, and the known limitations).

[3.9.0]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.9.0

## [3.8.0] - 2026-10-28

Performance: composite indexes for the username / IP throttle lookups (database storage; migration needed). See [UPGRADING](UPGRADING.md#to-380).

### Performance

- **Indexes for the throttle lookups (database storage).** Attempts are counted by `username` + `created_at` window
  (credential stuffing from many IPs) and by `ip_address` + `created_at`; only `(ip_address, username)` and
  `(created_at)` existed, so the username lookup scanned the whole time window. New indexes
  `idx_username_created_at (username, created_at)` and `idx_ip_created_at (ip_address, created_at)`.
  See [UPGRADING](UPGRADING.md#unreleased).

[3.8.0]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.8.0

## [3.7.1] - 2026-10-27

PHPStan clean on PHP 8.2-8.5 (retry-after time arithmetic), pinned Symfony minor CI cells See [UPGRADING](UPGRADING.md#to-371).

### Fixed

- `DatabaseRateLimiter` and `LoginThrottleInfoService` compute the retry-after time from the oldest attempt's timestamp instead of `DateTimeImmutable::modify()` (typed `static|false` before PHP 8.3). The value and its timezone are unchanged; PHPStan is now clean on PHP 8.2 to 8.5 (REQ-CS-005, REQ-CS-006).

### Changed

- PHPStan analyses against the whole supported PHP range (`phpVersion` 8.2 to 8.5 in `phpstan.neon.dist`), so the result no longer depends on the PHP runtime that runs it (REQ-CS-006).
- CI: each Symfony matrix cell installs its own minor (`<minor>.*` instead of `^<minor>`), so the `8.1` cell keeps testing 8.1 once newer 8.x minors ship (REQ-SF-002).

[3.7.1]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.7.1

## [3.7.0] - 2026-10-23

Optional Doctrine mapping of LoginAttempt (doctrine.register_mapping: true|false|auto) for hosts with cache storage See [UPGRADING](UPGRADING.md#to-370).

### Added

- `doctrine.register_mapping` (`true` default | `false` | `auto`): leave the `LoginAttempt` entity (`login_attempts` table) unmapped when no firewall uses `storage: database`, including under Doctrine `auto_mapping` (the extension now implements `PrependExtensionInterface` and prepends `mappings.NowoLoginThrottleBundle.mapping: false`). `false` with a `storage: database` firewall fails at container build. Unmapped, the repository, `DatabaseRateLimiterFactory` and `TablePrefixListener` services are not registered. New parameter `nowo_login_throttle.doctrine.mapping_enabled`. See [UPGRADING](UPGRADING.md#unreleased).

### Fixed

- `Entity\LoginAttempt` is no longer `final`: on PHP 8.2 / 8.3 (Doctrine ORM 3 lazy-ghost proxies, no native lazy objects) the mapped final entity made the proxy cache warmer fail at kernel boot (`Cannot generate lazy ghost: class "…LoginAttempt" is final`).

[3.7.0]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.7.0

## [3.6.0] - 2026-10-21

Wave-2 REQ compliance: configurable table prefix, injectable clock, demo moved to demo/symfony8 with form-type logins, full release-check chain. See [UPGRADING](UPGRADING.md#to-360).

### Added

- `doctrine.table_prefix` config and `Doctrine\TablePrefixListener`: prefixes `login_attempts` and its index names, never host entities (REQ-ORM-002).
- `LoginAttemptRepository` and `DatabaseRateLimiter` take an optional `Psr\Clock\ClockInterface` (wired with `NULL_ON_INVALID_REFERENCE`); runtime dependency `psr/clock` (REQ-DI-001).
- `.github/workflows/demo-smoke.yml` (weekly, tags, manual) running `make demo-smoke` (REQ-TEST-011); `.scripts/validate-translations.php` key parity across the 26 locales (REQ-MAKE-004).

### Changed

- Demo moved from `demo/demo-symfony8` to the canonical `demo/symfony8` (REQ-DOC-002); its login pages render `LoginFormType` / `ApiLoginFormType` (CSRF `_csrf_token` / `authenticate` in the form) instead of raw `<form>` / `<input>` markup (REQ-DEMO-001, REQ-TWIG-005); the entrypoint waits for `vendor/` so worker mode boots on a clean checkout. Demo fixes found while validating: the catch-all `main` firewall now comes after `api` / `admin` (it shadowed them, so admin and API logins were never authenticated) and `/api/login` answers 200 with the user identifier after a successful `json_login` (it always returned 401).
- Makefile: canonical `help`; `release-check` in REQ-MAKE-002 order with `check-open-prs`, `check-no-raw-html-form` and `igor` (REQ-MAKE-001/002, REQ-CS-008).
- Commands are registered by `#[AsCommand]` + autoconfiguration (manual `console.command` tags removed) (REQ-SF-003).
- Rector targets PHP 8.2 (package floor) with at most 2 workers (REQ-CS-003); Igor skips `.scripts/`; `.scripts/check-no-cursor-coauthor.sh` accepts git worktrees (REQ-GIT-001).
- Dependencies refreshed (Composer and pnpm/npm lock files of the bundle and its demos, campaign 2026-10-19).
- Documentation: wave-1 REQ compliance — README documentation list order, canonical issue templates, CONTRIBUTING Cursor Agent settings (REQ-IDE-006), tables of contents in long docs, Spec Kit inventory refresh (36/36, `CleanupLoginAttemptsCommand` mapped).

[3.6.0]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.6.0

## [3.5.1] - 2026-10-15

### Changed

- **Batched cleanup.** `LoginAttemptRepository::cleanup(int $watchPeriodSeconds, int $batchSize = 1000)` deletes old attempts in keyset batches (`id > :last ORDER BY id LIMIT n`, one short `DELETE … WHERE id IN (…)` per batch) instead of one unbounded `DELETE` (Nowo REQ-MESSENGER-007). Same return value; `LoginAttemptRepositoryInterface::cleanup()` is unchanged.

[3.5.1]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.5.1

## [3.5.0] - 2026-10-13

### Fixed

- `NowoLoginThrottleBundle::boot()` no longer globs/reads every `config/packages/*.y?ml` (and possibly writes `nowo_login_throttle.yaml`) on every kernel boot: the default-config generation now only runs in the `dev` environment from the CLI. Production, HTTP (FPM) and FrankenPHP worker boots do no filesystem scan or write.

### Changed

- Minimum Symfony version raised from 7.0 to **7.4** (`^7.4 || ^8.0`), matching the lowest version tested in CI; the Symfony 7.0 CI cell was removed.

[3.5.0]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.5.0

## [3.4.0] - 2026-10-13

### Security

- Database storage: usernames are now normalized (trimmed + lower-cased) before counting, so `Admin` / `admin` / ` admin ` share one bucket.
- Database storage: new IP-only cap (`max_count_attempts_per_ip`, default `5 × max_count_attempts`, like Symfony's `DefaultLoginRateLimiter`) blocks an IP that rotates usernames.

### Fixed

- Single-firewall `storage: database` on a firewall other than `main`/`default`: `security_config.limiter` and `nowo:login-throttle:configure-security` now reference the registered `nowo_login_throttle.database_rate_limiter.<firewall>` service instead of the nonexistent `nowo_login_throttle.database_rate_limiter` (container failed to compile).

[3.4.0]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.4.0

## [3.3.1] - 2026-10-09

### Changed

- Code style only: PHP CS Fixer pass on `CleanupLoginAttemptsCommand` and its test (`\sprintf`, alignment).

### Dependencies

- Dev: `igor-php/igor-php` constraint `^0.10.0` (Dependabot #11; resolves v0.10.1).
- Demo (Symfony 8): `doctrine/orm` 3.7.4, `doctrine/dbal` 4.5.0, `doctrine/migrations` 3.9.8, Symfony v8.1.8, `twig/twig` v3.30.0, `twig/extra-bundle` v3.29.0, `nowo-tech/hot-reload-bundle` v1.5.5, `nowo-tech/twig-inspector-bundle` v1.1.7.

[3.3.1]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.3.1

## [3.3.0] - 2026-09-28

### Security

- New `nowo:login-throttle:cleanup` command; `--dry-run` uses `countOlderThan()` so ops can preview deletions without writing.

### Added

- Console command `nowo:login-throttle:cleanup` to purge old throttle records (`--dry-run` supported).

### Changed

- **Doctrine ORM SortDirection:** replace string `'ASC'`/`'DESC'` in `#[ORM\OrderBy]` and QueryBuilder `orderBy`/`addOrderBy` with `SortDirection::Ascending`/`Descending` (doctrine/orm deprecation, https://github.com/doctrine/orm/issues/11313); require `doctrine/orm` `^3.7` where applicable.

## [3.2.2] - 2026-09-27

### Added

- **REQ-CS-008:** `igor-php/igor-php` (require-dev only), root `igor.json`, Composer/`Makefile` `igor` target, and `release-check` wiring for FrankenPHP worker-state audit.

### Changed

- **Worker safety (Igor):** justified `// @igor-ignore` annotations and/or `ResetInterface` / request-scoped fixes so `make igor` passes on package `src/`.

[3.3.0]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.3.0
[3.2.2]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.2.2

## [3.2.1] - 2026-09-24

### Fixed

- **FrankenPHP worker mode (no kernel reset), database storage:** `LoginAttemptRepository::recordAttempt()` detaches the attempt after flush and `getAttempts()` detaches the loaded rows, so `LoginAttempt` entities no longer accumulate in the identity map with every login POST.
- **FrankenPHP worker mode, database storage:** `recordAttempt()` resolves the EntityManager through `ManagerRegistry` and resets it when it is closed (before writing and after a failed flush), so one database error no longer breaks every later login on the worker.
- **Doctrine ORM 3 / `ServiceEntityRepository` proxy:** `createQueryBuilder()` and `getEntityManager()` always use the live manager from the registry (resetting when closed), so count/clear/cleanup keep working after `resetManager()` instead of querying a closed EntityManager cached by the proxy.
- **Bundle boot:** the default config file is only generated when the target directory is writable, and it is written with an exclusive lock (read-only images, concurrent worker boots).

### Added

- **Docs:** [`FRANKENPHP-WORKER-AUDIT.md`](FRANKENPHP-WORKER-AUDIT.md) — scenario B (reset kernel false) audit with remediation notes.
- **PHPStan:** include `ruleset-worker-strict.neon` from `nowo-tech/phpstan-frankenphp`.
- **Tests:** `LoginAttemptRepositoryWorkerModeTest` (identity map, closed-EM recovery, fresh manager after reset) and boot writable-guard coverage.

[3.2.1]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.2.1

## [3.2.0] - 2026-08-29

### Fixed

- **Database rate limiter / AuthKit forms:** `DatabaseRateLimiter` now reads nested username fields (`login_form[_username]`, `login_form[username]`, `login_form[email]`) in addition to flat `_username` / `username` / `email`, so AuthKit (and similar FormType) logins are tracked per user instead of as null-username IP-only attempts.
- **Successful login reset:** `DatabaseRateLimiter::reset()` now deletes matching `LoginAttempt` rows via `LoginAttemptRepositoryInterface::clearAttempts()` (previously a no-op that left the ban window active after a successful login).
- **`LoginThrottleInfoService`:** same nested username extraction so Twig attempt info matches the limiter.

### Added

- **`LoginAttemptRepositoryInterface::clearAttempts(ip, username)`** — removes attempts for IP + username (or IP + null username).

[3.2.0]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.2.0

## [3.1.4] - 2026-08-24

### Changed

- **Docs:** PHP-FIG PSR evaluation (REQ-CS-007).

### Notes

- **No API or configuration changes** for integrators unless noted above.

[3.1.4]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.1.4

## [3.1.3] - 2026-08-19

### Security

- **CI:** run `composer audit --locked` after dependency install (REQ-SEC / P3).

## [3.1.2] - 2026-08-18

### Changed

- **Demos:** pin `nowo-tech/hot-reload-bundle` to `^1.4` with FrankenPHP Mercure/`hot_reload` (`dev`/`test` only).

[3.1.2]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.1.2

## [3.1.1] - 2026-08-04

### Fixed
- **CI coverage:** cover `boot()` early-return branches when container/`kernel.project_dir` are invalid; guard uninitialized `$container` with `isset()`.

[3.1.1]: https://github.com/nowo-tech/LoginThrottleBundle/releases/tag/v3.1.1

## [3.1.0] - 2026-07-29

### Added

- **FrankenPHP Symfony 8 demo** — PHP **8.5**, `FRANKENPHP_MODE`; `make demo-smoke` / `down-dev` (REQ-DEMO-002/010, REQ-TEST-011, REQ-MAKE-007). See [`DEMO-FRANKENPHP.md`](DEMO-FRANKENPHP.md).
- **FrankenPHP Friendly** banner and GitHub About topics/homepage; TOC on long docs (REQ-DOCS-017/018/005).
- **`LoginAttemptRepositoryInterface`** — typed DI alias and test doubles; `LoginAttemptRepository` implements it.

### Changed

- **PHPStan / Rector** — PHPStan 2 + empty baseline (`ignoreErrors: []`); Rector 2; `nowo-tech/phpstan-frankenphp` (REQ-CS-006).
- **Concrete `src/` classes are `final`** — Prefer composition / the repository interface over subclassing bundle classes (REQ-PHP-001).
- **PHPUnit** — `SYMFONY_DEPRECATIONS_HELPER=max[direct]=0`; README documents **100%** line coverage (REQ-SF-005, REQ-TEST-007).
- **Security posture** — Formalize REQ-SEC-004 **Pass (conditional)** / Medium residual in [`SECURITY.md`](SECURITY.md).
- **Demo stack** — `.env.example` uses `APP_DEBUG=1`; MySQL without host ports; nginx/phpMyAdmin removed from compose (FrankenPHP serves HTTP).

## [3.0.0] - 2026-07-22

### Changed

- **Translation domain (REQ-I18N-003)** — Domain and resource files renamed from `nowo_login_throttle` to `NowoLoginThrottleBundle` (`src/Resources/translations/NowoLoginThrottleBundle.{locale}.yaml`). Message keys still use the `nowo_login_throttle.*` prefix. Bundle DI alias / config root `nowo_login_throttle` is unchanged.
- **`composer.json` branch alias** — `dev-main` maps to `3.0.x-dev`.
- **Documentation** — [`TRANSLATIONS.md`](TRANSLATIONS.md), [`UPGRADING.md`](UPGRADING.md), demo templates, and baseline inventory updated for the new domain.

### Breaking Changes

- Applications that call `|trans(..., 'nowo_login_throttle')` or `->trans(..., domain: 'nowo_login_throttle')` must switch the domain to `'NowoLoginThrottleBundle'`.
- Application overrides must be renamed from `translations/nowo_login_throttle.{locale}.yaml` to `translations/NowoLoginThrottleBundle.{locale}.yaml`.

## [2.2.0] - 2026-07-16

### Added

- **Code of Conduct** — [`CODE_OF_CONDUCT.md`](../CODE_OF_CONDUCT.md) (Contributor Covenant).
- **Git hygiene (REQ-GIT-001)** — `.scripts/check-no-cursor-coauthor.sh`, commit-msg hook, Cursor rule, and CI job `git-hygiene` so history never includes Cursor co-author trailers.
- **CI documentation** — [`docs/GITHUB_CI.md`](GITHUB_CI.md) describes REQ-GIT-001 adoption and verification.

### Changed

- **Demos** — Only `demo-symfony8` remains; Makefile/README updated accordingly.
- **Release checklist** — [`docs/RELEASE.md`](RELEASE.md) reminds maintainers to re-run `make check-no-cursor-coauthor` before push.
- **README / CONTRIBUTING** — Links to Code of Conduct and GitHub CI docs.

### Removed

- **`demo-symfony7`** — Symfony 7 demo dropped; use `demo-symfony8` for local demos (bundle still supports Symfony 7.0+ at runtime).

## [2.1.0] - 2026-07-09

### Added

- **GitHub Spec Kit** — `.specify/` scaffolding, Cursor Agent skills (`.cursor/skills/speckit-*`), and maintainer guide [`docs/SPEC-KIT.md`](SPEC-KIT.md).
- **Baseline specification** — `specs/001-baseline/` with `spec.md` and `code-inventory.md` mapping 100% of production code under `src/`.

### Changed

- **Spec-driven development docs** — [`docs/SPEC-DRIVEN-DEVELOPMENT.md`](SPEC-DRIVEN-DEVELOPMENT.md) documents the three-layer model (Spec Kit baseline, product behavior, traceability).
- **README** — Link to Spec Kit guide in the documentation index.

### Fixed

- **Demo Docker images (Symfony 7 & 8)** — Install `intl` PHP extension required by Symfony in Alpine containers.

## [2.0.0] - 2026-07-02

### Changed

- **Minimum requirements** — PHP 8.2+ and Symfony 7.0+ (Symfony 6.x and PHP 8.1 are no longer supported). Stay on `1.0.x` if you need Symfony 6 or PHP 8.1.
- **CI matrix** — Tests run on PHP 8.2–8.5 with Symfony 7.0, 7.4, 8.0, and 8.1 only.
- **`composer.json` branch alias** — `dev-main` maps to `2.0.x-dev`.
- **Demos** — Removed `demo-symfony6`; Symfony 7.4 and 8.1 demos remain (`demo-symfony7`, `demo-symfony8`).
- **`NowoLoginThrottleExtension`** — Extracted `resolveSharedLimiterServiceId()` to deduplicate shared database rate limiter registration.

### Fixed

- **CI coverage** — Restored 100% element coverage; expanded tests for command, extension, service, and rate limiter edge cases.
- **Symfony 7.4+ tests** — `ConfigureSecurityCommandTest` no longer uses removed `Application::add()` API.
- **Demo Symfony 8** — PHP 8.4 image and Doctrine 3 dependencies so `make update-deps` completes for the Symfony 8.1 demo.

### Removed

- **`demo-symfony6`** — Symfony 6 demo project (incompatible with new minimum Symfony version).

## [1.0.0] - 2025-07-02

### Added

- **Symfony Flex recipe 1.0** — Registers the bundle and copies default `nowo_login_throttle.yaml` when installed via Flex.
- **Static analysis toolchain** — PHPStan and Rector integrated in `composer.json` scripts and `make phpstan` / `make rector-dry`.
- **Release pipeline** — `make release-check` runs composer validation, code style, Rector, PHPStan, coverage, translation lint, and demo verification.
- **GitHub community files** — Issue templates, pull request template, `CODEOWNERS`, `FUNDING.yml`, and repository security policy.
- **Demo projects for Symfony 6 and 8** — Full standalone demos (`demo-symfony6`, `demo-symfony8`) alongside the existing Symfony 7.4 demo.
- **Documentation guides** — `INSTALLATION.md`, `USAGE.md`, `SECURITY.md`, and expanded `RELEASE.md`.

### Changed

- **Stable API (1.0)** — Marks the bundle as production-ready; configuration and public services remain backward compatible with `0.0.x`.
- **Makefile** — Standardized Docker Compose workflow (`ensure-up`, `release-check`, `update-deps`, translation validation).
- **Documentation clarifications**:
  - **`watch_period`** — Not the Symfony ban window (`timeout` is); with database storage it affects generated limiter service IDs, shared-firewall grouping, and optional `LoginAttemptRepository::cleanup()` pruning.
  - **Demos** — Ship with `login_throttling` already in `security.yaml`; document when to re-run `nowo:login-throttle:configure-security`.
  - **Database cleanup** — No built-in `nowo:login-throttle:cleanup` command; cleanup is app-defined (see `DATABASE_STORAGE.md`).
- **`NowoLoginThrottleBundle` docblock** — No longer claims automatic `security.yaml` updates; points to `nowo:login-throttle:configure-security`.
- **`Configuration` info strings** — Clarified `watch_period` semantics in the configuration tree.
- **Symfony compatibility docs** — README badges and requirements updated for Symfony 6.0+, 7.4+, 8.0+, and 8.1+.
- **Rector code quality pass** — Applied Rector rules across source and tests; removed unused `watchPeriodSeconds` property from internal `DatabaseRateLimiter` (factory DI signature unchanged).
- **Demo path-repo constraint** — Demos use `"nowo-tech/login-throttle-bundle": "@dev"` with the mounted path repository during local development.

### Fixed

- **Shared database rate limiter registration** — Safety check when resolving shared limiter service IDs for multiple firewalls with identical settings.
- **PHPStan baseline** — Added `phpstan-baseline.neon` for existing static-analysis debt; analysis scoped to `src/`.
- **Demo Symfony 6 CSRF config** — Simplified `csrf.yaml` for Symfony 6 compatibility.

## [0.0.15] - 2025-01-15

### Added
- **Countdown Timer Documentation**: Added comprehensive guide for implementing real-time countdown timers
  - Complete JavaScript implementation guide in `docs/TRANSLATIONS.md`
  - Examples for basic and advanced usage
  - Customization options and best practices
  - Support for multiple timers on the same page

### Changed
- **Human-Readable Rate Limiter Service Names**: Improved service ID generation for database rate limiters
  - Changed from MD5 hash-based names to descriptive format: `nowo_login_throttle.database_rate_limiter.shared_{max}_{timeout}s_{watch}s`
  - Example: `nowo_login_throttle.database_rate_limiter.shared_3_600s_3600s` (3 attempts, 600s timeout, 3600s watch period)
  - Makes it easy to identify configuration by looking at the service name
  - Updated `ConfigureSecurityCommand` to generate human-readable service IDs
  - Added comprehensive comments explaining the naming convention
  - Updated documentation in `CONFIGURATION.md` and `DATABASE_STORAGE.md`

- **Demo Enhancements**: Added real-time countdown timer to login templates
  - JavaScript countdown timer that updates every second
  - Displays remaining time in `HH:MM:SS` format
  - Auto-reloads page when countdown reaches zero
  - Applied to both main and admin login templates

### Documentation
- **Enhanced Translation Guide**: Added "Countdown Timer" section to `docs/TRANSLATIONS.md`
  - Step-by-step implementation guide
  - Complete code examples
  - Customization options
  - Multiple timer support
  - Best practices and tips

## [0.0.14] - 2025-01-15

### Fixed
- **Test Suite Corrections**: Fixed all remaining test failures
  - Fixed Repository tests by using `Query` instead of `AbstractQuery` in mocks for PHPUnit 10 compatibility
  - Used partial mocks for `LoginAttemptRepository` to properly override `createQueryBuilder` method
  - Fixed `testCommandHandlesExceptionWhenWritingFails` to handle cases where file system permissions allow writing
  - All 84 tests now pass successfully with 261 assertions

### Changed
- **Test Infrastructure**: Improved test reliability and compatibility
  - Repository tests now use proper mocking strategy for Doctrine ORM components
  - Command tests handle edge cases with file system permissions more gracefully
  - Better error handling in test assertions

## [0.0.13] - 2025-01-15

### Added
- **Extended Translation Support**: Added 20 additional language translations
  - French (fr), German (de), Italian (it), Portuguese (pt), Brazilian Portuguese (pt_BR)
  - Dutch (nl), Polish (pl), Russian (ru), Simplified Chinese (zh_CN), Traditional Chinese (zh_TW)
  - Japanese (ja), Korean (ko), Arabic (ar), Turkish (tr), Czech (cs)
  - Swedish (sv), Norwegian (no), Danish (da), Finnish (fi), Greek (el)
  - Hungarian (hu), Romanian (ro)
  - Total of 24 supported languages (including existing English and Spanish)
  - All translations follow the same structure and include all error and info messages

### Fixed
- **Extension Service Loading**: Fixed service loading order in `NowoLoginThrottleExtension`
  - Moved `services.yaml` loading after parameter definition to prevent reference errors
  - Ensures all parameters are available when services are registered
  - Fixes potential issues with parameter references in service definitions

- **Test Suite Improvements**: Enhanced test mocks for better compatibility
  - Updated `DatabaseRateLimiterTest` to properly mock `recordAttempt` return values
  - Improved mock expectations for multiple method calls

## [0.0.12] - 2025-01-15

### Fixed
- **Release Workflow Error Handling**: Fixed sync-releases workflow to handle already existing releases gracefully
  - Added error handling for 422 "already_exists" errors when release is created by release.yml before sync-releases runs
  - Prevents workflow failures when multiple workflows attempt to create the same release
  - Better logging and error messages for release creation conflicts

- **PHPUnit 10 Compatibility**: Fixed test suite for PHPUnit 10 compatibility
  - Replaced deprecated `withConsecutive()` with `willReturnCallback()` for PHPUnit 10
  - Fixed AbstractQuery mocks using `getMockBuilder()` for better compatibility with Doctrine ORM
  - Corrected `testConsumeWhenMaxAttemptsReached` assertion (should assert `false` when blocked)
  - Fixed `testConsumeWithDifferentUsernameFields` to allow multiple `isBlocked()` calls

- **Demo Translation Files**: Fixed translation file structure in demo
  - Created domain-specific translation files (`NowoLoginThrottleBundle.es.yaml`, `NowoLoginThrottleBundle.en.yaml`)
  - Corrected YAML structure to match bundle translation format
  - Translations now load correctly in demo application

### Added
- **Demo Development Tools**: Enhanced demo with development and database management tools
  - Added Symfony Web Profiler Bundle for debugging and profiling
  - Added Symfony Debug Bundle for enhanced error handling
  - Added phpMyAdmin service to docker-compose for easy database management
  - Updated Makefile to include phpMyAdmin URL in help and completion messages

### Changed
- **Translation Files**: Improved translation file organization
  - Moved translation files from `messages.*.yaml` to domain-specific `NowoLoginThrottleBundle.*.yaml` format
  - Better alignment with Symfony translation best practices

## [0.0.11] - 2025-01-15

### Fixed
- **GitHub Actions Workflow Syntax Errors**: Fixed critical JavaScript syntax errors in release workflows
  - Replaced all template literals with environment variables and string concatenation
  - Fixed `SyntaxError: Unexpected identifier` errors caused by multiline content in CHANGELOG
  - Fixed `SyntaxError: missing ) after argument list` errors in workflow scripts
  - All workflow variables now use `process.env` instead of direct interpolation
  - RegExp construction now uses string concatenation instead of template literals
  - Console.log statements use string concatenation for better compatibility

- **Release Workflow Reliability**: Improved release creation and update process
  - Multiline content (tag messages, CHANGELOG entries) now handled safely via environment variables
  - Prevents workflow failures when content contains special characters or code references
  - Better error handling and logging in workflow scripts

### Changed
- **Workflow Architecture**: Refactored GitHub Actions workflows for better maintainability
  - `release.yml`: Uses environment variables for all multiline content
  - `sync-releases.yml`: Enhanced with environment variable support throughout
  - Improved separation of concerns between workflow steps
  - Better handling of edge cases in release synchronization

## [0.0.10] - 2025-01-15

### Fixed
- **Symfony 7 RateLimit Compatibility**: Updated `DatabaseRateLimiter` to use correct `RateLimit` constructor signature
  - Added 4th parameter `limit` to `RateLimit` constructor calls
  - Fixed `calculateRetryAfter` to return `DateTimeImmutable` instead of `null` when no attempts found
  - Ensures compatibility with Symfony 7.x rate limiter component

- **Extension Configuration Processing**: Fixed `processMultipleFirewalls` to handle empty firewalls array correctly
  - Only processes multiple firewalls configuration when array is not empty
  - Prevents incorrect parameter setting when using single firewall configuration
  - Ensures `nowo_login_throttle.enabled` parameter is set correctly

- **Test Suite Updates**: Fixed multiple test issues for Symfony 7 compatibility
  - Updated test expectations for `isAccepted()` behavior (false when blocked, true when not blocked)
  - Fixed Doctrine Query mocks to use `AbstractQuery` instead of `Query` for compatibility
  - Updated test expectations for multiple method calls using `withConsecutive`
  - Fixed IP address handling in tests to account for `getClientIp()` fallback behavior

### Changed
- **Test Coverage**: Improved test reliability and compatibility with Symfony 7.x
  - All tests now properly handle Symfony 7 RateLimit constructor requirements
  - Better error handling in test mocks and expectations

## [0.0.9] - 2025-01-15

### Fixed
- **Workflow Tag Fetching**: Fixed `git fetch --tags` command in `sync-releases.yml` workflow
  - Added `--force` flag to handle existing tags gracefully
  - Prevents workflow failures when tags already exist locally
  - Added `|| true` to prevent workflow failure on tag conflicts

- **JavaScript Syntax in Workflows**: Fixed JavaScript syntax errors in `sync-releases.yml`
  - Replaced template literals with string concatenation for git command execution
  - Ensures proper YAML parsing and workflow execution

- **Admin Firewall Access Denied Error**: Fixed access denied error after failed login
  - Added `failure_path: admin_login` to admin firewall configuration
  - Prevents redirect to protected route after authentication failure
  - Users are now properly redirected back to login page on error

- **Translation Display Issues**: Fixed missing translation files and parameter display
  - Created translation files in demo (`messages.es.yaml` and `messages.en.yaml`)
  - Added default values for numeric parameters in templates to prevent null values
  - Enabled translator explicitly in framework configuration
  - Translation keys now display correctly with proper numeric values

- **LoginThrottleInfoService Repository Handling**: Improved handling when repository is not available
  - Added proper fallback when repository is null
  - Returns default values instead of throwing errors
  - Better error handling for database storage scenarios

### Changed
- **Demo Translation Support**: Enhanced demo application with full translation support
  - Added Spanish and English translation files
  - Improved template rendering with default parameter values
  - Better user experience with localized error messages

## [0.0.8] - 2025-01-15

### Fixed
- **Release Workflow Execution**: Fixed critical YAML syntax errors preventing workflows from running
  - Removed unused "Build release body" step that caused YAML parsing errors
  - Fixed permissions configuration in `sync-releases.yml` (removed duplicate `contents: read`)
  - Workflows now execute correctly when tags are pushed
  - Enables automatic release creation and synchronization

## [0.0.7] - 2025-01-15

### Fixed
- **Workflow Syntax Errors**: Fixed YAML syntax errors in GitHub Actions workflows
  - Corrected multiline template literals in `release.yml` (line 129)
  - Corrected multiline template literals in `sync-releases.yml` (line 145)
  - Replaced problematic template literals with string concatenation for proper YAML parsing

- **Entity Column Mapping**: Added explicit column names to `LoginAttempt` entity
  - Added `ip_address` column name mapping
  - Added `created_at` column name mapping
  - Ensures proper database column mapping and compatibility

- **Login Attempt Information Display**: Fixed issue where attempt counts were not displayed correctly
  - Added optional `username` parameter to `LoginThrottleInfoService::getAttemptInfo()` method
  - Updated `SecurityController` and `AdminController` to pass `lastUsername` from `AuthenticationUtils`
  - Ensures username is available even after authentication error redirect, allowing correct attempt counting
  - Fixes display of current attempts, max attempts, and remaining attempts in error messages

### Changed
- **Release Workflow Improvements**: Enhanced release creation workflow
  - Improved error handling and logging in release workflows
  - Better consistency using GitHub Script API for both create and update operations
  - More reliable release creation process

## [0.0.6] - 2025-01-15

### Added
- **Automatic Release Management with CHANGELOG**:
  - Enhanced `sync-releases.yml` workflow to automatically update existing releases missing changelog notes
  - Workflow now detects both missing releases and releases without CHANGELOG content
  - Improved summary reporting showing which releases were created vs updated

### Changed
- **Release Workflow Improvements**:
  - Modified `release.yml` to check if release exists before creating
  - Automatically updates existing releases with CHANGELOG if missing
  - Both workflows now ensure all releases always have CHANGELOG notes
  - Better error handling and reporting in release workflows

### Fixed
- **Release Synchronization**:
  - Fixed issue where releases could be created without CHANGELOG content
  - Ensures all releases are properly documented with changelog entries
  - Automatic retroactive update of existing releases

## [0.0.5] - 2025-01-15

### Added
- **Comprehensive Test Coverage**:
  - Added `LoginAttemptTest` for complete entity coverage
  - Added `DatabaseRateLimiterTest` with all scenarios (blocked, not blocked, max attempts, etc.)
  - Added `DatabaseRateLimiterFactoryTest` for factory pattern
  - Tests cover all methods and edge cases
  - Ensures 100% code coverage requirement

### Changed
- **Release Workflow Improvements**:
  - Improved `sync-releases.yml` workflow to use GitHub Script instead of jq for better reliability
  - Fixed output variable names in workflow
  - Better error handling and summary reporting

### Fixed
- **Workflow Reliability**:
  - Fixed sync-releases workflow to properly detect and create missing releases
  - Improved changelog pattern matching in release workflows

## [0.0.4] - 2025-01-15

### Added
- **Automated Release Management**:
  - New `sync-releases.yml` workflow to automatically find and create releases for tags without releases
  - Workflow can be triggered manually via GitHub Actions UI
  - Automatic daily check at 2 AM UTC for missing releases
  - Backup trigger when new tags are pushed
  - Automatically extracts changelog entries and tag messages for releases

### Changed
- **Release Workflow Improvements**:
  - Improved CHANGELOG pattern matching in `release.yml` workflow
  - Fixed regex pattern to properly escape dots in version numbers
  - Better error messages when changelog entries are not found
- **Internationalization (i18n) Support**:
  - Added translation files for Spanish (`messages.es.yaml`) and English (`messages.en.yaml`)
  - Translation keys under `NowoLoginThrottleBundle` domain for error and info messages
  - Support for displaying login attempt information in multiple languages
  - `symfony/translation` added as suggested dependency for i18n support

- **Login Attempt Information Service**:
  - New `LoginThrottleInfoService` to retrieve login attempt information for display
  - Service provides current attempts, remaining attempts, blocking status, and retry time
  - Automatic detection of tracking type (by IP or by username/email)
  - Support for both database and cache storage backends

- **Enhanced Repository Methods**:
  - Added `countAttemptsByIp()` method to count attempts by IP address only
  - Added `countAttemptsByUsername()` method to count attempts by username/email only
  - Updated `getAttempts()` to support filtering by IP only or username only

- **Improved User Experience**:
  - Login error messages now display attempt count and remaining attempts
  - Different messages for IP-based vs email-based tracking
  - Visual feedback showing when account is blocked and retry time
  - Messages automatically adapt based on tracking method (IP or email)

- **Demo Project Enhancements**:
  - Updated login templates to use translations from the bundle
  - Added attempt information display in error messages
  - Fixed API login route to use named routes instead of hardcoded paths
  - Improved form handling for API login with JSON submission

### Changed
- **Repository Methods**:
  - `getAttempts()` now accepts empty string for IP to filter by username only
  - `getAttempts()` now accepts null for username to filter by IP only

- **Service Configuration**:
  - `LoginThrottleInfoService` automatically detects tracking type based on username availability
  - Service returns `tracking_type` field indicating whether tracking is by 'ip' or 'username'

### Fixed
- **Demo Project**:
  - Fixed API login form to use named route `api_login` instead of hardcoded path
  - Fixed migration to include `roles` column in `users` table
  - Fixed migration to create `login_attempts` table with all required columns
  - Improved Makefile to handle schema update errors gracefully

### Testing
- Added comprehensive test suite for `LoginThrottleInfoService`
- Added tests for new repository methods (`countAttemptsByIp`, `countAttemptsByUsername`)
- Tests cover all tracking scenarios (IP-based, username-based, blocked accounts)
- Maintained 100% code coverage requirement

## [0.0.3] - 2025-12-30

### Added
- **Demo Project Improvements**:
  - Added navigation links between different firewall login pages
  - Each login page now includes links to test other firewalls (Main, API, Admin)
  - Navigation shows configuration summary (max attempts, timeout) for each firewall
  - Improved Makefile with step-by-step database setup messages
  - Added `doctrine:schema:update` to automatically create `login_attempts` table from entity mapping
  - Fixtures now load automatically when running `make up-symfony7`

### Fixed
- **Demo Database Setup**:
  - Fixed migration to use `doctrine:schema:update` for automatic `login_attempts` table creation
  - Removed manual `login_attempts` table creation from migration (now created automatically from entity)
  - Improved error handling in Makefile for database setup
  - Fixed `AppFixtures.php` to include demo users (demo@example.com and admin@example.com)

### Changed
- **Demo Project Configuration**:
  - Updated `composer.json` database script to include `doctrine:schema:update --force --complete`
  - Makefile now executes database commands step-by-step with informative messages
  - Better user experience when setting up the demo project

## [0.0.2] - 2025-12-30

### Fixed
- **Critical Bug Fix**: Corrected `RateLimit` namespace import in `DatabaseRateLimiter`
  - Changed from incorrect `Symfony\Component\HttpFoundation\RateLimiter\RateLimit` 
  - To correct `Symfony\Component\RateLimiter\RateLimit`
  - This fix resolves fatal errors when using database storage with Symfony 7.x
  - Affects: `DatabaseRateLimiter` class when `storage='database'` is configured

### Changed
- **Demo Project Improvements**:
  - Added `bin/console` file for Symfony demo project
  - Updated `docker-compose.yml` to properly load `.env` file
  - Updated `composer.json` to use Symfony ^7.4 (fixes security advisories)
  - Fixed `doctrine.yaml` configuration (removed invalid options)
  - Improved `Makefile` to handle `bin/console` existence checks
  - Updated `.env.example` with proper environment variables

## [0.0.1] - 2025-12-30

### Added
- **Initial release of Login Throttle Bundle**
  - Native Symfony `login_throttling` integration
  - Pre-configured settings with sensible defaults
  - Automatic configuration file generation
  - Command to automatically configure `security.yaml`
  - Support for custom rate limiters
  - Configuration options compatible with `anyx/login-gate-bundle`

- **Multiple Firewalls Support**: Added support for configuring multiple firewalls with independent throttling settings. Each firewall can have its own `max_count_attempts`, `timeout`, `storage`, and `rate_limiter` configuration. Firewalls with identical database storage configurations automatically share rate limiters. See [CONFIGURATION.md](docs/CONFIGURATION.md#multiple-firewalls) for examples.

- **Database Storage Support**: Added option to store login attempts in database instead of cache
  - New `storage` configuration option with values `'cache'` (default) or `'database'`
  - `DatabaseRateLimiter` service for database-backed rate limiting
  - Automatic service registration when `storage='database'` is configured
  - Full integration with Doctrine ORM for storing login attempts
  - Complete documentation in [DATABASE_STORAGE.md](DATABASE_STORAGE.md)
  - Supports migration from `anyx/login-gate-bundle` with ORM storage
  - Login attempts stored in `login_attempts` table with proper indexing
  - Repository methods for querying and auditing login attempts
  - Cleanup functionality for old login attempts

- **Configuration Options**:
  - `max_count_attempts` (maps to `max_attempts` in Symfony)
  - `timeout` (maps to `interval` in Symfony, converted from seconds)
  - `watch_period` (for informational purposes)
  - `firewall` (firewall name configuration, for single firewall setup)
  - `firewalls` (multiple firewalls configuration)
  - `storage` (storage backend: `'cache'` or `'database'`)
  - `rate_limiter` (optional custom rate limiter service)
  - `cache_pool` (cache pool for rate limiter state)
  - `lock_factory` (optional lock factory for rate limiter)

- **Documentation**:
  - Complete README with installation and usage instructions
  - CHANGELOG following Keep a Changelog format
  - CONFIGURATION guide with examples
  - UPGRADING guide with migration instructions from `anyx/login-gate-bundle`
  - CONTRIBUTING guide for contributors
  - BRANCHING strategy documentation
  - SERVICES.md with deployment examples (local, Docker, Kubernetes)

- **Testing**:
  - Complete test suite with PHPUnit
  - Tests for Bundle class
  - Tests for Configuration class
  - Tests for Extension class
  - 100% code coverage requirement

- **Development Tools**:
  - Makefile for development commands
  - PHP-CS-Fixer configuration (PSR-12)
  - PHPUnit configuration with coverage
  - GitHub Actions CI/CD workflow
    - Tests on multiple PHP (8.1-8.5) and Symfony (6.4, 7.0, 8.0) versions
    - Automatic code style fixes on push to main/master
    - Code style checks on pull requests
    - 100% code coverage validation
    - Codecov integration

- **Demo Project**:
  - Complete Symfony 7.0 demo project
  - Docker setup with PHP, Nginx, and MySQL
  - Authentication system demonstrating login throttling
  - Demo users for testing (`demo@example.com` / `demo123`, `admin@example.com` / `admin123`)
  - Makefile for demo management
  - Complete CRUD interface
  - Visual feedback for throttled attempts

- **Compatibility**:
  - Support for Symfony 6.0, 7.0, and 8.0
  - Support for PHP 8.1, 8.2, 8.3, 8.4, and 8.5

### Features

- ✅ Native Symfony login throttling integration
- ✅ Pre-configured settings with sensible defaults
- ✅ Automatic configuration file generation
- ✅ Command to automatically configure `security.yaml`
- ✅ Custom rate limiter support
- ✅ Database storage support (optional, via Doctrine ORM)
- ✅ Multiple firewalls support
- ✅ Easy migration from `anyx/login-gate-bundle`
- ✅ Compatible with Symfony 6.0, 7.0, and 8.0
- ✅ Configurable via YAML
- ✅ Comprehensive test suite with 100% coverage requirement
- ✅ Complete demo project
- ✅ GitHub Actions CI/CD
- ✅ Extensive documentation

