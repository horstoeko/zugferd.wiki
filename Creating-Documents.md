## Create new Document

If you want to create a new electronic document, please use the class `` horstoeko\zugferd\ZugferdDocumentBuilder``. This provides all the possibilities to create a compliant electronic document in the form of an XML. It is very easy to get started:

```php
$document = ZugferdDocumentBuilder::CreateNew(ZugferdProfiles::PROFILE_EN16931)
```

When instantiating the class, you just have to be clear about which profile you want to use. The currently supported profiles are defined in the class ``horstoeko\zugferd\ZugferdProfiles``. The following profiles are offered at the moment:

| Identifier | Description  |
| ---------- | -------------|
| PROFILE_MINIMUM | The MINIMUM profile includes the main information about the purchaser and vendor, the total invoice amount, and the total sales tax (VAT). Only the purchaser s reference can be given at item level. A breakdown of the sales tax (VAT) is not supported. It is therefore a booking aid.
| PROFILE_BASIC | The BASIC profile is a subset of EN 16931-1 and can be used for simple VAT-compliant invoices
| PROFILE_BASICWL | The BASIC WL profile does not contain any invoice items and therefore cannot display any VAT-compliant invoices. However, it contains all the information at document level that is required to post the invoice. It is therefore a booking aid
| PROFILE_EN16931 | The EN 16931 (COMFORT) profile completely maps the EN 16931-1 and focuses on the core elements of an electronic invoice
| PROFILE_EXTENDED | The EXTENDED profile is an extension of EN 16931-1 to support more complex business processes (invoices in which several deliveries / delivery locations are billed, structured payment conditions, further information at tem level to support warehousing, etc.)
| PROFILE_XRECHNUNG | The reference profile is based on the CIUS XRechnung, which is maintained by KoSIT. It represents an extension of EN 16931-1 with its own business rules, the national German laws and regulations. It is therefore more specific than the EN 16931 (COMFORT) profile.
| PROFILE_XRECHNUNG_2 | Version 2.0 of the profile PROFILE_XRECHNUNG
| PROFILE_XRECHNUNG_2_1 | Version 2.1 of the profile PROFILE_XRECHNUNG
| PROFILE_XRECHNUNG_2_2 | Version 2.2 of the profile PROFILE_XRECHNUNG
| PROFILE_XRECHNUNG_2_3 | Version 2.3 of the profile PROFILE_XRECHNUNG
| PROFILE_XRECHNUNG_3 | Version 3.0 of the profile PROFILE_XRECHNUNG

You can find more in-depth information on the following websites:

* [ZUGFeRD](https://de.wikipedia.org/wiki/ZUGFeRD) (German)
* [XRechnung](https://de.wikipedia.org/wiki/XRechnung) (German)
* [Factur-X](http://fnfe-mpe.org/factur-x/factur-x_en) (France)

## Using the created Document

### General information

There is a ``setDocumentInformation`` method that takes the general invoice information, such as the invoice number and date, but also other information such as the invoice currency:

```php
$document->setDocumentInformation("471102", "380", \DateTime::createFromFormat("Ymd", "20180305"), "EUR");
```

### Adding Trade Parties

Depending on the profile used, there are a different number of parties. The two most important ones, which must always be indicated, are the buyer party and the seller party:

Seller

```php
$document->setDocumentSeller("Lieferant GmbH", "549910");
$document->addDocumentSellerGlobalId("4000001123452", "0088");
$document->addDocumentSellerTaxRegistration("FC", "201/113/40209");
$document->addDocumentSellerTaxRegistration("VA", "DE123456789");
$document->setDocumentSellerAddress("Lieferantenstraße 20", "", "", "80333", "München", "DE");
$document->setDocumentSellerContact("Heinz Mükker", "Buchhaltung", "+49-111-2222222", "+49-111-3333333","info@lieferant.de");
```

Buyer

```php
$document->setDocumentBuyer("Kunden AG Mitte", "GE2020211");
$document->setDocumentBuyerReference("34676-342323");
$document->setDocumentBuyerAddress("Kundenstraße 15", "", "", "69876", "Frankfurt", "DE");
```

__ATTENTION - All methods that add a trading party to the document have in common that the corresponding ``setDocumentXXXXX`` must always be called first. For example, if ``setDocumentSellerAddress`` is called before ``setDocumentSeller``, nothing happens.__