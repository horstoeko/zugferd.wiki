# horstoeko\zugferd\ZugferdSettings

Class representing the general settings

## Methods

### getAmountDecimals <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Get the number of decimals to use for amount values

__Returns__ int


### setAmountDecimals <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Set the number of decimals to use for amount values

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| amountDecimals | int | :x: |

### getQuantityDecimals <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Get the number of decimals to use for amount values

__Returns__ int


### setQuantityDecimals <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Set the number of decimals to use for quantity values

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| quantityDecimals | int | :x: |

### getPercentDecimals <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Get the number of decimals to use for percent values

__Returns__ int


### setPercentDecimals <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Set the number of decimals to use for percent values

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| percentDecimals | int | :x: |

### getMeasureDecimals <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Get the number of decimals to use for measure values

__Returns__ int


### setMeasureDecimals <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Set the number of decimals to use for measure values

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| measureDecimals | int | :x: |

### getDecimalSeparator <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Get the decimal separator

__Returns__ string


### setDecimalSeparator <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Set the decimal separator

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| decimalSeparator | string | :x: |

### getThousandsSeparator <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Get the thousands separator

__Returns__ string


### setThousandsSeparator <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Set the thousands separator

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| thousandsSeparator | string | :x: |

### getIccProfileFilename <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Get the filename of the ICC Profile

__Returns__ string


### setIccProfileFilename <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Set the filename of the ICC Profile

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| iccProfileFilename | string | :x: |

### getXmpMetaDataFilename <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Get the filename for the XMP meta data

__Returns__ string


### setXmpMetaDataFilename <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Set the filename for the XMP meta data

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmpMetaDataFilename | string | :x: |

### getSpecialDecimalPlacesMaps <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Returns a list of node paths which have a special number of decimal places

__Returns__ array


### getSpecialDecimalPlacesMap <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Get a specific map for node paths with a special number of decimal places. If not map<br/>is found then the default value is returns

__Returns__ int

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| nodePath | string | :x: |
| defaultDecimalPlaces | int | :x: |

### setSpecialDecimalPlacesMaps <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Update the map of node paths which have a special number of decimal places

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| specialDecimalPlacesMaps | array | :x: |

### addSpecialDecimalPlacesMap <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Add a new map for a node path with a special number of decimal places

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| nodePath | string | :x: |
| defaultDecimalPlaces | int | :x: |

### setUnitAmountDecimals <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Set the number of decimals to use for unit single amount (unit prices) values

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| amountDecimals | int | :x: |

### getRootDirectory <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Get root directory

__Returns__ string


### getSourceDirectory <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Get the directory where all the sources are stored

__Returns__ string


### getAssetDirectory <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Get the directory where all the assets are stored

__Returns__ string


### getYamlDirectory <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Get the directory where all the assets are stored

__Returns__ string


### getValidationDirectory <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Get the directory where all the validation files are located

__Returns__ string


### getSchemaDirectory <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Get the directory where all the schema (XSD) files are located

__Returns__ string


### getFullIccProfileFilename <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Get the full filename of the ICC profile to use

__Returns__ string


### getFullXmpMetaDataFilename <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

Get the full filename containg the XNP information to user

__Returns__ string

