# horstoeko\zugferd\ZugferdDocumentPdfMerger

Class representing the facillity adding existing XML data (file or data-string)<br/>to an existing PDF with conversion to PDF/A

## Methods

### __construct
 : ``void``

Constructor

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmlDataOrFilename | string | :x: | The XML data as a string or the full qualified path to an XML-File<br/>containing the XML-data
| pdfData | string | :x: | The full filename or a string containing the binary pdf data. This<br/>is the original PDF (e.g. created by a ERP system)

### getProfileDefinitionParameter
 : ``mixed``

Get a parameter from profile definition

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| parameterName | string | :x: |

### generateDocument
 : ``static``

Generates the final document


### saveDocument
 : ``static``

Saves the document generated with generateDocument to a file

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| toFilename | string | :x: | The full qualified filename to which the generated PDF (with attachment)<br/>is stored

### saveDocumentInline
 : ``string``

Returns the PDF as an inline file

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| toFilename | string | :x: |

### downloadString
 : ``string``

Returns the PDF as a string

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| toFilename | string | :x: |

### setAdditionalCreatorTool
 : ``static``

Sets an additional creator tool (e.g. the ERP software that called the PHP library)

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| additionalCreatorTool | string | :x: | The name of the creator

### getCreatorToolName
 : ``string``

Returns the creator tool name (the PHP library, and if given also the additional creator tool)


### setAttachmentRelationshipType
 : ``static``

Set the type of relationship for the XML attachment. Allowed<br/>types are 'Data', 'Alternative'

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| relationshipType | string | :x: |

### getAttachmentRelationshipType
 : ``string``

Returns the relationship type for the XML attachment. This<br/>can return 'Data', 'Alternative'


### setAttachmentRelationshipTypeToData
 : ``static``

Set the type of relationship for the XML attachment to "Data"


### setAttachmentRelationshipTypeToAlternative
 : ``static``

Set the type of relationship for the XML attachment to "Alternative"


### setAttachmentRelationshipTypeToSource
 : ``static``

Set the type of relationship for the XML attachment to "Source"


### attachAdditionalFileByRealFile
 : ``static``

Attach an additional file to PDF. The file that is specified in $fullFilename<br/>must exists

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| fullFilename | string | :x: |
| displayName | string | :x: |
| relationshipType | string | :x: |

### attachAdditionalFileByContent
 : ``static``

Attach an additional file to PDF by a content string

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| content | string | :x: |
| filename | string | :x: |
| displayName | string | :x: |
| relationshipType | string | :x: |
