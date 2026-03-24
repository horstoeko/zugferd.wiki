## Summary

Class representing the facillity adding existing XML data (file or data-string)<br/>to an existing PDF with conversion to PDF/A

## Example

### Example for merging an existing PDF file with an existing XML file

```php
use horstoeko\zugferd\ZugferdDocumentPdfMerger;

$existingXmlFile = "/tmp/invoice_1.xml";
$existingPdfFile = "/tmp/emptypdf.pdf";
$mergeToPdf = "/tmp/fullpdf.pdf";

if (!file_exists($existingXmlFile) || !file_exists($existingPdfFile)) {
    throw new \Exception("XML and/or PDF does not exist");
}

(new ZugferdDocumentPdfMerger($existingXmlFile, $existingPdfFile))
    ->generateDocument()
    ->saveDocument($mergeToPdf);
```

### Example for merging an existing PDF file with a string which contains the XML

```php
use horstoeko\zugferd\ZugferdDocumentPdfMerger;

$xmlString= "<xml>...</xml>";
$existingPdfFile = "/tmp/emptypdf.pdf";
$mergeToPdf = "/tmp/fullpdf.pdf";

if (!file_exists($existingPdfFile)) {
    throw new \Exception("XML and/or PDF does not exist");
}

(new ZugferdDocumentPdfMerger($xmlString, $existingPdfFile))
    ->generateDocument()
    ->saveDocument($mergeToPdf);
```

### Example for merging a string which contains a PDF with an existing XML file

```php
use horstoeko\zugferd\ZugferdDocumentPdfMerger;

$existingXmlFile = "/tmp/invoice_1.xml";
$pdfString = "%PDF-1.4.....";
$mergeToPdf = "/tmp/fullpdf.pdf";

if (!file_exists($existingXmlFile)) {
    throw new \Exception("XML and/or PDF does not exist");
}

(new ZugferdDocumentPdfMerger($existingXmlFile, $pdfString))
    ->generateDocument()
    ->saveDocument($mergeToPdf);
```

### Example for merging a string which contains a PDF with a string which contains the XML

```php
use horstoeko\zugferd\ZugferdDocumentPdfMerger;

$xmlString= "<xml>...</xml>";
$pdfString = "%PDF-1.4.....";
$mergeToPdf = "/tmp/fullpdf.pdf";

(new ZugferdDocumentPdfMerger($xmlString, $pdfString))
    ->generateDocument()
    ->saveDocument($mergeToPdf);
```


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

_Saves the generated PDF document to a file_

#### Signature

```php
public function saveDocument(string $toFilename): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| toFilename | string | :x: | The full qualified filename to which the generated PDF (with attachment)is stored

#### Returns

Returns a value of type __static__

### saveDocumentInline

#### Summary

_Starts a HTTP download of the generated PDF document_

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

_Returns the content of the generared PDF as a string_

#### Signature

```php
public function downloadString(): string
{
}

```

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
| additionalCreatorTool | string | :x: | The name of the creator

#### Returns

Returns a value of type __static__

### setAttachmentRelationshipType

#### Summary

_Set the type of relationship for the XML attachment. Allowed<br/>types are 'Data', 'Alternative' and 'Source'_

#### Signature

```php
public function setAttachmentRelationshipType(string $relationshipType): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| relationshipType | string | :x: | Type of relationship

#### Returns

Returns a value of type __static__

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
