# horstoeko\zugferd\ZugferdXsdValidator

Class representing the validator against XSD for documents

## Methods

### __construct

#### Summary

_Constructor_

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

_Perform validation of document_

#### Signature

```php
public function validate(): \ZugferdXsdValidator;

```

### validationPased

> [!CAUTION]
> Deprecated 1.0.65 Use hasNoValidationErrors instead

#### Summary

_Returns true if validation passed otherwise false_

#### Signature

```php
public function validationPased(): bool;

```

### validationFailed

> [!CAUTION]
> Deprecated 1.0.65 Use hasValidationErrors instead

#### Summary

_Returns true if validation failed otherwise false_

#### Signature

```php
public function validationFailed(): bool;

```

### hasNoValidationErrors

#### Summary

_Returns true if validation passed otherwise false_

#### Signature

```php
public function hasNoValidationErrors(): bool;

```

### hasValidationErrors

#### Summary

_Returns true if validation errors are present otherwise false_

#### Signature

```php
public function hasValidationErrors(): bool;

```

### validationErrors

#### Summary

_Returns an array of all validation errors_

#### Signature

```php
public function validationErrors(): array;

```
