<!-- omit in toc -->
## Table of contents

- [General](#general)
- [Options](#options)
  - [Get the currently configured number of decimal places for amount fields](#get-the-currently-configured-number-of-decimal-places-for-amount-fields)
  - [Set the number of decimal places for amount fields](#set-the-number-of-decimal-places-for-amount-fields)
  - [Get the currently configured number of decimal places for quantity fields](#get-the-currently-configured-number-of-decimal-places-for-quantity-fields)
  - [Set the number of decimal places for quantity fields](#set-the-number-of-decimal-places-for-quantity-fields)
  - [Get the currently configured number of decimal places for percentage fields](#get-the-currently-configured-number-of-decimal-places-for-percentage-fields)
  - [Set the number of decimal places for percentage fields](#set-the-number-of-decimal-places-for-percentage-fields)
  - [Get the currently configured number of decimal places for measure fields](#get-the-currently-configured-number-of-decimal-places-for-measure-fields)
  - [Set the number of decimal places for measure fields](#set-the-number-of-decimal-places-for-measure-fields)
  - [Get the currently configured character for the decimal separator](#get-the-currently-configured-character-for-the-decimal-separator)
  - [Set the character to use as the decimal separator](#set-the-character-to-use-as-the-decimal-separator)
  - [Get the currently configured character for the thousands separator](#get-the-currently-configured-character-for-the-thousands-separator)
  - [Set the character to use as the thousands separator](#set-the-character-to-use-as-the-thousands-separator)
  - [Get the directory where the internal serializer stores it's cache](#get-the-directory-where-the-internal-serializer-stores-its-cache)
  - [Set the directory where the internal serializer stores it's cache](#set-the-directory-where-the-internal-serializer-stores-its-cache)
- [More granular definition of decimal places](#more-granular-definition-of-decimal-places)

## General

By means of the `ZugferdSettings` class it is possible to control various options for XML and PDF generation:

## Options

### Get the currently configured number of decimal places for amount fields

```php
public static function getAmountDecimals(): int
```

By default this returns: 2

### Set the number of decimal places for amount fields

```php
public static function setAmountDecimals(int $amountDecimals): void
```

### Get the currently configured number of decimal places for quantity fields

```php
public static function getQuantityDecimals(): int
```

By default this returns: 2

### Set the number of decimal places for quantity fields

```php
public static function setQuantityDecimals(int $quantityDecimals): void
```

### Get the currently configured number of decimal places for percentage fields

```php
public static function getPercentDecimals(): int
```

By default this returns: 2

### Set the number of decimal places for percentage fields

```php
public static function setPercentDecimals(int $percentDecimals): void
```

### Get the currently configured number of decimal places for measure fields

```php
public static function getMeasureDecimals(): int
```

By default this returns: 2

### Set the number of decimal places for measure fields

```php
public static function setMeasureDecimals(int $measureDecimals): void
```

### Get the currently configured character for the decimal separator

```php
public static function getDecimalSeparator(): string
```

By default this returns: . (a dot)

### Set the character to use as the decimal separator

```php
public static function setDecimalSeparator(string $decimalSeparator): void
```

### Get the currently configured character for the thousands separator

```php
public static function getThousandsSeparator(): string
```

By default this returns an empty string

### Set the character to use as the thousands separator

```php
public static function setThousandsSeparator(string $thousandsSeparator): void
```

### Get the directory where the internal serializer stores it's cache

```php
public static function getSerializerCacheDirectory(): string
```

By default this returns an empty string

### Set the directory where the internal serializer stores it's cache

```php
public static function setSerializerCacheDirectory(string $serializerCacheDirectoty): void
```

## More granular definition of decimal places

It is possible to specify further different decimal places for individual node paths, for example:

```php
ZugferdSettings::addSpecialDecimalPlacesMap('/rsm:CrossIndustryInvoice/rsm:SupplyChainTradeTransaction/ram:IncludedSupplyChainTradeLineItem/ram:SpecifiedLineTradeAgreement/ram:GrossPriceProductTradePrice/ram:ChargeAmount', 5);
```

[def]: #table-of-contents