# Configuration Guide

This document describes how to configure the Login Throttle Bundle.

For service configuration examples for different deployment scenarios (local development, Docker containers, Kubernetes), see [SERVICES.md](SERVICES.md).

## Table of contents

- [Configuration File](#configuration-file)
- [Configuration Options](#configuration-options)
- [Runtime settings (REQ-RUNTIME-004)](#runtime-settings-req-runtime-004)
- [How It Works](#how-it-works)
  - [Login Throttling](#login-throttling)
  - [Rate Limiter](#rate-limiter)
- [Examples](#examples)
  - [Basic Configuration](#basic-configuration)
  - [Advanced Configuration with Custom Rate Limiter](#advanced-configuration-with-custom-rate-limiter)
  - [Multiple Firewalls](#multiple-firewalls)
  - [Disabling Login Throttling](#disabling-login-throttling)
- [Automatic Configuration](#automatic-configuration)
  - [Configuration Priority](#configuration-priority)
  - [Manual Configuration](#manual-configuration)
- [Storage Backends](#storage-backends)
  - [Cache Storage (Default)](#cache-storage-default)
  - [Database Storage](#database-storage)
  - [Table prefix (database storage)](#table-prefix-database-storage)
  - [Optional entity mapping (cache storage)](#optional-entity-mapping-cache-storage)
- [Migration from anyx/login-gate-bundle](#migration-from-anyxlogin-gate-bundle)
  - [Before (anyx/login-gate-bundle)](#before-anyxlogin-gate-bundle)
  - [After (nowo-tech/login-throttle-bundle)](#after-nowo-techlogin-throttle-bundle)
- [Best Practices](#best-practices)
- [Service Configuration Examples](#service-configuration-examples)
- [Troubleshooting](#troubleshooting)
  - [Issue: Login throttling not working](#issue-login-throttling-not-working)
  - [Issue: Custom rate limiter not working](#issue-custom-rate-limiter-not-working)
  - [Issue: Configuration not loading](#issue-configuration-not-loading)
  - [Issue: Rate limiting not working across containers](#issue-rate-limiting-not-working-across-containers)
  - [Issue: Race conditions in distributed systems](#issue-race-conditions-in-distributed-systems)
  - [Issue: Command not found](#issue-command-not-found)

## Configuration File

The bundle configuration is defined in `config/packages/nowo_login_throttle.yaml`:

```yaml
nowo_login_throttle:
    enabled: true
    max_count_attempts: 3
    timeout: 600          # Ban period in seconds (600 = 10 minutes)
    max_count_attempts_per_ip: null  # Database: attempts per IP whatever the username (null = 5 × max_count_attempts)
    max_count_attempts_without_username: null  # Database: attempts per IP without a usable username (null = the per-IP cap; 3.13)
    username_from_passport: false    # Database: key json_login / custom authenticators on the submitted identifier (3.9)
    attempt_lock_timeout: 3          # Database: seconds an attempt waits for its IP address's lock, then fails closed (3.15)
    watch_period: 3600    # Database: part of shared limiter ID; use with repository cleanup — counting uses `timeout`
    firewall: 'main'      # Firewall name where login_throttling should be applied
    storage: 'cache'      # Storage backend: 'cache' (default) or 'database'
    rate_limiter: null    # Optional: Custom rate limiter service ID
    cache_pool: 'cache.rate_limiter'  # Cache pool for rate limiter state (only when storage=cache)
    lock_factory: null    # Optional: Lock factory service ID (only when storage=cache)
```

## Configuration Options

| Option | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | `bool` | `true` | Enable or disable login throttling |
| `max_count_attempts` | `int` | `3` | Maximum number of login attempts before throttling (maps to `max_attempts` in Symfony `login_throttling`) |
| `timeout` | `int` | `600` | Ban period in seconds (maps to `interval` in Symfony `login_throttling`, e.g., 600 = 10 minutes) |
| `max_count_attempts_per_ip` | `int\|null` | `null` | With **`storage: database`**, maximum attempts per IP address across all usernames within `timeout` (`null` = `5 × max_count_attempts`, like Symfony's default login limiter). Usernames are trimmed and lower-cased before counting. The cap counts **every** failed attempt from the IP, named or not, so failures on one account also count against other accounts behind the same IP; do not set it equal to `max_count_attempts` (keep a multiple, default 5×), or a few failures lock out everyone sharing that address (NAT, offices). It also bounds requests without a usable username unless `max_count_attempts_without_username` is set (3.13.0). |
| `max_count_attempts_without_username` | `int\|null` | `null` | With **`storage: database`** (3.13.0), maximum attempts per IP address **without a usable username** (missing, blank or unusable username in every field the bundle recognises: `_username`, `username`, `email`, also nested under `login_form`) within `timeout`. It counts only that IP's attempts without a username, so you can keep `max_count_attempts_per_ip` generous for shared IPs (NAT, offices) and still bound username-less requests tightly; the per-IP cap still applies on top. `null` = the effective per-IP cap (the behaviour before 3.13.0). Minimum `1`; a value above the effective per-IP cap (`max_count_attempts_per_ip`, or 5 × `max_count_attempts`) is a configuration error, since the cap would make it unreachable. Like `max_count_attempts`, the attempt that reaches it is refused. Failures cleared by a successful login keep their row without the username (3.11.0) and count for it too; `reset()` never clears it. Ignored with `storage: cache`: Symfony's `login_throttling` limiters have no username-less bucket. **It is not a hard bound per address.** Requests are username-less only when no field the bundle recognises (`_username`, `username`, `email`, also nested under `login_form`) holds a username. A client that sends one of those fields is keyed on the passport identifier Symfony authenticates and never counts toward this bound, so an attacker can step around it on `form_login` with a custom `username_parameter`, on custom authenticators, and on `json_login` (a urlencoded body can carry `_username`): those requests just fall back to the 3.12.0 limits (`max_count_attempts` per identifier, the per-IP cap per address). The per-IP cap remains the only hard bound per address. This option tightens honest username-less traffic; for `json_login` and custom authenticators, `username_from_passport: true` is the setting to use. **Login pages.** The IP-only status (`LoginThrottleStatusProvider::status()` / `LoginThrottleInfoService::getAttemptInfo()` without a username, e.g. on the login page before a username is typed) now reports this bound, so it can say "blocked" while named logins from the same address are still accepted. Do not disable the login form on that status alone: show it as a notice, or check the status again once the username is known. |
| `username_from_passport` | `bool` | `false` | With **`storage: database`** (all firewalls, since 3.9): when no `_username` / `username` / `email` POST field holds a username (e.g. `json_login`), key attempts on the identifier the visitor submitted (the passport `UserBadge` identifier Symfony stores on the request) instead of the IP only, like `form_login`. Never the resolved user, so it reveals nothing about which accounts exist. A request that does submit a username field is always keyed on that passport identifier, never on another POST field (REQ-SEC-006). **Leaving it off** means such requests have no bucket of their own: they are bounded by `max_count_attempts_per_ip` alone (5 × `max_count_attempts` by default), so one address gets that many attempts per `timeout`, whatever identifiers it tries. **Enabling it** gives each identifier its own `max_count_attempts` bucket, with the per-IP cap still bounding the address as a whole — tighter per account, and the setting to use for `json_login`. If the IP-only bound is too generous for your site, set `max_count_attempts_without_username` (3.13.0) rather than lowering `max_count_attempts_per_ip`, which also caps every account behind a shared IP. |
| `attempt_lock_timeout` | `int` | `3` | With **`storage: database`** (all firewalls, since 3.15): seconds an attempt that could still be let through waits for the lock of its IP address (attempts of one IP address are decided one after the other, see [HIGH-LOAD](HIGH-LOAD.md)). After that the login fails closed (`TransientStorageFailure`, before the password check). An attempt that a limit already refuses never takes the lock. A unit takes milliseconds: keep it short. Minimum `1`. |
| `conflict_response.mode` | `string` | `'bundle'` | 3.16 (REQ-RUNTIME-003): `bundle` answers a lock conflict of the attempt store on the login paths of the guarded firewalls with **409 + `Retry-After` + `CONFLICT_001`** (fails closed, the same answer whatever the account); `host` registers nothing and leaves the `TransientStorageFailure` to your own error handling. See [CONCURRENCY](CONCURRENCY.md). |
| `conflict_response.status` | `int\|null` | `null` | `409` or `503`. `null`: `nowo_transaction_doctrine.conflict_response.status` when NowoTransactionDoctrineBundle is registered, else 409. Ignored with `mode: host`. |
| `watch_period` | `int` | `3600` | With **`storage: database`**, part of the **generated rate limiter service ID** and **shared-limiter grouping** for multiple firewalls; use as the age threshold (seconds) when calling **`LoginAttemptRepository::cleanup()`** from your own task. Attempt counting uses **`timeout`**, not `watch_period`. |
| `firewall` | `string` | `'main'` | Firewall name where `login_throttling` should be applied |
| `storage` | `string` | `'cache'` | Storage backend: `'cache'` (uses Symfony cache) or `'database'` (stores in database via Doctrine ORM). See [DATABASE_STORAGE.md](DATABASE_STORAGE.md) for details. |
| `rate_limiter` | `string\|null` | `null` | Custom rate limiter service ID (optional). If not provided, Symfony will use default login throttling rate limiter, or database rate limiter if `storage=database` |
| `cache_pool` | `string` | `'cache.rate_limiter'` | Cache pool to use for storing the limiter state (only used when `storage=cache`) |
| `lock_factory` | `string\|null` | `null` | Lock factory service ID for rate limiter (optional, only used when `storage=cache`). Set to null to disable locking |

## Runtime settings (REQ-RUNTIME-004)

Runtime settings: none DB-capable; all env-only because every option is a security control (the throttle thresholds and
windows), a compile-time or bootstrap switch (whether a firewall is guarded, which storage and services exist) or a
fail-closed answer that must not need a database read. A value kept in the database could be raised by whoever can write
that table, so no throttle threshold is read from it. The bundle consumes no `nowo-tech/runtime-setting-contract`
variable and owns no secret.

| Key | Type | Default | Secret | Env-only | Why env-only |
| --- | --- | --- | --- | --- | --- |
| `enabled` (also per firewall) | bool | `true` | no | yes | **security control** and bootstrap switch: whether a firewall is throttled |
| `firewall` | string | `main` | no | yes | bootstrap switch: which firewall gets `login_throttling` in single-firewall mode |
| `firewalls` | map | `[]` | no | yes | bootstrap switch: the firewalls of the multiple-firewall mode and their own values of the keys marked "also per firewall" |
| `max_count_attempts` (also per firewall) | int (≥ 1) | `3` | no | yes | **security control**: brute-force threshold |
| `timeout` (also per firewall) | int (≥ 1, s) | `600` | no | yes | **security control**: ban period and window in which attempts are counted |
| `max_count_attempts_per_ip` (also per firewall) | int\|null (≥ 1) | `null` (5 × `max_count_attempts`) | no | yes | **security control**: cap per IP address |
| `max_count_attempts_without_username` (also per firewall) | int\|null (≥ 1) | `null` (the per-IP cap) | no | yes | **security control**: cap for attempts without a usable username; checked against the per-IP cap when the container is built |
| `watch_period` (also per firewall) | int (≥ 1, s) | `3600` | no | yes | compile-time wiring: part of the shared limiter service id in multiple-firewall mode (not in single-firewall mode); also the default age of `nowo:login-throttle:cleanup` (the first firewall's value in multiple-firewall mode, never below the longest database `timeout`), which can be set per run with `--watch-period` |
| `username_from_passport` | bool | `false` | no | yes | **security control**: which identifier an attempt is keyed on |
| `attempt_lock_timeout` | int (≥ 1, s) | `3` | no | yes | **security control**: lock wait of the attempt store; the login fails closed when it expires |
| `conflict_response.mode`, `.status` | enum / enum\|null | `bundle` / `null` (see [Configuration Options](#configuration-options)) | no | yes | **security control**: the answer to a lock conflict is the same whatever the account and must not need a database read |
| `storage` (also per firewall) | enum | `cache` | no | yes | compile-time wiring: selects the attempt store |
| `rate_limiter`, `cache_pool`, `lock_factory` (also per firewall) | string\|null / string / string\|null | `null` / `cache.rate_limiter` / `null` | no | yes | compile-time wiring: service ids, fixed when the container is built |
| `doctrine.table_prefix`, `doctrine.register_mapping` | string / bool or `auto` | `''` / `true` | no | yes | bootstrap switch: database mapping, needed before the database is read |

## How It Works

### Login Throttling

The bundle uses Symfony's native `login_throttling` feature, which:

1. **Tracks failed login attempts** per IP address and username combination
2. **Blocks further attempts** when the maximum number of attempts is reached
3. **Automatically resets** after the specified interval
4. **Uses Symfony's rate limiter** component for efficient tracking

The throttling is handled automatically by Symfony's security system - you don't need to add any code to your controllers or authentication logic.

### Rate Limiter

Symfony uses a rate limiter to track login attempts. You can:

1. **Use the default rate limiter**: Symfony automatically creates a rate limiter for login throttling
2. **Use a custom rate limiter**: Configure your own rate limiter service for more control

#### Custom Rate Limiter

To use a custom rate limiter, first create a rate limiter in `config/packages/framework.yaml`:

```yaml
framework:
    rate_limiter:
        login_throttle_limiter:
            policy: 'fixed_window'
            limit: 3
            interval: '10 minutes'
```

Then configure it in the bundle:

```yaml
nowo_login_throttle:
    rate_limiter: 'login_throttle_limiter'
    max_count_attempts: 3
    timeout: 600
```

**Note**: When using a custom rate limiter, the `max_attempts` and `interval` in `login_throttling` configuration are ignored. The rate limiter configuration takes precedence.

## Examples

### Basic Configuration

```yaml
nowo_login_throttle:
    enabled: true
    max_count_attempts: 3
    timeout: 600
    firewall: 'main'
```

### Advanced Configuration with Custom Rate Limiter

```yaml
# config/packages/framework.yaml
framework:
    rate_limiter:
        custom_login_limiter:
            policy: 'sliding_window'
            limit: 5
            interval: '15 minutes'

# config/packages/nowo_login_throttle.yaml
nowo_login_throttle:
    enabled: true
    max_count_attempts: 5
    timeout: 900
    firewall: 'main'
    rate_limiter: 'custom_login_limiter'
    cache_pool: 'cache.rate_limiter'
    lock_factory: 'lock.factory'
```

### Multiple Firewalls

The bundle supports two configuration modes:

#### Single Firewall Configuration (Simple Mode)

For a single firewall, use the simple configuration:

```yaml
nowo_login_throttle:
    enabled: true
    max_count_attempts: 3
    timeout: 600
    firewall: 'main'  # Configure for main firewall
```

#### Multiple Firewalls Configuration (Advanced Mode)

For multiple firewalls with independent throttling settings, use the `firewalls` configuration:

```yaml
nowo_login_throttle:
    firewalls:
        main:
            enabled: true
            max_count_attempts: 3
            timeout: 600
            storage: 'cache'
        api:
            enabled: true
            max_count_attempts: 5
            timeout: 300
            storage: 'database'
        admin:
            enabled: true
            max_count_attempts: 3
            timeout: 900
            storage: 'cache'
            rate_limiter: 'admin_login_limiter'  # Custom rate limiter
```

Each firewall can have:
- **Independent settings**: Different `max_count_attempts`, `timeout`, `storage`, etc.
- **Shared rate limiters**: Use the same `rate_limiter` service ID to share throttling state across firewalls
- **Different storage backends**: Mix cache and database storage for different firewalls

#### Sharing Rate Limiters Across Firewalls

To share the same rate limiter (and thus share throttling state) across multiple firewalls, use the same `rate_limiter` service ID:

```yaml
# config/packages/framework.yaml
framework:
    rate_limiter:
        shared_login_limiter:
            policy: 'fixed_window'
            limit: 5
            interval: '10 minutes'

# config/packages/nowo_login_throttle.yaml
nowo_login_throttle:
    firewalls:
        main:
            max_count_attempts: 5
            timeout: 600
            rate_limiter: 'shared_login_limiter'  # Shared limiter
        api:
            max_count_attempts: 5
            timeout: 600
            rate_limiter: 'shared_login_limiter'  # Same limiter = shared state
```

When using database storage, firewalls with the same configuration (same `max_count_attempts`, `timeout`, `watch_period`) automatically share the same rate limiter service. The bundle generates human-readable service IDs based on the configuration values:

- **Service ID Format**: `nowo_login_throttle.database_rate_limiter.shared_{max_attempts}_{timeout}s_{watch_period}s` (suffixed with `_ip{n}` when `max_count_attempts_per_ip` is set explicitly, then `_nu{n}` when `max_count_attempts_without_username` is, 3.13.0)
- **Example**: `nowo_login_throttle.database_rate_limiter.shared_5_300s_3600s` (5 attempts, 300 seconds timeout, 3600 seconds watch period)

This naming convention makes it easy to identify the configuration by looking at the service name, and ensures that firewalls with identical settings share the same rate limiter to optimize resource usage.

### Disabling Login Throttling

To disable login throttling:

```yaml
nowo_login_throttle:
    enabled: false
```

## Automatic Configuration

**Important**: The bundle does NOT automatically configure `security.yaml`. You must either:
1. Run the provided command (recommended), or
2. Manually configure `login_throttling` in `security.yaml`

After installing the bundle, run the command to automatically configure `security.yaml`:

```bash
php bin/console nowo:login-throttle:configure-security
```

This command will:
1. Read your `nowo_login_throttle.yaml` configuration
2. Add or update `login_throttling` in your `security.yaml`
3. Configure all firewalls specified in your bundle configuration (single or multiple)
4. Automatically set the correct rate limiter service IDs for database storage

**Note**: If `login_throttling` is already configured in `security.yaml`, the command will skip it unless you use the `--force` option.

### Configuration Priority

**What Symfony uses**: Symfony's security system reads `security.yaml` directly. The `login_throttling` configuration in `security.yaml` is what actually controls throttling behavior.

**What the bundle does**: The bundle configuration (`nowo_login_throttle.yaml`) is used by the command to generate/update the `login_throttling` section in `security.yaml`. The bundle itself does not read or enforce its own configuration directly.

**What happens if configurations differ**:
- If `security.yaml` has `login_throttling` configured but `nowo_login_throttle.yaml` has different values, **Symfony will use what's in `security.yaml`**.
- The bundle configuration in `nowo_login_throttle.yaml` is only used as a template by the command to update `security.yaml`.
- To sync them, run the command: `php bin/console nowo:login-throttle:configure-security --force`

**Best Practice**: Keep configurations in sync by:
1. Configuring the bundle in `nowo_login_throttle.yaml`
2. Running the command to update `security.yaml`
3. Avoid manually editing `login_throttling` in `security.yaml` (use the bundle config instead)

### Manual Configuration

If you prefer not to use the command, you can manually add the `login_throttling` configuration to your `config/packages/security.yaml`:

```yaml
security:
    firewalls:
        main:
            login_throttling:
                max_attempts: 3
                interval: '10 minutes'
                # Optional: custom rate limiter
                limiter: 'login_throttle_limiter'
                # Optional: custom cache pool
                cache_pool: 'cache.rate_limiter'
                # Optional: lock factory
                lock_factory: 'lock.factory'
```

**Important Notes on Manual Configuration**:
- When configuring manually, ensure the configuration matches `nowo_login_throttle.yaml` to avoid confusion
- For database storage, the rate limiter service IDs are automatically generated by the bundle with human-readable names based on configuration values:
  - **Format**: `nowo_login_throttle.database_rate_limiter.shared_{max_attempts}_{timeout}s_{watch_period}s`
  - **Example**: `nowo_login_throttle.database_rate_limiter.shared_5_300s_3600s` (5 attempts, 300 seconds timeout, 3600 seconds watch period)
  - This makes it easy to identify the configuration by looking at the service name
- The `interval` value is automatically converted from seconds in the bundle config to a human-readable format (e.g., `600` seconds = `'10 minutes'`)
- If you manually configure `security.yaml`, changes to `nowo_login_throttle.yaml` will not be reflected in `security.yaml` until you run the command

## Storage Backends

The bundle supports two storage backends for login attempts:

### Cache Storage (Default)

Uses Symfony's cache system (file, Redis, Memcached, etc.). This is the default and recommended for most applications:

```yaml
nowo_login_throttle:
    storage: 'cache'  # Default
    cache_pool: 'cache.rate_limiter'
```

**Benefits:**
- Very fast (~1-5ms per operation)
- Works out of the box
- No database setup required
- Best for high-traffic applications

### Database Storage

Stores login attempts in a database table using Doctrine ORM. Similar to `anyx/login-gate-bundle` with ORM storage:

```yaml
nowo_login_throttle:
    storage: 'database'
```

**Benefits:**
- Persistent storage for auditing
- Can query and analyze login attempts
- No external dependencies (Redis/Memcached)
- Better for compliance/auditing requirements

For detailed information on database storage, see [DATABASE_STORAGE.md](DATABASE_STORAGE.md).

### Table prefix (database storage)

Since 3.6 (REQ-ORM-002). Namespace the bundle-owned table when several applications share one database:

```yaml
nowo_login_throttle:
    storage: 'database'
    doctrine:
        table_prefix: 'app_'   # default '' (no prefix); letters, digits and underscores only
```

| Default | With `table_prefix: 'app_'` |
|---------|-----------------------------|
| table `login_attempts` | `app_login_attempts` |
| indexes `idx_ip_username`, `idx_created_at`, `idx_username_created_at`, `idx_ip_created_at` | `app_idx_ip_username`, `app_idx_created_at`, `app_idx_username_created_at`, `app_idx_ip_created_at` |

`Nowo\LoginThrottleBundle\Doctrine\TablePrefixListener` (Doctrine `loadClassMetadata`, registered only when the prefix is not empty) rewrites the `LoginAttempt` mapping only; host entities are never touched. Setting a prefix on an existing install renames the table: generate a migration (`doctrine:migrations:diff`) and rename instead of dropping.

The attempt windows (`countAttempts()`, `cleanup()`, retry-after of accepted attempts) use the injected `Psr\Clock\ClockInterface` when the container has one (Symfony Clock), so tests can freeze time.

### Optional entity mapping (cache storage)

Doctrine `auto_mapping` maps `src/Entity` of every bundle, so by default the `LoginAttempt` entity (and the `login_attempts` table in your schema / `doctrine:migrations:diff`) exists even when every firewall uses `storage: cache`. `doctrine.register_mapping` controls it:

```yaml
nowo_login_throttle:
    storage: 'cache'
    doctrine:
        register_mapping: auto   # true (default) | false | auto
```

| Value | Entity mapped | Notes |
|-------|---------------|-------|
| `true` (default) | Always | Previous behaviour. |
| `auto` | Only when the single-firewall `storage` or any entry of `firewalls` is `database` | Recommended for cache-only hosts. |
| `false` | Never | With `storage: database` on any firewall, alias `LoginAttemptStoreInterface` (or the deprecated `LoginAttemptRepositoryInterface`) to your own store (3.14); without one the container build fails with an `InvalidArgumentException`. |

When the entity is not mapped:

- the extension prepends `doctrine.orm.entity_managers.<manager>.mappings.NowoLoginThrottleBundle.mapping: false` on the auto-mapped entity manager (the one with `auto_mapping: true`, else `default_entity_manager`, else `default`). It does nothing when DoctrineBundle is not registered, when there is no `doctrine.orm` configuration, or when the host already declares a `NowoLoginThrottleBundle` mapping;
- `LoginAttemptRepository`, its `LoginAttemptStoreInterface` / `LoginAttemptRepositoryInterface` aliases, `DatabaseRateLimiterFactory` and `TablePrefixListener` are not registered; unless the host aliases its own store, `nowo:login-throttle:cleanup` reports that there is nothing to clean and `LoginThrottleInfoService` uses the cache-storage defaults;
- the boolean parameter `nowo_login_throttle.doctrine.mapping_enabled` (`NowoLoginThrottleExtension::MAPPING_ENABLED_PARAMETER`) is `false`.

Hosts that switch an existing install to `auto` / `false` can drop the `login_attempts` table in a migration.

## Migration from anyx/login-gate-bundle

This bundle is designed as a drop-in replacement for `anyx/login-gate-bundle`. The configuration options are compatible:

### Before (anyx/login-gate-bundle)

```yaml
# config/packages/login_gate.yaml
login_gate:
    storages: ['orm']
    options:
        max_count_attempts: 3
        timeout: 600
        watch_period: 3600
```

### After (nowo-tech/login-throttle-bundle)

**Option 1: Using Database Storage (like the old bundle)**

```yaml
# config/packages/nowo_login_throttle.yaml
nowo_login_throttle:
    enabled: true
    storage: 'database'  # Use database storage
    max_count_attempts: 3
    timeout: 600
    watch_period: 3600
    firewall: 'main'
```

**Option 2: Using Cache Storage (default, recommended for new projects)**

```yaml
# config/packages/nowo_login_throttle.yaml
nowo_login_throttle:
    enabled: true
    storage: 'cache'  # Default, uses Symfony cache
    max_count_attempts: 3
    timeout: 600
    watch_period: 3600
    firewall: 'main'
```

Then run:

```bash
php bin/console nowo:login-throttle:configure-security
```

See [DATABASE_STORAGE.md](DATABASE_STORAGE.md) for detailed information on database storage, or [MIGRATION_FROM_ANYX.md](MIGRATION_FROM_ANYX.md) for complete migration instructions.

## Best Practices

1. **Choose the right storage backend**:
   - Use `storage: 'cache'` (default) for high-traffic applications and better performance
   - Use `storage: 'database'` for auditing requirements, compliance, or when you need to query login attempts
2. **Set appropriate timeout**: Balance security with user experience (600 seconds = 10 minutes is a good default)
3. **Configure max attempts**: 3-5 attempts is usually sufficient to prevent brute force attacks
4. **Use custom rate limiter for advanced scenarios**: If you need more control, create a custom rate limiter
5. **Test throttling behavior**: Ensure throttling works correctly in your application flow
6. **Monitor failed attempts**: Consider logging failed login attempts for security monitoring
7. **Use appropriate cache pool** (when using cache storage): Use a dedicated cache pool for rate limiting to avoid conflicts
8. **Enable lock factory for high concurrency** (when using cache storage): Use lock factory if you have high concurrent login attempts
9. **Set up cleanup tasks** (when using database storage): Regularly clean up old login attempts to prevent database bloat

## Service Configuration Examples

For detailed examples of service configurations for different deployment scenarios (local development, Docker containers, Kubernetes), see [SERVICES.md](SERVICES.md).

The document includes:
- Local development configurations
- Docker container setups
- Kubernetes deployments
- Environment-specific configurations
- Advanced rate limiter configurations
- Storage comparison (File, Redis, Database, Memcached)

## Troubleshooting

### Issue: Login throttling not working

**Solution**: Ensure that:
1. The bundle is enabled (`enabled: true`)
2. `security.yaml` has `login_throttling` configured
3. Run `php bin/console nowo:login-throttle:configure-security` to configure `security.yaml`
4. Clear cache: `php bin/console cache:clear`

### Issue: Custom rate limiter not working

**Solution**: 
1. Verify the rate limiter is defined in `framework.yaml`
2. Check that the service ID matches in both configurations
3. Clear cache: `php bin/console cache:clear`
4. Verify the rate limiter service exists: `php bin/console debug:container | grep rate_limiter`

### Issue: Configuration not loading

**Solution**:
1. Clear cache: `php bin/console cache:clear`
2. Verify configuration: `php bin/console debug:config nowo_login_throttle`
3. Check file location: `config/packages/nowo_login_throttle.yaml`
4. Ensure bundle is registered in `config/bundles.php`

### Issue: Rate limiting not working across containers

**Solution**: Use a shared cache (Redis/Memcached) instead of file cache. See [SERVICES.md](SERVICES.md) for examples.

### Issue: Race conditions in distributed systems

**Solution**: Enable lock factory for Kubernetes or multiple containers:
```yaml
lock_factory: 'lock.factory'
```

### Issue: Command not found

**Solution**: 
1. Clear cache: `php bin/console cache:clear`
2. Verify bundle is installed: `composer show nowo-tech/login-throttle-bundle`
3. Check bundle is registered: `php bin/console debug:container | grep login.throttle`

