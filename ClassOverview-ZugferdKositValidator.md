# horstoeko\zugferd\ZugferdKositValidator

Class representing the validator against Schematron (Kosit) for documents

## Methods

### __construct

#### Summary

Constructor

#### Signature

```php
public function __construct(?horstoeko\zugferd\ZugferdDocument $document = null): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| document | horstoeko\zugferd\ZugferdDocument | :heavy_check_mark: |

### setDocument

#### Summary

Set the ZugferdDocument instance to validate

#### Signature

```php
public function setDocument(horstoeko\zugferd\ZugferdDocument $document): \ZugferdKositValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| document | horstoeko\zugferd\ZugferdDocument | :x: |

### setBaseDirectory

#### Summary

Setup the base directory. In the base directory all files will be downloaded<br/>and created

#### Signature

```php
public function setBaseDirectory(string $newBaseDirectory): \ZugferdKositValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newBaseDirectory | string | :x: |

### setValidatorDownloadUrl

#### Summary

Setup the KOSIT validator application download url

#### Signature

```php
public function setValidatorDownloadUrl(string $newValidatorDownloadUrl): \ZugferdKositValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorDownloadUrl | string | :x: |

### setValidatorScenarioDownloadUrl

#### Summary

Setup the KOSIT validator scenario download url

#### Signature

```php
public function setValidatorScenarioDownloadUrl(string $newValidatorScenarioDownloadUrl): \ZugferdKositValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorScenarioDownloadUrl | string | :x: |

### setValidatorAppZipFilename

#### Summary

Set the filename of the ZIP file which contains the validation application

#### Signature

```php
public function setValidatorAppZipFilename(string $newValidatorAppZipFilename): \ZugferdKositValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorAppZipFilename | string | :x: |

### setValidatorScenarioZipFilename

#### Summary

Set the filename of the ZIP file which contains the validation scenarios

#### Signature

```php
public function setValidatorScenarioZipFilename(string $newValidatorScenarioZipFilename): \ZugferdKositValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorScenarioZipFilename | string | :x: |

### setValidatorAppJarFilename

#### Summary

Set the filename of the applications JAR

#### Signature

```php
public function setValidatorAppJarFilename(string $newValidatorAppJarFilename): \ZugferdKositValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorAppJarFilename | string | :x: |

### setValidatorAppScenarioFilename

#### Summary

Set the filename of the application scenario file

#### Signature

```php
public function setValidatorAppScenarioFilename(string $newValidatorAppScenarioFilename): \ZugferdKositValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorAppScenarioFilename | string | :x: |

### setFileToValidateFilename

#### Summary

Set the filename of the file which contains the temporary xml data to validate

#### Signature

```php
public function setFileToValidateFilename(string $newFileToValidateFilename): \ZugferdKositValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newFileToValidateFilename | string | :x: |

### disableCleanup

#### Summary

Disable cleanup base directory

#### Signature

```php
public function disableCleanup(): \ZugferdKositValidator
{
}

```

### enableCleanup

#### Summary

Enable cleanup base directory

#### Signature

```php
public function enableCleanup(): \ZugferdKositValidator
{
}

```

### validate

#### Summary

Perform validation

#### Signature

```php
public function validate(): \ZugferdKositValidator
{
}

```

### getValidationErrors

#### Summary

Returns an array of all validation errors

#### Signature

```php
public function getValidationErrors(): array
{
}

```

### hasNoValidationErrors

#### Summary

Returns true if __no__ validation errors are present otherwise false

#### Signature

```php
public function hasNoValidationErrors(): bool
{
}

```

### hasValidationErrors

#### Summary

Returns true if validation errors are present otherwise false

#### Signature

```php
public function hasValidationErrors(): bool
{
}

```

### getValidationWarnings

#### Summary

Returns an array of all validation warnings

#### Signature

```php
public function getValidationWarnings(): array
{
}

```

### hasNoValidationWarnings

#### Summary

Returns true if __no__ validation warnings are present otherwise false

#### Signature

```php
public function hasNoValidationWarnings(): bool
{
}

```

### hasValidationWarnings

#### Summary

Returns true if validation warnings are present otherwise false

#### Signature

```php
public function hasValidationWarnings(): bool
{
}

```

### getValidationInformation

#### Summary

Returns an array of all validation information

#### Signature

```php
public function getValidationInformation(): array
{
}

```

### hasNoValidationInformation

#### Summary

Returns true if __no__ validation information are present otherwise false

#### Signature

```php
public function hasNoValidationInformation(): bool
{
}

```

### hasValidationInformation

#### Summary

Returns true if validation Information are present otherwise false

#### Signature

```php
public function hasValidationInformation(): bool
{
}

```

### getProcessErrors

#### Summary

Return an array of all internal errors (such as download error or system exceptions)

#### Signature

```php
public function getProcessErrors(): array
{
}

```

### hasNoProcessErrors

#### Summary

Returns true if there are __no__ system errors (e.g. exceptions before the validation app was called)

#### Signature

```php
public function hasNoProcessErrors(): bool
{
}

```

### hasProcessErrors

#### Summary

Returns true if there are any system errors (e.g. exceptions before the validation app was called)

#### Signature

```php
public function hasProcessErrors(): bool
{
}

```

### getProcessOutput

#### Summary

Returns an array of all messages from process system (calling external applications)

#### Signature

```php
public function getProcessOutput(): array
{
}

```
