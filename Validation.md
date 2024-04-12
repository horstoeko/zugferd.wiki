## Table of contents

- [Table of contents](#table-of-contents)
- [Different mechanisms](#different-mechanisms)
  - [Pure XSD Validation](#pure-xsd-validation)
  - [Validation using the Kosit Validation tool](#validation-using-the-kosit-validation-tool)

## Different mechanisms

There are generally two classes in this library that can validate documents:

* A pure schema validation against the schema (XSD) by the class ``ZugferdXsdValidator``.
* A complete validation including business rules by the class ``ZugferdKositValidator``. This class relies on an external tool from the __Coordination Office for IT Standards (KoSIT)__ (German institution of the Federal Republic of Germany) to perform the validation. The validation currently only takes into account validation in accordance with EN16931 and the German CIUS XRechnung. For more details see [KoSIT Validator on GitHub](https://github.com/itplr-kosit/validator?tab=readme-ov-file). At present, this feature is still to be considered experimental.

### Pure XSD Validation

If only a pure validation against the XSD schema is required, then the class ``ZugferdXsdValidator`` is completely sufficient. A handling description is available in the form of an example implementation in the [examples](https://github.com/horstoeko/zugferd/tree/master/examples) folder under [XsdValidator.php](https://github.com/horstoeko/zugferd/blob/master/examples/XsdValidator.php).

Using the class ``ZugferdXsdValidator`` is very simple: When a new instance of this class is created, the constructor expects a parameter of the type ``ZugferdDocument``. This makes it possible to check/validate both incoming documents from ``ZugferdDocumentReader`` and ``ZugferdDocumentPdfReader`` as well as outgoing documents from ``ZugferdDocumentBuilder``:

From ``ZugferdDocumentReader``:

```php
$document = ZugferdDocumentReader::readAndGuessFromFile(dirname(__FILE__) . "/incoming.xml");

$xsdValidator = new ZugferdXsdValidator($document);
$xsdValidator->validate();
```

From ``ZugferdDocumentPdfReader``:

```php
$document = ZugferdDocumentPdfReader::readAndGuessFromFile(dirname(__FILE__) . "/incoming.pdf");

$xsdValidator = new ZugferdXsdValidator($document);
$xsdValidator->validate();
```

From ``ZugferdDocumentBuilder``

```php
$document = ZugferdDocumentBuilder::CreateNew(ZugferdProfiles::PROFILE_EN16931);
$document
    ->setDocumentInformation("471102", "380", \DateTime::createFromFormat("Ymd", "20180305"), "EUR")
    .....

$xsdValidator = new ZugferdXsdValidator($document);
$xsdValidator->validate();
```

After executing the ``validate`` method, further methods are available to determine any validation errors:

| Method | Description
| :----- | :----------
| $xsdValidator->validationPased  | Returns true or false. True if the validation has been passed successfully
| $xsdValidator->validationFailed | Returns true or false. True if the validation failed
| $xsdValidator->validationErrors | Returns an array of strings. Each array element contains a validation error

### Validation using the Kosit Validation tool

__Important note__: At present, this feature is still to be considered experimental.

For a more extensive validation, use the class ``ZugferdKositValidator``. Please note that this class requires a functioning and complete JAVA installation (e.g. ``openjdk-11-jre-headless`` for Linux operating systems) to perform the validation correctly, as the external tool (KoSIT-Validator) is a pure JAVA application that is called by the class. A handling description is also available in the form of an example implementation in the [examples](https://github.com/horstoeko/zugferd/tree/master/examples) folder under [XsdValidator.php](https://github.com/horstoeko/zugferd/blob/master/examples/KositValidator.php).

As with the ``ZugferdXsdValidator``, this class can receive several different input instances: ``ZugferdDocumentReader``, ``ZugferdDocumentPdfReader`` and ``ZugferdDocumentBuilder``. See [ZugferdXsdValidator](https://github.com/horstoeko/zugferd/wiki/Validation#pure-xsd-validation).

#### Change the version of the validator application and the used scenarios

By default, the class ``ZugferdKositValidator`` uses version 1.5.0 of the KoSIT validator and the validation rule from 15.11.2023. You can also change the version to be used by changing the download URL:

```php
$kositValidator = new ZugferdKositValidator()
$kositValidator->setValidatorDownloadUrl('https://github.com/itplr-kosit/validator/releases/download/v1.4.2/validator-1.4.2-distribution.zip');
$kositValidator->setValidatorScenarioDownloadUrl('https://github.com/itplr-kosit/validator-configuration-xrechnung/releases/download/release-2023-07-31/validator-configuration-xrechnung_3.0.0_2023-07-31.zip');
```

After changing the download URL of the JAVA application, it may also be necessary to change the file name of the JAR file to be executed:

```php
$kositValidator->setValidatorAppJarFilename('validationtool-1.4.2-java8-standalone.jar');
```

#### Methods to control behavior

Overall, there are different methods to change the behavior of the class ``ZugferdKositValidator``:

| Method | Description | Default
| :----- | :---------- | :------
| setBaseDirectory | Sets the temporary directory where all the needed files are downloaded and unpacked to | ```sys_get_temp_dir()```
| setValidatorDownloadUrl | Sets a different URL (a different version) where the Release of an KoSIT-Validator-Application is located |
| setValidatorScenarioDownloadUrl | Sets a different URL where the release of validation rules is located |
| disableCleanup | Disable cleaning the BaseDirectory (see ``setBaseDirectory``)
| enableCleanup | Enable cleaning the BaseDirectory (see ``setBaseDirectory``)

#### Run Validation

To start a validation, use the ``validate`` method

```php
$kositValidator = new ZugferdKositValidator()
$kositValidator->validate();
```

#### Obtain process errors

Process errors can be of various types. For example, the download or unpacking of one of the JAVA validation applications fails.

| Method | Description
| :----- | :----------
| getProcessErrors | Returns process errors as an string errors.
| hasNoProcessErrors | Returns true if there are no process errors.
| hasProcessErrors | Returns true if there are process errors.

#### Obtain validation errors/warnings/information

To obtain the validation results, there are various methods that provide you with information about the validation result:

| Method | Description
| :----- | :----------
| getValidationErrors | Returns a string array with "real" validation errors. Each item contains one validation error
| hasNoValidationErrors | Returns true if there are no "real" validation errors.
| hasValidationErrors | Returns true if there are "real" validation errors.
| getValidationWarnings | Returns a string array with validation warnings. Each item contains one validation warning
| hasNoValidationWarnings | Returns true if there are no validation warnings.
| hasValidationWarnings | Returns true if there are validation warnings.
| getValidationInformation | Returns a string array with validation information. Each item contains one validation information
| hasNoValidationInformation | Returns true if there are no validation information.
| hasValidationInformation | Returns true if there are validation information.
