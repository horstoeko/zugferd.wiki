## Summary

Class representing the facillity adding existing XML data (file or data-string)<br/>to an existing PDF with conversion to PDF/A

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

### getProfileDefinitionParameter

#### Summary

_Get a parameter from profile definition_

#### Signature

```php
public function getProfileDefinitionParameter(string $parameterName): mixed
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| parameterName | string | :x: |

#### Returns

Returns a value of type __mixed__
