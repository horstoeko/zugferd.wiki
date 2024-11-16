# horstoeko\zugferd\ZugferdDocumentPdfReader

Class representing the document reader for incoming PDF/A-Documents with<br/>attached XML data in BASIC-, EN16931- and EXTENDED profile

## Methods

### readAndGuessFromFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function readAndGuessFromFile(string $pdfFilename): \ZugferdDocumentReader
{
}

```
Load a PDF file (ZUGFeRD/Factur-X)

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfFilename | string | :x: | Contains a full-qualified filename which must exist and must be readable

### readAndGuessFromContent <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function readAndGuessFromContent(string $pdfContent): \ZugferdDocumentReader
{
}

```
Tries to load an attachment content from PDF and return a ZugferdDocumentReader

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfContent | string | :x: | String containing the binary pdf data

### getXmlFromFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function getXmlFromFile(string $pdfFilename): string
{
}

```
Returns a XML content from a PDF file

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfFilename | string | :x: | Contains a full-qualified filename which must exist and must be readable

### getXmlFromContent <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function getXmlFromContent(string $pdfContent): string
{
}

```
Returns a XML content from a PDF binary stream (string)

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfContent | string | :x: |
