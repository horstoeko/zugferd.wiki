# horstoeko\zugferd\ZugferdDocumentPdfBuilder

Class representing the facillity adding XML data from ZugferdDocumentBuilder<br/>to an existing PDF with conversion to PDF/A

## Methods

### fromPdfFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

No summary available.

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentBuilder | horstoeko\zugferd\ZugferdDocumentBuilder | :x: |
| pdfFileName | string | :x: |

### fromPdfString <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

No summary available.

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentBuilder | horstoeko\zugferd\ZugferdDocumentBuilder | :x: |
| pdfContent | string | :x: |

### __construct

Constructor

__Returns__ void

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentBuilder | horstoeko\zugferd\ZugferdDocumentBuilder | :x: | The instance of the document builder. Needed to get the XML data
| pdfData | string | :x: | The full filename or a string containing the binary pdf data. This<br/>is the original PDF (e.g. created by a ERP system)

### generateDocument

Generates the final document

__Returns__ static


### saveDocument

Saves the document generated with generateDocument to a file

__Returns__ static

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| toFilename | string | :x: | The full qualified filename to which the generated PDF (with attachment)<br/>is stored

### saveDocumentInline

Returns the PDF as an inline file

__Returns__ string

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| toFilename | string | :x: |

### downloadString

Returns the PDF as a string

__Returns__ string

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| toFilename | string | :x: |

### setAdditionalCreatorTool

Sets an additional creator tool (e.g. the ERP software that called the PHP library)

__Returns__ static

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| additionalCreatorTool | string | :x: | The name of the creator

### getCreatorToolName

Returns the creator tool name (the PHP library, and if given also the additional creator tool)

__Returns__ string


### setAttachmentRelationshipType

Set the type of relationship for the XML attachment. Allowed<br/>types are 'Data', 'Alternative'

__Returns__ static

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| relationshipType | string | :x: |

### getAttachmentRelationshipType

Returns the relationship type for the XML attachment. This<br/>can return 'Data', 'Alternative'

__Returns__ string


### setAttachmentRelationshipTypeToData

Set the type of relationship for the XML attachment to "Data"

__Returns__ static


### setAttachmentRelationshipTypeToAlternative

Set the type of relationship for the XML attachment to "Alternative"

__Returns__ static


### setAttachmentRelationshipTypeToSource

Set the type of relationship for the XML attachment to "Source"

__Returns__ static


### attachAdditionalFileByRealFile

Attach an additional file to PDF. The file that is specified in $fullFilename<br/>must exists

__Returns__ static

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| fullFilename | string | :x: |
| displayName | string | :x: |
| relationshipType | string | :x: |

### attachAdditionalFileByContent

Attach an additional file to PDF by a content string

__Returns__ static

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| content | string | :x: |
| filename | string | :x: |
| displayName | string | :x: |
| relationshipType | string | :x: |
