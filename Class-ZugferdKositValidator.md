## Summary

Class representing the validator against Schematron (Kosit) for documents

## Example

### Validation of a document read by ZugferdDocumentPdfReader

```php
$kositValidator = new ZugferdKositValidator();

$document = ZugferdDocumentPdfReader::readAndGuessFromFile("/tmp/invoice.pdf");
$kositValidator->setDocument($document)->disableCleanup()->validate();

if ($kositValidator->hasValidationErrors()) {
    echo "Validation failed";
    foreach ($kositValidator->getValidationErrors() as $validationError) {
        echo " - " . $validationError . PHP_EOL;
    }
} else {
    echo "mValidation passed";
}
```

### Validation of a document read by ZugferdDocumentReader

```php
$kositValidator = new ZugferdKositValidator();

$document = ZugferdDocumentReader::readAndGuessFromFile("/tmp/factur-x.xml");
$kositValidator->setDocument($document)->disableCleanup()->validate();

if ($kositValidator->hasValidationErrors()) {
    echo "Validation failed";
    foreach ($kositValidator->getValidationErrors() as $validationError) {
        echo " - " . $validationError . PHP_EOL;
    }
} else {
    echo "mValidation passed";
}
```


## Methods

### __construct

#### Summary

_Constructor_

#### Signature

```php
public function __construct(?horstoeko\zugferd\ZugferdDocument $document = null): void;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| document | horstoeko\zugferd\ZugferdDocument | :heavy_check_mark: |

### setDocument

#### Summary

_Set the ZugferdDocument instance to validate_

#### Signature

```php
public function setDocument(horstoeko\zugferd\ZugferdDocument $document): \ZugferdKositValidator;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| document | horstoeko\zugferd\ZugferdDocument | :x: |

### setBaseDirectory

#### Summary

_Setup the base directory. In the base directory all files will be downloaded<br/>and created_

#### Signature

```php
public function setBaseDirectory(string $newBaseDirectory): \ZugferdKositValidator;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newBaseDirectory | string | :x: |

### setValidatorDownloadUrl

#### Summary

_Setup the KOSIT validator application download url_

#### Signature

```php
public function setValidatorDownloadUrl(string $newValidatorDownloadUrl): \ZugferdKositValidator;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorDownloadUrl | string | :x: |

### setValidatorScenarioDownloadUrl

#### Summary

_Setup the KOSIT validator scenario download url_

#### Signature

```php
public function setValidatorScenarioDownloadUrl(string $newValidatorScenarioDownloadUrl): \ZugferdKositValidator;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorScenarioDownloadUrl | string | :x: |

### setValidatorAppZipFilename

#### Summary

_Set the filename of the ZIP file which contains the validation application_

#### Signature

```php
public function setValidatorAppZipFilename(string $newValidatorAppZipFilename): \ZugferdKositValidator;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorAppZipFilename | string | :x: |

### setValidatorScenarioZipFilename

#### Summary

_Set the filename of the ZIP file which contains the validation scenarios_

#### Signature

```php
public function setValidatorScenarioZipFilename(string $newValidatorScenarioZipFilename): \ZugferdKositValidator;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorScenarioZipFilename | string | :x: |

### setValidatorAppJarFilename

#### Summary

_Set the filename of the applications JAR_

#### Signature

```php
public function setValidatorAppJarFilename(string $newValidatorAppJarFilename): \ZugferdKositValidator;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorAppJarFilename | string | :x: |

### setValidatorAppScenarioFilename

#### Summary

_Set the filename of the application scenario file_

#### Signature

```php
public function setValidatorAppScenarioFilename(string $newValidatorAppScenarioFilename): \ZugferdKositValidator;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorAppScenarioFilename | string | :x: |

### setFileToValidateFilename

#### Summary

_Set the filename of the file which contains the temporary xml data to validate_

#### Signature

```php
public function setFileToValidateFilename(string $newFileToValidateFilename): \ZugferdKositValidator;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newFileToValidateFilename | string | :x: |

### disableCleanup

#### Summary

_Disable cleanup base directory_

#### Signature

```php
public function disableCleanup(): \ZugferdKositValidator;

```

### enableCleanup

#### Summary

_Enable cleanup base directory_

#### Signature

```php
public function enableCleanup(): \ZugferdKositValidator;

```

### validate

#### Summary

_Perform validation_

#### Signature

```php
public function validate(): \ZugferdKositValidator;

```

### getValidationErrors

#### Summary

_Returns an array of all validation errors_

#### Signature

```php
public function getValidationErrors(): array;

```

### hasNoValidationErrors

#### Summary

_Returns true if __no__ validation errors are present otherwise false_

#### Signature

```php
public function hasNoValidationErrors(): bool;

```

### hasValidationErrors

#### Summary

_Returns true if validation errors are present otherwise false_

#### Signature

```php
public function hasValidationErrors(): bool;

```

### getValidationWarnings

#### Summary

_Returns an array of all validation warnings_

#### Signature

```php
public function getValidationWarnings(): array;

```

### hasNoValidationWarnings

#### Summary

_Returns true if __no__ validation warnings are present otherwise false_

#### Signature

```php
public function hasNoValidationWarnings(): bool;

```

### hasValidationWarnings

#### Summary

_Returns true if validation warnings are present otherwise false_

#### Signature

```php
public function hasValidationWarnings(): bool;

```

### getValidationInformation

#### Summary

_Returns an array of all validation information_

#### Signature

```php
public function getValidationInformation(): array;

```

### hasNoValidationInformation

#### Summary

_Returns true if __no__ validation information are present otherwise false_

#### Signature

```php
public function hasNoValidationInformation(): bool;

```

### hasValidationInformation

#### Summary

_Returns true if validation Information are present otherwise false_

#### Signature

```php
public function hasValidationInformation(): bool;

```

### getProcessErrors

#### Summary

_Return an array of all internal errors (such as download error or system exceptions)_

#### Signature

```php
public function getProcessErrors(): array;

```

### hasNoProcessErrors

#### Summary

_Returns true if there are __no__ system errors (e.g. exceptions before the validation app was called)_

#### Signature

```php
public function hasNoProcessErrors(): bool;

```

### hasProcessErrors

#### Summary

_Returns true if there are any system errors (e.g. exceptions before the validation app was called)_

#### Signature

```php
public function hasProcessErrors(): bool;

```

### getProcessOutput

#### Summary

_Returns an array of all messages from process system (calling external applications)_

#### Signature

```php
public function getProcessOutput(): array;

```
