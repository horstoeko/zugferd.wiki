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
    ->setAdditionalCreatorTool('Contoso ERP 1.0')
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
    ->setAdditionalCreatorTool('Contoso ERP 1.0')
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
    ->setAdditionalCreatorTool('Contoso ERP 1.0')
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
    ->setAdditionalCreatorTool('Contoso ERP 1.0')
    ->generateDocument()
    ->saveDocument($mergeToPdf);
```


## Methods

### __construct

#### Summary

_Constructor_

#### Signature

```php
public function __construct(string $xmlDataOrFilename, string $pdfData): void;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmlDataOrFilename | string | :x: | The XML data as a string or the full qualified path to an XML-File<br/>containing the XML-data
| pdfData | string | :x: | The full filename or a string containing the binary pdf data. This<br/>is the original PDF (e.g. created by a ERP system)

### getProfileDefinitionParameter

#### Summary

_Get a parameter from profile definition_

#### Signature

```php
public function getProfileDefinitionParameter(string $parameterName): mixed;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| parameterName | string | :x: |

### generateDocument

#### Summary

_Generates the final document_

#### Signature

```php
public function generateDocument(): static;

```

### saveDocument

#### Summary

_Saves the document generated with generateDocument to a file_

#### Signature

```php
public function saveDocument(string $toFilename): static;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| toFilename | string | :x: | The full qualified filename to which the generated PDF (with attachment)<br/>is stored

### saveDocumentInline

#### Summary

_Returns the PDF as an inline file_

#### Signature

```php
public function saveDocumentInline(string $toFilename): string;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| toFilename | string | :x: |

### downloadString

#### Summary

_Returns the PDF as a string_

#### Signature

```php
public function downloadString(string $toFilename): string;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| toFilename | string | :x: |

### setAdditionalCreatorTool

#### Summary

_Sets an additional creator tool (e.g. the ERP software that called the PHP library)_

#### Signature

```php
public function setAdditionalCreatorTool(string $additionalCreatorTool): static;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| additionalCreatorTool | string | :x: | The name of the creator

### getCreatorToolName

#### Summary

_Returns the creator tool name (the PHP library, and if given also the additional creator tool)_

#### Signature

```php
public function getCreatorToolName(): string;

```

### setAttachmentRelationshipType

#### Summary

_Set the type of relationship for the XML attachment. Allowed<br/>types are 'Data', 'Alternative'_

#### Signature

```php
public function setAttachmentRelationshipType(string $relationshipType): static;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| relationshipType | string | :x: |

### getAttachmentRelationshipType

#### Summary

_Returns the relationship type for the XML attachment. This<br/>can return 'Data', 'Alternative'_

#### Signature

```php
public function getAttachmentRelationshipType(): string;

```

### setAttachmentRelationshipTypeToData

#### Summary

_Set the type of relationship for the XML attachment to "Data"_

#### Signature

```php
public function setAttachmentRelationshipTypeToData(): static;

```

### setAttachmentRelationshipTypeToAlternative

#### Summary

_Set the type of relationship for the XML attachment to "Alternative"_

#### Signature

```php
public function setAttachmentRelationshipTypeToAlternative(): static;

```

### setAttachmentRelationshipTypeToSource

#### Summary

_Set the type of relationship for the XML attachment to "Source"_

#### Signature

```php
public function setAttachmentRelationshipTypeToSource(): static;

```

### attachAdditionalFileByRealFile

#### Summary

_Attach an additional file to PDF. The file that is specified in $fullFilename<br/>must exists_

#### Signature

```php
public function attachAdditionalFileByRealFile(
  string $fullFilename,
  string $displayName = '',
  string $relationshipType = ''
): static;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| fullFilename | string | :x: |
| displayName | string | :x: |
| relationshipType | string | :x: |

### attachAdditionalFileByContent

#### Summary

_Attach an additional file to PDF by a content string_

#### Signature

```php
public function attachAdditionalFileByContent(
  string $content,
  string $filename,
  string $displayName = '',
  string $relationshipType = ''
): static;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| content | string | :x: |
| filename | string | :x: |
| displayName | string | :x: |
| relationshipType | string | :x: |
