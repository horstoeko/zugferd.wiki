# horstoeko\zugferd\ZugferdSettings

Class representing the general settings

## Methods

### getAmountDecimals <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function getAmountDecimals(): int
{
}

```
Get the number of decimals to use for amount values


### setAmountDecimals <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function setAmountDecimals(int $amountDecimals): void
{
}

```
Set the number of decimals to use for amount values

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| amountDecimals | int | :x: |

### getQuantityDecimals <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function getQuantityDecimals(): int
{
}

```
Get the number of decimals to use for amount values


### setQuantityDecimals <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function setQuantityDecimals(int $quantityDecimals): void
{
}

```
Set the number of decimals to use for quantity values

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| quantityDecimals | int | :x: |

### getPercentDecimals <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function getPercentDecimals(): int
{
}

```
Get the number of decimals to use for percent values


### setPercentDecimals <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function setPercentDecimals(int $percentDecimals): void
{
}

```
Set the number of decimals to use for percent values

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| percentDecimals | int | :x: |

### getMeasureDecimals <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function getMeasureDecimals(): int
{
}

```
Get the number of decimals to use for measure values


### setMeasureDecimals <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function setMeasureDecimals(int $measureDecimals): void
{
}

```
Set the number of decimals to use for measure values

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| measureDecimals | int | :x: |

### getDecimalSeparator <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function getDecimalSeparator(): string
{
}

```
Get the decimal separator


### setDecimalSeparator <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function setDecimalSeparator(string $decimalSeparator): void
{
}

```
Set the decimal separator

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| decimalSeparator | string | :x: |

### getThousandsSeparator <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function getThousandsSeparator(): string
{
}

```
Get the thousands separator


### setThousandsSeparator <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function setThousandsSeparator(string $thousandsSeparator): void
{
}

```
Set the thousands separator

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| thousandsSeparator | string | :x: |

### getIccProfileFilename <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function getIccProfileFilename(): string
{
}

```
Get the filename of the ICC Profile


### setIccProfileFilename <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function setIccProfileFilename(string $iccProfileFilename): void
{
}

```
Set the filename of the ICC Profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| iccProfileFilename | string | :x: |

### getXmpMetaDataFilename <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function getXmpMetaDataFilename(): string
{
}

```
Get the filename for the XMP meta data


### setXmpMetaDataFilename <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function setXmpMetaDataFilename(string $xmpMetaDataFilename): void
{
}

```
Set the filename for the XMP meta data

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmpMetaDataFilename | string | :x: |

### getSpecialDecimalPlacesMaps <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function getSpecialDecimalPlacesMaps(): array
{
}

```
Returns a list of node paths which have a special number of decimal places


### getSpecialDecimalPlacesMap <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function getSpecialDecimalPlacesMap(string $nodePath, int $defaultDecimalPlaces): int
{
}

```
Get a specific map for node paths with a special number of decimal places. If not map<br/>is found then the default value is returns

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| nodePath | string | :x: |
| defaultDecimalPlaces | int | :x: |

### setSpecialDecimalPlacesMaps <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function setSpecialDecimalPlacesMaps(array $specialDecimalPlacesMaps): void
{
}

```
Update the map of node paths which have a special number of decimal places

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| specialDecimalPlacesMaps | array | :x: |

### addSpecialDecimalPlacesMap <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function addSpecialDecimalPlacesMap(string $nodePath, int $defaultDecimalPlaces): void
{
}

```
Add a new map for a node path with a special number of decimal places

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| nodePath | string | :x: |
| defaultDecimalPlaces | int | :x: |

### setUnitAmountDecimals <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function setUnitAmountDecimals(int $amountDecimals): void
{
}

```
Set the number of decimals to use for unit single amount (unit prices) values

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| amountDecimals | int | :x: |

### getRootDirectory <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function getRootDirectory(): string
{
}

```
Get root directory


### getSourceDirectory <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function getSourceDirectory(): string
{
}

```
Get the directory where all the sources are stored


### getAssetDirectory <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function getAssetDirectory(): string
{
}

```
Get the directory where all the assets are stored


### getYamlDirectory <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function getYamlDirectory(): string
{
}

```
Get the directory where all the assets are stored


### getValidationDirectory <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function getValidationDirectory(): string
{
}

```
Get the directory where all the validation files are located


### getSchemaDirectory <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function getSchemaDirectory(): string
{
}

```
Get the directory where all the schema (XSD) files are located


### getFullIccProfileFilename <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function getFullIccProfileFilename(): string
{
}

```
Get the full filename of the ICC profile to use


### getFullXmpMetaDataFilename <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function getFullXmpMetaDataFilename(): string
{
}

```
Get the full filename containg the XNP information to user

