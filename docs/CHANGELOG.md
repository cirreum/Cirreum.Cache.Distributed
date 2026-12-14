# Changelog

All notable changes to **Cirreum.Cache.Distributed** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

For detailed migration steps on major version bumps, see the per-version migration
guides linked at the bottom of each entry.

---

## [Unreleased]

## [1.0.23] - 2026-12-14

### Updated

- Updated NuGet packages (.NET 10.0.16 security servicing wave).

## [1.0.22] - 2026-11-29

### Updated

- Updated NuGet packages (.NET 10.0.15 servicing wave).

## [1.0.21] - 2026-10-26

### Updated

- **`Cirreum.Domain`** — `5.1.0` → `5.1.1` (re-pinned against `Cirreum.Contracts` 6.2.0, host invocations). Where referenced, **`Cirreum.Messaging.Distributed`** — `2.0.6` → `2.1.0` (envelope `Subject`).

## [1.0.20] - 2026-10-25

### Updated

- Updated NuGet packages.

## [1.0.19] - 2026-08-29

### Updated

- Updated NuGet packages.

## [1.0.18] - 2026-08-25

### Updated

- Updated NuGet packages.

## [1.0.17] - 2026-08-24

### Updated

- Updated NuGet packages.

## [1.0.16] - 2026-08-20

### Updated

- Updated NuGet packages.

## [1.0.15] - 2026-08-19

### Updated

- Updated NuGet packages.

## [1.0.14] - 2026-08-17

### Updated

- Updated NuGet packages.

## [1.0.12] - 2026-08-04

### Updated

- Updated NuGet packages (Cirreum spine 4.2.0 wave: `Cirreum.Contracts` 4.2.0 / `Cirreum.Domain` 4.2.0 and current patch releases).

## [1.0.11] - 2026-07-31

### Updated

- Updated NuGet packages (Cirreum spine 4.0.1 wave: `Cirreum.Contracts` 4.0.1 / `Cirreum.Domain` 4.0.1 / `Cirreum.Kernel` 2.0.1 / `Cirreum.AuthenticationProvider` 2.0.3).

## [1.0.10] - 2026-07-30

### Updated

- Re-pinned `Cirreum.Domain` `2.0.0` → `3.0.0` — restores operation-authorization enforcement
  (the fail-open intercept fix shipped in Domain 2.0.1/3.0.0) and adopts the `IPolicyAuthorizer`
  vocabulary; see Cirreum.Domain `MIGRATION-v3.md`.

## [1.0.9] - 2026-07-27

### Updated

- Updated NuGet packages.

## [1.0.8] - 2026-07-24

### Updated

- Updated NuGet packages.

## [1.0.7] - 2026-07-24

### Updated

- Updated NuGet packages.

## [1.0.6] - 2026-07-20

### Updated

- Updated NuGet packages.

## [1.0.5] - 2026-07-19

### Updated

- Updated NuGet packages.

## [1.0.2] - 2026-07-04

### Updated

- Updated NuGet packages.

## [1.0.1] - 2026-07-04

### Updated

- Updated NuGet packages.

## [1.0.0] - 2026-07-03

### Added

- Initial release of **Cirreum.Cache.Distributed**, the `IDistributedCache`-backed
  implementation of `ICacheService`. Supersedes the legacy `Cirreum.QueryCache.Distributed`
  package (now archived); the lineage moved to a new package id alongside the Cirreum 1.0
  foundation reset and the code-first caching model.
- `AddDistributedCacheService()` registers `DistributedCacheService` as the active
  `ICacheService` via the foundation's code-first `AddCacheService(factory)` helper — the
  registration call itself selects the provider (no `CacheProvider` enum, no
  `Cirreum:Cache:Provider` appsettings switch). Fails fast at registration time if no
  `IDistributedCache` has been registered (e.g. `AddStackExchangeRedisCache`,
  `AddSqlServerCache`, `AddDistributedMemoryCache`).
- Targets `Cirreum.Domain` 1.x and consumes the code-first cache abstractions
  (`ICacheService` / `CacheExpirationPolicy`).
- Entries with no configured expiration are bounded by a default 5-minute TTL rather than
  persisting indefinitely (`IDistributedCache` has no built-in default).
- A payload that fails to deserialize (corrupt bytes or schema drift) is evicted and
  recomputed instead of failing every read until it expires.
- Cached `Result` / `Result<T>` values round-trip correctly via the `Cirreum.Result`
  System.Text.Json converter (see ADR-0024).
- Tag-based eviction is unsupported by `IDistributedCache`: `RemoveByTagAsync` /
  `RemoveByTagsAsync` throw `NotSupportedException`.
