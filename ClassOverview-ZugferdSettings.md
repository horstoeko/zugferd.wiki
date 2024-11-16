# horstoeko\zugferd\ZugferdSettings

## getAmountDecimals ``static``

Get the number of decimals to use for amount values

__Returns__ int


## setAmountDecimals ``static``

Set the number of decimals to use for amount values

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| amountDecimals | int | :x: |

## getQuantityDecimals ``static``

Get the number of decimals to use for amount values

__Returns__ int


## setQuantityDecimals ``static``

Set the number of decimals to use for quantity values

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| quantityDecimals | int | :x: |

## getPercentDecimals ``static``

Get the number of decimals to use for percent values

__Returns__ int


## setPercentDecimals ``static``

Set the number of decimals to use for percent values

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| percentDecimals | int | :x: |

## getMeasureDecimals ``static``

Get the number of decimals to use for measure values

__Returns__ int


## setMeasureDecimals ``static``

Set the number of decimals to use for measure values

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| measureDecimals | int | :x: |

## getDecimalSeparator ``static``

Get the decimal separator

__Returns__ string


## setDecimalSeparator ``static``

Set the decimal separator

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| decimalSeparator | string | :x: |

## getThousandsSeparator ``static``

Get the thousands separator

__Returns__ string


## setThousandsSeparator ``static``

Set the thousands separator

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| thousandsSeparator | string | :x: |

## getIccProfileFilename ``static``

Get the filename of the ICC Profile

__Returns__ string


## setIccProfileFilename ``static``

Set the filename of the ICC Profile

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| iccProfileFilename | string | :x: |

## getXmpMetaDataFilename ``static``

Get the filename for the XMP meta data

__Returns__ string


## setXmpMetaDataFilename ``static``

Set the filename for the XMP meta data

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmpMetaDataFilename | string | :x: |

## getSpecialDecimalPlacesMaps ``static``

Returns a list of node paths which have a special number of decimal places

__Returns__ array


## getSpecialDecimalPlacesMap ``static``

Get a specific map for node paths with a special number of decimal places. If not map<br/>is found then the default value is returns

__Returns__ int

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| nodePath | string | :x: |
| defaultDecimalPlaces | int | :x: |

## setSpecialDecimalPlacesMaps ``static``

Update the map of node paths which have a special number of decimal places

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| specialDecimalPlacesMaps | array | :x: |

## addSpecialDecimalPlacesMap ``static``

Add a new map for a node path with a special number of decimal places

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| nodePath | string | :x: |
| defaultDecimalPlaces | int | :x: |

## setUnitAmountDecimals ``static``

Set the number of decimals to use for unit single amount (unit prices) values

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| amountDecimals | int | :x: |

## getRootDirectory ``static``

Get root directory

__Returns__ string


## getSourceDirectory ``static``

Get the directory where all the sources are stored

__Returns__ string


## getAssetDirectory ``static``

Get the directory where all the assets are stored

__Returns__ string


## getYamlDirectory ``static``

Get the directory where all the assets are stored

__Returns__ string


## getValidationDirectory ``static``

Get the directory where all the validation files are located

__Returns__ string


## getSchemaDirectory ``static``

Get the directory where all the schema (XSD) files are located

__Returns__ string


## getFullIccProfileFilename ``static``

Get the full filename of the ICC profile to use

__Returns__ string


## getFullXmpMetaDataFilename ``static``

Get the full filename containg the XNP information to user

__Returns__ string

