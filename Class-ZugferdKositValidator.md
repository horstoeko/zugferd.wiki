## Summary

Class representing the validator against Schematron (Kosit) for documents.

This class requires a JAVA running setup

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
public function __construct(mixed $document = null): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| document | mixed | :x: |

### fromString <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Create a KositValidator-Instance by a given content string_

#### Signature

```php
public static function fromString(string $document): horstoeko\zugferd\ZugferdKositValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| document | string | :x: |

#### Returns

Returns a value of type __\ZugferdKositValidator__

### fromZugferdDocument <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Create a KositValidator-Instance by a given ZugferdDocument (ZugferdDocumentReader, ZugferdDocumentBuilder)_

#### Signature

```php
public static function fromZugferdDocument(
  horstoeko\zugferd\ZugferdDocument $zugferdDocument,
): horstoeko\zugferd\ZugferdKositValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| zugferdDocument | horstoeko\zugferd\ZugferdDocument | :x: |

#### Returns

Returns a value of type __\ZugferdKositValidator__

### setDocument

#### Summary

_Set the ZugferdDocument instance to validate_

#### Signature

```php
public function setDocument(mixed $document): horstoeko\zugferd\ZugferdKositValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| document | mixed | :x: |

#### Returns

Returns a value of type __\ZugferdKositValidator__

### setBaseDirectory

#### Summary

_Setup the base directory. In the base directory all files will be downloaded<br/>and created_

#### Signature

```php
public function setBaseDirectory(string $newBaseDirectory): horstoeko\zugferd\ZugferdKositValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newBaseDirectory | string | :x: |

#### Returns

Returns a value of type __\ZugferdKositValidator__

### setValidatorDownloadUrl

#### Summary

_Setup the KOSIT validator application download url_

#### Signature

```php
public function setValidatorDownloadUrl(string $newValidatorDownloadUrl): horstoeko\zugferd\ZugferdKositValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorDownloadUrl | string | :x: |

#### Returns

Returns a value of type __\ZugferdKositValidator__

### setValidatorScenarioDownloadUrl

#### Summary

_Setup the KOSIT validator scenario download url_

#### Signature

```php
public function setValidatorScenarioDownloadUrl(
  string $newValidatorScenarioDownloadUrl,
): horstoeko\zugferd\ZugferdKositValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorScenarioDownloadUrl | string | :x: |

#### Returns

Returns a value of type __\ZugferdKositValidator__

### setValidatorAppZipFilename

#### Summary

_Set the filename of the ZIP file which contains the validation application_

#### Signature

```php
public function setValidatorAppZipFilename(
  string $newValidatorAppZipFilename,
): horstoeko\zugferd\ZugferdKositValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorAppZipFilename | string | :x: |

#### Returns

Returns a value of type __\ZugferdKositValidator__

### setValidatorScenarioZipFilename

#### Summary

_Set the filename of the ZIP file which contains the validation scenarios_

#### Signature

```php
public function setValidatorScenarioZipFilename(
  string $newValidatorScenarioZipFilename,
): horstoeko\zugferd\ZugferdKositValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorScenarioZipFilename | string | :x: |

#### Returns

Returns a value of type __\ZugferdKositValidator__

### setValidatorAppJarFilename

#### Summary

_Set the filename of the applications JAR_

#### Signature

```php
public function setValidatorAppJarFilename(
  string $newValidatorAppJarFilename,
): horstoeko\zugferd\ZugferdKositValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorAppJarFilename | string | :x: |

#### Returns

Returns a value of type __\ZugferdKositValidator__

### setValidatorAppScenarioFilename

#### Summary

_Set the filename of the application scenario file_

#### Signature

```php
public function setValidatorAppScenarioFilename(
  string $newValidatorAppScenarioFilename,
): horstoeko\zugferd\ZugferdKositValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorAppScenarioFilename | string | :x: |

#### Returns

Returns a value of type __\ZugferdKositValidator__

### disableCleanup

#### Summary

_Disable cleanup base directory_

#### Signature

```php
public function disableCleanup(): horstoeko\zugferd\ZugferdKositValidator
{
}

```

#### Returns

Returns a value of type __\ZugferdKositValidator__

### enableCleanup

#### Summary

_Enable cleanup base directory_

#### Signature

```php
public function enableCleanup(): horstoeko\zugferd\ZugferdKositValidator
{
}

```

