# horstoeko\zugferd\ZugferdDocumentValidator

Class representing the document validator for incoming documents

## Methods

### __construct

#### Summary

Constructor

#### Signature

```php
public function __construct(horstoeko\zugferd\ZugferdDocument $document): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| document | horstoeko\zugferd\ZugferdDocument | :x: |

### validateDocument

#### Summary

Perform the validation of the document

#### Signature

```php
public function validateDocument(): \ConstraintViolationListInterface
{
}

```
