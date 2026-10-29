## Summary

Class representing the validator against PDF files using VeraPDF.

This class requires a JAVA running setup

## Methods

### fromFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Create a ZugferdPdfValidator-Instance by an existing PDF-File_

#### Signature

```php
public static function fromFile(string $pdfFilename): horstoeko\zugferd\ZugferdPdfValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfFilename | string | :x: |

#### Returns

Returns a value of type __\ZugferdPdfValidator__

### fromContent <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Create a ZugferdPdfValidator-Instance by a given content string_

#### Signature

```php
public static function fromContent(string $pdfContent): horstoeko\zugferd\ZugferdPdfValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfContent | string | :x: |

#### Returns

Returns a value of type __\ZugferdPdfValidator__

### setPdfContent

#### Summary

_Set the PDF content to validate_

#### Signature

```php
public function setPdfContent(string $pdfContent): horstoeko\zugferd\ZugferdPdfValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfContent | string | :x: |

#### Returns

Returns a value of type __\ZugferdPdfValidator__

### setBaseDirectory

#### Summary

_Setup the base directory. In the base directory all files will be downloaded<br/>and created_

#### Signature

```php
public function setBaseDirectory(string $newBaseDirectory): horstoeko\zugferd\ZugferdPdfValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newBaseDirectory | string | :x: |

#### Returns

Returns a value of type __\ZugferdPdfValidator__

### setValidatorDownloadUrl

#### Summary

_Setup the VeraPDF validator application download url_

#### Signature

```php
public function setValidatorDownloadUrl(string $newValidatorDownloadUrl): horstoeko\zugferd\ZugferdPdfValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorDownloadUrl | string | :x: |

#### Returns

Returns a value of type __\ZugferdPdfValidator__

### setValidatorAppZipFilename

#### Summary

_Set the filename of the ZIP file which contains the validation application_

#### Signature

```php
public function setValidatorAppZipFilename(
  string $newValidatorAppZipFilename,
): horstoeko\zugferd\ZugferdPdfValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newValidatorAppZipFilename | string | :x: |

#### Returns

Returns a value of type __\ZugferdPdfValidator__

### setValidatorRuleset

#### Summary

_Set the Ruleset to use for validation._

_Allowed values are 0, 1a, 1b, 2a, 2b, 2u, 3a, 3b, 3u, 4, 4f, 4e, ua1, ua2_

#### Signature

```php
public function setValidatorRuleset(string $newVlidatorRuleset): horstoeko\zugferd\ZugferdPdfValidator
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newVlidatorRuleset | string | :x: |

#### Returns

Returns a value of type __\ZugferdPdfValidator__

### disableCleanup

#### Summary

_Disable cleanup base directory_

#### Signature

```php
public function disableCleanup(): horstoeko\zugferd\ZugferdPdfValidator
{
}

```

#### Returns

Returns a value of type __\ZugferdPdfValidator__

### enableCleanup

#### Summary

_Enable cleanup base directory_

#### Signature

```php
public function enableCleanup(): horstoeko\zugferd\ZugferdPdfValidator
{
}

```

#### Returns

Returns a value of type __\ZugferdPdfValidator__

### validate

#### Summary

_Perform validation_

#### Signature

```php
public function validate(): horstoeko\zugferd\ZugferdPdfValidator
{
}

```

#### Returns

Returns a value of type __\ZugferdPdfValidator__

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

_Returns true if __no__ validation errors are present otherwise false_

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
