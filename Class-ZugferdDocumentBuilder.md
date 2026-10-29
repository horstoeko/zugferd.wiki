## Summary

Class representing the document builder for outgoing documents

## Example

```php
  use horstoeko\zugferd\codelists\ZugferdCountryCodes;
  use horstoeko\zugferd\codelists\ZugferdCurrencyCodes;
  use horstoeko\zugferd\codelists\ZugferdElectronicAddressScheme;
  use horstoeko\zugferd\codelists\ZugferdInvoiceType;
  use horstoeko\zugferd\codelists\ZugferdReferenceCodeQualifiers;
  use horstoeko\zugferd\codelists\ZugferdUnitCodes;
  use horstoeko\zugferd\codelists\ZugferdVatCategoryCodes;
  use horstoeko\zugferd\codelists\ZugferdVatTypeCodes;
  use horstoeko\zugferd\ZugferdDocumentBuilder;
  use horstoeko\zugferd\ZugferdProfiles;

  // Create an empty invoice document in the EN16931 profile
  $document = ZugferdDocumentBuilder::CreateNew(ZugferdProfiles::PROFILE_EN16931);

  // Add invoice and position information
  $document
    ->setDocumentInformation('R-2024/00001', ZugferdInvoiceType::INVOICE, DateTime::createFromFormat("Ymd", "20241231"), ZugferdCurrencyCodes::EURO)
    ->addDocumentNote('Lieferant GmbH' . PHP_EOL . 'Lieferantenstraße 20' . PHP_EOL . '80333 München' . PHP_EOL . 'Deutschland' . PHP_EOL . 'Geschäftsführer: Hans Muster' . PHP_EOL . 'Handelsregisternummer: H A 123' . PHP_EOL . PHP_EOL, null, 'REG')
    ->setDocumentBillingPeriod(DateTime::createFromFormat("Ymd", "20250101"), DateTime::createFromFormat("Ymd", "20250131"), "01.01.2025 - 31.01.2025")
    ->setDocumentSeller("Lieferant GmbH", "549910")
    ->addDocumentSellerGlobalId("4000001123452", "0088")
    ->addDocumentSellerTaxNumber("201/113/40209")
    ->addDocumentSellerVATRegistrationNumber("DE123456789")
    ->setDocumentSellerAddress("Lieferantenstraße 20", "", "", "80333", "München", ZugferdCountryCodes::GERMANY)
    ->setDocumentSellerContact("H. Müller", "Verkauf", "+49-111-2222222", "+49-111-3333333", "hm@lieferant.de")
    ->setDocumentSellerCommunication(ZugferdElectronicAddressScheme::UNECE3155_EM, 'sales@lieferant.de')
    ->setDocumentBuyer("Kunden AG Mitte", "GE2020211")
    ->setDocumentBuyerAddress("Kundenstraße 15", "", "", "69876", "Frankfurt", ZugferdCountryCodes::GERMANY)
    ->setDocumentBuyerContact("H. Meier", "Einkauf", "+49-333-4444444", "+49-333-5555555", "hm@kunde.de")
    ->setDocumentBuyerCommunication(ZugferdElectronicAddressScheme::UNECE3155_EM, 'purchase@kunde.de')
    ->setDocumentShipTo("Kunden AG Ost")
    ->setDocumentShipToAddress("Lieferstraße 1", "", "", "04109", "Leipzig", ZugferdCountryCodes::GERMANY)
    ->setDocumentSupplyChainEvent(DateTime::createFromFormat("Ymd", "20250115"))
    ->addDocumentPaymentMeanToDirectDebit("DE12500105170648489890", "R-2024/00001")
    ->addDocumentPaymentTerm('Wird von Konto DE12500105170648489890 abgebucht', DateTime::createFromFormat("Ymd", "20250131"), 'MANDATE-2024/000001')
    ->addNewPosition("1")
    ->setDocumentPositionProductDetails("Trennblätter A4", "50er Pack", "TB100A4")
    ->setDocumentPositionNetPrice(9.9000)
    ->setDocumentPositionQuantity(20, ZugferdUnitCodes::REC20_PIECE)
    ->addDocumentPositionTax(ZugferdVatCategoryCodes::STAN_RATE, ZugferdVatTypeCodes::VALUE_ADDED_TAX, 19)
    ->setDocumentPositionLineSummation(198.0)
    ->addNewPosition("2")
    ->setDocumentPositionProductDetails("Joghurt Banane", "B-Ware", "ARNR2")
    ->setDocumentPositionNetPrice(5.5000)
    ->setDocumentPositionQuantity(50, ZugferdUnitCodes::REC20_PIECE)
    ->addDocumentPositionTax(ZugferdVatCategoryCodes::STAN_RATE, ZugferdVatTypeCodes::VALUE_ADDED_TAX, 7)
    ->setDocumentPositionLineSummation(275.0)
    ->addNewPosition("3")
    ->setDocumentPositionProductDetails("Joghurt Erdbeer", "", "ARNR3")
    ->setDocumentPositionNetPrice(4.0000)
    ->setDocumentPositionQuantity(100, ZugferdUnitCodes::REC20_PIECE)
    ->addDocumentPositionTax(ZugferdVatCategoryCodes::STAN_RATE, ZugferdVatTypeCodes::VALUE_ADDED_TAX, 7)
    ->setDocumentPositionLineSummation(400.0)
    ->addDocumentTax(ZugferdVatCategoryCodes::STAN_RATE, ZugferdVatTypeCodes::VALUE_ADDED_TAX, 198.0, 37.62, 19.0)
    ->addDocumentTax(ZugferdVatCategoryCodes::STAN_RATE, ZugferdVatTypeCodes::VALUE_ADDED_TAX, 675.0, 47.25, 7.0)
    ->setDocumentSummation(957.87, 957.87, 873.00, 0.0, 0.0, 873.00, 84.87)
    ->writeFile(dirname(__FILE__) . "/factur-x.xml");
```


## Methods

### __toString

#### Summary

_Receive the content as XML string_

#### Signature

```php
public function __toString(): string
{
}

```

#### Returns

Returns a value of type __string__

### createNew <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Creates a new ZugferdDocumentBuilder with profile $profile_

#### Signature

```php
public static function createNew(int $profileId): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| profileId | int | :x: |

#### Returns

Returns a value of type __self__

### initNewDocument

#### Summary

_Initialized a new document with profile settings_

_Returns $this, so a derived builder such as ZugferdQuickDescriptor keeps its own<br/>type through createNew(). The native return type cannot say static: the package<br/>still supports PHP 7.3._

#### Signature

```php
public function initNewDocument(): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```

#### Returns

Returns a value of type __self__

### getContent

#### Summary

_Write the content of a CrossIndustryInvoice object to a string_

#### Signature

```php
public function getContent(): string
{
}

```

#### Returns

Returns a value of type __string__

### getContentAsDomDocument

#### Summary

_Write the content of a invoice object to a DOMDocument instance_

#### Signature

```php
public function getContentAsDomDocument(): DOMDocument
{
}

```

#### Returns

Returns a value of type __\DOMDocument__

### getContentAsDomXPath

#### Summary

_Write the content of a invoice object to a DOMXpath instance_

#### Signature

```php
public function getContentAsDomXPath(): DOMXPath
{
}

```

#### Returns

Returns a value of type __\DOMXPath__

### writeFile

#### Summary

_Write the content of a CrossIndustryInvoice object to a file_

#### Signature

```php
public function writeFile(string $xmlfilename): horstoeko\zugferd\ZugferdDocument
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmlfilename | string | :x: |

#### Returns

Returns a value of type __\ZugferdDocument__

### setDocumentInformation

#### Summary

_Set main information about this document._

#### Signature

