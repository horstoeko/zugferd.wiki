## Summary

Class representing the facillity adding XML data from ZugferdDocumentBuilder<br/>to an existing PDF with conversion to PDF/A

## Methods

### fromPdfFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_No summary available._

#### Signature

```php
public static function fromPdfFile(
  horstoeko\zugferd\ZugferdDocumentBuilder $documentBuilder,
  string $pdfFileName,
): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentBuilder | horstoeko\zugferd\ZugferdDocumentBuilder | :x: |
| pdfFileName | string | :x: |

### fromPdfString <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_No summary available._

#### Signature

```php
public static function fromPdfString(
  horstoeko\zugferd\ZugferdDocumentBuilder $documentBuilder,
  string $pdfContent,
): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentBuilder | horstoeko\zugferd\ZugferdDocumentBuilder | :x: |
| pdfContent | string | :x: |

### __construct

#### Summary

_Constructor_

#### Signature

```php
public function __construct(horstoeko\zugferd\ZugferdDocumentBuilder $documentBuilder, string $pdfData): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentBuilder | horstoeko\zugferd\ZugferdDocumentBuilder | :x: | <br/>The instance of the document builder. Needed to get the XML data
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
