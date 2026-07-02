# AGENTS.md

Steering notes for AI agents working in this repository. For install and usage see [README.md](README.md); for dev setup, testing, and the PR process see [CONTRIBUTING.md](CONTRIBUTING.md).

## What this is

A standalone PHP library that formats street addresses into locale-specific layouts. Locale rules originate from Google's libaddressinput.

## Domain

- A locale is a two digit ISO country code (e.g. `GB`, `DE`).
- Each locale has a format string (`fmt`) stored as JSON metadata.
- An address is a set of attributes (`ADMIN_AREA`, `LOCALITY`, `RECIPIENT`, `ORGANIZATION`, `DEPENDENT_LOCALITY`, `POSTAL_CODE`, `SORTING_CODE`, `STREET_ADDRESS`, `COUNTRY`) rendered into that format string.

## Code layout

- `src/Adamlc/AddressFormat/Format.php` — the formatter; entry point for the public API and `ArrayAccess`.
- `src/Adamlc/AddressFormat/i18n/` — per-locale JSON metadata files.
- `src/Adamlc/AddressFormat/Exceptions/` — library exceptions.
- `src/Adamlc/AddressFormat/PopulateLocales.php` — regenerates the `i18n` files from the upstream data source; not part of normal runtime.
- `tests/` — PHPUnit tests.

## Conventions

- Autoloading is PSR-0 under the `Adamlc\AddressFormat` namespace (see `composer.json`).
- Code follows the PSR-2 coding standard.
- The PHP version is pinned in `composer.json` (`require.php`).

## Quality gates

- Tests: PHPUnit, configured in `phpunit.xml.dist`.
- Coding standard: PSR-2 (enforced by php_code_sniffer in `.scrutinizer.yml`).

## Hard constraints

- Adding or updating a locale means adding or editing a JSON file in `src/Adamlc/AddressFormat/i18n/`, not changing formatter logic.
- Keep the public API of `Format` stable; it is consumed by downstream packages.
- Regenerate locale data through `PopulateLocales`; do not hand-edit generated `i18n` files for routine data changes.
