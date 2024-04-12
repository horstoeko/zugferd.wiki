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

### Validation using the Kosit Validation tool

For a more extensive validation, use the class ``ZugferdKositValidator``. Attention! This class requires a functioning and complete JAVA installation (e.g. ``openjdk-11-jre-headless`` for Linux operating systems) to perform the validation correctly, as the external tool (KoSIT-Validator) is a pure JAVA application that is called by the class. A handling description is also available in the form of an example implementation in the [examples](https://github.com/horstoeko/zugferd/tree/master/examples) folder under [XsdValidator.php](https://github.com/horstoeko/zugferd/blob/master/examples/KositValidator.php).

__Please note__: At present, this feature is still to be considered experimental.
