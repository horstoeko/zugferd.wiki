<!-- omit in toc -->
## Table of contents

- [General](#general)
- [Options](#options)
  - [Returns the currently configured number of decimal places for amount fields _(Default: 2)_.](#returns-the-currently-configured-number-of-decimal-places-for-amount-fields-default-2)
  - [Set the number of decimal places for amount fields.](#set-the-number-of-decimal-places-for-amount-fields)
  - [Returns the currently configured number of decimal places for quantity fields _(Default: 2)_.](#returns-the-currently-configured-number-of-decimal-places-for-quantity-fields-default-2)
  - [Set the number of decimal places for quantity fields.](#set-the-number-of-decimal-places-for-quantity-fields)
  - [Returns the currently configured number of decimal places for percentage fields _(Default: 2)_.](#returns-the-currently-configured-number-of-decimal-places-for-percentage-fields-default-2)
  - [Set the number of decimal places for percentage fields.](#set-the-number-of-decimal-places-for-percentage-fields)
  - [Returns the currently configured number of decimal places for measure fields _(Default: 2)_.](#returns-the-currently-configured-number-of-decimal-places-for-measure-fields-default-2)
  - [Set the number of decimal places for measure fields.](#set-the-number-of-decimal-places-for-measure-fields)
  - [Returns the currently configured character for the decimal separator. \_(Default: .)](#returns-the-currently-configured-character-for-the-decimal-separator-_default-)
  - [Set the character to use as the decimal separator.](#set-the-character-to-use-as-the-decimal-separator)
  - [Returns the currently configured character for the thousands separator. _(Default: Empty)_](#returns-the-currently-configured-character-for-the-thousands-separator-default-empty)
  - [Set the character to use as the thousands separator.](#set-the-character-to-use-as-the-thousands-separator)
  - [Get the directory where the internal serializer stores it's cache. _(Default: Empty)_](#get-the-directory-where-the-internal-serializer-stores-its-cache-default-empty)
  - [Set the directory where the internal serializer stores it's cache.](#set-the-directory-where-the-internal-serializer-stores-its-cache)
- [More granular definition of decimal places](#more-granular-definition-of-decimal-places)

## General

By means of the `ZugferdSettings` class it is possible to control various options for XML and PDF generation:

## Options

### Returns the currently configured number of decimal places for amount fields _(Default: 2)_.

```php
public static function getAmountDecimals(): int
```

### Set the number of decimal places for amount fields.

```php
public static function setAmountDecimals(int $amountDecimals): void
```

### Returns the currently configured number of decimal places for quantity fields _(Default: 2)_.

```php
public static function getQuantityDecimals(): int
```

### Set the number of decimal places for quantity fields.

```php
public static function setQuantityDecimals(int $quantityDecimals): void
```

### Returns the currently configured number of decimal places for percentage fields _(Default: 2)_.

```php
public static function getPercentDecimals(): int
```

### Set the number of decimal places for percentage fields.

```php
public static function setPercentDecimals(int $percentDecimals): void
```

### Returns the currently configured number of decimal places for measure fields _(Default: 2)_.

```php
public static function getMeasureDecimals(): int
```

### Set the number of decimal places for measure fields.

```php
public static function setMeasureDecimals(int $measureDecimals): void
```

### Returns the currently configured character for the decimal separator. _(Default: .)

```php
public static function getDecimalSeparator(): string
```

### Set the character to use as the decimal separator.

```php
public static function setDecimalSeparator(string $decimalSeparator): void
```

### Returns the currently configured character for the thousands separator. _(Default: Empty)_

```php
public static function getThousandsSeparator(): string
```

### Set the character to use as the thousands separator.

```php
public static function setThousandsSeparator(string $thousandsSeparator): void
```

### Get the directory where the internal serializer stores it's cache. _(Default: Empty)_

```php
public static function getSerializerCacheDirectory(): string
```

### Set the directory where the internal serializer stores it's cache.

```php
public static function setSerializerCacheDirectory(string $serializerCacheDirectoty): void
```

## More granular definition of decimal places

It is possible to specify further different decimal places for individual node paths, for example:

```php
ZugferdSettings::addSpecialDecimalPlacesMap('/rsm:CrossIndustryInvoice/rsm:SupplyChainTradeTransaction/ram:IncludedSupplyChainTradeLineItem/ram:SpecifiedLineTradeAgreement/ram:GrossPriceProductTradePrice/ram:ChargeAmount', 5);
```

[def]: #table-of-contents