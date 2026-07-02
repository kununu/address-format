# Address Format

[![Software License](https://img.shields.io/badge/license-MIT-brightgreen.svg?style=flat-square)](LICENSE)

A PHP library to parse street addresses into localized formats. The address formats are based on the data supplied by Google's libaddressinput.

## Installation

Install as a Composer package:

```bash
composer require adamlc/address-format
```

## Usage

```php
// Create an address formatter instance
$address_formatter = new Adamlc\AddressFormat\Format;

// Set a locale using a two digit ISO country code
$address_formatter->setLocale('GB');

// Set the address parts / attributes
$address_formatter['ADMIN_AREA'] = 'London';
$address_formatter['LOCALITY'] = 'Greenwich';
$address_formatter['RECIPIENT'] = 'Joe Bloggs';
$address_formatter['ORGANIZATION'] = 'Novotel London';
$address_formatter['POSTAL_CODE'] = 'SE10 8JA';
$address_formatter['STREET_ADDRESS'] = '173-185 Greenwich High Road';
$address_formatter['COUNTRY'] = 'United Kingdom';

// Get the address in localised format
$html = true; // Optional - return the address with HTML <br> instead of \n new lines

echo $address_formatter->formatAddress($html);
```

The above code produces:

```
Joe Bloggs
Novotel London
173-185 Greenwich High Road
Greenwich
London
SE10 8JA
```

Attributes can also be set and read through the `setAttribute()` / `getAttribute()` methods, cleared with `clearAttributes()`, and the ordered fields for the current locale retrieved with `validAddressPieces()`.

The locale metadata lives in `src/Adamlc/AddressFormat/i18n`.

The following attributes are available:

- `ADMIN_AREA`
- `LOCALITY`
- `RECIPIENT`
- `ORGANIZATION`
- `DEPENDENT_LOCALITY`
- `POSTAL_CODE`
- `SORTING_CODE`
- `STREET_ADDRESS`
- `COUNTRY`

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development setup, testing, and the pull request process.
