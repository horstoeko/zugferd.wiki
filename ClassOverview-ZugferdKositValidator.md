# horstoeko\zugferd\ZugferdKositValidator

Class representing the validator against Schematron (Kosit) for documents

## __construct

Constructor

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| document | horstoeko\zugferd\ZugferdDocument | :heavy_check_mark: |

## setDocument

Set the ZugferdDocument instance to validate

__Returns__ \ZugferdKositValidator

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| document | horstoeko\zugferd\ZugferdDocument | :x: |

## setBaseDirectory

Setup the base directory. In the base directory all files will be downloaded<br/>and created

__Returns__ \ZugferdKositValidator

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newBaseDirectory | string | :x: |

## setValidatorDownloadUrl

Setup the KOSIT validator application download url

__Returns__ \ZugferdKositValidator

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorDownloadUrl | string | :x: |

## setValidatorScenarioDownloadUrl

Setup the KOSIT validator scenario download url

__Returns__ \ZugferdKositValidator

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorScenarioDownloadUrl | string | :x: |

## setValidatorAppZipFilename

Set the filename of the ZIP file which contains the validation application

__Returns__ \ZugferdKositValidator

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorAppZipFilename | string | :x: |

## setValidatorScenarioZipFilename

Set the filename of the ZIP file which contains the validation scenarios

__Returns__ \ZugferdKositValidator

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorScenarioZipFilename | string | :x: |

## setValidatorAppJarFilename

Set the filename of the applications JAR

__Returns__ \ZugferdKositValidator

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorAppJarFilename | string | :x: |

## setValidatorAppScenarioFilename

Set the filename of the application scenario file

__Returns__ \ZugferdKositValidator

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorAppScenarioFilename | string | :x: |

## setFileToValidateFilename

Set the filename of the file which contains the temporary xml data to validate

__Returns__ \ZugferdKositValidator

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newFileToValidateFilename | string | :x: |

## disableCleanup

Disable cleanup base directory

__Returns__ \ZugferdKositValidator


## enableCleanup

Enable cleanup base directory

__Returns__ \ZugferdKositValidator


## validate

Perform validation

__Returns__ \ZugferdKositValidator


## resolveScenatioZipFilename

Get the full filename of the archive to download which contains the Java validation application scenarios

__Returns__ string


## getValidationErrors

Returns an array of all validation errors

__Returns__ array


## hasNoValidationErrors

Returns true if __no__ validation errors are present otherwise false

__Returns__ bool


## hasValidationErrors

Returns true if validation errors are present otherwise false

__Returns__ bool


## getValidationWarnings

Returns an array of all validation warnings

__Returns__ array


## hasNoValidationWarnings

Returns true if __no__ validation warnings are present otherwise false

__Returns__ bool


## hasValidationWarnings

Returns true if validation warnings are present otherwise false

__Returns__ bool


## getValidationInformation

Returns an array of all validation information

__Returns__ array


## hasNoValidationInformation

Returns true if __no__ validation information are present otherwise false

__Returns__ bool


## hasValidationInformation

Returns true if validation Information are present otherwise false

__Returns__ bool


## getProcessErrors

Return an array of all internal errors (such as download error or system exceptions)

__Returns__ array


## hasNoProcessErrors

Returns true if there are __no__ system errors (e.g. exceptions before the validation app was called)

__Returns__ bool


## hasProcessErrors

Returns true if there are any system errors (e.g. exceptions before the validation app was called)

__Returns__ bool


## getProcessOutput

Returns an array of all messages from process system (calling external applications)

__Returns__ array

