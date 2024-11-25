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

### generateDocument

#### Summary

_Generates the final document_

#### Signature

```php
public function generateDocument(): static
{
}

```

#### Returns

Returns a value of type __static__

### saveDocument

#### Summary

_Saves the document generated with generateDocument to a file_

#### Signature

```php
public function saveDocument(string $toFilename): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| toFilename | string | :x: | <br/>The full qualified filename to which the generated PDF (with attachment)<br/>is stored

#### Returns

Returns a value of type __static__

### saveDocumentInline

#### Summary

_Returns the PDF as an inline file_

#### Signature

```php
public function saveDocumentInline(string $toFilename): string
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| toFilename | string | :x: |

#### Returns

Returns a value of type __string__

### downloadString

#### Summary

_Returns the PDF as a string_

#### Signature

```php
public function downloadString(string $toFilename): string
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| toFilename | string | :x: |

#### Returns

Returns a value of type __string__

### setAdditionalCreatorTool

#### Summary

_Sets an additional creator tool (e.g. the ERP software that called the PHP library)_

#### Signature

```php
public function setAdditionalCreatorTool(string $additionalCreatorTool): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| additionalCreatorTool | string | :x: | <br/>The name of the creator

#### Returns

Returns a value of type __static__

### getCreatorToolName

#### Summary

_Returns the creator tool name (the PHP library, and if given also the additional creator tool)_

#### Signature

```php
public function getCreatorToolName(): string
{
}

```

#### Returns

Returns a value of type __string__

### setAttachmentRelationshipType

#### Summary

_Set the type of relationship for the XML attachment. Allowed<br/>types are 'Data', 'Alternative'_

#### Signature

```php
public function setAttachmentRelationshipType(string $relationshipType): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| relationshipType | string | :x: |

#### Returns

Returns a value of type __static__

### getAttachmentRelationshipType

#### Summary

_Returns the relationship type for the XML attachment. This<br/>can return 'Data', 'Alternative'_

#### Signature

```php
public function getAttachmentRelationshipType(): string
{
}

```

#### Returns

Returns a value of type __string__

### setAttachmentRelationshipTypeToData

#### Summary

_Set the type of relationship for the XML attachment to "Data"_

#### Signature

```php
public function setAttachmentRelationshipTypeToData(): static
{
}

```

#### Returns

Returns a value of type __static__

### setAttachmentRelationshipTypeToAlternative

#### Summary

_Set the type of relationship for the XML attachment to "Alternative"_

#### Signature

```php
public function setAttachmentRelationshipTypeToAlternative(): static
{
}

```

#### Returns

Returns a value of type __static__

### setAttachmentRelationshipTypeToSource

#### Summary

_Set the type of relationship for the XML attachment to "Source"_

#### Signature

```php
public function setAttachmentRelationshipTypeToSource(): static
{
}

```

#### Returns

Returns a value of type __static__

### attachAdditionalFileByRealFile

#### Summary

_Attach an additional file to PDF. The file that is specified in $fullFilename<br/>must exists_

#### Signature

```php
public function attachAdditionalFileByRealFile(
  string $fullFilename,
  string $displayName = '',
  string $relationshipType = '',
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| fullFilename | string | :x: |
| displayName | string | :x: |
| relationshipType | string | :x: |

#### Returns

Returns a value of type __static__

### attachAdditionalFileByContent

#### Summary

_Attach an additional file to PDF by a content string_

#### Signature

```php
public function attachAdditionalFileByContent(
  string $content,
  string $filename,
  string $displayName = '',
  string $relationshipType = '',
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| content | string | :x: |
| filename | string | :x: |
| displayName | string | :x: |
| relationshipType | string | :x: |

#### Returns

Returns a value of type __static__
