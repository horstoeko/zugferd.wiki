## Summary

Class representing the validator against XSD for documents

## Methods

### __construct

#### Summary

_Constructor_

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

### validate

#### Summary

_Perform validation of document_

#### Signature

```php
public function validate(): \ZugferdXsdValidator
{
}

```

#### Returns

Returns a value of type __\ZugferdXsdValidator__

### validationPassed

> [!CAUTION]
> Deprecated 1.0.65 Use hasNoValidationErrors instead

#### Summary

_Returns true if validation passed, otherwise false_

#### Signature

```php
public function validationPassed(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### validationPased

> [!CAUTION]
> Deprecated 1.0.65 Use hasNoValidationErrors instead. Note: This method was also misspelled and has been replaced by validationPassed()

#### Summary

_Returns true if validation passed, otherwise false_

#### Signature

```php
public function validationPased(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### validationFailed

> [!CAUTION]
> Deprecated 1.0.65 Use hasValidationErrors instead

#### Summary

_Returns true if validation failed otherwise false_

#### Signature

```php
public function validationFailed(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### hasNoValidationErrors

#### Summary

_Returns true if validation passed otherwise false_

#### Signature

```php
public function hasNoValidationErrors(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### hasValidationErrors

#### Summary

_Returns true if validation errors are present otherwise false_

#### Signature

```php
public function hasValidationErrors(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### validationErrors

#### Summary

_Returns an array of all validation errors_

#### Signature

```php
public function validationErrors(): array
{
}

```

#### Returns

Returns a value of type __array__
