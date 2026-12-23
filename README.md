# BRANDX for PHP

**vikdon/brandx 1.0.0** · PHP 8.2+ (64-bit) · 23 December 2026 · Viktor Donner

Read, validate, edit and export [BRANDX 1.0](https://github.com/vikdon/BrandX/blob/v1.0.0/spec/core.md) brand kits locally. The library includes three schemas and all 25 extension profiles. It requires DOM, JSON and zlib and has no third-party PHP runtime dependencies.

This repository packages the PHP implementation from [BRANDX SDK v1.0.0](https://github.com/vikdon/BrandX-sdk/tree/v1.0.0/php) for Composer. Report issues in the [shared SDK tracker](https://github.com/vikdon/BrandX-sdk/issues).

## Install from [Packagist](https://packagist.org/packages/vikdon/brandx)

```sh
composer require vikdon/brandx
```

Composer loads the `Vikdon\BrandX` namespace through `vendor/autoload.php`. For matching examples in other languages, see [JavaScript on npm](https://www.npmjs.com/package/@vikdon/brandx), [Python on PyPI](https://pypi.org/project/vikdon-brandx/) and the [SDK comparison](https://github.com/vikdon/BrandX-sdk#read-the-same-value-three-ways).

## Read a kit

Download the [BRANDX Core Kit](https://raw.githubusercontent.com/vikdon/BrandX-kits/v1.0.0/examples/brandx.brandx) as `brandx.brandx` next to the script in your application root.

```php
<?php
declare(strict_types=1);

use Vikdon\BrandX\Kit;

require __DIR__ . '/vendor/autoload.php';

$kit = Kit::load(__DIR__ . '/brandx.brandx');
echo $kit->brand()->name, PHP_EOL;             // BRANDX
echo $kit->color('primary')->hex, PHP_EOL;     // #FF601F
echo $kit->font('heading')->weight, PHP_EOL;   // 700
$mark = $kit->logo();                          // Original SVG bytes
```

For standalone use, keep `autoload.php`, `src/` and `schemas/` together. Load the standalone `autoload.php` in place of Composer's autoloader.

## Create and edit

```php
$kit = Kit::create('sample-studio', 'Sample Studio', 'A. Designer', '2026-12-23');
$updated = $kit->withBrand(['name' => 'Sample Works', 'revision' => '2'], '2026-12-24');
$bytes = $updated->toBytes();
$check = Kit::fromBytes($bytes);
echo $check->brand()->name;  // Sample Works
```

Load a local file with `Kit::load($path)`. Use `Kit::fromBytes($bytes)` for a binary string from another transport. Both validate before returning a kit. To assemble a kit, pass an associative array of exact payload paths to byte strings to `Kit::fromParts($parts)`. Include `core.json` and omit the generated OPC items. When `manifest.json` is absent, known 1.0 modules are inferred as optional. Supply the manifest to require a module or preserve a future version.

Call `withBrand` with a nonempty selection of `name`, `revision` and `description`. Specify the modification date as `YYYY-MM-DD`. The ID is stable. Choose the revision explicitly when the content changes. The method returns a new validated kit and preserves every other payload.

## Accessors

| Method | Result |
| --- | --- |
| `brand()`, `metadata()`, `core()`, `manifest()` | Detached JSON objects as `stdClass` |
| `extensions()`, `assets()` | Lists of descriptors or asset records including rights |
| `part($path)`, `asset($id)`, `logo($role = 'primary')` | Exact payload bytes |
| `tokens()`, `token($ref)` | Map of full references to resolved records or one associative record with `type` and `value` |
| `color($role)`, `font($role)` | Color object or family and optional weight |
| `extension($id)`, `rules($id)` | Active module or ordered list of rule objects |
| `opaque()` | List of optional extensions that were preserved without interpretation |
| `toBytes()` | Deterministic stored ZIP with regenerated OPC metadata |

For example, `$kit->token('tokens/brandx.tokens.json#brand.orange')['value']->hex` reads the project orange in the BRANDX example. The exact role names in a different kit are listed in `$kit->core()`.

## Error handling and limits

Catch `InvalidArgumentException` for failed validation and unsupported edits, `OutOfBoundsException` for missing lookups, and `RuntimeException` for local loading errors. Unsupported required modules stop import. A kit with an unknown optional module can be re-exported unchanged. Edits are blocked to protect opaque references.

The reader checks ZIP bounds, OPC metadata, JSON, tokens, asset signatures, supported module schemas and cross-references. It performs no extraction, media playback, remote fetching or rights verification. Choose file paths inside your application and set a request limit appropriate to your PHP memory allocation. Large kits require memory for both input and decoded data.

## Campaign rules

Download [Avenor Motors](https://github.com/vikdon/BrandX-kits/blob/main/examples/avenor.brandx) as `avenor.brandx` next to the script. Using the same imports and autoloader as above, read its five Brand Compliance rules.

```php
$campaign = Kit::load(__DIR__ . '/avenor.brandx');
foreach ($campaign->rules('brand-compliance') as $rule) {
    echo $rule->id, ' ', $rule->statement, PHP_EOL;
}
```

Explore the [kit collection](https://github.com/vikdon/BrandX-kits) or [open Avenor in the editor](https://brandx.vikdon.com/editor/?sample=avenor).

## Development

From a Git checkout, run the suite with the standalone loader and then with Composer.

```sh
php tests/run.php
composer install
composer test
```

The test kits live in `tests/fixtures/` in Git. Distribution archives omit tests and CI files. One fixture intentionally requires an unsupported module to check that the reader rejects it.

## License

The library, schemas and test code use the [MIT License](LICENSE). Original example material in the test kits is © 2026 Viktor Donner, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Individual assets retain their own licenses. The BRANDX kit includes the font copyright and SIL Open Font License in `assets/font-license.json`.
