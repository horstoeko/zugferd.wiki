# horstoeko\zugferd\ZugferdDocumentPdfReader

## readAndGuessFromFile

Load a PDF file (ZUGFeRD/Factur-X)

__Returns__ \ZugferdDocumentReader

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfFilename | string | :x: | Contains a full-qualified filename which must exist and must be readable

## readAndGuessFromContent

Tries to load an attachment content from PDF and return a ZugferdDocumentReader

__Returns__ \ZugferdDocumentReader

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfContent | string | :x: | String containing the binary pdf data

## getXmlFromFile

Returns a XML content from a PDF file

__Returns__ string

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfFilename | string | :x: | Contains a full-qualified filename which must exist and must be readable

## getXmlFromContent

Returns a XML content from a PDF binary stream (string)

__Returns__ string

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfContent | string | :x: |
