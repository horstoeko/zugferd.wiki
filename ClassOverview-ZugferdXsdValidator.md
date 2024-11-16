# horstoeko\zugferd\ZugferdXsdValidator

Class representing the validator against XSD for documents

## Methods

### __construct
 : ``void``

Constructor

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| document | horstoeko\zugferd\ZugferdDocument | :x: |

### validate
 : ``\ZugferdXsdValidator``

Perform validation of document


### validationPased
 : ``bool``

Returns true if validation passed otherwise false


### validationFailed
 : ``bool``

Returns true if validation failed otherwise false


### hasNoValidationErrors
 : ``bool``

Returns true if validation passed otherwise false


### hasValidationErrors
 : ``bool``

Returns true if validation errors are present otherwise false


### validationErrors
 : ``array``

Returns an array of all validation errors

