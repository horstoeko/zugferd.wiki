<!-- omit in toc -->
## Table of contents

- [Simple example with all required fields (EN16931-Profile)](#simple-example-with-all-required-fields-en16931-profile)
  - [Create a new document](#create-a-new-document)
  - [General document information](#general-document-information)
  - [Commenting a document](#commenting-a-document)
  - [Indication of seller information (mandatory information)](#indication-of-seller-information-mandatory-information)
    - [General information](#general-information)
    - [Global identifiers](#global-identifiers)
    - [Details of tax information](#details-of-tax-information)
      - [Sales tax identification number (Umsatzsteuer-Identifikationsnummer)](#sales-tax-identification-number-umsatzsteuer-identifikationsnummer)
      - [Tax number (Steuernummer)](#tax-number-steuernummer)
    - [Address information](#address-information)

## Simple example with all required fields (EN16931-Profile)

The following example contains the most important calls to generate a valid electronic invoice in the EN16931 profile

### Create a new document

First we create a new document. The document is empty:

```php
use DateTime;
use horstoeko\zugferd\ZugferdDocumentBuilder;
use horstoeko\zugferd\ZugferdProfiles;
use horstoeko\zugferd\codelists\ZugferdCurrencyCodes;
use horstoeko\zugferd\codelists\ZugferdInvoiceType;
use horstoeko\zugferd\codelists\ZugferdPaymentMeans;
use horstoeko\zugferd\codelists\ZugferdReferenceCodeQualifiers;
use horstoeko\zugferd\codelists\ZugferdSchemeIdentifiers;

$document = ZugferdDocumentBuilder::CreateNew(ZugferdProfiles::PROFILE_EN16931);
```

### General document information

Let's start with the general billing information...

```php
$document ->setDocumentInformation(
    "471102",
    ZugferdInvoiceType::INVOICE,
    DateTime::createFromFormat("Ymd", "20180305"),
    ZugferdCurrencyCodes::EURO);
```

The first parameter contains the invoice number. The invoice number is a unique identifier that makes an invoice identifiable and distinguishes it from other invoices from the same issuer. The second parameter is the document type. The most common document types are “Invoice” (INVOICE, 380), “Credit note” (CREDITNOTE, 381) and “Credit note in credit memo procedure” (SELFBILLEDINVOICE, 389). You can find an overview under [this link](https://github.com/horstoeko/zugferd/wiki/Codelists2#untdid-1001). The third parameter contains the invoice date (date the invoice was issued). This should be the date on which the calculation of payment due dates is based. Finally, the last parameter contains the invoice currency. The invoice must be issued in only one currency, with the exception of the total tax amount in the accounting currency (BT-111) in accordance with Article 230 of Directive 2006/112/EC [2] on value added tax. The lists of permitted currencies are maintained by the ISO 4217 Maintenance Agency “Codes for the representation of currencies and funds”.

### Commenting a document

Let us now add several comments to the invoice.

```php
$document->addDocumentNote('Invoice as per order dated 01.03.2018.');
```

These remarks are free text. This can be, for example, the reason for a correction or an allocation note in the event that the invoice has been placed in a factoring procedure.

### Indication of seller information (mandatory information)

Each document __must__ contain details of the sender (seller).

#### General information

Contains general information about the sender (seller).

```php
$document ->setDocumentSeller("Lieferant GmbH", "549910");
```

First, we indicate the full formal name under which the seller is registered in the national register of legal entities or as a taxable person or otherwise acts as a person(s). The second parameter is optional. This is a seller identifier. It should be known to the buyer and seller, e.g. a previously exchanged seller identifier assigned by the buyer.

#### Global identifiers

It is possible that the seller has one or more globally unique identifiers. These can be specified here. As the name of the method mentioned below suggests, several global identifiers can be specified.

```php
$document->addDocumentSellerGlobalId("4000001123452", ZugferdSchemeIdentifiers::ISO_6523_0088);
```

The first parameter is the seller's identifier, which is a unique identifier assigned to a seller by a global registration organization. The second parameter (also mandatory) is the identifier for the identification scheme and must be selected from the entries in the list published by the [ISO/IEC 6523 Mainte-nance Agency](https://github.com/horstoeko/zugferd/wiki/Codelists#isoiec-17-6523---identifier-scheme-code-icd). Commonly used here are the corresponding codes for GLN, DUNS, BIC or ODETTE.

#### Details of tax information

The information mentioned below is also mandatory.

##### Sales tax identification number (Umsatzsteuer-Identifikationsnummer)

Set the VAT number preceded by a country code. A supplier registered as a VAT payer must provide their VAT identification number, unless they use an authorized tax representative.

```php
$document->addDocumentSellerTaxRegistration(ZugferdReferenceCodeQualifiers::VAT_REGI_NUMB, "DE123456789");
```

There is a shorthand method for this:

```php
$document->addDocumentSellerVATRegistrationNumber("DE123456789");
```

##### Tax number (Steuernummer)

This is the local identification (defined by the seller's address) of the seller for tax purposes or a reference that allows the seller to indicate their reporting status for tax purposes

```php
$document->addDocumentSellerTaxRegistration(ZugferdReferenceCodeQualifiers::FISC_NUMB, "201/113/40209");
```

There is a shorthand method for this:

```php
$document->addDocumentSellerTaxNumber("201/113/40209");
```

#### Address information

In order to comply with the legal requirements, a sufficient number of components of the seller's address must be entered:

```php
$document->setDocumentSellerAddress("Lieferantenstraße 20", "", "", "80333", "München", "DE")
```

The first parameter usually contains the street name and the house number or the post office box. The second one is an additional address line in an address that can be used to provide further details in addition to the main line. The third parameter is an additional address line in an address that can be used to provide further details in addition to the main line. The fourth parameter specifies a zip code, for example. The fifth entry is the usual name of the city or municipality in which the seller's address is located. The last one contains a code with which the country is designated. The lists of approved countries are maintained by the [EN ISO 3166-1](https://github.com/horstoeko/zugferd/wiki/Codelists2#country-codes) Maintenance Agency “Codes for the representation of names of countries and their subdivisions”.