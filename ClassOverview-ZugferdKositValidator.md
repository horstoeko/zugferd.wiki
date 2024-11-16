# horstoeko\zugferd\ZugferdKositValidator

Class representing the validator against Schematron (Kosit) for documents

## Methods

### __construct

```php
public function __construct(?horstoeko\zugferd\ZugferdDocument $document = null): void
{
}

```
Constructor

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| document | horstoeko\zugferd\ZugferdDocument | :heavy_check_mark: |

### setDocument

```php
public function setDocument(horstoeko\zugferd\ZugferdDocument $document): \ZugferdKositValidator
{
}

```
Set the ZugferdDocument instance to validate

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| document | horstoeko\zugferd\ZugferdDocument | :x: |

### setBaseDirectory

```php
public function setBaseDirectory(string $newBaseDirectory): \ZugferdKositValidator
{
}

```
Setup the base directory. In the base directory all files will be downloaded<br/>and created

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newBaseDirectory | string | :x: |

### setValidatorDownloadUrl

```php
public function setValidatorDownloadUrl(string $newValidatorDownloadUrl): \ZugferdKositValidator
{
}

```
Setup the KOSIT validator application download url

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorDownloadUrl | string | :x: |

### setValidatorScenarioDownloadUrl

```php
public function setValidatorScenarioDownloadUrl(string $newValidatorScenarioDownloadUrl): \ZugferdKositValidator
{
}

```
Setup the KOSIT validator scenario download url

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorScenarioDownloadUrl | string | :x: |

### setValidatorAppZipFilename

```php
public function setValidatorAppZipFilename(string $newValidatorAppZipFilename): \ZugferdKositValidator
{
}

```
Set the filename of the ZIP file which contains the validation application

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorAppZipFilename | string | :x: |

### setValidatorScenarioZipFilename

```php
public function setValidatorScenarioZipFilename(string $newValidatorScenarioZipFilename): \ZugferdKositValidator
{
}

```
Set the filename of the ZIP file which contains the validation scenarios

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorScenarioZipFilename | string | :x: |

### setValidatorAppJarFilename

```php
public function setValidatorAppJarFilename(string $newValidatorAppJarFilename): \ZugferdKositValidator
{
}

```
Set the filename of the applications JAR

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorAppJarFilename | string | :x: |

### setValidatorAppScenarioFilename

```php
public function setValidatorAppScenarioFilename(string $newValidatorAppScenarioFilename): \ZugferdKositValidator
{
}

```
Set the filename of the application scenario file

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorAppScenarioFilename | string | :x: |

### setFileToValidateFilename

```php
public function setFileToValidateFilename(string $newFileToValidateFilename): \ZugferdKositValidator
{
}

```
Set the filename of the file which contains the temporary xml data to validate

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newFileToValidateFilename | string | :x: |

### disableCleanup

```php
public function disableCleanup(): \ZugferdKositValidator
{
}

```
Disable cleanup base directory


### enableCleanup

```php
public function enableCleanup(): \ZugferdKositValidator
{
}

```
Enable cleanup base directory


### validate

```php
public function validate(): \ZugferdKositValidator
{
}

```
Perform validation


### getValidationErrors

```php
public function getValidationErrors(): array
{
}

```
Returns an array of all validation errors


### hasNoValidationErrors

```php
public function hasNoValidationErrors(): bool
{
}

```
Returns true if __no__ validation errors are present otherwise false


### hasValidationErrors

```php
public function hasValidationErrors(): bool
{
}

```
Returns true if validation errors are present otherwise false


### getValidationWarnings

```php
public function getValidationWarnings(): array
{
}

```
Returns an array of all validation warnings


### hasNoValidationWarnings

```php
public function hasNoValidationWarnings(): bool
{
}

```
Returns true if __no__ validation warnings are present otherwise false


### hasValidationWarnings

```php
public function hasValidationWarnings(): bool
{
}

```
Returns true if validation warnings are present otherwise false


### getValidationInformation

```php
public function getValidationInformation(): array
{
}

```
Returns an array of all validation information


### hasNoValidationInformation

```php
public function hasNoValidationInformation(): bool
{
}

```
Returns true if __no__ validation information are present otherwise false


### hasValidationInformation

```php
public function hasValidationInformation(): bool
{
}

```
Returns true if validation Information are present otherwise false


### getProcessErrors

```php
public function getProcessErrors(): array
{
}

```
Return an array of all internal errors (such as download error or system exceptions)


### hasNoProcessErrors

```php
public function hasNoProcessErrors(): bool
{
}

```
Returns true if there are __no__ system errors (e.g. exceptions before the validation app was called)


### hasProcessErrors

```php
public function hasProcessErrors(): bool
{
}

```
Returns true if there are any system errors (e.g. exceptions before the validation app was called)


### getProcessOutput

```php
public function getProcessOutput(): array
{
}

```
Returns an array of all messages from process system (calling external applications)

