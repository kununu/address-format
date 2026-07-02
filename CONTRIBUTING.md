# Contributing

Thanks for contributing to this project.

## Development setup

1. Clone the repository.
2. Install dependencies:

   ```bash
   composer install
   ```

The PHP version required is pinned in `composer.json` (`require.php`).

## Testing

Run the test suite with PHPUnit:

```bash
vendor/bin/phpunit
```

The configuration lives in `phpunit.xml.dist`, and tests are in `tests/`.

If you add a new feature, add tests for it.

## Coding standard

Code must follow the PSR-2 coding standard. This is checked by php_code_sniffer as configured in `.scrutinizer.yml`.

## Locale data

Locale metadata files in `src/Adamlc/AddressFormat/i18n/` are generated from the upstream data source via `PopulateLocales`. Regenerate them rather than editing generated files by hand for routine data changes.

## Pull request process

1. Create a branch for your change.
2. Ensure the test suite passes and your code follows PSR-2.
3. Open a pull request describing the change.
