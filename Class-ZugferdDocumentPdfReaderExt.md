## Summary

Class representing the extended document reader for incoming PDF/A-Documents with<br/>attached XML data in BASIC-, EN16931- and EXTENDED profile. The Extended PDF reader<br/>reads also additinal attached documents from PDF

## Methods

### fromFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Load a PDF file_

#### Signature

```php
public static function fromFile(string $pdfFilename): horstoeko\zugferd\ZugferdDocumentPdfReaderExt
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfFilename | string | :x: | Contains a full-qualified filename which must exist and must be readable

#### Returns

Returns a value of type __\ZugferdDocumentPdfReaderExt__

### fromContent <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Load a PDF content string_

#### Signature

```php
public static function fromContent(string $pdfContent): horstoeko\zugferd\ZugferdDocumentPdfReaderExt
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfContent | string | :x: | Contains the raw data of a PDF

#### Returns

Returns a value of type __\ZugferdDocumentPdfReaderExt__

### readAndGuessFromFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Load a PDF file and return a ZugferDocumentReader-Instance_

#### Signature

```php
public static function readAndGuessFromFile(string $pdfFilename): horstoeko\zugferd\ZugferdDocumentReader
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

_Load a PDF content and return a ZugferDocumentReader-Instance_

#### Signature

```php
public static function readAndGuessFromContent(string $pdfContent): horstoeko\zugferd\ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfContent | string | :x: | Contains the raw data of a PDF

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getInvoiceDocumentContentFromFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Returns a invoice document XML content from a PDF file<br/>similar to ZugferdDocumentPdfReader::getXmlFromContent_

#### Signature

```php
public static function getInvoiceDocumentContentFromFile(string $pdfFilename): string
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfFilename | string | :x: | Contains a full-qualified filename which must exist and must be readable

#### Returns

Returns a value of type __string__

### getInvoiceDocumentContentFromContent <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Returns a invoice document XML content from a PDF content string_

#### Signature

```php
public static function getInvoiceDocumentContentFromContent(string $pdfContent): string
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfContent | string | :x: | Contains the raw data of a PDF

#### Returns

Returns a value of type __string__

### getAdditionalDocumentContentsFromFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Returns all additional documents (except the invoice document) from a PDF file_

#### Signature

```php
public static function getAdditionalDocumentContentsFromFile(string $pdfFilename): array
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfFilename | string | :x: | Contains a full-qualified filename which must exist and must be readable

#### Returns

Returns a value of type __array<int, array{type: int, content: string, filename: string, mimetype: string}>__

### getAdditionalDocumentContentsFromContent <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Returns all additional documents (except the invoice document) from a PDF content string_

#### Signature

```php
public static function getAdditionalDocumentContentsFromContent(string $pdfContent): array
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfContent | string | :x: | Contains the raw data of a PDF

#### Returns

Returns a value of type __array<int, array{type: int, content: string, filename: string, mimetype: string}>__

### resolveInvoiceDocumentReader

#### Summary

_Returns an instance of ZugferdDocumentReader by a valid invoice attachment_

#### Signature

```php
public function resolveInvoiceDocumentReader(): horstoeko\zugferd\ZugferdDocumentReader
{
}

```

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### resolveInvoiceDocumentContent

#### Summary

_Returns the content as string if a valid invoice attachment was found, otherwise<br/>an exception will be raised_

#### Signature

```php
public function resolveInvoiceDocumentContent(): string
{
}

```

#### Returns

Returns a value of type __string__

### resolveAdditionalDocumentContents

#### Summary

_Returns a list of all additional attached documents except the invoice document_

#### Signature

```php
public function resolveAdditionalDocumentContents(): array
{
}

```

#### Returns

Returns a value of type __array<int, array{type: int, content: string, filename: string, mimetype: string}>__
