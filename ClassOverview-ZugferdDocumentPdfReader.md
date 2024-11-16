# horstoeko\zugferd\ZugferdDocumentPdfReader

Class representing the document reader for incoming PDF/A-Documents with<br/>attached XML data in BASIC-, EN16931- and EXTENDED profile

## Methods

### readAndGuessFromFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

Load a PDF file (ZUGFeRD/Factur-X)

#### Signature

```php
public static function readAndGuessFromFile(string $pdfFilename): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfFilename | string | :x: | Contains a full-qualified filename which must exist and must be readable

### readAndGuessFromContent <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

Tries to load an attachment content from PDF and return a ZugferdDocumentReader

#### Signature

```php
public static function readAndGuessFromContent(string $pdfContent): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfContent | string | :x: | String containing the binary pdf data

### getXmlFromFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

Returns a XML content from a PDF file

#### Signature

```php
public static function getXmlFromFile(string $pdfFilename): string
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfFilename | string | :x: | Contains a full-qualified filename which must exist and must be readable

### getXmlFromContent <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

Returns a XML content from a PDF binary stream (string)

#### Signature

```php
public static function getXmlFromContent(string $pdfContent): string
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfContent | string | :x: |
