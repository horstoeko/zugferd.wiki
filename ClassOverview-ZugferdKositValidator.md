# horstoeko\zugferd\ZugferdKositValidator

Class representing the validator against Schematron (Kosit) for documents

## Methods

### __construct
 : ``void``

Constructor

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| document | horstoeko\zugferd\ZugferdDocument | :heavy_check_mark: |

### setDocument
 : ``\ZugferdKositValidator``

Set the ZugferdDocument instance to validate

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| document | horstoeko\zugferd\ZugferdDocument | :x: |

### setBaseDirectory
 : ``\ZugferdKositValidator``

Setup the base directory. In the base directory all files will be downloaded<br/>and created

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newBaseDirectory | string | :x: |

### setValidatorDownloadUrl
 : ``\ZugferdKositValidator``

Setup the KOSIT validator application download url

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorDownloadUrl | string | :x: |

### setValidatorScenarioDownloadUrl
 : ``\ZugferdKositValidator``

Setup the KOSIT validator scenario download url

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorScenarioDownloadUrl | string | :x: |

### setValidatorAppZipFilename
 : ``\ZugferdKositValidator``

Set the filename of the ZIP file which contains the validation application

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorAppZipFilename | string | :x: |

### setValidatorScenarioZipFilename
 : ``\ZugferdKositValidator``

Set the filename of the ZIP file which contains the validation scenarios

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorScenarioZipFilename | string | :x: |

### setValidatorAppJarFilename
 : ``\ZugferdKositValidator``

Set the filename of the applications JAR

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorAppJarFilename | string | :x: |

### setValidatorAppScenarioFilename
 : ``\ZugferdKositValidator``

Set the filename of the application scenario file

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorAppScenarioFilename | string | :x: |

### setFileToValidateFilename
 : ``\ZugferdKositValidator``

Set the filename of the file which contains the temporary xml data to validate

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newFileToValidateFilename | string | :x: |

### disableCleanup
 : ``\ZugferdKositValidator``

Disable cleanup base directory


### enableCleanup
 : ``\ZugferdKositValidator``

Enable cleanup base directory


### validate
 : ``\ZugferdKositValidator``

Perform validation


### getValidationErrors
 : ``array``

Returns an array of all validation errors


### hasNoValidationErrors
 : ``bool``

Returns true if __no__ validation errors are present otherwise false


### hasValidationErrors
 : ``bool``

Returns true if validation errors are present otherwise false


### getValidationWarnings
 : ``array``

Returns an array of all validation warnings


### hasNoValidationWarnings
 : ``bool``

Returns true if __no__ validation warnings are present otherwise false


### hasValidationWarnings
 : ``bool``

Returns true if validation warnings are present otherwise false


### getValidationInformation
 : ``array``

Returns an array of all validation information


### hasNoValidationInformation
 : ``bool``

Returns true if __no__ validation information are present otherwise false


### hasValidationInformation
 : ``bool``

Returns true if validation Information are present otherwise false


### getProcessErrors
 : ``array``

Return an array of all internal errors (such as download error or system exceptions)


### hasNoProcessErrors
 : ``bool``

Returns true if there are __no__ system errors (e.g. exceptions before the validation app was called)


### hasProcessErrors
 : ``bool``

Returns true if there are any system errors (e.g. exceptions before the validation app was called)


### getProcessOutput
 : ``array``

Returns an array of all messages from process system (calling external applications)

