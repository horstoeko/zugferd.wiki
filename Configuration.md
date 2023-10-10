## Table of contents

- [Table of contents](#table-of-contents)
- [General](#general)
- [Options](#options)
  - [Formatting amount values](#formatting-amount-values)
  - [Formatting quantity values](#formatting-quantity-values)
  - [Formatting percentage values](#formatting-percentage-values)
  - [Other formatting parameters](#other-formatting-parameters)

## General

By means of the `ZugferdSettings` class it is possible to control various options for XML and PDF generation:

## Options

### Formatting amount values

```php
// Returns the currently configured number of decimal places for amount fields _(Default: 2)_.
public static function getAmountDecimals(): int
```

```php
// Set the number of decimal places for amount fields.
public static function setAmountDecimals(int $amountDecimals): void
```

### Formatting quantity values

```php
// Returns the currently configured number of decimal places for quantity fields _(Default: 2)_.
public static function getQuantityDecimals(): int
```

```php
// Set the number of decimal places for quantity fields.
public static function setQuantityDecimals(int $quantityDecimals): void
```

### Formatting percentage values

```php
// Returns the currently configured number of decimal places for percentage fields _(Default: 2)_.
public static function getPercentDecimals(): int
```

```php
// Set the number of decimal places for percentage fields.
public static function setPercentDecimals(int $percentDecimals): void
```

### Other formatting parameters

```php
// Returns the currently configured character for the decimal separator. _(Default: .)
public static function getDecimalSeparator(): string
```

```php
// Set the character to use as the decimal separator.
public static function setDecimalSeparator(string $decimalSeparator): void
```

```php
// Returns the currently configured character for the thousands separator. _(Default: Empty)_
public static function getThousandsSeparator(): string
```

```php
// Set the character to use as the thousands separator.
public static function setThousandsSeparator(string $thousandsSeparator): void
```
