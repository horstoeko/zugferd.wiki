# horstoeko\zugferd\ZugferdSettings

## getAmountDecimals

Get the number of decimals to use for amount values

__Returns__ int


## setAmountDecimals

Set the number of decimals to use for amount values

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| amountDecimals | int | :x: | 

## getQuantityDecimals

Get the number of decimals to use for amount values

__Returns__ int


## setQuantityDecimals

Set the number of decimals to use for quantity values

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| quantityDecimals | int | :x: | 

## getPercentDecimals

Get the number of decimals to use for percent values

__Returns__ int


## setPercentDecimals

Set the number of decimals to use for percent values

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| percentDecimals | int | :x: | 

## getMeasureDecimals

Get the number of decimals to use for measure values

__Returns__ int


## setMeasureDecimals

Set the number of decimals to use for measure values

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| measureDecimals | int | :x: | 

## getDecimalSeparator

Get the decimal separator

__Returns__ string


## setDecimalSeparator

Set the decimal separator

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| decimalSeparator | string | :x: | 

## getThousandsSeparator

Get the thousands separator

__Returns__ string


## setThousandsSeparator

Set the thousands separator

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| thousandsSeparator | string | :x: | 

## getIccProfileFilename

Get the filename of the ICC Profile

__Returns__ string


## setIccProfileFilename

Set the filename of the ICC Profile

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| iccProfileFilename | string | :x: | 

## getXmpMetaDataFilename

Get the filename for the XMP meta data

__Returns__ string


## setXmpMetaDataFilename

Set the filename for the XMP meta data

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmpMetaDataFilename | string | :x: | 

## getSpecialDecimalPlacesMaps

Returns a list of node paths which have a special number of decimal places

__Returns__ array


## getSpecialDecimalPlacesMap

Get a specific map for node paths with a special number of decimal places. If not map is found then the default value is returns

__Returns__ int

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| nodePath | string | :x: | 
| defaultDecimalPlaces | int | :x: | 

## setSpecialDecimalPlacesMaps

Update the map of node paths which have a special number of decimal places

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| specialDecimalPlacesMaps | array | :x: | 

## addSpecialDecimalPlacesMap

Add a new map for a node path with a special number of decimal places

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| nodePath | string | :x: | 
| defaultDecimalPlaces | int | :x: | 

## setUnitAmountDecimals

Set the number of decimals to use for unit single amount (unit prices) values

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| amountDecimals | int | :x: | 

## getRootDirectory

Get root directory

__Returns__ string


## getSourceDirectory

Get the directory where all the sources are stored

__Returns__ string


## getAssetDirectory

Get the directory where all the assets are stored

__Returns__ string


## getYamlDirectory

Get the directory where all the assets are stored

__Returns__ string


## getValidationDirectory

Get the directory where all the validation files are located

__Returns__ string


## getSchemaDirectory

Get the directory where all the schema (XSD) files are located

__Returns__ string


## getFullIccProfileFilename

Get the full filename of the ICC profile to use

__Returns__ string


## getFullXmpMetaDataFilename

Get the full filename containg the XNP information to user

__Returns__ string

