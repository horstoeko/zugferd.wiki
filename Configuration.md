<!-- omit in toc -->
## Table of contents

- [General](#general)
- [Options](#options)
- [More granular definition of decimal places](#more-granular-definition-of-decimal-places)

## General

By means of the `ZugferdSettings` class it is possible to control various options for XML and PDF generation:

## Options

```php
public static function getAmountDecimals(): int
```

Returns the currently configured number of decimal places for amount fields _(Default: 2)_.

```php
public static function setAmountDecimals(int $amountDecimals): void
```

Set the number of decimal places for amount fields.

```php
public static function getQuantityDecimals(): int
```

Returns the currently configured number of decimal places for quantity fields _(Default: 2)_.

```php
public static function setQuantityDecimals(int $quantityDecimals): void
```

Set the number of decimal places for quantity fields.

```php
public static function getPercentDecimals(): int
```

Returns the currently configured number of decimal places for percentage fields _(Default: 2)_.

```php
public static function setPercentDecimals(int $percentDecimals): void
```

Set the number of decimal places for percentage fields.

```php
public static function getMeasureDecimals(): int
```

Returns the currently configured number of decimal places for measure fields _(Default: 2)_.

```php
public static function setMeasureDecimals(int $measureDecimals): void
```

Set the number of decimal places for measure fields.

```php
public static function getDecimalSeparator(): string
```

Returns the currently configured character for the decimal separator. _(Default: .)

```php
public static function setDecimalSeparator(string $decimalSeparator): void
```

Set the character to use as the decimal separator.

```php
public static function getThousandsSeparator(): string
```

Returns the currently configured character for the thousands separator. _(Default: Empty)_

```php
public static function setThousandsSeparator(string $thousandsSeparator): void
```

Set the character to use as the thousands separator.

```php
public static function getSerializerCacheDirectory(): string
```

Get the directory where the internal serializer stores it's cache. _(Default: Empty)_

```php
public static function setSerializerCacheDirectory(string $serializerCacheDirectoty): void
```

Set the directory where the internal serializer stores it's cache.

## More granular definition of decimal places

It is possible to specify further different decimal places for individual node paths, for example:

```php
ZugferdSettings::addSpecialDecimalPlacesMap('/rsm:CrossIndustryInvoice/rsm:SupplyChainTradeTransaction/ram:IncludedSupplyChainTradeLineItem/ram:SpecifiedLineTradeAgreement/ram:GrossPriceProductTradePrice/ram:ChargeAmount', 5);
```

[def]: #table-of-contents