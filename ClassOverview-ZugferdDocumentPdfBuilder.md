# horstoeko\zugferd\ZugferdDocumentPdfBuilder

Class representing the facillity adding XML data from ZugferdDocumentBuilder<br/>to an existing PDF with conversion to PDF/A

## Methods

### fromPdfFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

No summary available.

#### Signature

```php
public static function fromPdfFile(
	horstoeko\zugferd\ZugferdDocumentBuilder $documentBuilder,
	string $pdfFileName
): void {
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentBuilder | horstoeko\zugferd\ZugferdDocumentBuilder | :x: |
| pdfFileName | string | :x: |

### fromPdfString <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

No summary available.

#### Signature

```php
public static function fromPdfString(
	horstoeko\zugferd\ZugferdDocumentBuilder $documentBuilder,
	string $pdfContent
): void {
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentBuilder | horstoeko\zugferd\ZugferdDocumentBuilder | :x: |
| pdfContent | string | :x: |

### __construct

#### Summary

Constructor

#### Signature

```php
public function __construct(horstoeko\zugferd\ZugferdDocumentBuilder $documentBuilder, string $pdfData): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentBuilder | horstoeko\zugferd\ZugferdDocumentBuilder | :x: | The instance of the document builder. Needed to get the XML data
| pdfData | string | :x: | The full filename or a string containing the binary pdf data. This<br/>is the original PDF (e.g. created by a ERP system)

### generateDocument

#### Summary

Generates the final document

#### Signature

```php
public function generateDocument(): static
{
}

```

### saveDocument

#### Summary

Saves the document generated with generateDocument to a file

#### Signature

```php
public function saveDocument(string $toFilename): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| toFilename | string | :x: | The full qualified filename to which the generated PDF (with attachment)<br/>is stored

### saveDocumentInline

#### Summary

Returns the PDF as an inline file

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

### downloadString

#### Summary

Returns the PDF as a string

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

### setAdditionalCreatorTool

#### Summary

Sets an additional creator tool (e.g. the ERP software that called the PHP library)

#### Signature

```php
public function setAdditionalCreatorTool(string $additionalCreatorTool): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| additionalCreatorTool | string | :x: | The name of the creator

### getCreatorToolName

#### Summary

Returns the creator tool name (the PHP library, and if given also the additional creator tool)

#### Signature

```php
public function getCreatorToolName(): string
{
}

```

### setAttachmentRelationshipType

#### Summary

Set the type of relationship for the XML attachment. Allowed<br/>types are 'Data', 'Alternative'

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

### getAttachmentRelationshipType

#### Summary

Returns the relationship type for the XML attachment. This<br/>can return 'Data', 'Alternative'

#### Signature

```php
public function getAttachmentRelationshipType(): string
{
}

```

### setAttachmentRelationshipTypeToData

#### Summary

Set the type of relationship for the XML attachment to "Data"

#### Signature

```php
public function setAttachmentRelationshipTypeToData(): static
{
}

```

### setAttachmentRelationshipTypeToAlternative

#### Summary

Set the type of relationship for the XML attachment to "Alternative"

#### Signature

```php
public function setAttachmentRelationshipTypeToAlternative(): static
{
}

```

### setAttachmentRelationshipTypeToSource

#### Summary

Set the type of relationship for the XML attachment to "Source"

#### Signature

```php
public function setAttachmentRelationshipTypeToSource(): static
{
}

```

### attachAdditionalFileByRealFile

#### Summary

Attach an additional file to PDF. The file that is specified in $fullFilename<br/>must exists

#### Signature

```php
public function attachAdditionalFileByRealFile(
	string $fullFilename,
	string $displayName = '',
	string $relationshipType = ''
): static {
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| fullFilename | string | :x: |
| displayName | string | :x: |
| relationshipType | string | :x: |

### attachAdditionalFileByContent

#### Summary

Attach an additional file to PDF by a content string

#### Signature

```php
public function attachAdditionalFileByContent(
	string $content,
	string $filename,
	string $displayName = '',
	string $relationshipType = ''
): static {
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| content | string | :x: |
| filename | string | :x: |
| displayName | string | :x: |
| relationshipType | string | :x: |
