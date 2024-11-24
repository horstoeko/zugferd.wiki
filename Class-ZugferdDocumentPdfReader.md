## Summary

Class representing the document reader for incoming PDF/A-Documents with<br/>attached XML data in BASIC-, EN16931- and EXTENDED profile

## Methods

### readAndGuessFromFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Load a PDF file (ZUGFeRD/Factur-X)_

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

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### readAndGuessFromContent <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Tries to load an attachment content from PDF and return a ZugferdDocumentReader_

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

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getXmlFromFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Returns a XML content from a PDF file_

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

#### Returns

Returns a value of type __string__

### getXmlFromContent <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Returns a XML content from a PDF binary stream (string)_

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

#### Returns

Returns a value of type __string__
