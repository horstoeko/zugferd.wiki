# horstoeko\zugferd\ZugferdDocumentValidator

Class representing the document validator for incoming documents

## Methods

### __construct

```php
public function __construct(horstoeko\zugferd\ZugferdDocument $document): void
{
}

```
Constructor

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| document | horstoeko\zugferd\ZugferdDocument | :x: |

### validateDocument

```php
public function validateDocument(): \ConstraintViolationListInterface
{
}

```
Perform the validation of the document

