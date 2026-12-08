# Changelog

All notable changes to the LicenseFlow Ruby SDK will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.4.0](https://github.com/Lade007/seamless-ux-studio/compare/sdk-ruby-vv2.3.0...sdk-ruby/v2.4.0) (2026-12-08)


### Features

* **platform:** consolidate duplicate pages, modernize sidebar, enforce tier gating, and align CLI/SDK canonical endpoints ([e2d2d68](https://github.com/Lade007/seamless-ux-studio/commit/e2d2d68404960b9e555cb8af56379cba28ae5bb9))

## [2.4.0](https://github.com/Lade007/seamless-ux-studio/compare/sdk-ruby-vv2.3.0...sdk-ruby/v2.4.0) (2026-12-08)


### Features

* **platform:** consolidate duplicate pages, modernize sidebar, enforce tier gating, and align CLI/SDK canonical endpoints ([e2d2d68](https://github.com/Lade007/seamless-ux-studio/commit/e2d2d68404960b9e555cb8af56379cba28ae5bb9))

## [2.3.0] - 2026-10-13

### Changed
- Core calls (verify, activate, deactivate, checkout, lease status, offline, usage, entitlements, authorize) use the new canonical API addresses on api.licenseflow.dev, e.g. `/v1/licenses/verify`.
- If the gateway does not recognise a new address it falls back once to the legacy path. Self-hosted and direct backend URLs keep using legacy paths.
- Legacy paths remain supported indefinitely; no code changes are required.

## [2.2.0] - 2026-04-06

### Added - Phase 5 Enterprise Finalization
- **Entitlements**: `has_feature?` and `get_entitlement` helper methods.
- **Release Management**: `check_for_updates` and `download_artifact`.
- **Usage Credits**: `consume_credits` and `get_credits_balance`.
- **Offline Licensing**: `verify_offline_license` with Ed25519 support.

## [2.1.0] - 2026-02-17

### Added
- Environment scoping support: `environment_id` parameter now supported in all license operations
- Cache isolation between environments to prevent cross-environment cache collisions

### Changed
- Updated `verify()` method to include `environment_id` in cache key generation
- Cache key format now: `"verify:#{license_key}:#{device_id}:#{environment_id}"`
- Defaults to `'default'` environment when `environment_id` is not provided

### Technical Details
- **Breaking Change**: None - fully backward compatible
- **Migration**: No code changes required for existing implementations
- **Usage**: Pass `environment_id` parameter in method calls to scope licenses to specific environments

## [2.0.0] - Previous Release

Initial release with core license management features.