#### Returns

Returns a value of type __\ZugferdKositValidator__

### disableRemoteMode

#### Summary

_Disable the usage of a remote host validation_

#### Signature

```php
public function disableRemoteMode(): horstoeko\zugferd\ZugferdKositValidator
{
}

```

#### Returns

Returns a value of type __\ZugferdKositValidator__

### enableRemoteMode

#### Summary

_Enable the usage of a remote host validation_

#### Signature

```php
public function enableRemoteMode(): horstoeko\zugferd\ZugferdKositValidator
{
}

```

#### Returns

Returns a value of type __\ZugferdKositValidator__

### setRemoteModeHost

#### Summary

_Set the hostname or the ip of the remote host where the validation application<br/>is running in daemon mode_

#### Signature

```php
public function setRemoteModeHost(string $remoteModeHost): horstoeko\zugferd\ZugferdKositValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| remoteModeHost | string | :x: |

#### Returns

Returns a value of type __\ZugferdKositValidator__

### setRemoteModePort

#### Summary

_Set the port of the remote host where the validation application<br/>is running in daemon mode_

#### Signature

```php
public function setRemoteModePort(int $remoteModePort): horstoeko\zugferd\ZugferdKositValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| remoteModePort | int | :x: |

#### Returns

Returns a value of type __\ZugferdKositValidator__

### getRemoteModeUrl

#### Summary

_Returns the full remote mode URL_

#### Signature

```php
public function getRemoteModeUrl(): string
{
}

```

#### Returns

Returns a value of type __string__

### validate

#### Summary

_Perform validation_

#### Signature

```php
public function validate(): horstoeko\zugferd\ZugferdKositValidator
{
}

```

#### Returns

Returns a value of type __\ZugferdKositValidator__

### getValidationErrors

#### Summary

_Returns an array of all validation errors_

#### Signature

```php
public function getValidationErrors(): array
{
}

```

#### Returns

Returns a value of type __array<int, string>__

### hasNoValidationErrors

#### Summary

_Returns true if the document was actually validated and __no__ validation<br/>errors are present, otherwise false._

_If the validation application never ran - for example because JAVA is missing,<br/>a required file could not be downloaded or the remote host is unreachable - this<br/>returns false, because no statement about the document can be made. Use<br/>ZugferdKositValidator::hasProcessErrors to tell such an infrastructure failure<br/>apart from a document which was really rejected._

#### Signature

```php
public function hasNoValidationErrors(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### hasValidationErrors

#### Summary

_Returns true if validation errors are present otherwise false_

#### Signature

```php
public function hasValidationErrors(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getValidationWarnings

#### Summary

_Returns an array of all validation warnings_

#### Signature

```php
public function getValidationWarnings(): array
{
}

```

#### Returns

Returns a value of type __array<int, string>__

### hasNoValidationWarnings

#### Summary

_Returns true if __no__ validation warnings are present otherwise false_

#### Signature

```php
public function hasNoValidationWarnings(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### hasValidationWarnings

#### Summary

_Returns true if validation warnings are present otherwise false_

#### Signature

```php
public function hasValidationWarnings(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getValidationInformation

#### Summary

_Returns an array of all validation information_

#### Signature

```php
public function getValidationInformation(): array
{
}

```

#### Returns

Returns a value of type __array<int, string>__

### hasNoValidationInformation

#### Summary

_Returns true if __no__ validation information are present otherwise false_

#### Signature

```php
public function hasNoValidationInformation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### hasValidationInformation

#### Summary

_Returns true if validation Information are present otherwise false_

#### Signature

```php
public function hasValidationInformation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getProcessErrors

#### Summary

_Return an array of all internal errors (such as download error or system exceptions)_

#### Signature

```php
public function getProcessErrors(): array
{
}

```

#### Returns

Returns a value of type __array<int, string>__

### hasNoProcessErrors

#### Summary

_Returns true if there are __no__ system errors (e.g. exceptions before the validation app was called)_

#### Signature

```php
public function hasNoProcessErrors(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### hasProcessErrors

#### Summary

_Returns true if there are any system errors (e.g. exceptions before the validation app was called)_

#### Signature

```php
public function hasProcessErrors(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getProcessOutput

#### Summary

_Returns an array of all messages from process system (calling external applications)_

#### Signature

```php
public function getProcessOutput(): array
{
}

```

#### Returns

Returns a value of type __array<int, string>__
