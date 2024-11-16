# horstoeko\zugferd\ZugferdXsdValidator

Class representing the validator against XSD for documents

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

### validate

```php
public function validate(): \ZugferdXsdValidator
{
}

```
Perform validation of document


### validationPased

```php
public function validationPased(): bool
{
}

```
Returns true if validation passed otherwise false


### validationFailed

```php
public function validationFailed(): bool
{
}

```
Returns true if validation failed otherwise false


### hasNoValidationErrors

```php
public function hasNoValidationErrors(): bool
{
}

```
Returns true if validation passed otherwise false


### hasValidationErrors

```php
public function hasValidationErrors(): bool
{
}

```
Returns true if validation errors are present otherwise false


### validationErrors

```php
public function validationErrors(): array
{
}

```
Returns an array of all validation errors

