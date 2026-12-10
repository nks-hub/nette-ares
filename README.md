# Nette ARES

[![Latest Stable Version](https://poser.pugx.org/nks-hub/nette-ares/v)](https://packagist.org/packages/nks-hub/nette-ares)
[![Total Downloads](https://poser.pugx.org/nks-hub/nette-ares/downloads)](https://packagist.org/packages/nks-hub/nette-ares)
[![PHP Version](https://img.shields.io/badge/php-%3E%3D8.1-8892BF.svg)](https://php.net/)
[![Nette Version](https://img.shields.io/badge/nette-%5E3.1%20%7C%7C%20%5E4.0-blue.svg)](https://nette.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Nette DI extension for [ARES](https://ares.gov.cz/) (the Czech Administrative Register of Economic Subjects): company lookup by IČO and by name, with cached results. PHP 8.1+.

## Features

- 🔍 **Lookup by IČO** - Returns an `AresResult` with address, VAT ID (DIČ) and legal form
- 📝 **Search by name** - Returns up to `limit` (default 10) matching companies; the name needs at least 3 characters
- 💾 **Caching** - Results are cached for `cacheTtl` (default 1 month) and can be cleared per IČO
- ✅ **Activity check** - `isActive()` returns false for a dissolved, unknown or malformed IČO and throws when ARES cannot be reached
- 🔢 **IČO checksum** - `AresClient::isValidIco()` verifies the modulo 11 check digit without a network call
- 🎯 **Nette integration** - DI extension registered through `extra.nette.extensions` in `composer.json`
- 🛡️ **Strict types** - Every source file declares `strict_types=1`; result properties are typed

## Requirements

- PHP 8.1+
- Nette 3.1+ / 4.0+

## Installation

```bash
composer require nks-hub/nette-ares
```

## Configuration

Nette picks the extension up from `extra.nette.extensions` in `composer.json`. To register it manually in `config.neon`:

```neon
extensions:
    ares: NksHub\NetteAres\DI\AresExtension
```

Optional configuration:

```neon
ares:
    cacheTtl: '1 month'   # How long to cache results (default: 1 month)
```

## Usage

### Look up a company by IČO

```php
use NksHub\NetteAres\AresClient;
use NksHub\NetteAres\AresException;

class MyPresenter extends Nette\Application\UI\Presenter
{
    public function __construct(
        private AresClient $ares,
    ) {}

    public function actionDetail(string $ico): void
    {
        try {
            $result = $this->ares->findByIco($ico);

            echo $result->obchodniJmeno;      // "Asseco Central Europe, a.s."
            echo $result->ico;                 // "27074358"
            echo $result->dic;                 // "CZ27074358"
            echo $result->getStreet();         // "Budějovická 778/3a"
            echo $result->getCity();           // "Praha - Michle"
            echo $result->getFormattedPsc();   // "140 00"
            echo $result->kodStatu;            // "CZ"

        } catch (AresException $e) {
            $this->flashMessage($e->getMessage(), 'danger');
        }
    }
}
```

### Search companies by name

```php
$results = $this->ares->searchByName('Asseco', limit: 5);

foreach ($results as $result) {
    echo "{$result->obchodniJmeno} (IČO: {$result->ico})\n";
}
```

### Check whether a company is active

```php
try {
    echo $this->ares->isActive('27074358') ? 'Company is active' : 'Company is dissolved or unknown';
} catch (AresException $e) {
    echo 'ARES is unavailable, try again later';
}
```

`isActive()` returns `false` only when ARES answers that the IČO is unknown (HTTP 404), the IČO is malformed, or the company has a dissolution date. A connection failure, a timeout or an HTTP 5xx answer throws `AresException`, so an outage is never reported as a dissolved company. The "not found" exception has code `404`; other API errors carry the HTTP status code.

### Validate the IČO checksum

```php
AresClient::isValidIco('27074358'); // true
AresClient::isValidIco('27074359'); // false
```

`findByIco()` checks only the format (8 digits after padding), so it still asks ARES about numbers with a wrong check digit. Call `isValidIco()` first to reject typos without a request.

### Get the VAT ID (DIČ)

```php
$dic = $this->ares->getDic('27074358'); // "CZ27074358" or null
```

### Use in an AJAX handler (typically for forms)

```php
public function handleAresLookup(string $ico): void
{
    try {
        $result = $this->ares->findByIco($ico);
        $this->sendJson($result->toArray());
    } catch (AresException $e) {
        $this->sendJson(['error' => $e->getMessage()]);
    }
}
```

`toArray()` returns:
```php
[
    'ico'            => '27074358',
    'dic'            => 'CZ27074358',
    'company'        => 'Asseco Central Europe, a.s.',
    'street'         => 'Budějovická 778/3a',
    'city'           => 'Praha - Michle',
    'zip'            => '140 00',
    'country'        => 'CZ',
    'textovaAdresa'  => 'Budějovická 778/3a, Michle, 14000 Praha 4',
    'pravniForma'    => '121',
    'isPhysicalPerson' => false,
]
```

### Cache

Results stay cached for `cacheTtl` (default 1 month). To invalidate them:

```php
$this->ares->clearCacheByIco('27074358'); // a specific IČO
$this->ares->clearCache();                 // the whole ARES cache
```

## AresResult

| Property | Type | Description |
|---|---|---|
| `ico` | `string` | IČO (8 digits) |
| `dic` | `?string` | DIČ (format CZ + IČO) |
| `obchodniJmeno` | `string` | Business name |
| `pravniForma` | `?string` | Legal form code |
| `ulice` | `?string` | Street name |
| `cisloDomovni` | `?int` | Building number (číslo popisné) |
| `cisloOrientacni` | `?int` | Orientation number (číslo orientační) |
| `mesto` | `?string` | Municipality |
| `castObce` | `?string` | Municipality part |
| `psc` | `?int` | Postal code (PSČ) |
| `kodStatu` | `?string` | Country code |
| `textovaAdresa` | `?string` | Full address as text |
| `datumVzniku` | `?string` | Date of establishment |
| `datumZaniku` | `?string` | Date of dissolution |

Helper methods: `getStreet()`, `getCity()`, `getFormattedPsc()`, `toArray()`.

## API

The extension calls the [ARES REST API v3](https://ares.gov.cz/ekonomicke-subjekty-v-be/rest/v3/api-docs):

- `GET /ekonomicke-subjekty/{ico}`: lookup by IČO
- `POST /ekonomicke-subjekty/vyhledat`: search by name

ARES requires no authentication. Keep caching on.

## Development

Tests use [Nette Tester](https://tester.nette.org/) and mock the HTTP layer, so they run offline:

```bash
composer install
composer test
```

## Contributing

Contributions are welcome! For major changes, please open an issue first.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: description'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Support

- 📧 **Email:** dev@nks-hub.cz
- 🐛 **Bug reports:** [GitHub Issues](https://github.com/nks-hub/nette-ares/issues)
- 📖 **ARES API docs:** [ares.gov.cz](https://ares.gov.cz/ekonomicke-subjekty-v-be/rest/v3/api-docs)

## License

MIT License — see [LICENSE](LICENSE) for details.

## Star history

[![Star History Chart](https://api.star-history.com/svg?repos=nks-hub/nette-ares&type=Date)](https://www.star-history.com/?repos=nks-hub%2Fnette-ares&type=date)

---

<p align="center">
  Made with ❤️ by <a href="https://github.com/nks-hub">NKS Hub</a>
</p>
