# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [10.0.0] - 2026-12-24

### Changed

- `RailsMultisite::Middleware` and `RailsMultisite::ConnectionManagement.host`
  now select the site from the `Host` header and ignore `X-Forwarded-Host` and
  `Forwarded`. A proxy that rewrites `Host` must now forward the original value.

## [9.0.1] - 2026-12-22

### Fixed

- Ensure `RailsMultisite::ConnectionManagement.with_connection`,
  `RailsMultisite::ConnectionManagement.with_hostname`,
  `RailsMultisite::ConnectionManagement.each_connection`, and
  `RailsMultisite::ConnectionManagement::NullInstance#with_connection` always
  release active connections and restore the caller's database connection when
  a block exits via an exception or nonlocal return.

## [9.0.0] - 2026-08-18

### Changed

- Changed `RailsMultisite::ConnectionManagement.with_connection`,
  `RailsMultisite::ConnectionManagement.with_hostname`, and
  `RailsMultisite::ConnectionManagement.establish_connection` to raise
  `RailsMultisite::UnknownSiteError` for unknown databases or hostnames by
  default. Pass `raise_on_missing: false` to retain fallback behavior.
  `RailsMultisite::ConnectionManagement.establish_connection` now accepts
  `db:`, `host:`, and `raise_on_missing:` keyword arguments instead of a
  positional options hash.

## [8.0.0] - 2026-04-22

### Added

- Support for Rails 8.1+
- Bump minimum Ruby support to >= 3.3 since Ruby 3.2 is EOL.
- Bump minimum Rails support to >= 7.2 since Rails 7.1 is EOL.

## [7.0.0] - 2025-07-22

### Added

- Support for Rails 8.0+
- Bump minimum Ruby support to >= 3.2 since Ruby 3.1 is EOL.
- Bump minimum Rails support to >= 7.1 since Rails 7.0 is EOL.

## [6.1.0] - 2024-08-13

### Added

- Support for Rails 7.2+

## [6.0.0] - 2024-03-14

### Added

- Bump minimum Ruby support to >= 3.1 since Ruby 3.0 is EOL on 2024-03-31.

## [5.0.1] - 2024-03-12

- Small refactor of ConnectionManagement
- Drop support for Rails < 6.1

## [5.0.0] - 2023-05-31

- Add support for Rails 7.1+
- Drop support for Ruby < 3.0
- Drop support for Rails < 6.0

## [4.0.1] - 2022-01-13

- Add support for Rails 7.0+

## [4.0.0] - 2021-11-15

- Vary the encrypted/signed cookie salts per-hostname (fix for CVE-2021-41263). This update will
  cause existing cookies to be invalidated

## [3.1.0] - 2021-09-10

- Make config file path configurable via `Rails.configuration.multisite_config_path`

## [3.0.0] - 2021-03-24

- First version to support Rails 6.1 / 7
- Removed support for Ruby 2.4 which is no longer maintained

## [2.4.0] - 2020-09-15

- **ws parameter is only supported for RailsMultisite::ConnectionManagement.asset_hostname
  previously we would support this for any hostname and careful attackers could use this
  maliciously. Additionally, if **ws is used we will always strip request cookies as an
  extra security measure.

## [2.3.0] - 2020-06-10

- Allow the default connection handler to be changed.

## [2.2.2] - 2020-06-02

- Use `ActiveRecord::Base.connection_handlers` to keep track of all connection handlers.

## [2.1.2] - 2020-05-08

- Add support for `Rails.configuration.skip_multisite_middleware`, if configured railstie will avoid
  all configuration of middleware.

## [2.1.1] - 2020-03-13

- Add `current_db_hostnames` to get a listing of current db hostnames

## [2.1.0] - 2020-02-28

- When reloading, only update changed connection specs. This means that ActiveRecord can keep the existing SchemaCache for unchanged connections
- Remove support for Rails 4
- Remove support for Ruby 2.3

## [2.0.7] - 2019-04-29

- Add support for Rails 6
- Remove support for Ruby 2.2 as it is EOL

## [2.0.6] - 2019-01-23

- Fixed a bug where calling `RailsMultisite::ConnectionManagement#establish_connection`
  with a `db: default, raise_on_missing: true` would raise an error.

## [2.0.5] - YANKED

## [2.0.4] - 2018-02-12

- Fix bug where calling `RailsMultisite::ConnectionManagement.current_hostname`
  with a `default` connection would throw an undefined method error.

## [2.0.3] - yanked

- Base `RailsMultisite::ConnectionManagement.current_hostname` on `@host_spec_cache`.

## [2.0.2]

- with_connection should return result of block

## [1.1.2]

- raise error if RAILS_DB is specified yet missing

## [1.1.1]

- allows db_lookup callback for middleware, this allows you to whitelist paths in multisite

## [1.0.6]

- Revert deprecation fix because it can break multisite in subtle ways.
- Allow `db` to be passed as a symbol to `RailsMultisite::ConnectionManagement.establish_connection`.

## [1.0.5]

- Fix deprecation warnings.