```php
public function setDocumentInformation(
  string $documentNo,
  string $documentTypeCode,
  DateTimeInterface $documentDate,
  string $invoiceCurrency,
  ?string $documentName = null,
  ?string $documentLanguage = null,
  ?DateTimeInterface $effectiveSpecifiedPeriod = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentNo | string | :x: | __BT-1, From MINIMUM__ The document no issued by the seller
| documentTypeCode | string | :x: | __BT-3, From MINIMUM__ The type of the document, See \horstoeko\codelists\ZugferdInvoiceType for details
| documentDate | DateTimeInterface | :x: | __BT-2, From MINIMUM__ Date of invoice. The date when the document was issued by the seller
| invoiceCurrency | string | :x: | __BT-5, From MINIMUM__ Code for the invoice currency
| documentName | string | :heavy_check_mark: | __BT-X-2, From EXTENDED__ Document Type. The documenttype (free text)
| documentLanguage | string | :heavy_check_mark: | __BT-X-4, From EXTENDED__ Language indicator. The language code in which the document was written
| effectiveSpecifiedPeriod | DateTimeInterface | :heavy_check_mark: | __BT-X-6-000, From EXTENDED__ The contractual due date of the invoice

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

#### Example

```php
$document = ZugferdDocumentBuilder::CreateNew(ZugferdProfiles::PROFILE_EN16931);
$document->setDocumentInformation('R-2024/00001', ZugferdInvoiceType::INVOICE, DateTime::createFromFormat("Ymd", "20241231"), ZugferdCurrencyCodes::EURO)
```

### setDocumentGeneralPaymentInformation

#### Summary

_Set general payment information._

#### Signature

```php
public function setDocumentGeneralPaymentInformation(
  ?string $creditorReferenceID = null,
  ?string $paymentReference = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| creditorReferenceID | string | :heavy_check_mark: | __BT-90, From BASIC WL__ Identifier of the creditor
| paymentReference | string | :heavy_check_mark: | __BT-83, From BASIC WL__ Intended use for payment

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentBuyerReference

#### Summary

_An identifier assigned by the buyer and used for internal routing._

___Note__: The reference is specified by the buyer (e.g. contact details, department, office ID, project code),<br/>but stated by the seller on the invoice.<br/><br/>__Note__: The route ID must be specified in the Buyer Reference (BT-10) in the XRechnung. According to the XRechnung<br/>standard, two syntaxes are permitted for displaying electronic invoices: Universal Business Language (UBL) and UN/CEFACT<br/>Cross Industry Invoice (CII)._

#### Signature

```php
public function setDocumentBuyerReference(?string $buyerReference): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| buyerReference | string | :heavy_check_mark: | __BT-10, From MINIMUM__ An identifier assigned by the buyer and used for internal routing

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentRoutingId

#### Summary

_Set the routing-id (needed for German XRechnung)._

_This is an alias-method for setDocumentBuyerReference<br/><br/>__Note__: The route ID must be specified in the Buyer Reference (BT-10) in the XRechnung._

#### Signature

```php
public function setDocumentRoutingId(string $routingId): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| routingId | string | :x: | __BT-10, From MINIMUM__ An identifier assigned by the buyer and used for internal routing

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentBusinessProcess

#### Summary

_Set grouping of business process information._

#### Signature

```php
public function setDocumentBusinessProcess(string $id): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | __BT-23, From MINIMUM__ Identifies the context of a business process where the transaction is taking place, thus allowing the buyer to process the invoice in an appropriate manner

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setIsDocumentCopy

#### Summary

_Mark document as a copy from the original one __(BT-X-3-00, BT-X-3, From EXTENDED)___

#### Signature

```php
public function setIsDocumentCopy(): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setIsTestDocument

#### Summary

_Mark document as a test document._

#### Signature

```php
public function setIsTestDocument(): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setForeignCurrency

#### Summary

_Sets a foreign currency (code) with the tax amount. The exchange rate<br/>is calculated by tax amounts_

#### Signature

```php
public function setForeignCurrency(
  string $foreignCurrencyCode,
  float $foreignTaxAmount,
  ?float $exchangeRate = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| foreignCurrencyCode | string | :x: | __BT-6, From BASIC WL__ Foreign currency code
| foreignTaxAmount | float | :x: | __BT-X-260, From EXTENDED__ Tax total amount in the foreign currency
| exchangeRate | float | :heavy_check_mark: | __BT-X-260, From EXTENDED__ Exchange Rate

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentNote

#### Summary

_Add a note to the docuzment_

#### Signature

```php
public function addDocumentNote(
  string $content,
  ?string $contentCode = null,
  ?string $subjectCode = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| content | string | :x: | __BT-22, From BASIC WL__ A free text containing unstructured information that is relevant to the invoice as a whole
| contentCode | string | :heavy_check_mark: | __BT-X-5, From EXTENDED__ A code to classify the content of the free text of the invoice
| subjectCode | string | :heavy_check_mark: | __BT-21, From BASIC WL__ The qualification of the free text for the invoice from BT-22

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentSeller

#### Summary

_Detailed information about the seller (=service provider)_

#### Signature

```php
public function setDocumentSeller(
  string $name,
  ?string $id = null,
  ?string $description = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | __BT-27, From MINIMUM__ The full formal name under which the seller is registered in the National Register of Legal Entities, Taxable Person or otherwise acting as person(s)
| id | string | :heavy_check_mark: | __BT-29, From BASIC WL__ An identifier of the seller. In many systems, seller identification is key information. Multiple seller IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and seller, e.g. a previously exchanged, buyer-assigned identifier of the seller
| description | string | :heavy_check_mark: | __BT-33, From EN 16931__ Further legal information that is relevant for the seller

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentSellerId

#### Summary

_Add an id to the document seller_

#### Signature

```php
public function addDocumentSellerId(string $id): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | __BT-29, From BASIC WL__ An identifier of the seller. In many systems, seller identification is key information. Multiple seller IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and seller, e.g. a previously exchanged, buyer-assigned identifier of the seller

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentSellerGlobalId

#### Summary

_Add a global id for the seller_

___Notes__<br/><br/>- The Seller's ID identification scheme is a unique identifier<br/>  assigned to a seller by a global registration organization_

#### Signature

```php
public function addDocumentSellerGlobalId(
  ?string $globalID = null,
  ?string $globalIDType = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | __BT-29/BT-29-0, From BASIC WL__ The seller's identifier identification scheme is an identifier uniquely assigned to a seller by a global registration organization
| globalIDType | string | :heavy_check_mark: | __BT-29-1, From BASIC WL__ If the identifier is used for the identification scheme, it must be selected from the entries in the list published by the ISO / IEC 6523 Maintenance Agency

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentSellerTaxRegistration

#### Summary

_Add detailed information on the seller's tax information_

_The local identification (defined by the seller's address) of the seller for tax purposes or a reference that enables the seller<br/>to indicate his reporting status for tax purposes The sales tax identification number of the seller<br/>Note: This information may affect how the buyer the invoice settled (such as in relation to social security contributions). So<br/>e.g. In some countries, if the seller is not reported for tax, the buyer will withhold the tax amount and pay it on behalf of the<br/>seller. Sales tax number with a prefixed country code. A supplier registered as subject to VAT must provide his sales tax<br/>identification number, unless he uses a tax agent._

#### Signature

```php
public function addDocumentSellerTaxRegistration(
  ?string $taxRegType = null,
  ?string $taxRegId = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxRegType | string | :heavy_check_mark: | __BT-31-0/BT-32-0, From MINIMUM/EN 16931__ Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxRegId | string | :heavy_check_mark: | __BT-31/32, From MINIMUM/EN 16931__ Tax number of the seller or sales tax identification number of the seller

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentSellerVATRegistrationNumber

#### Summary

_Add information about the seller's VAT Registration Number (Umsatzsteueridentnummer)_

#### Signature

```php
public function addDocumentSellerVATRegistrationNumber(
  ?string $vatRegNo = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| vatRegNo | string | :heavy_check_mark: | __BT-31, From MINIMUM/EN 16931__ VAT Registration Number (Umsatzsteueridentnummer)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentSellerTaxNumber

#### Summary

_Add information about the seller's Tax Number (Steuernummer)_

#### Signature

```php
public function addDocumentSellerTaxNumber(?string $taxNo = null): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxNo | string | :heavy_check_mark: | __BT-32, From MINIMUM/EN 16931__ Tax Number (Steuernummer)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentSellerAddress

#### Summary

_Sets detailed information on the business address of the seller_

#### Signature

```php
public function setDocumentSellerAddress(
  ?string $lineOne = null,
  ?string $lineTwo = null,
  ?string $lineThree = null,
  ?string $postCode = null,
  ?string $city = null,
  ?string $country = null,
  ?string $subDivision = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineOne | string | :heavy_check_mark: | __BT-35, From BASIC WL__ The main line in the sellers address. This is usually the street name and house number or the post office box
| lineTwo | string | :heavy_check_mark: | __BT-36, From BASIC WL__ Line 2 of the seller's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line used to provide additional details in addition to the main line
| lineThree | string | :heavy_check_mark: | __BT-162, From BASIC WL__ Line 3 of the seller's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postCode | string | :heavy_check_mark: | __BT-38, From BASIC WL__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BT-37, From BASIC WL__ Usual name of the city or municipality in which the seller's address is located
| country | string | :heavy_check_mark: | __BT-40, From MINIMUM__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subDivision | string | :heavy_check_mark: | __BT-39, From BASIC WL__ The sellers state

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentSellerLegalOrganisation

#### Summary

_Set Organization details_

#### Signature

```php
public function setDocumentSellerLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalOrgId | string | :heavy_check_mark: | __BT-30, From MINIMUM__ An identifier issued by an official registrar that identifies the seller as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided, it should be known to the buyer and seller
| legalOrgType | string | :heavy_check_mark: | __BT-30-1, From MINIMUM__ The identifier for the identification scheme of the legal registration of the seller. If the identification scheme is used, it must be selected from ISO/IEC 6523 list
| legalOrgName | string | :heavy_check_mark: | __BT-28, From BASIC WL__ A name by which the seller is known, if different from the seller's name (also known as the company name). Note: This may be used if different from the seller's name.

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentSellerContact

#### Summary

_Set detailed information on the seller's contact person_

_For EN 16931-compliant CII output, `$contactPersonName` and `$contactDepartmentName` are alternative CII representations<br/>of the seller contact point (BT-41) and must not both be populated (CII-SR-465). The builder does not apply any precedence._

#### Signature

```php
public function setDocumentSellerContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-41, From EN 16931__ Such as personal name, name of contact person or department or office
| contactDepartmentName | string | :heavy_check_mark: | __BT-41-0, From EN 16931__ If a contact person is specified, either the name or the department must be transmitted
| contactPhoneNo | string | :heavy_check_mark: | __BT-42, From EN 16931__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-107, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-43, From EN 16931__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentSellerContact

#### Summary

_Add an (additional) contact to the seller party (EXTENDED Profile only)_

_For EN 16931-compliant CII output, `$contactPersonName` and `$contactDepartmentName` are alternative CII representations<br/>of the seller contact point (BT-41) and must not both be populated (CII-SR-465). The builder does not apply any precedence._

#### Signature

```php
public function addDocumentSellerContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-41, From EN 16931__ Such as personal name, name of contact person or department or office
| contactDepartmentName | string | :heavy_check_mark: | __BT-41-0, From EN 16931__ If a contact person is specified, either the name or the department must be transmitted
| contactPhoneNo | string | :heavy_check_mark: | __BT-42, From EN 16931__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-107, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-43, From EN 16931__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentSellerCommunication

#### Summary

_Set the seller's electronic communication information_

#### Signature

```php
public function setDocumentSellerCommunication(
  ?string $uriScheme,
  ?string $uri,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriScheme | string | :heavy_check_mark: | __BT-34-1, From BASIC WL__ The identifier for the identification scheme of the seller's electronic address
| uri | string | :heavy_check_mark: | __BT-34, From BASIC WL__ Specifies the electronic address of the seller to which the response to the invoice can be sent at application level

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentBuyer

#### Summary

_Detailed information about the buyer (service recipient)_

#### Signature

```php
public function setDocumentBuyer(
  string $name,
  ?string $id = null,
  ?string $description = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | __BT-44, From MINIMUM__ The full name of the buyer
| id | string | :heavy_check_mark: | __BT-46, From BASIC WL__ An identifier of the buyer. In many systems, buyer identification is key information. Multiple buyer IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and buyer, e.g. a previously exchanged, seller-assigned identifier of the buyer
| description | string | :heavy_check_mark: | __BT-X-334, From EXTENDED__ Further legal information about the buyer

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentBuyerId

#### Summary

_Add an id to the document buyer_

#### Signature

```php
public function addDocumentBuyerId(string $id): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | __BT-46, From BASIC WL__ An identifier of the buyer. In many systems, buyer identification is key information. Multiple buyer IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and buyer, e.g. a previously exchanged, seller-assigned identifier of the buyer

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentBuyerGlobalId

#### Summary

_Add a global id for the buyer_

#### Signature

```php
public function addDocumentBuyerGlobalId(
  ?string $globalID = null,
  ?string $globalIDType = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | __BT-46-0, From BASIC WL__ The buyers's identifier identification scheme is an identifier uniquely assigned to a buyer by a global registration organization
| globalIDType | string | :heavy_check_mark: | __BT-46-1, From BASIC WL__ If the identifier is used for the identification scheme, it must be selected from the entries in the list published by the ISO / IEC 6523 Maintenance Agency

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentBuyerTaxRegistration

#### Summary

_Add detailed information on the buyers's tax information_

_The local identification (defined by the buyers's address) of the buyers for tax purposes or a reference that enables the buyers<br/>to indicate his reporting status for tax purposes The sales tax identification number of the buyers<br/>Note: This information may affect how the buyer the invoice settled (such as in relation to social security contributions). So<br/>e.g. In some countries, if the buyers is not reported for tax, the buyer will withhold the tax amount and pay it on behalf of the<br/>buyers. Sales tax number with a prefixed country code. A supplier registered as subject to VAT must provide his sales tax<br/>identification number, unless he uses a tax agent._

#### Signature

```php
public function addDocumentBuyerTaxRegistration(
  ?string $taxRegType = null,
  ?string $taxRegId = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxRegType | string | :heavy_check_mark: | __BT-48-0, From BASIC WL__ Type of tax number (FC = Tax number, VA = Sales tax identification number)
| taxRegId | string | :heavy_check_mark: | __BT-48, From BASIC WL__ Tax number or sales tax identification number

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentBuyerVATRegistrationNumber

#### Summary

_Add information about the buyers's VAT Registration Number (Umsatzsteueridentnummer)_

#### Signature

```php
public function addDocumentBuyerVATRegistrationNumber(
  ?string $vatRegNo = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| vatRegNo | string | :heavy_check_mark: | __BT-48, From MINIMUM/EN 16931__ VAT Registration Number (Umsatzsteueridentnummer)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentBuyerTaxNumber

#### Summary

_Add information about the buyer's Tax Number (Steuernummer)_

#### Signature

```php
public function addDocumentBuyerTaxNumber(?string $taxNo = null): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxNo | string | :heavy_check_mark: | __BT-48, From MINIMUM/EN 16931__ Tax Number (Steuernummer)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentBuyerAddress

#### Summary

_Sets detailed information on the business address of the buyer_

#### Signature

```php
public function setDocumentBuyerAddress(
  ?string $lineOne = null,
  ?string $lineTwo = null,
  ?string $lineThree = null,
  ?string $postCode = null,
  ?string $city = null,
  ?string $country = null,
  ?string $subDivision = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineOne | string | :heavy_check_mark: | __BT-50, From BASIC WL__ The main line in the buyers address. This is usually the street name and house number or the post office box
| lineTwo | string | :heavy_check_mark: | __BT-51, From BASIC WL__ Line 2 of the buyers address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| lineThree | string | :heavy_check_mark: | __BT-163, From BASIC WL__ Line 3 of the buyers address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postCode | string | :heavy_check_mark: | __BT-53, From BASIC WL__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BT-52, From BASIC WL__ Usual name of the city or municipality in which the buyers address is located
| country | string | :heavy_check_mark: | __BT-55, From BASIC WL__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subDivision | string | :heavy_check_mark: | __BT-54, From BASIC WL__ The buyers state

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentBuyerLegalOrganisation

#### Summary

_Set legal organisation of the buyer party_

#### Signature

```php
public function setDocumentBuyerLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalOrgId | string | :heavy_check_mark: | __BT-47, From MINIMUM__ An identifier issued by an official registrar that identifies the buyer as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided, it should be known to the buyer and buyer
| legalOrgType | string | :heavy_check_mark: | __BT-47-1, From MINIMUM__ The identifier for the identification scheme of the legal registration of the buyer. If the identification scheme is used, it must be selected from ISO/IEC 6523 list
| legalOrgName | string | :heavy_check_mark: | __BT-45, From EN 16931__ A name by which the buyer is known, if different from the buyers name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentBuyerContact

#### Summary

_Set contact of the buyer party_

_For EN 16931-compliant CII output, `$contactPersonName` and `$contactDepartmentName` are alternative CII representations<br/>of the buyer contact point (BT-56) and must not both be populated (CII-SR-466). The builder does not apply any precedence._

#### Signature

```php
public function setDocumentBuyerContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-56, From EN 16931__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT-56-0, From EN 16931__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT-57, From EN 16931__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-115, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-58, From EN 16931__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentBuyerContact

#### Summary

_Add an (additional) contact to the buyer party contact person (EXTENDED Profile only)_

_For EN 16931-compliant CII output, `$contactPersonName` and `$contactDepartmentName` are alternative CII representations<br/>of the buyer contact point (BT-56) and must not both be populated (CII-SR-466). The builder does not apply any precedence._

#### Signature

```php
public function addDocumentBuyerContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-56, From EN 16931__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT-56-0, From EN 16931__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT-57, From EN 16931__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-115, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-58, From EN 16931__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentBuyerCommunication

#### Summary

_Set the buyers's electronic communication information_

#### Signature

```php
public function setDocumentBuyerCommunication(
  ?string $uriScheme,
  ?string $uri,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriScheme | string | :heavy_check_mark: | __BT-49-1, From BASIC WL__ The identifier for the identification scheme of the buyer's electronic address
| uri | string | :heavy_check_mark: | __BT-49, From BASIC WL__ Specifies the buyer's electronic address to which the invoice is sent

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentSellerTaxRepresentativeTradeParty

#### Summary

_Sets the Information about the seller's tax representative_

#### Signature

```php
public function setDocumentSellerTaxRepresentativeTradeParty(
  string $name,
  ?string $id = null,
  ?string $description = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | __BT-62, From BASIC WL__ The full name of the seller's tax agent
| id | string | :heavy_check_mark: | __BT-X-116, From EXTENDED__ An identifier of the sellers tax agent
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the sellers tax agent

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentSellerTaxRepresentativeGlobalId

#### Summary

_Add a global id for the seller's Tax representative party_

#### Signature

```php
public function addDocumentSellerTaxRepresentativeGlobalId(
  ?string $globalID = null,
  ?string $globalIDType = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | __BT-X-117, From EXTENDED__ The seller's tax agent identifier identification scheme is an identifier uniquely assigned to a seller by a global registration organization
| globalIDType | string | :heavy_check_mark: | __BT-X-117-1, From EXTENDED__ If the identifier is used for the identification scheme, it must be selected from the entries in the list published by the ISO / IEC 6523 Maintenance Agency

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentSellerTaxRepresentativeTaxRegistration

#### Summary

_Add Tax registration to seller's tax representative party_

#### Signature

```php
public function addDocumentSellerTaxRepresentativeTaxRegistration(
  ?string $taxRegType = null,
  ?string $taxRegId = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxRegType | string | :heavy_check_mark: | __BT-63-0, From BASIC WL__ Type of tax number (FC = Tax number, VA = Sales tax identification number)
| taxRegId | string | :heavy_check_mark: | __BT-63, From BASIC WL__ Tax number or sales tax identification number

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentSellerTaxRepresentativeAddress

#### Summary

_Sets the postal address of the seller's tax representative party_

#### Signature

```php
public function setDocumentSellerTaxRepresentativeAddress(
  ?string $lineOne = null,
  ?string $lineTwo = null,
  ?string $lineThree = null,
  ?string $postCode = null,
  ?string $city = null,
  ?string $country = null,
  ?string $subDivision = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineOne | string | :heavy_check_mark: | __BT-64, From BASIC WL__ The main line in the sellers tax agent address. This is usually the street name and house number or the post office box
| lineTwo | string | :heavy_check_mark: | __BT-65, From BASIC WL__ Line 2 of the sellers tax agent address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| lineThree | string | :heavy_check_mark: | __BT-164, From BASIC WL__ Line 3 of the sellers tax agent address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postCode | string | :heavy_check_mark: | __BT-67, From BASIC WL__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BT-66, From BASIC WL__ Usual name of the city or municipality in which the sellers tax agent address is located
| country | string | :heavy_check_mark: | __BT-69, From BASIC WL__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subDivision | string | :heavy_check_mark: | __BT-68, From BASIC WL__ The sellers tax agent state

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentSellerTaxRepresentativeLegalOrganisation

#### Summary

_Set legal organisation of the seller's tax representative party_

#### Signature

```php
public function setDocumentSellerTaxRepresentativeLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalOrgId | string | :heavy_check_mark: |  An identifier issued by an official registrar that identifies the seller tax agent as a legal entity or legal person
| legalOrgType | string | :heavy_check_mark: |  The identifier for the identification scheme of the legal registration of the sellers tax agent. If the identification scheme is used, it must be selected from  ISO/IEC 6523 list
| legalOrgName | string | :heavy_check_mark: |  A name by which the sellers tax agent is known, if different from the  sellers tax agent name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentSellerTaxRepresentativeContact

#### Summary

_Set detailed information on the seller's tax representative party contact person_

#### Signature

```php
public function setDocumentSellerTaxRepresentativeContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-120, From EXTENDED__ Such as personal name, name of contact person or department or office
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-121, From EXTENDED__ If a contact person is specified, either the name or the department must be transmitted
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-122, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-123, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-124, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentSellerTaxRepresentativeContact

#### Summary

_Add an (additional) contact to the seller's tax representative party (EXTENDED Profile only)_

#### Signature

```php
public function addDocumentSellerTaxRepresentativeContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-120, From EXTENDED__ Such as personal name, name of contact person or department or office
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-121, From EXTENDED__ If a contact person is specified, either the name or the department must be transmitted
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-122, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-123, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-124, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentBuyerTaxRepresentativeTradeParty

#### Summary

_Sets the information about the buyer's tax representative party (BG-X-54, EXTENDED Profile)_

#### Signature

```php
public function setDocumentBuyerTaxRepresentativeTradeParty(
  string $name,
  ?string $id = null,
  ?string $description = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | __BT-X-362, From EXTENDED__ The full name of the buyer's tax representative
| id | string | :heavy_check_mark: | __BT-X-364, From EXTENDED__ An identifier of the buyer's tax representative
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the buyer's tax representative

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentBuyerTaxRepresentativeGlobalId

#### Summary

_Add a global id for the buyer's tax representative party_

#### Signature

```php
public function addDocumentBuyerTaxRepresentativeGlobalId(
  ?string $globalID = null,
  ?string $globalIDType = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | __BT-X-365, From EXTENDED__ The buyer's tax representative identifier identification scheme is an identifier uniquely assigned to a party by a global registration organization
| globalIDType | string | :heavy_check_mark: | __BT-X-365-0, From EXTENDED__ If the identifier is used for the identification scheme, it must be selected from the entries in the list published by the ISO / IEC 6523 Maintenance Agency

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentBuyerTaxRepresentativeTaxRegistration

#### Summary

_Add tax registration to buyer's tax representative party_

#### Signature

```php
public function addDocumentBuyerTaxRepresentativeTaxRegistration(
  ?string $taxRegType = null,
  ?string $taxRegId = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxRegType | string | :heavy_check_mark: | __BT-X-367-0, From EXTENDED__ Type of tax number (FC = Tax number, VA = Sales tax identification number)
| taxRegId | string | :heavy_check_mark: | __BT-X-367, From EXTENDED__ Tax number or sales tax identification number

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentBuyerTaxRepresentativeAddress

#### Summary

_Sets the postal address of the buyer's tax representative party_

#### Signature

```php
public function setDocumentBuyerTaxRepresentativeAddress(
  ?string $lineOne = null,
  ?string $lineTwo = null,
  ?string $lineThree = null,
  ?string $postCode = null,
  ?string $city = null,
  ?string $country = null,
  ?string $subDivision = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineOne | string | :heavy_check_mark: | __BT-X-383, From EXTENDED__ The main line in the buyer's tax representative address
| lineTwo | string | :heavy_check_mark: | __BT-X-384, From EXTENDED__ Line 2 of the buyer's tax representative address
| lineThree | string | :heavy_check_mark: | __BT-X-385, From EXTENDED__ Line 3 of the buyer's tax representative address
| postCode | string | :heavy_check_mark: | __BT-X-382, From EXTENDED__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BT-X-386, From EXTENDED__ Usual name of the city or municipality in which the buyer's tax representative address is located
| country | string | :heavy_check_mark: | __BT-X-387, From EXTENDED__ Code used to identify the country. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency "Codes for the representation of names of countries and their subdivisions"
| subDivision | string | :heavy_check_mark: | __BT-X-388, From EXTENDED__ The buyer's tax representative state

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentBuyerTaxRepresentativeLegalOrganisation

#### Summary

_Set legal organisation of the buyer's tax representative party_

#### Signature

```php
public function setDocumentBuyerTaxRepresentativeLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalOrgId | string | :heavy_check_mark: |  An identifier issued by an official registrar that identifies the buyer's tax representative as a legal entity or legal person
| legalOrgType | string | :heavy_check_mark: |  The identifier for the identification scheme of the legal registration of the buyer's tax representative. If the identification scheme is used, it must be selected from ISO/IEC 6523 list
| legalOrgName | string | :heavy_check_mark: |  A name by which the buyer's tax representative is known, if different from the buyer's tax representative name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentBuyerTaxRepresentativeContact

#### Summary

_Set detailed information on the buyer's tax representative party contact person BG-X-55_

#### Signature

```php
public function setDocumentBuyerTaxRepresentativeContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-369, From EXTENDED__ Such as personal name, name of contact person or department or office
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-370, From EXTENDED__ If a contact person is specified, either the name or the department must be transmitted
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-372, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-373, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-374, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentBuyerTaxRepresentativeContact

#### Summary

_Add an (additional) contact to the buyer's tax representative party (EXTENDED Profile only)_

#### Signature

```php
public function addDocumentBuyerTaxRepresentativeContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-369, From EXTENDED__ Such as personal name, name of contact person or department or office
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-370, From EXTENDED__ If a contact person is specified, either the name or the department must be transmitted
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-372, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-373, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-374, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentProductEndUser

#### Summary

_Detailed information on the deviating end user (general informaton)_

#### Signature

```php
public function setDocumentProductEndUser(
  string $name,
  ?string $id = null,
  ?string $description = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | __BT-X-128, From EXTENDED__ Name/company name of the end user
| id | string | :heavy_check_mark: | __BT-X-126, From EXTENDED__ An identifier of the product end user
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the product end user

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentProductEndUserGlobalId

#### Summary

_Add a Global identifier of the deviating end user_

#### Signature

```php
public function addDocumentProductEndUserGlobalId(
  ?string $globalID = null,
  ?string $globalIDType = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | __BT-X-127, From EXTENDED__ The identifier is uniquely assigned to a party by a global registration organization
| globalIDType | string | :heavy_check_mark: | __BT-X-127-0, From EXTENDED__ If the identifier is used for the identification scheme, it must be selected from the entries in the list published by the ISO / IEC 6523 Maintenance Agency

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentProductEndUserTaxRegistration

#### Summary

_Add Tax registration to the deviating end user_

#### Signature

```php
public function addDocumentProductEndUserTaxRegistration(
  ?string $taxRegType = null,
  ?string $taxRegId = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxRegType | string | :heavy_check_mark: |  Type of tax number (FC = Tax number, VA = Sales tax identification number)
| taxRegId | string | :heavy_check_mark: |  Tax number or sales tax identification number

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentProductEndUserAddress

#### Summary

_Sets the postal address of the Product Enduser party_

#### Signature

```php
public function setDocumentProductEndUserAddress(
  ?string $lineOne = null,
  ?string $lineTwo = null,
  ?string $lineThree = null,
  ?string $postCode = null,
  ?string $city = null,
  ?string $country = null,
  ?string $subDivision = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineOne | string | :heavy_check_mark: | __BT-X-397, From EXTENDED__ The main line in the product end users address. This is usually the street name and house number or the post office box
| lineTwo | string | :heavy_check_mark: | __BT-X-398, From EXTENDED__ Line 2 of the product end users address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| lineThree | string | :heavy_check_mark: | __BT-X-399, From EXTENDED__ Line 3 of the product end users address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postCode | string | :heavy_check_mark: | __BT-X-396, From EXTENDED__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BT-X-400, From EXTENDED__ Usual name of the city or municipality in which the product end users address is located
| country | string | :heavy_check_mark: | __BT-X-401, From EXTENDED__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subDivision | string | :heavy_check_mark: | __BT-X-402, From EXTENDED__ The product end users state

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentProductEndUserLegalOrganisation

#### Summary

_Set legal organisation of the Product Enduser party_

#### Signature

```php
public function setDocumentProductEndUserLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalOrgId | string | :heavy_check_mark: | __BT-X-129, From EXTENDED__ An identifier issued by an official registrar that identifies the product end user as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided, it should be known to all trade parties
| legalOrgType | string | :heavy_check_mark: | __BT-X-129-0, From EXTENDED__The identifier for the identification scheme of the legal registration of the product end user. If the identification scheme is used, it must be selected from ISO/IEC 6523 list
| legalOrgName | string | :heavy_check_mark: | __BT-X-130, From EXTENDED__ A name by which the product end user is known, if different from the product end users name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentProductEndUserContact

#### Summary

_Set contact of the Product Enduser party_

#### Signature

```php
public function setDocumentProductEndUserContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-131, From EXTENDED__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-132, From EXTENDED__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-133, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-134, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-135, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentProductEndUserContact

#### Summary

_Add an (additional) contact to the Product Enduser party (EXTENDED Profile only)_

#### Signature

```php
public function addDocumentProductEndUserContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-131, From EXTENDED__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-132, From EXTENDED__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-133, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-134, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-135, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentShipTo

#### Summary

_Ship-To_

#### Signature

```php
public function setDocumentShipTo(
  ?string $name = null,
  ?string $id = null,
  ?string $description = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-70, From BASIC WL__ The name of the party to whom the goods are being delivered or for whom the services are being performed. Must be used if the recipient of the goods or services is not the same as the buyer.
| id | string | :heavy_check_mark: | __BT-71, From BASIC WL__ An identifier for the place where the goods are delivered or where the services are provided. Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and seller, e.g. a previously exchanged identifier assigned by the buyer or seller.
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the party

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentShipTolId

#### Summary

_Add an id to the Ship-to Trade Party_

#### Signature

```php
public function addDocumentShipTolId(string $id): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | __BT-71, From BASIC WL__ An identifier for the place where the goods are delivered or where the services are provided. Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and seller, e.g. a previously exchanged identifier assigned by the buyer or seller.

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentShipToGlobalId

#### Summary

_Add a global id for the Ship-to Trade Party_

#### Signature

```php
public function addDocumentShipToGlobalId(
  ?string $globalID = null,
  ?string $globalIDType = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | __BT-71-0, From BASIC WL__ Global identifier of the goods recipient
| globalIDType | string | :heavy_check_mark: | __BT-71-1, From BASIC WL__ Type of global identification number, must be selected from the entries in the list published by the ISO / IEC 6523 Maintenance Agency

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentShipToTaxRegistration

#### Summary

_Add Tax registration to Ship-To Trade party_

#### Signature

```php
public function addDocumentShipToTaxRegistration(
  ?string $taxRegType = null,
  ?string $taxRegId = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxRegType | string | :heavy_check_mark: | __BT-X-161-0, From EXTENDED__ Type of tax number (FC = Tax number, VA = Sales tax identification number)
| taxRegId | string | :heavy_check_mark: | __BT-X-161, From EXTENDED__ Tax number or sales tax identification number

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentShipToAddress

#### Summary

_Sets the postal address of the Ship-To party_

#### Signature

```php
public function setDocumentShipToAddress(
  ?string $lineOne = null,
  ?string $lineTwo = null,
  ?string $lineThree = null,
  ?string $postCode = null,
  ?string $city = null,
  ?string $country = null,
  ?string $subDivision = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineOne | string | :heavy_check_mark: | __BT-75, From BASIC WL__ The main line in the party's address. This is usually the street name and house number or the post office box
| lineTwo | string | :heavy_check_mark: | __BT-76, From BASIC WL__ Line 2 of the party's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| lineThree | string | :heavy_check_mark: | __BT-165, From BASIC WL__ Line 3 of the party's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postCode | string | :heavy_check_mark: | __BT-78, From BASIC WL__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BT-77, From BASIC WL__ Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | __BT-80, From BASIC WL__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subDivision | string | :heavy_check_mark: | __BT-79, From BASIC WL__ The party's state

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentShipToLegalOrganisation

#### Summary

_Set legal organisation of the Ship-To party_

#### Signature

```php
public function setDocumentShipToLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalOrgId | string | :heavy_check_mark: | __BT-X-153, From EXTENDED__ An identifier issued by an official registrar that identifies the party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided, it should be known to the buyer or seller party
| legalOrgType | string | :heavy_check_mark: | __BT-X-153-0, From EXTENDED__ The identifier for the identification scheme of the legal registration of the party. In particular, the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalOrgName | string | :heavy_check_mark: | __BT-X-154, From EXTENDED__ A name by which the party is known, if different from the party's name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentShipToContact

#### Summary

_Set contact of the Ship-To party_

#### Signature

```php
public function setDocumentShipToContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-155, From EXTENDED__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-156, From EXTENDED__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-157, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-158, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-159, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentShipToContact

#### Summary

_Add an (additional) contact to the Ship-To party_

#### Signature

```php
public function addDocumentShipToContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-155, From EXTENDED__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-156, From EXTENDED__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-157, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-158, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-159, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentUltimateShipTo

#### Summary

_Detailed information on the different end recipient_

#### Signature

```php
public function setDocumentUltimateShipTo(
  ?string $name = null,
  ?string $id = null,
  ?string $description = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-X-164, From EXTENDED__ Name or company name of the different end recipient
| id | string | :heavy_check_mark: | __BT-X-162, From EXTENDED__ Identification of the different end recipient. Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes.
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the different end recipient

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentUltimateShipToId

#### Summary

_Add an id to the different end recipient_

#### Signature

```php
public function addDocumentUltimateShipToId(string $id): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | __BT-X-162, From EXTENDED__ Identification of the different end recipient. Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes.

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentUltimateShipToGlobalId

#### Summary

_Add a global id for the different end recipient_

#### Signature

```php
public function addDocumentUltimateShipToGlobalId(
  ?string $globalID = null,
  ?string $globalIDType = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | __BT-X-163, From EXTENDED__ Global identifier of the different end recipient
| globalIDType | string | :heavy_check_mark: | __BT-X-163-0, From EXTENDED__ Type of global identification number, must be selected from the entries in the list published by the ISO / IEC 6523 Maintenance Agency

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentUltimateShipToTaxRegistration

#### Summary

_Add Tax registration to the different end recipient_

#### Signature

```php
public function addDocumentUltimateShipToTaxRegistration(
  ?string $taxRegType = null,
  ?string $taxRegId = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxRegType | string | :heavy_check_mark: | __BT-X-180-0, From EXTENDED__ Type of tax number (FC = Tax number, VA = Sales tax identification number)
| taxRegId | string | :heavy_check_mark: | __BT-X-180, From EXTENDED__ Tax number or sales tax identification number

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentUltimateShipToAddress

#### Summary

_Sets the postal address of the different end recipient_

#### Signature

```php
public function setDocumentUltimateShipToAddress(
  ?string $lineOne = null,
  ?string $lineTwo = null,
  ?string $lineThree = null,
  ?string $postCode = null,
  ?string $city = null,
  ?string $country = null,
  ?string $subDivision = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineOne | string | :heavy_check_mark: | __BT-X-173, From EXTENDED__ The main line in the party's address. This is usually the street name and house number or the post office box. For major customer addresses, this field must be filled with "-".
| lineTwo | string | :heavy_check_mark: | __BT-X-174, From EXTENDED__ Line 2 of the party's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| lineThree | string | :heavy_check_mark: | __BT-X-175, From EXTENDED__ Line 3 of the party's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postCode | string | :heavy_check_mark: | __BT-X-172, From EXTENDED__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BT-X-176, From EXTENDED__ Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | __BT-X-177, From EXTENDED__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subDivision | string | :heavy_check_mark: | __BT-X-178, From EXTENDED__ The party's state

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentUltimateShipToLegalOrganisation

#### Summary

_Set legal organisation of the different end recipient_

#### Signature

```php
public function setDocumentUltimateShipToLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalOrgId | string | :heavy_check_mark: | __BT-X-165, From EXTENDED__ An identifier issued by an official registrar that identifies the party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided, it should be known to the buyer or seller party
| legalOrgType | string | :heavy_check_mark: | __BT-X-165-0, From EXTENDED__ The identifier for the identification scheme of the legal registration of the party. In particular, the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalOrgName | string | :heavy_check_mark: | __BT-X-166, From EXTENDED__ A name by which the party is known, if different from the party's name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentUltimateShipToContact

#### Summary

_Set contact of the different end recipient_

#### Signature

```php
public function setDocumentUltimateShipToContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-167, From EXTENDED__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-168, From EXTENDED__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-169, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-170, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-171, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentUltimateShipToContact

#### Summary

_Add an (additional) contact to the different end recipient._

#### Signature

```php
public function addDocumentUltimateShipToContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-167, From EXTENDED__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-168, From EXTENDED__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-169, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-170, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-171, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentShipFrom

#### Summary

_Set detailed information of the deviating consignor party_

#### Signature

```php
public function setDocumentShipFrom(
  ?string $name = null,
  ?string $id = null,
  ?string $description = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-X-183, From EXTENDED__ The name of the party
| id | string | :heavy_check_mark: | __BT-X-181, From EXTENDED__ An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g. a previously exchanged identifier assigned by the buyer or seller.
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the party

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentShipFromId

#### Summary

_Add an id to the deviating consignor party_

#### Signature

```php
public function addDocumentShipFromId(string $id): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | __BT-X-181, From EXTENDED__ An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g. a previously exchanged identifier assigned by the buyer or seller.

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentShipFromGlobalId

#### Summary

_Add a global id for the deviating consignor party_

#### Signature

```php
public function addDocumentShipFromGlobalId(
  ?string $globalID = null,
  ?string $globalIDType = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | __BT-X-182, From EXTENDED__ Global identifier of the goods recipient
| globalIDType | string | :heavy_check_mark: | __BT-X-182-0, From EXTENDED__ Type of global identification number, must be selected from the entries in the list published by the ISO / IEC 6523 Maintenance Agency

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentShipFromTaxRegistration

#### Summary

_Add Tax registration to the deviating consignor party_

#### Signature

```php
public function addDocumentShipFromTaxRegistration(
  ?string $taxRegType = null,
  ?string $taxRegId = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxRegType | string | :heavy_check_mark: |  Type of tax number (FC = Tax number, VA = Sales tax identification number)
| taxRegId | string | :heavy_check_mark: |  Tax number or sales tax identification number

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentShipFromAddress

#### Summary

_Sets the postal address of the deviating consignor party_

#### Signature

```php
public function setDocumentShipFromAddress(
  ?string $lineOne = null,
  ?string $lineTwo = null,
  ?string $lineThree = null,
  ?string $postCode = null,
  ?string $city = null,
  ?string $country = null,
  ?string $subDivision = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineOne | string | :heavy_check_mark: | __BT-X-192, From EXTENDED__ The main line in the party's address. This is usually the street name and house number or the post office box
| lineTwo | string | :heavy_check_mark: | __BT-X-193, From EXTENDED__ Line 2 of the party's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| lineThree | string | :heavy_check_mark: | __BT-X-194, From EXTENDED__ Line 3 of the party's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postCode | string | :heavy_check_mark: | __BT-X-191, From EXTENDED__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BT-X-195, From EXTENDED__ Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | __BT-X-196, From EXTENDED__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subDivision | string | :heavy_check_mark: | __BT-X-197, From EXTENDED__ The party's state

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentShipFromLegalOrganisation

#### Summary

_Set legal organisation of the deviating consignor party_

#### Signature

```php
public function setDocumentShipFromLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalOrgId | string | :heavy_check_mark: | __BT-X-184, From EXTENDED__ An identifier issued by an official registrar that identifies the party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided, it should be known to the buyer or seller party
| legalOrgType | string | :heavy_check_mark: | __BT-X-184-0, From EXTENDED__ The identifier for the identification scheme of the legal registration of the party. In particular, the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalOrgName | string | :heavy_check_mark: | __BT-X-185, From EXTENDED__ A name by which the party is known, if different from the party's name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentShipFromContact

#### Summary

_Set contact of the deviating consignor party_

#### Signature

```php
public function setDocumentShipFromContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-186, From EXTENDED__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-187, From EXTENDED__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-188, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-189, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-190, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentShipFromContact

#### Summary

_Add an (additional) contact to the deviating consignor party_

#### Signature

```php
public function addDocumentShipFromContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-186, From EXTENDED__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-187, From EXTENDED__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-188, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-189, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-190, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentInvoicer

#### Summary

_Detailed information about the Invoicer Party_

#### Signature

```php
public function setDocumentInvoicer(
  string $name,
  ?string $id = null,
  ?string $description = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | __BT-X-207, From EXTENDED__ The name of the party
| id | string | :heavy_check_mark: | __BT-X-205, From EXTENDED__ An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g. a previously exchanged identifier assigned by the buyer or seller.
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the party

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentInvoicerId

#### Summary

_Add an id to the Invoicer Party_

#### Signature

```php
public function addDocumentInvoicerId(string $id): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | __BT-X-205, From EXTENDED__ An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g. a previously exchanged identifier assigned by the buyer or seller.

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentInvoicerGlobalId

#### Summary

_Add a global id to the Invoicer Party_

#### Signature

```php
public function addDocumentInvoicerGlobalId(
  ?string $globalID = null,
  ?string $globalIDType = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | __BT-X-206, From EXTENDED__ Global identifier of the goods recipient
| globalIDType | string | :heavy_check_mark: | __BT-X-206-0, From EXTENDED__ Type of global identification number, must be selected from the entries in the list published by the ISO / IEC 6523 Maintenance Agency

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentInvoicerTaxRegistration

#### Summary

_Add Tax registration to Invoicer Party_

#### Signature

```php
public function addDocumentInvoicerTaxRegistration(
  ?string $taxRegType = null,
  ?string $taxRegId = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxRegType | string | :heavy_check_mark: |  Type of tax number (FC = Tax number, VA = Sales tax identification number)
| taxRegId | string | :heavy_check_mark: |  Tax number or sales tax identification number

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentInvoicerAddress

#### Summary

_Sets the postal address of the Invoicer Party_

#### Signature

```php
public function setDocumentInvoicerAddress(
  ?string $lineOne = null,
  ?string $lineTwo = null,
  ?string $lineThree = null,
  ?string $postCode = null,
  ?string $city = null,
  ?string $country = null,
  ?string $subDivision = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineOne | string | :heavy_check_mark: | __BT-X-216, From EXTENDED__ The main line in the party's address. This is usually the street name and house number or the post office box
| lineTwo | string | :heavy_check_mark: | __BT-X-217, From EXTENDED__ Line 2 of the party's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| lineThree | string | :heavy_check_mark: | __BT-X-218, From EXTENDED__ Line 3 of the party's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postCode | string | :heavy_check_mark: | __BT-X-215, From EXTENDED__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BT-X-219, From EXTENDED__ Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | __BT-X-220, From EXTENDED__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subDivision | string | :heavy_check_mark: | __BT-X-221, From EXTENDED__ The party's state

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentInvoicerLegalOrganisation

#### Summary

_Set legal organisation of the Invoicer Party_

#### Signature

```php
public function setDocumentInvoicerLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalOrgId | string | :heavy_check_mark: | __BT-X-208, From EXTENDED__ An identifier issued by an official registrar that identifies the party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided, it should be known to the buyer or seller party
| legalOrgType | string | :heavy_check_mark: | __BT-X-208-0, From EXTENDED__ The identifier for the identification scheme of the legal registration of the party. In particular, the following scheme codes are used: 0021 : SWIFT, 0088 : EAN,* 0060 : DUNS, 0177 : ODETTE
| legalOrgName | string | :heavy_check_mark: | __BT-X-209, From EXTENDED__ A name by which the party is known, if different from the party's name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentInvoicerContact

#### Summary

_Set contact of the Invoicer Party_

#### Signature

```php
public function setDocumentInvoicerContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-210, From EXTENDED__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-211, From EXTENDED__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-212, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-213, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-214, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentInvoicerContact

#### Summary

_Add an (additional) contact to the Invoicer Party_

#### Signature

```php
public function addDocumentInvoicerContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-210, From EXTENDED__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-211, From EXTENDED__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-212, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-213, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-214, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentInvoicee

#### Summary

_Set detailed information on the different invoice recipient_

#### Signature

```php
public function setDocumentInvoicee(
  string $name,
  ?string $id = null,
  ?string $description = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | __BT-X-226, From EXTENDED__ The name of the party
| id | string | :heavy_check_mark: | __BT-X-224, From EXTENDED__ An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g. a previously exchanged identifier assigned by the buyer or seller.
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the party

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentInvoiceeId

#### Summary

_Add an id to the Invoicee Party_

#### Signature

```php
public function addDocumentInvoiceeId(string $id): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | __BT-X-224, From EXTENDED__ An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g. a previously exchanged identifier assigned by the buyer or seller.

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentInvoiceeGlobalId

#### Summary

_Add a global id for the Invoicee Party_

#### Signature

```php
public function addDocumentInvoiceeGlobalId(
  ?string $globalID = null,
  ?string $globalIDType = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | __BT-X-225, From EXTENDED__ Global identification number
| globalIDType | string | :heavy_check_mark: | __BT-X-225-0, From EXTENDED__ Type of global identification number, must be selected from the entries in the list published by the ISO / IEC 6523 Maintenance Agency

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentInvoiceeTaxRegistration

#### Summary

_Add Tax registration to the Invoicee Party_

#### Signature

```php
public function addDocumentInvoiceeTaxRegistration(
  ?string $taxRegType = null,
  ?string $taxRegId = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxRegType | string | :heavy_check_mark: | __BT-X-242-0, From EXTENDED__ Type of tax number (FC = Tax number, VA = Sales tax identification number)
| taxRegId | string | :heavy_check_mark: | __BT-X-242, From EXTENDED__ Tax number or sales tax identification number

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentInvoiceeAddress

#### Summary

_Sets the postal address of the Invoicee Party_

#### Signature

```php
public function setDocumentInvoiceeAddress(
  ?string $lineOne = null,
  ?string $lineTwo = null,
  ?string $lineThree = null,
  ?string $postCode = null,
  ?string $city = null,
  ?string $country = null,
  ?string $subDivision = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineOne | string | :heavy_check_mark: | __BT-X-235, From EXTENDED__ The main line in the party's address. This is usually the street name and house number or the post office box
| lineTwo | string | :heavy_check_mark: | __BT-X-236, From EXTENDED__ Line 2 of the party's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| lineThree | string | :heavy_check_mark: | __BT-X-237, From EXTENDED__ Line 3 of the party's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postCode | string | :heavy_check_mark: | __BT-X-234, From EXTENDED__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BT-X-238, From EXTENDED__ Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | __BT-X-239, From EXTENDED__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subDivision | string | :heavy_check_mark: | __BT-X-240, From EXTENDED__ The party's state

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentInvoiceeLegalOrganisation

#### Summary

_Set legal organisation of the Invoicee Party_

#### Signature

```php
public function setDocumentInvoiceeLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalOrgId | string | :heavy_check_mark: | __BT-X-227, From EXTENDED__ An identifier issued by an official registrar that identifies the party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided, it should be known to the buyer or seller party
| legalOrgType | string | :heavy_check_mark: | __BT-X-227-0, From EXTENDED__ The identifier for the identification scheme of the legal registration of the party. In particular, the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalOrgName | string | :heavy_check_mark: | __BT-X-228, From EXTENDED__ A name by which the party is known, if different from the party's name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentInvoiceeContact

#### Summary

_Set contact of the Invoicee Party_

#### Signature

```php
public function setDocumentInvoiceeContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-229, From EXTENDED__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-230, From EXTENDED__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-231, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-232, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-233, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentInvoiceeContact

#### Summary

_Add an (additional) contact to the Invoicee Party_

#### Signature

```php
public function addDocumentInvoiceeContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-229, From EXTENDED__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-230, From EXTENDED__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-231, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-232, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-233, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPayee

#### Summary

_Set detailed information about the payee, i.e. about the place that receives the payment._

_The role of the payee may also be performed by a party other than the seller, e.g. by a factoring service._

#### Signature

```php
public function setDocumentPayee(
  string $name,
  ?string $id = null,
  ?string $description = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | __BT-59, From BASIC WL__ The name of the party. Must be used if the payee is not the same as the seller. However, the name of the payee may match the name of the seller.
| id | string | :heavy_check_mark: | __BT-60, From BASIC WL__ An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g. a previously exchanged identifier assigned by the buyer or seller.
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the party

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPayeeId

#### Summary

_Add an id to the payee trade party_

#### Signature

```php
public function addDocumentPayeeId(string $id): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | __BT-60, From BASIC WL__ An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g. a previously exchanged identifier assigned by the buyer or seller.

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPayeeGlobalId

#### Summary

_Add a global id for the payee trade party_

#### Signature

```php
public function addDocumentPayeeGlobalId(
  ?string $globalID = null,
  ?string $globalIDType = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | __BT-60-0, From BASIC WL__ Global identification number
| globalIDType | string | :heavy_check_mark: | __BT-60-1, From BASIC WL__ Type of global identification number, must be selected from the entries in the list published by the ISO / IEC 6523 Maintenance Agency

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPayeeTaxRegistration

#### Summary

_Add Tax registration to payee trade party_

#### Signature

```php
public function addDocumentPayeeTaxRegistration(
  ?string $taxRegType = null,
  ?string $taxRegId = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxRegType | string | :heavy_check_mark: | __BT-X-257-0, From EXTENDED__ Type of tax number (FC = Tax number, VA = Sales tax identification number)
| taxRegId | string | :heavy_check_mark: | __BT-X-257, From EXTENDED Tax number or sales tax identification number

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPayeeAddress

#### Summary

_Sets the postal address of the payee trade party_

#### Signature

```php
public function setDocumentPayeeAddress(
  ?string $lineOne = null,
  ?string $lineTwo = null,
  ?string $lineThree = null,
  ?string $postCode = null,
  ?string $city = null,
  ?string $country = null,
  ?string $subDivision = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineOne | string | :heavy_check_mark: | __BT-X-250, From EXTENDED__ The main line in the party's address. This is usually the street name and house number or the post office box
| lineTwo | string | :heavy_check_mark: | __BT-X-251, From EXTENDED__ Line 2 of the party's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| lineThree | string | :heavy_check_mark: | __BT-X-252, From EXTENDED__ Line 3 of the party's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postCode | string | :heavy_check_mark: | __BT-X-249, From EXTENDED__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BT-X-253, From EXTENDED__ Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | __BT-X-254, From EXTENDED__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subDivision | string | :heavy_check_mark: | __BT-X-255, From EXTENDED__ The party's state

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPayeeLegalOrganisation

#### Summary

_Set legal organisation of the payee trade party_

#### Signature

```php
public function setDocumentPayeeLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalOrgId | string | :heavy_check_mark: | __BT-61, From BASIC WL__ An identifier issued by an official registrar that identifies the party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided, it should be known to the buyer or seller party
| legalOrgType | string | :heavy_check_mark: | __BT-61-1, From BASIC WL__ The identifier for the identification scheme of the legal registration of the party. In particular, the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalOrgName | string | :heavy_check_mark: | __BT-X-243, From EXTENDED__ A name by which the party is known, if different from the party's name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPayeeContact

#### Summary

_Set contact of the payee trade party_

#### Signature

```php
public function setDocumentPayeeContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-244, From EXTENDED__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-245, From EXTENDED__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-246, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-247, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-248, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPayeeContact

#### Summary

_Add an (additional) contact to the payee trade party_

#### Signature

```php
public function addDocumentPayeeContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-244, From EXTENDED__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-245, From EXTENDED__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-246, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-247, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-248, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentDeliveryTerms

#### Summary

_Set information on the delivery conditions_

#### Signature

```php
public function setDocumentDeliveryTerms(?string $code): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| code | string | :heavy_check_mark: | __BT-X-145, From EXTENDED__ The code indicating the type of delivery for these commercial delivery terms. To be selected from the entries in the list UNTDID 4053 + INCOTERMS

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentSellerOrderReferencedDocument

#### Summary

_Set details of the associated order confirmation._

#### Signature

```php
public function setDocumentSellerOrderReferencedDocument(
  string $issuerAssignedId,
  ?DateTimeInterface $issueDate = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-14, From EN 16931__ An identifier issued by the seller for a referenced sales order (Order confirmation number)
| issueDate | DateTimeInterface | :heavy_check_mark: | __BT-X-146, From EXTENDED__ Order confirmation date

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentBuyerOrderReferencedDocument

#### Summary

_Set details of the related buyer order._

#### Signature

```php
public function setDocumentBuyerOrderReferencedDocument(
  ?string $issuerAssignedId,
  ?DateTimeInterface $issueDate = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-13, From MINIMUM__ An identifier issued by the buyer for a referenced order (order number)
| issueDate | DateTimeInterface | :heavy_check_mark: | __BT-X-147, From EXTENDED__ Date of order

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentQuotationReferencedDocument

#### Summary

_Set details of the associated offer_

#### Signature

```php
public function setDocumentQuotationReferencedDocument(
  ?string $issuerAssignedId,
  ?DateTimeInterface $issueDate = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-X-403, From EXTENDED__ Offer number
| issueDate | DateTimeInterface | :heavy_check_mark: | __BT-X-404, From EXTENDED__ Date of offer

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentContractReferencedDocument

#### Summary

_Set details of the associated contract_

#### Signature

```php
public function setDocumentContractReferencedDocument(
  ?string $issuerAssignedId,
  ?DateTimeInterface $issueDate = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-12, From BASIC WL__ The contract reference should be assigned once in the context of the specific trade relationship and for a defined period of time (contract number)
| issueDate | DateTimeInterface | :heavy_check_mark: | __BT-X-26, From EXTENDED__ Contract date

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentAdditionalReferencedDocument

#### Summary

_Set information about billing documents that provide evidence of claims made in the bill_

___Notes__<br/>- The documents justifying the invoice can be used to reference a document number, which should be<br/>  known to the recipient, as well as an external document (referenced by a URL) or an embedded document (such<br/>  as a timesheet as a PDF file). The option of linking to an external document is e.g. required when it comes<br/>  to large attachments and / or sensitive information, e.g. for personal services, which must be separated<br/>  from the bill_

#### Signature

```php
public function addDocumentAdditionalReferencedDocument(
  string $issuerAssignedId,
  string $typeCode,
  ?string $uriId = null,
  mixed $name = null,
  ?string $refTypeCode = null,
  ?DateTimeInterface $issueDate = null,
  ?string $binaryDataFilename = null,
  ?string $base64EncodedData = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-122, From EN 16931__ The identifier of the tender or lot to which the invoice relates, or an identifier specified by the seller for an object on which the invoice is based, or an identifier of the document on which the invoice is based
| typeCode | string | :x: | __BT-122-0, From EN 16931__ Type of referenced document (See codelist UNTDID 1001)<br/>- Code 916 "reference paper" is used to reference the identification of the<br/>document on which the invoice is based - Code 50 "Price / sales catalog response"<br/>is used to reference the tender or the lot - Code 130 "invoice data sheet" is used<br/>to reference an identifier for an object specified by the seller
| uriId | string | :heavy_check_mark: | __BT-124, From EN 16931__ A means of locating the resource, including the primary access method intended for it, e.g. http:// or ftp://. The storage location of the external document must be used if the buyer requires further information as<br/>supporting documents for the invoiced amounts. External documents are not part of the invoice. Invoice processing should be possible without access to external documents. Access to external documents can entail certain risks.
| name | mixed | :x: | __BT-123, From EN 16931__ A description of the document, e.g. Hourly billing, usage or consumption report, etc.
| refTypeCode | string | :heavy_check_mark: | __BT-18-1, From ENN 16931__ The identifier for the identification scheme of the identifier of the item invoiced. If it is not clear to the recipient which scheme is used for the identifier, an identifier of the scheme should be used, which must be selected from UNTDID 1153 in accordance with the code list entries.
| issueDate | DateTimeInterface | :heavy_check_mark: | __BT-X-149, From EXTENDED__ Document date
| binaryDataFilename | string | :heavy_check_mark: | __BT-125, From EN 16931__ Contains a file name of an attachment document embedded as a binary object
| base64EncodedData | string | :heavy_check_mark: | __BT-125, From EN 16931__ Contains BASE64-Encoded data an attachment document embedded as a binary object. You must provide $binaryDataFilename

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentInvoiceSupportingDocumentWithUri

#### Summary

_Add an invoice supporting additional document reference with an URL which specifies the location where the information can be found<br/>The invoice supporting documents can be used to reference a document number, which should be known to the recipient, as well as an external document (referenced by a URL)._

_The option of linking to an external document is required, for example, when large attachments and/or sensitive information, e.g. for personal services, are involved,<br/>which must be separated from the invoice._

#### Signature

```php
public function addDocumentInvoiceSupportingDocumentWithUri(
  string $issuerAssignedId,
  string $uriId,
  mixed $name = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-122, From EN 16931__ Identification of the document supporting the invoice
| uriId | string | :x: | __BT-124, From EN 16931__ A means of locating the resource, including the primary access method intended for it, e.g. http:// or ftp://. The storage location of the external document must be used if the buyer requires further information as
| name | mixed | :x: | __BT-123, From EN 16931__ A description of the document, e.g. Hourly billing, usage or consumption report, etc.

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentInvoiceSupportingDocumentWithFile

#### Summary

_Add an invoice supporting additional document reference with an URL which specifies the location where the information can be found<br/>The invoice supporting documents can be used to reference both a document number, which should be known to the recipient, and an embedded file (such as a timesheet as a PDF file)._

#### Signature

```php
public function addDocumentInvoiceSupportingDocumentWithFile(
  string $issuerAssignedId,
  string $binaryDataFilename,
  mixed $name = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-122, From EN 16931__ Identification of the document supporting the invoice
| binaryDataFilename | string | :x: | __BT-125, From EN 16931__ Contains a file name of an attachment document embedded as a binary object
| name | mixed | :x: | __BT-123, From EN 16931__ A description of the document, e.g. Hourly billing, usage or consumption report, etc.

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentTenderOrLotReferenceDocument

#### Summary

_Add a tender or lot document reference_

#### Signature

```php
public function addDocumentTenderOrLotReferenceDocument(
  string $issuerAssignedId,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-122, From EN 16931__ Tender or lot reference

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentInvoicedObjectReferenceDocument

#### Summary

_Add details of the calculated object_

#### Signature

```php
public function addDocumentInvoicedObjectReferenceDocument(
  string $issuerAssignedId,
  string $refTypeCode,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-18, From EN 16931__ Depending on the application, this can be a subscription number, a telephone number, a meter reading, a vehicle, a person, etc
| refTypeCode | string | :x: | __BT-18-1, From ENN 16931__ The identifier for the identification scheme of the identifier of the item invoiced. If it is not clear to the recipient which scheme is used for the identifier, an identifier of the scheme should be used, which must be selected from UNTDID 1153 in accordance with the code list entries.

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentInvoiceSupportingDocumentWithBase64Data

#### Summary

_Add an invoice supporting additional document reference with an URL which specifies the location where the information can be found<br/>The invoice supporting documents can be used to reference both a document number, which should be known to the recipient, and an embedded file (such as a timesheet as a PDF file)._

#### Signature

```php
public function addDocumentInvoiceSupportingDocumentWithBase64Data(
  string $issuerAssignedId,
  string $attachmentFilename,
  string $base64EncodedData,
  mixed $name = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-122, From EN 16931__ Identification of the document supporting the invoice
| attachmentFilename | string | :x: | __BT-125, From EN 16931__ Contains a file name of an attachment document embedded as a binary object
| base64EncodedData | string | :x: | __BT-125, From EN 16931__ Contains BASE64-Encoded data an attachment document embedded as a binary object. You must provide $binaryDataFilename
| name | mixed | :x: | __BT-123, From EN 16931__ A description of the document, e.g. Hourly billing, usage or consumption report, etc.

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentInvoiceReferencedDocument

#### Summary

_Set a Reference to the previous invoice_

_To be used if:<br/>- a previous invoice is corrected<br/>- reference is made from a final invoice to previous partial invoices<br/>- reference is made from a final invoice to previous invoices for advance payments.     *_

#### Signature

```php
public function setDocumentInvoiceReferencedDocument(
  string $issuerAssignedId,
  ?string $typeCode = null,
  ?DateTimeInterface $issueDate = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-25, From BASIC WL__ The identification of an invoice previously sent by the seller
| typeCode | string | :heavy_check_mark: | __BT-X-555, From EXTENDED__ Type of previous invoice (code)
| issueDate | DateTimeInterface | :heavy_check_mark: | __BT-26, From BASIC WL__ Date of the previous invoice

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentInvoiceReferencedDocument

#### Summary

_Add a Reference to the previous invoice_

_To be used if:<br/>- a previous invoice is corrected<br/>- reference is made from a final invoice to previous partial invoices<br/>- reference is made from a final invoice to previous invoices for advance payments.     *_

#### Signature

```php
public function addDocumentInvoiceReferencedDocument(
  string $issuerAssignedId,
  ?string $typeCode = null,
  ?DateTimeInterface $issueDate = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-25, From BASIC WL__ The identification of an invoice previously sent by the seller
| typeCode | string | :heavy_check_mark: | __BT-X-555, From EXTENDED__ Type of previous invoice (code)
| issueDate | DateTimeInterface | :heavy_check_mark: | __BT-26, From BASIC WL__ Date of the previous invoice

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentProcuringProject

#### Summary

_Set Details of a project reference_

#### Signature

```php
public function setDocumentProcuringProject(
  string $id,
  string $name = 'Project Reference',
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | __BT-11, From EN 16931__ The identifier of the project to which the invoice relates
| name | string | :x: | __BT-11-0, From EN 16931__  The name of the project to which the invoice relates

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentUltimateCustomerOrderReferencedDocument

#### Summary

_Details of the associated end customer order_

#### Signature

```php
public function addDocumentUltimateCustomerOrderReferencedDocument(
  string $issuerAssignedId,
  ?DateTimeInterface $issueDate = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-X-150, From EXTENDED__ Order number of the end customer
| issueDate | DateTimeInterface | :heavy_check_mark: | __BT-X-151, From EXTENDED__ Date of the order issued by the end customer

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentSupplyChainEvent

#### Summary

_Set detailed information on the actual delivery_

#### Signature

```php
public function setDocumentSupplyChainEvent(?DateTimeInterface $date): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| date | DateTimeInterface | :heavy_check_mark: | __BT-72, From BASIC WL__ Actual delivery time

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentDespatchAdviceReferencedDocument

#### Summary

_Set Detailed information on the actual delivery_

#### Signature

```php
public function setDocumentDespatchAdviceReferencedDocument(
  ?string $issuerAssignedId,
  ?DateTimeInterface $issueDate = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-16, From BASIC WL__ Shipping notification reference
| issueDate | DateTimeInterface | :heavy_check_mark: | __BT-X-200, From EXTENDED__ Shipping notification date

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentReceivingAdviceReferencedDocument

#### Summary

_Set detailed information on the associated goods receipt notification_

#### Signature

```php
public function setDocumentReceivingAdviceReferencedDocument(
  string $issuerAssignedId,
  ?DateTimeInterface $issueDate = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-15, From EN 16931__ An identifier for a referenced goods receipt notification (Goods receipt number)
| issueDate | DateTimeInterface | :heavy_check_mark: | __BT-X-201, From EXTENDED__ Goods receipt date

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentDeliveryNoteReferencedDocument

#### Summary

_Set detailed information on the associated delivery bill_

#### Signature

```php
public function setDocumentDeliveryNoteReferencedDocument(
  string $issuerAssignedId,
  ?DateTimeInterface $issueDate = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-X-202, From EXTENDED__ Delivery slip number
| issueDate | DateTimeInterface | :heavy_check_mark: | __BT-X-203, From EXTENDED__ Delivery slip date

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPaymentMean

#### Summary

_Add detailed information on the payment method_

___Notes__<br/><br/>The SpecifiedTradeSettlementPaymentMeans element can only be repeated for each bank account if<br/>several bank accounts are to be transferred for transfers. The code for the payment method in the Typecode<br/>element must therefore not differ in the repetitions. The elements ApplicableTradeSettlementFinancialCard<br/>and PayerPartyDebtorFinancialAccount must not be specified for bank transfers._

#### Signature

```php
public function addDocumentPaymentMean(
  string $typeCode,
  ?string $information = null,
  ?string $cardType = null,
  ?string $cardId = null,
  ?string $cardHolderName = null,
  ?string $buyerIban = null,
  ?string $payeeIban = null,
  ?string $payeeAccountName = null,
  ?string $payeePropId = null,
  ?string $payeeBic = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| typeCode | string | :x: | __BT-81, From BASIC WL__ The expected or used means of payment, expressed as a code. The entries from the UNTDID 4461 code list must be used. A distinction should be made between SEPA and non-SEPA payments as well as between credit payments, direct debits, card payments and other means of payment In particular, the following codes can be used:<br/>- 10: cash<br/>- 20: check<br/>- 30: transfer<br/>- 42: Payment to bank account<br/>- 48: Card payment<br/>- 49: direct debit<br/>- 57: Standing order<br/>- 58: SEPA Credit Transfer<br/>- 59: SEPA Direct Debit<br/>- 97: Report
| information | string | :heavy_check_mark: | __BT-82, From EN 16931__ The expected or used means of payment expressed in text form, e.g. cash, bank transfer, direct debit, credit card, etc.
| cardType | string | :heavy_check_mark: |  The type of the card
| cardId | string | :heavy_check_mark: | __BT-87, From EN 16931__ The primary account number (PAN) to which the card used for payment belongs. In accordance with card payment security standards, an invoice should never contain a full payment card master account number. The following specification of the PCI Security Standards Council currently applies: The first 6 and last 4 digits at most are to be displayed
| cardHolderName | string | :heavy_check_mark: | __BT-88, From EN 16931__ Name of the payment card holder
| buyerIban | string | :heavy_check_mark: | __BT-91, From BASIC WL__ The account to be debited by the direct debit
| payeeIban | string | :heavy_check_mark: | __BT-84, From BASIC WL__ A unique identifier for the financial account held with a payment service provider to which the payment should be made
| payeeAccountName | string | :heavy_check_mark: | __BT-85, From BASIC WL__ The name of the payment account held with a payment service provider to which the payment should be made
| payeePropId | string | :heavy_check_mark: | __BT-84-0, From BASIC WL__ National account number (not for SEPA)
| payeeBic | string | :heavy_check_mark: | __BT-86, From EN 16931__ An identifier for the payment service provider with which the payment account is held

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPaymentMeanToCreditTransfer

#### Summary

_Sets the document payment means to _SEPA Credit Transfer__

#### Signature

```php
public function addDocumentPaymentMeanToCreditTransfer(
  string $payeeIban,
  ?string $payeeAccountName = null,
  ?string $payeePropId = null,
  ?string $payeeBic = null,
  ?string $paymentReference = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| payeeIban | string | :x: | __BT-84, From BASIC WL__ A unique identifier for the financial account held with a payment service provider to which the payment should be made
| payeeAccountName | string | :heavy_check_mark: | __BT-85, From BASIC WL__ The name of the payment account held with a payment service provider to which the payment should be made
| payeePropId | string | :heavy_check_mark: | __BT-BT-84-0, From BASIC WL__ National account number (not for SEPA)
| payeeBic | string | :heavy_check_mark: | __BT-86, From EN 16931__ An identifier for the payment service provider with which the payment account is held
| paymentReference | string | :heavy_check_mark: | __BT-83, From BASIC WL__ A text value used to link the payment to the invoice issued by the seller

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPaymentMeanToCreditTransferNonSepa

#### Summary

_Sets the document payment means to _Non-SEPA Credit Transfer__

#### Signature

```php
public function addDocumentPaymentMeanToCreditTransferNonSepa(
  string $payeeIban,
  ?string $payeeAccountName = null,
  ?string $payeePropId = null,
  ?string $payeeBic = null,
  ?string $paymentReference = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| payeeIban | string | :x: | __BT-84, From BASIC WL__ A unique identifier for the financial account held with a payment service provider to which the payment should be made
| payeeAccountName | string | :heavy_check_mark: | __BT-85, From BASIC WL__ The name of the payment account held with a payment service provider to which the payment should be made
| payeePropId | string | :heavy_check_mark: | __BT-BT-84-0, From BASIC WL__ National account number (not for SEPA)
| payeeBic | string | :heavy_check_mark: | __BT-86, From EN 16931__ An identifier for the payment service provider with which the payment account is held
| paymentReference | string | :heavy_check_mark: | __BT-83, From BASIC WL__ A text value used to link the payment to the invoice issued by the seller

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPaymentMeanToDirectDebit

#### Summary

_Sets the document payment means to _SEPA Direct Debit__

#### Signature

```php
public function addDocumentPaymentMeanToDirectDebit(
  string $buyerIban,
  ?string $creditorReferenceID = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| buyerIban | string | :x: | __BT-91, From BASIC WL__ The account to be debited by the direct debit
| creditorReferenceID | string | :heavy_check_mark: | __BT-90, From BASIC WL__ Unique bank identifier of the payee or the seller assigned by the bank of the payee or the seller

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPaymentMeanToDirectDebitNonSepa

#### Summary

_Sets the document payment means to _Non-SEPA Direct Debit__

#### Signature

```php
public function addDocumentPaymentMeanToDirectDebitNonSepa(
  string $buyerIban,
  ?string $creditorReferenceID = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| buyerIban | string | :x: | __BT-91, From BASIC WL__ The account to be debited by the direct debit
| creditorReferenceID | string | :heavy_check_mark: | __BT-90, From BASIC WL__ Unique bank identifier of the payee or the seller assigned by the bank of the payee or the seller

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPaymentMeanToPaymentCard

#### Summary

_Sets the document payment means to _Payment card__

#### Signature

```php
public function addDocumentPaymentMeanToPaymentCard(
  string $cardType,
  string $cardId,
  ?string $cardHolderName = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| cardType | string | :x: |  The type of the card
| cardId | string | :x: | __BT-87, From EN 16931__ The primary account number (PAN) to which the card used for payment belongs. In accordance with card payment security standards, an invoice should never contain a full payment card master account number. The following specification of the PCI Security Standards Council currently applies: The first 6 and last 4 digits at most are to be displayed
| cardHolderName | string | :heavy_check_mark: | __BT-88, From EN 16931__ Name of the payment card holder

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentTax

#### Summary

_Add a VAT breakdown (at document level)_

#### Signature

```php
public function addDocumentTax(
  string $categoryCode,
  string $typeCode,
  float $basisAmount,
  float $calculatedAmount,
  ?float $rateApplicablePercent = null,
  ?string $exemptionReason = null,
  ?string $exemptionReasonCode = null,
  ?float $lineTotalBasisAmount = null,
  ?float $allowanceChargeBasisAmount = null,
  ?DateTimeInterface $taxPointDate = null,
  ?string $dueDateTypeCode = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | :x: | __BT-118, From BASIC WL__ Coded description of a sales tax category<br/>The following entries from UNTDID 5305 are used (details in<br/>brackets): - Standard rate (sales tax is due according to the<br/>normal procedure) - Goods to be taxed according to the zero rate<br/>(sales tax is charged with a percentage of zero) - Tax exempt<br/>(USt./IGIC/IPSI) - Reversal of the tax liability (the rules for<br/>reversing the tax liability at USt./IGIC/IPSI apply) - VAT exempt<br/>for intra-community deliveries of goods (USt./IGIC/IPSI not levied<br/>due to rules on intra-community deliveries) - Free export item, tax<br/>not levied (VAT / IGIC/IPSI not levied due to export outside the<br/>EU) - Services outside the tax scope (sales are not subject to VAT<br/>/ IGIC/IPSI) - Canary Islands general indirect tax (IGIC tax<br/>applies) - IPSI (tax for Ceuta / Melilla) applies. The codes for<br/>the VAT category are as follows: - S = sales tax is due at the<br/>normal rate - Z = goods to be taxed according to the zero rate - E<br/>= tax exempt - AE = reversal of tax liability - K = VAT is not<br/>shown for intra-community deliveries - G = tax not levied due to<br/>export outside the EU - O = Outside the tax scope - L = IGIC<br/>(Canary Islands) - M = IPSI (Ceuta / Melilla)
| typeCode | string | :x: | __BT-118-0, From BASIC WL__ Coded description of a sales tax category. Note: Fixed value = "VAT"
| basisAmount | float | :x: | __BT-116, From BASIC WL__ Tax base amount, Each sales tax breakdown must show a category-specific tax base amount
| calculatedAmount | float | :x: | __BT-117, From BASIC WL__ The total amount to be paid for the relevant VAT category. Note: Calculated by multiplying the amount to be taxed according to the sales tax category by the sales tax rate applicable for the sales tax category concerned
| rateApplicablePercent | float | :heavy_check_mark: | __BT-119, From BASIC WL__ The sales tax rate, expressed as the percentage applicable to the sales tax category in question. Note: The code of the sales tax category and the category-specific sales tax rate must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)
| exemptionReason | string | :heavy_check_mark: | __BT-120, From BASIC WL__ Reason for tax exemption (free text)
| exemptionReasonCode | string | :heavy_check_mark: | __BT-121, From BASIC WL__ Reason given in code form for the exemption of the amount from VAT. Note: Code list issued and maintained by the Connecting Europe Facility.
| lineTotalBasisAmount | float | :heavy_check_mark: | __BT-X-262, From EXTENDED__ An amount used as the basis for calculating sales tax, duty or customs duty
| allowanceChargeBasisAmount | float | :heavy_check_mark: | __BT-X-263, From EXTENDED__ Total amount Additions and deductions to the tax rate at document level
| taxPointDate | DateTimeInterface | :heavy_check_mark: | __BT-7-00, From EN 16931__ Date on which tax is due. This is not used in Germany. Instead, the delivery and service date must be specified.
| dueDateTypeCode | string | :heavy_check_mark: | __BT-8, From BASIC WL__ The code for the date on which the VAT becomes relevant for settlement for the seller and for the buyer

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentTaxSimple

#### Summary

_Add a VAT breakdown (at document level) in a more simple way_

#### Signature

```php
public function addDocumentTaxSimple(
  string $categoryCode,
  string $typeCode,
  float $basisAmount,
  float $calculatedAmount,
  ?float $rateApplicablePercent = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | :x: | __BT-118, From BASIC WL__ Coded description of a sales tax category<br/>The following entries from UNTDID 5305 are used (details in<br/>brackets): - Standard rate (sales tax is due according to the<br/>normal procedure) - Goods to be taxed according to the zero rate<br/>(sales tax is charged with a percentage of zero) - Tax exempt<br/>(USt./IGIC/IPSI) - Reversal of the tax liability (the rules for<br/>reversing the tax liability at USt./IGIC/IPSI apply) - VAT exempt<br/>for intra-community deliveries of goods (USt./IGIC/IPSI not levied<br/>due to rules on intra-community deliveries) - Free export item, tax<br/>not levied (VAT / IGIC/IPSI not levied due to export outside the<br/>EU) - Services outside the tax scope (sales are not subject to VAT<br/>/ IGIC/IPSI) - Canary Islands general indirect tax (IGIC tax<br/>applies) - IPSI (tax for Ceuta / Melilla) applies. The codes for<br/>the VAT category are as follows: - S = sales tax is due at the<br/>normal rate - Z = goods to be taxed according to the zero rate - E<br/>= tax exempt - AE = reversal of tax liability - K = VAT is not<br/>shown for intra-community deliveries - G = tax not levied due to<br/>export outside the EU - O = Outside the tax scope - L = IGIC<br/>(Canary Islands) - M = IPSI (Ceuta / Melilla)
| typeCode | string | :x: | __BT-118-0, From BASIC WL__ Coded description of a sales tax category. Note: Fixed value = "VAT"
| basisAmount | float | :x: | __BT-116, From BASIC WL__ Tax base amount, Each sales tax breakdown must show a category-specific tax base amount
| calculatedAmount | float | :x: | __BT-117, From BASIC WL__ The total amount to be paid for the relevant VAT category. Note: Calculated by multiplying the amount to be taxed according to the sales tax category by the sales tax rate applicable for the sales tax category concerned
| rateApplicablePercent | float | :heavy_check_mark: | __BT-119, From BASIC WL__ The sales tax rate, expressed as the percentage applicable to the sales tax category in question. Note: The code of the sales tax category and the category-specific sales tax rate must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentBillingPeriod

#### Summary

_Get detailed information on the billing period_

#### Signature

```php
public function setDocumentBillingPeriod(
  ?DateTimeInterface $startDate,
  ?DateTimeInterface $endDate,
  ?string $description,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| startDate | DateTimeInterface | :heavy_check_mark: | __BT-73, From BASIC WL__ Start of the billing period
| endDate | DateTimeInterface | :heavy_check_mark: | __BT-74, From BASIC WL__ End of the billing period
| description | string | :heavy_check_mark: | __BT-X-264, From EXTENDED__ Further information of the billing period (Obsolete)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentAllowanceCharge

#### Summary

_Add information about surcharges and charges applicable to the bill as a whole, Deductions,<br/>such as for withheld taxes may also be specified in this group_

#### Signature

```php
public function addDocumentAllowanceCharge(
  float $actualAmount,
  bool $isCharge,
  string $taxCategoryCode,
  string $taxTypeCode,
  ?float $rateApplicablePercent,
  ?float $sequence = null,
  ?float $calculationPercent = null,
  ?float $basisAmount = null,
  ?float $basisQuantity = null,
  ?string $basisQuantityUnitCode = null,
  ?string $reasonCode = null,
  ?string $reason = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | :x: | __BT-92/BT-99, From BASIC WL__ Amount of the surcharge or discount at document level
| isCharge | bool | :x: | __BT-20-1/BT-21-1, From BASIC WL__ Switch that indicates whether the following data refer to an surcharge or a discount, true means that this an charge
| taxCategoryCode | string | :x: | __BT-95/BT-102, From BASIC WL__ A coded indication of which sales tax category applies to the surcharge or deduction at document level<br/><br/>The following entries from UNTDID 5305 are used (details in brackets):<br/>- Standard rate (sales tax is due according to the normal procedure)<br/>- Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/>- Tax exempt (USt./IGIC/IPSI)<br/>- Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/>- VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/>- Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/>- Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/>- Canary Islands general indirect tax (IGIC tax applies)<br/>- IPSI (tax for Ceuta / Melilla) applies.<br/><br/>The codes for the VAT category are as follows:<br/>- S = sales tax is due at the normal rate<br/>- Z = goods to be taxed according to the zero rate<br/>- E = tax exempt<br/>- AE = reversal of tax liability<br/>- K = VAT is not shown for intra-community deliveries<br/>- G = tax not levied due to export outside the EU<br/>- O = Outside the tax scope<br/>- L = IGIC (Canary Islands)<br/>- M = IPSI (Ceuta/Melilla)
| taxTypeCode | string | :x: | __BT-95-0/BT-102-0, From BASIC WL__ Code for the VAT category of the surcharge or charge at document level. Note: Fixed value = "VAT"
| rateApplicablePercent | float | :heavy_check_mark: | __BT-96/BT-103, From BASIC WL__ VAT rate for the surcharge or discount on document level. Note: The code of the sales tax category and the category-specific sales tax rate must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)
| sequence | float | :heavy_check_mark: | __BT-X-265, From EXTENDED__ Calculation order
| calculationPercent | float | :heavy_check_mark: | __BT-94/BT-101, From BASIC WL__ Percentage surcharge or discount at document level
| basisAmount | float | :heavy_check_mark: | __BT-93/BT-100, From BASIC WL__ The base amount that may be used in conjunction with the percentage of the surcharge or discount at document level to calculate the amount of the discount at document level
| basisQuantity | float | :heavy_check_mark: | __BT-X-266, From EXTENDED__ Base quantity of the discount
| basisQuantityUnitCode | string | :heavy_check_mark: | __BT-X-267, From EXTENDED__ Unit of the price base quantity
| reasonCode | string | :heavy_check_mark: | __BT-98/BT-105, From BASIC WL__ The reason given as a code for the surcharge or discount at document level. Note: Use entries from the UNTDID 5189 code list. The code of the reason for the surcharge or discount at document level and the reason for the surcharge or discount at document level must correspond to each other<br/><br/>Code list: UNTDID 7161 Complete list, code list: UNTDID 5189 Restricted<br/>Include PEPPOL subset:<br/>- 41 - Bonus for works ahead of schedule<br/>- 42 - Other bonus<br/>- 60 - Manufacturer’s consumer discount<br/>- 62 - Due to military status<br/>- 63 - Due to work accident<br/>- 64 - Special agreement<br/>- 65 - Production error discount<br/>- 66 - New outlet discount<br/>- 67 - Sample discount<br/>- 68 - End-of-range discount<br/>- 70 - Incoterm discount<br/>- 71 - Point of sales threshold allowance<br/>- 88 - Material surcharge/deduction<br/>- 95 - Discount<br/>- 100 - Special rebate<br/>- 102 - Fixed long term<br/>- 103 - Temporary<br/>- 104 - Standard<br/>- 105 - Yearly turnover
| reason | string | :heavy_check_mark: | __BT-97/BT-104, From BASIC WL__ The reason given in text form for the surcharge or discount at document level

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentLogisticsServiceCharge

#### Summary

_Add detailed information on logistics service fees_

#### Signature

```php
public function addDocumentLogisticsServiceCharge(
  string $description,
  float $appliedAmount,
  ?array $taxTypeCodes = null,
  ?array $taxCategoryCodes = null,
  ?array $rateApplicablePercents = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | :x: | __BT-X-271, From EXTENDED__ Identification of the service fee
| appliedAmount | float | :x: | __BT-X-272, From EXTENDED__ Amount of the service fee
| taxTypeCodes | array | :heavy_check_mark: | __BT-X-273-0, From EXTENDED__ Code of the Tax type. Note: Fixed value = "VAT"
| taxCategoryCodes | array | :heavy_check_mark: | __BT-X-273, From EXTENDED__ Code of the VAT category
| rateApplicablePercents | array | :heavy_check_mark: | __BT-X-274, From EXTENDED__ The sales tax rate, expressed as the percentage applicable to the sales tax category in question. Note: The code of the sales tax category and the category-specific sales tax rate must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPaymentTerm

#### Summary

_Add a payment term_

#### Signature

```php
public function addDocumentPaymentTerm(
  ?string $description = null,
  ?DateTimeInterface $dueDate = null,
  ?string $directDebitMandateID = null,
  ?float $partialPaymentAmount = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | :heavy_check_mark: | __BT-20, From _BASIC WL__ A text description of the payment terms that apply to the payment amount due (including a description of possible penalties). Note: This element can contain multiple lines and multiple conditions.
| dueDate | DateTimeInterface | :heavy_check_mark: | __BT-9, From BASIC WL__ The date by which payment is due Note: The payment due date reflects the net payment due date. In the case of partial payments, this indicates the first due date of a net payment. The corresponding description of more complex payment terms can be given in BT-20.
| directDebitMandateID | string | :heavy_check_mark: | __BT-89, From BASIC WL__ Unique identifier assigned by the payee to reference the direct debit authorization
| partialPaymentAmount | float | :heavy_check_mark: | __BT-X-275, From EXTENDED__ Amount of the partial payment

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDiscountTermsToPaymentTerms

#### Summary

_Add discount Terms to last added payment term_

#### Signature

```php
public function addDiscountTermsToPaymentTerms(
  ?float $calculationPercent = null,
  ?DateTimeInterface $basisDateTime = null,
  ?float $basisPeriodMeasureValue = null,
  ?string $basisPeriodMeasureUnitCode = null,
  ?float $basisAmount = null,
  ?float $actualDiscountAmount = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| calculationPercent | float | :heavy_check_mark: | __BT-X-286, From EXTENDED__ Percentage of the down payment
| basisDateTime | DateTimeInterface | :heavy_check_mark: | __BT-X-282, From EXTENDED__ Due date reference date
| basisPeriodMeasureValue | float | :heavy_check_mark: | __BT-X-283, From EXTENDED__ Maturity period (basis)
| basisPeriodMeasureUnitCode | string | :heavy_check_mark: | __BT-X-284, From EXTENDED__ Maturity period (unit)
| basisAmount | float | :heavy_check_mark: | __BT-X-285, From EXTENDED__ Base amount of the payment discount
| actualDiscountAmount | float | :heavy_check_mark: | __BT-X-287, From EXTENDED__ Amount of the payment discount

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addPenaltyTermsToPaymentTerms

#### Summary

_Add penalty Terms to last added payment term_

#### Signature

```php
public function addPenaltyTermsToPaymentTerms(
  ?float $calculationPercent = null,
  ?DateTimeInterface $basisDateTime = null,
  ?float $basisPeriodMeasureValue = null,
  ?string $basisPeriodMeasureUnitCode = null,
  ?float $basisAmount = null,
  ?float $actualPenaltyAmount = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| calculationPercent | float | :heavy_check_mark: | __BT-X-280, From EXTENDED__ Percentage of the payment surcharge
| basisDateTime | DateTimeInterface | :heavy_check_mark: | __BT-X-276, From EXTENDED__ Due date reference date
| basisPeriodMeasureValue | float | :heavy_check_mark: | __BT-X-277, From EXTENDED__ Maturity period (basis)
| basisPeriodMeasureUnitCode | string | :heavy_check_mark: | __BT-X-278, From EXTENDED__ Maturity period (unit)
| basisAmount | float | :heavy_check_mark: | __BT-X-279, From EXTENDED__ Basic amount of the payment surcharge
| actualPenaltyAmount | float | :heavy_check_mark: | __BT-X-281, From EXTENDED__ Amount of the payment surcharge

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPaymentTermXRechnung

#### Summary

_Add a payment term in XRechnung-Style (in the Form #SKONTO#TAGE=14#PROZENT=1.00#BASISBETRAG=2.53#)_

#### Signature

```php
public function addDocumentPaymentTermXRechnung(
  string $description,
  array $paymentDiscountDays = [],
  array $paymentDiscountPercents = [],
  array $paymentDiscountBaseAmounts = [],
  ?DateTimeInterface $dueDate = null,
  ?string $directDebitMandateID = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | :x: | __BT-20, From _EN 16931 XRECHNUNG__ Text to add
| paymentDiscountDays | array | :x: | __BT-20, BR-DE-18, From _EN 16931 XRECHNUNG__ Array of Payment discount days (array of integer)
| paymentDiscountPercents | array | :x: | __BT-20, BR-DE-18, From _EN 16931 XRECHNUNG__ Array of Payment discount percents (array of decimal)
| paymentDiscountBaseAmounts | array | :x: | __BT-20, BR-DE-18, From _EN 16931 XRECHNUNG__ Array of Payment discount base amounts (array of decimal)
| dueDate | DateTimeInterface | :heavy_check_mark: | __BT-9, From EN 16931 XRECHNUNG__ The date by which payment is due Note: The payment due date reflects the net payment due date. In the case of partial payments, this indicates the first due date of a net payment. The corresponding description of more complex payment terms can be given in BT-20.
| directDebitMandateID | string | :heavy_check_mark: | __BT-89, From EN 16931 XRECHNUNG__ Unique identifier assigned by the payee to reference the direct debit authorization

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentReceivableSpecifiedTradeAccountingAccount

#### Summary

_Add information on the booking reference_

#### Signature

```php
public function addDocumentReceivableSpecifiedTradeAccountingAccount(
  string $id,
  ?string $typeCode = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | __BT-19, From BASIC WL__ Posting reference of the byuer. If required, this reference shall be provided by the Buyer to the Seller prior to the issuing of the Invoice.
| typeCode | string | :heavy_check_mark: | __BT-X-290, From EXTENDED__ Type of the posting reference. Allowed values: 1 = Financial, 2 = Subsidiary, 3 = Budget, 4 = Cost Accounting, 5 = Payable, 6 = Job Cost Accounting

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### initDocumentSummation

#### Summary

_Initilize the main document summation_

#### Signature

```php
public function initDocumentSummation(): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentSummation

#### Summary

_Document money summation_

#### Signature

```php
public function setDocumentSummation(
  float $grandTotalAmount,
  float $duePayableAmount,
  ?float $lineTotalAmount = null,
  ?float $chargeTotalAmount = null,
  ?float $allowanceTotalAmount = null,
  ?float $taxBasisTotalAmount = null,
  ?float $taxTotalAmount = null,
  ?float $roundingAmount = null,
  ?float $totalPrepaidAmount = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| grandTotalAmount | float | :x: | __BT-112, From MINIMUM__ Total invoice amount including sales tax
| duePayableAmount | float | :x: | __BT-115, From MINIMUM__ Payment amount due
| lineTotalAmount | float | :heavy_check_mark: | __BT-106, From BASIC WL__ Sum of the net amounts of all invoice items
| chargeTotalAmount | float | :heavy_check_mark: | __BT-108, From BASIC WL__ Sum of the surcharges at document level
| allowanceTotalAmount | float | :heavy_check_mark: | __BT-107, From BASIC WL__ Sum of the discounts at document level
| taxBasisTotalAmount | float | :heavy_check_mark: | __BT-109, From MINIMUM__ Total invoice amount excluding sales tax
| taxTotalAmount | float | :heavy_check_mark: | __BT-110/111, From MINIMUM/BASIC WL__ if BT-6 is not null $taxTotalAmount = BT-111. Total amount of the invoice sales tax, Total tax amount in the booking currency
| roundingAmount | float | :heavy_check_mark: | __BT-114, From EN 16931__ Rounding amount
| totalPrepaidAmount | float | :heavy_check_mark: | __BT-113, From BASIC WL__ Prepayment amount

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addNewPosition

#### Summary

_Adds a new position (line) to document_

#### Signature

```php
public function addNewPosition(
  string $lineid,
  ?string $lineStatusCode = null,
  ?string $lineStatusReasonCode = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineid | string | :x: | __BT-126, From BASIC__ Identification of the invoice item
| lineStatusCode | string | :heavy_check_mark: | __BT-X-7, From EXTENDED__ Indicates whether the invoice item contains prices that must be taken into account when calculating the invoice amount or whether only information is included
| lineStatusReasonCode | string | :heavy_check_mark: | __BT-X-8, From EXTENDED__ Adds the type to specify whether the invoice line is:<br/><br/>- DETAIL: detail (normal position)<br/>- GROUP: Subtotal<br/>- INFORMATION: Information only

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addNewTextPosition

> [!CAUTION]
> Deprecated 1.0.75

#### Summary

_Adds a new text-only position (line) to document_

#### Signature

```php
public function addNewTextPosition(
  string $lineid,
  ?string $lineStatusCode = null,
  ?string $lineStatusReasonCode = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineid | string | :x: | __BT-126, From BASIC__ Identification of the invoice item
| lineStatusCode | string | :heavy_check_mark: | __BT-X-7, From EXTENDED__ Indicates whether the invoice item contains prices that must be taken into account when calculating the invoice amount or whether only information is included
| lineStatusReasonCode | string | :heavy_check_mark: | __BT-X-8, From EXTENDED__ Adds the type to specify whether the invoice line is:

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionNote

#### Summary

_Add detailed information on the free text on the position._

#### Signature

```php
public function setDocumentPositionNote(
  ?string $content,
  ?string $contentCode = null,
  ?string $subjectCode = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| content | string | :heavy_check_mark: | __BT-127, From BASIC__ A free text that contains unstructured information that is relevant to the invoice item
| contentCode | string | :heavy_check_mark: | __BT-X-9, From EXTENDED__ A code to classify the content of the free text of the invoice. The code is agreed bilaterally and must have the same meaning as BT-127.
| subjectCode | string | :heavy_check_mark: | __BT-X-10, From EXTENDED__ Code for qualifying the free text for the invoice item (Codelist UNTDID 4451)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionProductDetails

#### Summary

_Adds product details to the last created position (line) in the document._

#### Signature

```php
public function setDocumentPositionProductDetails(
  string $name,
  ?string $description = null,
  ?string $sellerAssignedID = null,
  ?string $buyerAssignedID = null,
  ?string $globalIDType = null,
  ?string $globalID = null,
  ?string $industryAssignedID = null,
  ?string $modelID = null,
  ?string $batchID = null,
  ?string $brandName = null,
  ?string $modelName = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | __BT-153, From BASIC__ A name of the item (item name)
| description | string | :heavy_check_mark: | __BT-154, From EN 16931__ A description of the item, the item description makes it possible to describe the item and its properties in more detail than is possible with the item name
| sellerAssignedID | string | :heavy_check_mark: | __BT-155, From EN 16931__ An identifier assigned to the item by the seller
| buyerAssignedID | string | :heavy_check_mark: | __BT-156, From EN 16931__ An identifier assigned to the item by the buyer. The article number of the buyer is a clear, bilaterally agreed identification of the product. It can, for example, be the customer article number or the article number assigned by the manufacturer.
| globalIDType | string | :heavy_check_mark: | __BT-157-1, From BASIC__ The scheme for $globalID
| globalID | string | :heavy_check_mark: | __BT-157, From BASIC__ Identification of an article according to the registered scheme (Global identifier of the product, GTIN, ...)
| industryAssignedID | string | :heavy_check_mark: | __BT-X-309, From EXTENDED__ ID assigned by the industry to the contained referenced product
| modelID | string | :heavy_check_mark: | __BT-X-533, From EXTENDED__ A unique model identifier for this product
| batchID | string | :heavy_check_mark: | __BT-X-534. From EXTENDED__ Identification of the batch (lot) of the product
| brandName | string | :heavy_check_mark: | __BT-X-535. From EXTENDED__ The brand name, expressed as text, for this product
| modelName | string | :heavy_check_mark: | __BT-X-536. From EXTENDED__ Model designation of the product

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPositionProductCharacteristic

#### Summary

_Add extra characteristics to the formerly added product._

_Contains information about the characteristics of the goods and services invoiced._

#### Signature

```php
public function addDocumentPositionProductCharacteristic(
  string $description,
  string $value,
  ?string $typeCode = null,
  ?float $valueMeasure = null,
  ?string $valueMeasureUnitCode = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | :x: | __BT-160, From EN 16931__ The name of the attribute or property of the product such as "Colour"
| value | string | :x: | __BT-161, From EN 16931__ The value of the attribute or property of the product such as "Red"
| typeCode | string | :heavy_check_mark: | __BT-X-11, From EXTENDED__ Type of product characteristic (code). The codes must be taken from the UNTDID 6313 codelist.
| valueMeasure | float | :heavy_check_mark: | __BT-X-12, From EXTENDED__ Value of the product property (numerical measured variable)
| valueMeasureUnitCode | string | :heavy_check_mark: | __BT-X-12-0, From EXTENDED__ Unit of measurement code

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPositionProductClassification

#### Summary

_Add detailed information on product classification._

#### Signature

```php
public function addDocumentPositionProductClassification(
  string $classCode,
  ?string $className = null,
  ?string $listId = null,
  ?string $listVersionId = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| classCode | string | :x: | __BT-158, From EN 16931__ Item classification identifier. Classification codes are used for grouping similar items that can serve different purposes, such as public procurement (according to the Common Procurement Vocabulary ([CPV]), e-commerce (UNSPSC), etc.
| className | string | :heavy_check_mark: | __BT-X-138, From EXTENDED__ Name with which an article can be classified according to type or quality
| listId | string | :heavy_check_mark: | __BT-158-1, From EN 16931__ The identifier for the identification scheme of the item classification identifier. The identification scheme must be selected from the entries in UNTDID 7143 [6].
| listVersionId | string | :heavy_check_mark: | __BT-158-2, From EN 16931__ The version of the identification scheme

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPositionReferencedProduct

#### Summary

_Add detailed information on included products. This information relates to the product that has just been added._

#### Signature

```php
public function addDocumentPositionReferencedProduct(
  string $name,
  ?string $description = null,
  ?string $sellerAssignedID = null,
  ?string $buyerAssignedID = null,
  ?string $globalID = null,
  ?string $globalIDType = null,
  ?float $unitQuantity = null,
  ?string $unitCode = null,
  ?string $industryAssignedID = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | __BT-X-18, From EXTENDED__ Name of the referenced product contained
| description | string | :heavy_check_mark: | __BT-X-19, From EXTENDED__ Description of the included referenced product
| sellerAssignedID | string | :heavy_check_mark: | __BT-X-16, From EXTENDED__ ID assigned by the seller of the contained referenced product
| buyerAssignedID | string | :heavy_check_mark: | __BT-X-17, From EXTENDED__ ID of the referenced product assigned by the buyer
| globalID | string | :heavy_check_mark: | __BT-X-15, From EXTENDED__ Global ID of the referenced product contained
| globalIDType | string | :heavy_check_mark: | __BT-X-15-1, From EXTENDED__ Identification of the scheme
| unitQuantity | float | :heavy_check_mark: | __BT-X-20, From EXTENDED__ Quantity of the referenced product contained
| unitCode | string | :heavy_check_mark: | __BT-X-20-1, From EXTENDED__ Unit code of Quantity of the referenced product contained
| industryAssignedID | string | :heavy_check_mark: | __BT-X-309, From EXTENDED__ ID of the referenced product contained assigned by the industry

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionProductOriginTradeCountry

#### Summary

_Sets the detailed information on the product origin._

#### Signature

```php
public function setDocumentPositionProductOriginTradeCountry(
  string $country,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| country | string | :x: | __BT-159, From EN 16931__ The code indicating the country the goods came from. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”.

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionSellerOrderReferencedDocument

#### Summary

_Set details of a sales order reference._

#### Signature

```php
public function setDocumentPositionSellerOrderReferencedDocument(
  string $issuerAssignedId,
  string $lineId,
  ?DateTimeInterface $issueDate = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-X-537, From EXTENDED__ Document number of a sales order reference
| lineId | string | :x: | __BT-X-538, From EXTENDED__ An identifier for a position within a sales order
| issueDate | DateTimeInterface | :heavy_check_mark: | __BT-X-539, From EXTENDED__ Date of sales order

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionBuyerOrderReferencedDocument

#### Summary

_Set details of the related buyer order position._

#### Signature

```php
public function setDocumentPositionBuyerOrderReferencedDocument(
  string $issuerAssignedId,
  string $lineId,
  ?DateTimeInterface $issueDate = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-X-21, From EXTENDED__ An identifier issued by the buyer for a referenced order (order number)
| lineId | string | :x: | __BT-132, From EN 16931__ An identifier for a position within an order placed by the buyer. Note: Reference is made to the order reference at the document level.
| issueDate | DateTimeInterface | :heavy_check_mark: | __BT-X-22, From EXTENDED__ Date of order

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionQuotationReferencedDocument

#### Summary

_Set details of the associated offer position._

#### Signature

```php
public function setDocumentPositionQuotationReferencedDocument(
  string $issuerAssignedId,
  string $lineId,
  ?DateTimeInterface $issueDate = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-X-310, From EXTENDED__ Offer number
| lineId | string | :x: | __BT-X-311, From EXTENDED__ Position identifier within the offer
| issueDate | DateTimeInterface | :heavy_check_mark: | __BT-X-312, From EXTENDED__ Date of offder

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionContractReferencedDocument

#### Summary

_Set details of the related contract position._

#### Signature

```php
public function setDocumentPositionContractReferencedDocument(
  string $issuerAssignedId,
  string $lineId,
  ?DateTimeInterface $issueDate = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-X-24, From EXTENDED__ The contract reference should be assigned once in the context of the specific trade relationship and for a defined period of time (contract number)
| lineId | string | :x: | __BT-X-25, From EXTENDED__ Identifier of the according contract position
| issueDate | DateTimeInterface | :heavy_check_mark: | __BT-X-26, From EXTENDED__ Contract date

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPositionAdditionalReferencedDocument

#### Summary

_Add an additional Document reference on a position._

_The documents justifying the invoice can be used to reference a document number, which should be<br/>known to the recipient, as well as an external document (referenced by a URL) or an embedded document (such<br/>as a timesheet as a PDF file). The option of linking to an external document is e.g. required when it comes<br/>to large attachments and / or sensitive information, e.g. for personal services, which must be separated<br/>from the bill_

#### Signature

```php
public function addDocumentPositionAdditionalReferencedDocument(
  string $issuerAssignedId,
  string $typeCode,
  ?string $uriId = null,
  ?string $lineId = null,
  ?string $name = null,
  ?string $refTypeCode = null,
  ?DateTimeInterface $issueDate = null,
  ?string $binaryDataFilename = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-X-27, From EXTENDED__ The identifier of the tender or lot to which the invoice relates, or an identifier specified by the seller for an object on which the invoice is based, or an identifier of the document on which the invoice is based
| typeCode | string | :x: | __BT-X-30, From EXTENDED__ Type of referenced document (See codelist UNTDID 1001)
| uriId | string | :heavy_check_mark: | __BT-X-28, From EXTENDED__ The Uniform Resource Locator (URL) at which the external document is available. A means of finding the resource including the primary access method intended for it, e.g. http: // or ftp: //. The location of the external document must be used if the buyer needs additional information to support the amounts billed. External documents are not part of the invoice. Access to external documents can involve certain risks.
| lineId | string | :heavy_check_mark: | __BT-X-29, From EXTENDED__ The referenced position identifier in the additional document
| name | string | :heavy_check_mark: | __BT-X-299, From EXTENDED__ A description of the document, e.g. Hourly billing, usage or consumption report, etc.
| refTypeCode | string | :heavy_check_mark: | __BT-X-32, From EXTENDED__ The identifier for the identification scheme of the identifier of the item invoiced. If it is not clear to the recipient which scheme is used for the identifier, an identifier of the scheme should be used, which must be selected from UNTDID 1153 in accordance with the code list entries.
| issueDate | DateTimeInterface | :heavy_check_mark: | __BT-X-33, From EXTENDED__ Document date
| binaryDataFilename | string | :heavy_check_mark: | __BT-X-31, From EXTENDED__ Contains a file name of an attachment document embedded as a binary object

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPositionUltimateCustomerOrderReferencedDocument

#### Summary

_Add a referennce of a associated end customer order._

#### Signature

```php
public function addDocumentPositionUltimateCustomerOrderReferencedDocument(
  string $issuerAssignedId,
  string $lineId,
  ?DateTimeInterface $issueDate = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-X-43, From EXTENDED__ Order number of the end customer
| lineId | string | :x: | __BT-X-44, From EXTENDED__ Order item (end customer)
| issueDate | DateTimeInterface | :heavy_check_mark: | __BT-X-45, From EXTENDED__ Document date of end customer order

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionGrossPrice

#### Summary

_Set the unit price excluding sales tax before deduction of the discount on the item price._

#### Signature

```php
public function setDocumentPositionGrossPrice(
  float $amount,
  ?float $basisQuantity = null,
  ?string $basisQuantityUnitCode = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| amount | float | :x: | __BT-148, From BASIC__ The unit price excluding sales tax before deduction of the discount on the item price. If the price is shown according to the net calculation, the price must also be shown according to the gross calculation.
| basisQuantity | float | :heavy_check_mark: | __BT-149-1, From BASIC__ The number of item units for which the price applies (price base quantity)
| basisQuantityUnitCode | string | :heavy_check_mark: | __BT-150-1, From BASIC__ The unit code of the number of item units for which the price applies (price base quantity)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPositionGrossPriceAllowanceCharge

#### Summary

_Detailed information on surcharges and discounts on item gross price._

#### Signature

```php
public function addDocumentPositionGrossPriceAllowanceCharge(
  float $actualAmount,
  bool $isCharge,
  ?float $calculationPercent = null,
  ?float $basisAmount = null,
  ?string $reason = null,
  ?string $taxTypeCode = null,
  ?string $taxCategoryCode = null,
  ?float $rateApplicablePercent = null,
  ?float $sequence = null,
  ?float $basisQuantity = null,
  ?string $basisQuantityUnitCode = null,
  ?string $reasonCode = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | :x: | __BT-147, From BASIC__ Discount on the item price. The total discount subtracted from the gross price to calculate the net price. Note: Only applies if the discount is given per unit and is not included in the gross price.
| isCharge | bool | :x: | __BT-147-02, From BASIC__ Switch for surcharge/discount, if true then its an charge
| calculationPercent | float | :heavy_check_mark: | __BT-X-34, From EXTENDED__Discount/surcharge in percent. Up to level EN16931, only the final result of the discount (ActualAmount) is transferred
| basisAmount | float | :heavy_check_mark: | __BT-X-35, From EXTENDED__ Base amount of the discount/surcharge
| reason | string | :heavy_check_mark: | __BT-X-36, From EXTENDED__ Reason for surcharge/discount (free text)
| taxTypeCode | string | :heavy_check_mark: | __BT-??, From BASIC__
| taxCategoryCode | string | :heavy_check_mark: | __BT-??, From BASIC__
| rateApplicablePercent | float | :heavy_check_mark: | __BT-??, From BASIC__
| sequence | float | :heavy_check_mark: | __BT-??, From BASIC__
| basisQuantity | float | :heavy_check_mark: | __BT-??, From BASIC__
| basisQuantityUnitCode | string | :heavy_check_mark: | __BT-??, From BASIC__
| reasonCode | string | :heavy_check_mark: | __BT-X-313, From EXTENDED__ Reason code for surcharge/discount

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionNetPrice

#### Summary

_Set detailed information on the net price of the item._

#### Signature

```php
public function setDocumentPositionNetPrice(
  float $amount,
  ?float $basisQuantity = null,
  ?string $basisQuantityUnitCode = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| amount | float | :x: | __BT-146, From BASIC__ Net price of the item
| basisQuantity | float | :heavy_check_mark: | __BT-149, From BASIC__ Base quantity at the item price
| basisQuantityUnitCode | string | :heavy_check_mark: | __BT-150, From BASIC__ Code of the unit of measurement of the base quantity at the item price

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionNetPriceTax

#### Summary

_Tax included for B2C on position level._

#### Signature

```php
public function setDocumentPositionNetPriceTax(
  string $categoryCode,
  string $typeCode,
  float $rateApplicablePercent,
  float $calculatedAmount,
  ?string $exemptionReason = null,
  ?string $exemptionReasonCode = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | :x: |  Coded description of a sales tax category
| typeCode | string | :x: |  Coded description of a sales tax category. Note: Fixed value = "VAT"
| rateApplicablePercent | float | :x: |  The sales tax rate, expressed as the percentage applicable to the sales tax category in question. Note: The code of the sales tax category and the category-specific sales tax rate must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)
| calculatedAmount | float | :x: |  The total amount to be paid for the relevant VAT category. Note: Calculated by multiplying the amount to be taxed according to the sales tax category by the sales tax rate applicable for the sales tax category concerned
| exemptionReason | string | :heavy_check_mark: |  Reason for tax exemption (free text)
| exemptionReasonCode | string | :heavy_check_mark: |  Reason given in code form for the exemption of the amount from VAT. Note: Code list issued and maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionQuantity

#### Summary

_Set the position Quantity._

#### Signature

```php
public function setDocumentPositionQuantity(
  float $billedQuantity,
  string $billedQuantityUnitCode,
  ?float $chargeFreeQuantity = null,
  ?string $chargeFreeQuantityUnitCpde = null,
  ?float $packageQuantity = null,
  ?string $packageQuantityUnitCode = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| billedQuantity | float | :x: | __BT-129, From BASIC__ The quantity of individual items (goods or services) billed in the relevant line
| billedQuantityUnitCode | string | :x: | __BT-130, From BASIC__ The unit of measure applicable to the amount billed
| chargeFreeQuantity | float | :heavy_check_mark: | __BT-X-46, From EXTENDED__ Quantity, free of charge
| chargeFreeQuantityUnitCpde | string | :heavy_check_mark: | __BT-X-46-0, From EXTENDED__ Unit of measure code for the quantity free of charge
| packageQuantity | float | :heavy_check_mark: | __BT-X-47, From EXTENDED__ Number of packages
| packageQuantityUnitCode | string | :heavy_check_mark: | __BT-X-47-0, From EXTENDED__ Unit of measure code for number of packages

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionShipTo

#### Summary

_Set detailed information on the different ship-to party at position level._

#### Signature

```php
public function setDocumentPositionShipTo(
  ?string $name = null,
  ?string $id = null,
  ?string $description = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-X-50, From EXTENDED__ The name of the party to whom the goods are being delivered or for whom the services are being performed. Must be used if the recipient of the goods or services is not the same as the buyer.
| id | string | :heavy_check_mark: | __BT-X-48, From EXTENDED__ An identifier for the place where the goods are delivered or where the services are provided. Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and seller, e.g. a previously exchanged identifier assigned by the buyer or seller.
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the party (Obsolete)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPositionShipToGlobalId

#### Summary

_Add a global id for the Ship-to Trade Party at position level._

#### Signature

```php
public function addDocumentPositionShipToGlobalId(
  ?string $globalID = null,
  ?string $globalIDType = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | __BT-X-49, From EXTENDED__ The identifier is uniquely assigned to a party by a global registration organization
| globalIDType | string | :heavy_check_mark: | __BT-X-49-0, From EXTENDED__ If the identifier is used for the identification scheme, it must be selected from the entries in the list published by the ISO / IEC 6523 Maintenance Agency

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPositionShipToTaxRegistration

#### Summary

_Add Tax registration to Ship-To Trade party at position level._

#### Signature

```php
public function addDocumentPositionShipToTaxRegistration(
  ?string $taxRegType = null,
  ?string $taxRegId = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxRegType | string | :heavy_check_mark: | __BT-X-66-0, From EXTENDED__ Type of tax number (FC = Tax number, VA = Sales tax identification number)
| taxRegId | string | :heavy_check_mark: | __BT-X-66, From EXTENDED__ Tax number or sales tax identification number

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionShipToAddress

#### Summary

_Sets the postal address of the Ship-To party at position level._

#### Signature

```php
public function setDocumentPositionShipToAddress(
  ?string $lineOne = null,
  ?string $lineTwo = null,
  ?string $lineThree = null,
  ?string $postCode = null,
  ?string $city = null,
  ?string $country = null,
  ?string $subDivision = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineOne | string | :heavy_check_mark: | __BG-X-59, From EXTENDED__ The main line in the product end users address. This is usually the street name and house number or the post office box
| lineTwo | string | :heavy_check_mark: | __BG-X-60, From EXTENDED__ Line 2 of the product end users address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| lineThree | string | :heavy_check_mark: | __BG-X-61, From EXTENDED__ Line 3 of the product end users address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postCode | string | :heavy_check_mark: | __BG-X-58, From EXTENDED__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BG-X-62, From EXTENDED__ Usual name of the city or municipality in which the product end users address is located
| country | string | :heavy_check_mark: | __BG-X-63, From EXTENDED__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subDivision | string | :heavy_check_mark: | __BG-X-64, From EXTENDED__ The product end users state

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionShipToLegalOrganisation

#### Summary

_Set legal organisation of the Ship-To party on position level._

#### Signature

```php
public function setDocumentPositionShipToLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalOrgId | string | :heavy_check_mark: | __BT-X-51, From EXTENDED__ An identifier issued by an official registrar that identifies the party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided, it should be known to the buyer or seller party
| legalOrgType | string | :heavy_check_mark: | __BT-X-51-0, From EXTENDED__ Registration of the party. In particular, the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalOrgName | string | :heavy_check_mark: | __BT-X-52, From EXTENDED__ A name by which the party is known, if different from the party's name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionShipToContact

#### Summary

_Set contact of the Ship-To party on position level._

#### Signature

```php
public function setDocumentPositionShipToContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-54, From EXTENDED__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-54-1, From EXTENDED__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-55, From EXTENDED__ Detailed information on the party's phone number
| contactFaxNo | string | :heavy_check_mark: | __BT-X-56, From EXTENDED__ Detailed information on the party's fax number
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-57, From EXTENDED__ Detailed information on the party's email address

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPositionShipToContact

#### Summary

_Add an additional contact to the Ship-To party on position level._

#### Signature

```php
public function addDocumentPositionShipToContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-54, From EXTENDED__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-54-1, From EXTENDED__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-55, From EXTENDED__ Detailed information on the party's phone number
| contactFaxNo | string | :heavy_check_mark: | __BT-X-56, From EXTENDED__ Detailed information on the party's fax number
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-57, From EXTENDED__ Detailed information on the party's email address

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionUltimateShipTo

#### Summary

_Detailed information on the different end recipient on position level._

#### Signature

```php
public function setDocumentPositionUltimateShipTo(
  ?string $name = null,
  ?string $id = null,
  ?string $description = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-X-69, From EXTENDED__ The name of the party to whom the goods are being delivered or for whom the services are being performed. Must be used if the recipient of the goods or services is not the same as the buyer.
| id | string | :heavy_check_mark: | __BT-X-67, From EXTENDED__ An identifier for the party Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and seller, e.g. a previously exchanged identifier assigned by the buyer or seller.
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the party (Obsolete)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPositionUltimateShipToGlobalId

#### Summary

_Add a global id for the Ship-to Trade Party on position level._

#### Signature

```php
public function addDocumentPositionUltimateShipToGlobalId(
  ?string $globalID = null,
  ?string $globalIDType = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | __BT-X-68, From EXTENDED__ Global identifier of the parfty
| globalIDType | string | :heavy_check_mark: | __BT-X-68-0, From EXTENDED__ Type of global identification number, must be selected from the entries in the list published by the ISO / IEC 6523 Maintenance Agency

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPositionUltimateShipToTaxRegistration

#### Summary

_Add Tax registration to Ship-To Trade party on position level._

#### Signature

```php
public function addDocumentPositionUltimateShipToTaxRegistration(
  ?string $taxRegType = null,
  ?string $taxRegId = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxRegType | string | :heavy_check_mark: | __BT-X-84-0, From EXTENDED__ Type of tax number (FC = Tax number, VA = Sales tax identification number)
| taxRegId | string | :heavy_check_mark: | __BT-X-84, From EXTENDED__ Tax number or sales tax identification number

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionUltimateShipToAddress

#### Summary

_Sets the postal address of the Ship-To party on position level._

#### Signature

```php
public function setDocumentPositionUltimateShipToAddress(
  ?string $lineOne = null,
  ?string $lineTwo = null,
  ?string $lineThree = null,
  ?string $postCode = null,
  ?string $city = null,
  ?string $country = null,
  ?string $subDivision = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineOne | string | :heavy_check_mark: | __BT_X-77, From EXTENDED__ The main line in the party's address. This is usually the street name and house number or the post office box
| lineTwo | string | :heavy_check_mark: | __BT_X-78, From EXTENDED__ Line 2 of the party's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| lineThree | string | :heavy_check_mark: | __BT_X-79, From EXTENDED__ Line 3 of the party's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postCode | string | :heavy_check_mark: | __BT_X-76, From EXTENDED__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BT_X-80, From EXTENDED__ Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | __BT_X-81, From EXTENDED__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subDivision | string | :heavy_check_mark: | __BT_X-82, From EXTENDED__ The party's state

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionUltimateShipToLegalOrganisation

#### Summary

_Set legal organisation of the Ship-To party on position level._

#### Signature

```php
public function setDocumentPositionUltimateShipToLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalOrgId | string | :heavy_check_mark: | __BT_X-70, From EXTENDED__ An identifier issued by an official registrar that identifies the party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided, it should be known to the buyer or seller party
| legalOrgType | string | :heavy_check_mark: | __BT_X-70-0, From EXTENDED__ The identifier for the identification scheme of the legal registration of the party. In particular, the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalOrgName | string | :heavy_check_mark: | __BT_X-71, From EXTENDED__ A name by which the party is known, if different from the party's name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionUltimateShipToContact

#### Summary

_Set contact of the Ship-To party on position level._

#### Signature

```php
public function setDocumentPositionUltimateShipToContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT_X-72, From EXTENDED__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT_X-72-1, From EXTENDED__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT_X-73, From EXTENDED__ Detailed information on the party's phone number
| contactFaxNo | string | :heavy_check_mark: | __BT_X-74, From EXTENDED__ Detailed information on the party's fax number
| contactEmailAddress | string | :heavy_check_mark: | __BT_X-75, From EXTENDED__ Detailed information on the party's email address

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPositionUltimateShipToContact

#### Summary

_Add an additional contact of the Ship-To party on position level._

#### Signature

```php
public function addDocumentPositionUltimateShipToContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT_X-72, From EXTENDED__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT_X-72-1, From EXTENDED__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT_X-73, From EXTENDED__ Detailed information on the party's phone number
| contactFaxNo | string | :heavy_check_mark: | __BT_X-74, From EXTENDED__ Detailed information on the party's fax number
| contactEmailAddress | string | :heavy_check_mark: | __BT_X-75, From EXTENDED__ Detailed information on the party's email address

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionSupplyChainEvent

#### Summary

_Detailed information on the actual delivery on position level._

#### Signature

```php
public function setDocumentPositionSupplyChainEvent(
  ?DateTimeInterface $date,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| date | DateTimeInterface | :heavy_check_mark: | __BT-X-85, From EXTENDED__ Actual delivery date

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionDespatchAdviceReferencedDocument

#### Summary

_Detailed information on the associated shipping notification on position level._

#### Signature

```php
public function setDocumentPositionDespatchAdviceReferencedDocument(
  string $issuerAssignedId,
  ?string $lineId = null,
  ?DateTimeInterface $issueDate = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-X-86, From EXTENDED__ Shipping notification number
| lineId | string | :heavy_check_mark: | __BT-X-87, From EXTENDED__ Shipping notification position
| issueDate | DateTimeInterface | :heavy_check_mark: | __BT-X-88, From EXTENDED__ Date of Shipping notification number

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionReceivingAdviceReferencedDocument

#### Summary

_Detailed information on the associated goods receipt notification._

#### Signature

```php
public function setDocumentPositionReceivingAdviceReferencedDocument(
  string $issuerAssignedId,
  ?string $lineId = null,
  ?DateTimeInterface $issueDate = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-X-89, From EXTENDED__ Goods receipt number
| lineId | string | :heavy_check_mark: | __BT-X-90, From EXTENDED__ Goods receipt position
| issueDate | DateTimeInterface | :heavy_check_mark: | __BT-X-91, From EXTENDED__ Date of Goods receipt

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionDeliveryNoteReferencedDocument

#### Summary

_Detailed information on the associated delivery bill on position level._

#### Signature

```php
public function setDocumentPositionDeliveryNoteReferencedDocument(
  string $issuerAssignedId,
  ?string $lineId = null,
  ?DateTimeInterface $issueDate = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-X-92, From EXTENDED__ Delivery note number
| lineId | string | :heavy_check_mark: | __BT-X-93, From EXTENDED__ Delivery note position
| issueDate | DateTimeInterface | :heavy_check_mark: | __BT-X-94, From EXTENDED__ Date of Delivery note

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPositionTax

#### Summary

_Add information about the sales tax that applies to the goods and services invoiced in the relevant invoice line._

#### Signature

```php
public function addDocumentPositionTax(
  string $categoryCode,
  string $typeCode,
  ?float $rateApplicablePercent,
  ?float $calculatedAmount = null,
  ?string $exemptionReason = null,
  ?string $exemptionReasonCode = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | :x: | __BT-151, From BASIC__ Coded description of a sales tax category
| typeCode | string | :x: | __BT-151-0, From BASIC__ In EN 16931 only the tax type “sales tax” with the code “VAT” is supported. Should other types of tax be specified, such as an insurance tax or a mineral oil tax the EXTENDED profile must be used. The code for the tax type must then be taken from the code list UNTDID 5153.
| rateApplicablePercent | float | :heavy_check_mark: | __BT-152, From BASIC__ The VAT rate applicable to the item invoiced and expressed as a percentage. Note: The code of the sales tax category and the category-specific sales tax rate  must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)
| calculatedAmount | float | :heavy_check_mark: | __BT-X-95, From EXTENDED__ Tax amount. Information only for taxes that are not VAT (Obsolete)
| exemptionReason | string | :heavy_check_mark: | __BT-X-96, From EXTENDED__ Reason for tax exemption (free text) (Obsolete)
| exemptionReasonCode | string | :heavy_check_mark: | __BT-X-97, From EXTENDED__ Reason given in code form for the exemption of the amount from VAT. Note: Code list issued and maintained by the Connecting Europe Facility. (Obsolete)

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionBillingPeriod

#### Summary

_Set information about the period relevant for the invoice item. Also known as the invoice line delivery period._

#### Signature

```php
public function setDocumentPositionBillingPeriod(
  ?DateTimeInterface $startDate,
  ?DateTimeInterface $endDate,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| startDate | DateTimeInterface | :heavy_check_mark: | __BT-134, From BASIC__ Start of the billing period
| endDate | DateTimeInterface | :heavy_check_mark: | __BT-135, From BASIC__ End of the billing period

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPositionAllowanceCharge

#### Summary

_Add surcharges and discounts on position level._

#### Signature

```php
public function addDocumentPositionAllowanceCharge(
  float $actualAmount,
  bool $isCharge,
  ?float $calculationPercent = null,
  ?float $basisAmount = null,
  ?string $reasonCode = null,
  ?string $reason = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | :x: | __BT-136/BT-141, From BASIC__ The surcharge/discount amount excluding sales tax
| isCharge | bool | :x: | __BT-27-1/BT-28-1, From BASIC__ (true for BT-/ and false for /BT-) Switch that indicates whether the following data refer to an allowance or a discount, true means that it is a surcharge
| calculationPercent | float | :heavy_check_mark: | __BT-138, From BASIC__ The percentage that may be used in conjunction with the base invoice line discount amount to calculate the invoice line discount amount
| basisAmount | float | :heavy_check_mark: | __BT-137, From EN 16931__ The base amount that may be used in conjunction with the invoice line discount percentage to calculate the invoice line discount amount
| reasonCode | string | :heavy_check_mark: | __BT-140/BT-145, From BASIC__ The reason given as a code for the invoice line discount
| reason | string | :heavy_check_mark: | __BT-139/BT-144, From BASIC__ The reason given in text form for the invoice item discount/surcharge

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionLineSummation

#### Summary

_Set information on item totals._

#### Signature

```php
public function setDocumentPositionLineSummation(float $lineTotalAmount): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineTotalAmount | float | :x: | __BT-131, From BASIC__ The total amount of the invoice item

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### setDocumentPositionLineSummationExt

#### Summary

_Set information on item totals (with support for EXTENDED profile)._

#### Signature

```php
public function setDocumentPositionLineSummationExt(
  float $lineTotalAmount,
  ?float $chargeTotalAmount = null,
  ?float $allowanceTotalAmount = null,
  ?float $taxTotalAmount = null,
  ?float $grandTotalAmount = null,
  ?float $totalAllowanceChargeAmount = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineTotalAmount | float | :x: | __BT-131, From BASIC__ The total amount of the invoice item
| chargeTotalAmount | float | :heavy_check_mark: | __BT-X-327, From EXTENDED__ Total amount of item surcharges
| allowanceTotalAmount | float | :heavy_check_mark: | __BT-X-328, From EXTENDED__ Total amount of item discounts
| taxTotalAmount | float | :heavy_check_mark: | __BT-X-329, From EXTENDED__ Total amount of item taxes
| grandTotalAmount | float | :heavy_check_mark: | __BT-X-330, From EXTENDED__ Total gross amount of the item
| totalAllowanceChargeAmount | float | :heavy_check_mark: | __BT-X-98, From EXTENDED__ Total amount of item surcharges and discounts

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPositionInvoiceReferencedDocument

#### Summary

_Add a Reference to the previous invoice (on position level)._

_To be used if:<br/>- a previous invoice is corrected<br/>- reference is made from a final invoice to previous partial invoices<br/>- reference is made from a final invoice to previous invoices for advance payments.     *_

#### Signature

```php
public function addDocumentPositionInvoiceReferencedDocument(
  string $issuerAssignedId,
  string $lineid,
  ?string $typeCode = null,
  ?DateTimeInterface $issueDate = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-X-331, From EXTENDED__ The identification of an invoice previously sent by the seller
| lineid | string | :x: | __BT-X-540, From EXTENDED__ Identification of the invoice item
| typeCode | string | :heavy_check_mark: | __BT-X-332, From EXTENDED__ Type of previous invoice (code)
| issueDate | DateTimeInterface | :heavy_check_mark: | __BT-X-333, From EXTENDED__ Date of the previous invoice

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPositionAdditionalReferencedDocumentObj

> [!CAUTION]
> Deprecated v1.0.110 Please use addDocumentPositionAdditionalReferencedObjDocument instead

#### Summary

_Add an additional Document reference on a position (Object detection)._

#### Signature

```php
public function addDocumentPositionAdditionalReferencedDocumentObj(
  string $issuerAssignedId,
  string $typeCode,
  ?string $refTypeCode = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-128, From EN 16931__ The identifier of the tender or lot to which the invoice relates, or an identifier specified by the seller for an object on which the invoice is based, or an identifier of the document on which the invoice is based
| typeCode | string | :x: | __BT-128-0, From EN 16931__ Type of referenced document (See codelist UNTDID 1001)
| refTypeCode | string | :heavy_check_mark: | __BT-128-1, From EN 16931__ The identifier for the identification scheme of the identifier of the item invoiced. If it is not clear to the recipient which scheme is used for the identifier, an identifier of the scheme should be used, which must be selected from UNTDID 1153 in accordance with the code list entries.

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPositionAdditionalReferencedObjDocument

#### Summary

_Add an additional Document reference on a position (Object detection)._

#### Signature

```php
public function addDocumentPositionAdditionalReferencedObjDocument(
  string $issuerAssignedId,
  string $typeCode,
  ?string $refTypeCode = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :x: | __BT-128, From EN 16931__ The identifier of the tender or lot to which the invoice relates, or an identifier specified by the seller for an object on which the invoice is based, or an identifier of the document on which the invoice is based
| typeCode | string | :x: | __BT-128-0, From EN 16931__ Type of referenced document (See codelist UNTDID 1001)
| refTypeCode | string | :heavy_check_mark: | __BT-128-1, From EN 16931__ The identifier for the identification scheme of the identifier of the item invoiced. If it is not clear to the recipient which scheme is used for the identifier, an identifier of the scheme should be used, which must be selected from UNTDID 1153 in accordance with the code list entries.

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__

### addDocumentPositionReceivableSpecifiedTradeAccountingAccount

#### Summary

_Add an AccountingAccount on position level._

#### Signature

```php
public function addDocumentPositionReceivableSpecifiedTradeAccountingAccount(
  string $id,
  ?string $typeCode = null,
): horstoeko\zugferd\ZugferdDocumentBuilder
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | __BT-133, From EN 16931__ Posting reference of the byuer. If required, this reference shall be provided by the Buyer to the Seller prior to the issuing of the Invoice.
| typeCode | string | :heavy_check_mark: | __BT-X-99, From EXTENDED__ Type of the posting reference. Allowed values: 1 = Financial, 2 = Subsidiary, 3 = Budget, 4 = Cost Accounting, 5 = Payable, 6 = Job Cost Accounting

#### Returns

Returns a value of type __\ZugferdDocumentBuilder__
