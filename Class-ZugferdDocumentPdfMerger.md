## Summary

Class representing the facillity adding existing XML data (file or data-string)<br/>to an existing PDF with conversion to PDF/A

## Methods

### __construct

#### Summary

_Constructor_

#### Signature

```php
public function __construct(string $xmlDataOrFilename, string $pdfData): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmlDataOrFilename | string | :x: | <br/>The XML data as a string or the full qualified path to an XML-File<br/>containing the XML-data
| pdfData | string | :x: | <br/>The full filename or a string containing the binary pdf data. This<br/>is the original PDF (e.g. created by a ERP system)

### setDeterministicModeEnabled

#### Summary

_Set the the deterministic mode. This mode should only be used<br/>for testing purposes_

#### Signature

```php
public function setDeterministicModeEnabled(bool $deterministicModeEnabled): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| deterministicModeEnabled | bool | :x: |

#### Returns

Returns a value of type __static__

### setAuthorTemplate

#### Summary

_Set the template for the author meta information_

#### Signature

```php
public function setAuthorTemplate(string $authorTemplate): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| authorTemplate | string | :x: |

#### Returns

Returns a value of type __static__

### setKeywordTemplate

#### Summary

_Set the template for the keyword meta information_

#### Signature

```php
public function setKeywordTemplate(string $keywordTemplate): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| keywordTemplate | string | :x: |

#### Returns

Returns a value of type __static__

### setTitleTemplate

#### Summary

_Set the template for the title meta information_

#### Signature

```php
public function setTitleTemplate(string $titleTemplate): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| titleTemplate | string | :x: |

#### Returns

Returns a value of type __static__

### setSubjectTemplate

#### Summary

_Set the template for the subject meta information_

#### Signature

```php
public function setSubjectTemplate(string $subjectTemplate): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| subjectTemplate | string | :x: |

#### Returns

Returns a value of type __static__

### setMetaInformationCallback

#### Summary

_Set the user defined callback for generating custom meta information_

#### Signature

```php
public function setMetaInformationCallback(?callable $callback = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| callback | callable | :heavy_check_mark: |

#### Returns

Returns a value of type __static__
