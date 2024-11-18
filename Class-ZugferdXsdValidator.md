# horstoeko\zugferd\ZugferdXsdValidator

Class representing the validator against XSD for documents

## Methods

### __construct

#### Summary

Constructor

#### Signature

```php
public function __construct(horstoeko\zugferd\ZugferdDocument $document): void;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| document | horstoeko\zugferd\ZugferdDocument | :x: |

### validate

#### Summary

Perform validation of document

#### Signature

```php
public function validate(): \ZugferdXsdValidator;

```

### validationPased

> [!CAUTION]
> Deprecated 1.0.65 Use hasNoValidationErrors instead

#### Summary

Returns true if validation passed otherwise false

#### Signature

```php
public function validationPased(): bool;

```

### validationFailed

> [!CAUTION]
> Deprecated 1.0.65 Use hasValidationErrors instead

#### Summary

Returns true if validation failed otherwise false

#### Signature

```php
public function validationFailed(): bool;

```

### hasNoValidationErrors

#### Summary

Returns true if validation passed otherwise false

#### Signature

```php
public function hasNoValidationErrors(): bool;

```

### hasValidationErrors

#### Summary

Returns true if validation errors are present otherwise false

#### Signature

```php
public function hasValidationErrors(): bool;

```

### validationErrors

#### Summary

Returns an array of all validation errors

#### Signature

```php
public function validationErrors(): array;

```
