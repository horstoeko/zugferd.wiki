## Summary

Class representing the document reader for incoming XML-Documents with<br/>XML data in BASIC-, EN16931- and EXTENDED profile

## Methods

### readAndGuessFromFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Guess the profile type of an XML file._

#### Signature

```php
public static function readAndGuessFromFile(string $xmlFilename): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmlFilename | string | :x: |

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### readAndGuessFromContent <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Guess the profile type of the read XML document._

#### Signature

```php
public static function readAndGuessFromContent(string $xmlContent): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmlContent | string | :x: | The XML content as a string to read the invoice data from

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### setBinaryDataDirectory

#### Summary

_Set the directory where the attached binary data from additional referenced documents are temporarily stored._

#### Signature

```php
public function setBinaryDataDirectory(string $binaryDataDirectory): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| binaryDataDirectory | string | :x: |

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInformation

#### Summary

_Read general information about the document._

#### Signature

```php
public function getDocumentInformation(
  ?string $documentNo,
  ?string $documentTypeCode,
  ?DateTime $documentDate,
  ?string $invoiceCurrency,
  ?string $taxCurrency,
  ?string $documentName,
  ?string $documentLanguage,
  ?DateTime $effectiveSpecifiedPeriod,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentNo | string | :heavy_check_mark: | __BT-1, From MINIMUM__ The document no issued by the seller
| documentTypeCode | string | :heavy_check_mark: | __BT-3, From MINIMUM__ The type of the document, See \horstoeko\codelists\ZugferdInvoiceType for details
| documentDate | DateTime | :heavy_check_mark: | __BT-2, From MINIMUM__ Date of invoice. The date when the document was issued by the seller
| invoiceCurrency | string | :heavy_check_mark: | __BT-5, From MINIMUM__ Code for the invoice currency
| taxCurrency | string | :heavy_check_mark: | __BT-6, From BASIC WL__ Code for the currency of the VAT entry
| documentName | string | :heavy_check_mark: | __BT-X-2, From EXTENDED__ Document Type. The document type (free text)
| documentLanguage | string | :heavy_check_mark: | __BT-X-4, From EXTENDED__ Language indicator. The language code in which the document was written
| effectiveSpecifiedPeriod | DateTime | :heavy_check_mark: | __BT-X-6-000, From EXTENDED__ The contractual due date of the invoice

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBusinessProcess

#### Summary

_Get the business process specified in the document context._

#### Signature

```php
public function getDocumentBusinessProcess(?string $businessProcess): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| businessProcess | string | :heavy_check_mark: | __BT-23, From BASIC WL__ Identifies the business process context in which the transaction appears

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentForeignCurrency

#### Summary

_Get information about the foreign currency used in the document._

_This is the counterpart to ZugferdDocumentBuilder::setForeignCurrency._

#### Signature

```php
public function getDocumentForeignCurrency(
  ?string $foreignCurrencyCode,
  ?float $foreignTaxAmount,
  ?float $exchangeRate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| foreignCurrencyCode | string | :heavy_check_mark: | __BT-6, From BASIC WL__ Foreign currency code
| foreignTaxAmount | float | :heavy_check_mark: | __BT-X-260, From EXTENDED__ Tax total amount in the foreign currency
| exchangeRate | float | :heavy_check_mark: | __BT-X-260, From EXTENDED__ Exchange rate from invoice currency to foreign currency

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentGeneralPaymentInformation

#### Summary

_Read general payment information._

#### Signature

```php
public function getDocumentGeneralPaymentInformation(
  ?string $creditorReferenceID,
  ?string $paymentReference,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| creditorReferenceID | string | :heavy_check_mark: | __BT-90, From BASIC WL__ Identifier of the creditor
| paymentReference | string | :heavy_check_mark: | __BT-83, From BASIC WL__ Intended use for payment

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBuyerReference

#### Summary

_Get the identifier assigned by the buyer and used for internal routing._

#### Signature

```php
public function getDocumentBuyerReference(?string $buyerReference): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| buyerReference | string | :heavy_check_mark: | __BT-10, From MINIMUM__ An identifier assigned by the buyer and used for internal routing

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentRoutingId

#### Summary

_Get the routing-id (needed for German XRechnung)._

_This is an alias-method for getDocumentBuyerReference._

#### Signature

```php
public function getDocumentRoutingId(?string $routingId): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| routingId | string | :heavy_check_mark: | __BT-10, From MINIMUM__ An identifier assigned by the buyer and used for internal routing

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getIsDocumentCopy

#### Summary

_Get the copy-identifier._

#### Signature

```php
public function getIsDocumentCopy(?bool $copyIndicator): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| copyIndicator | bool | :heavy_check_mark: | __BT-X-3-00, BT-X-3, From EXTENDED__ Returns true if this document is a copy from the original document

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getIsTestDocument

#### Summary

_Get the test-document-identifier._

#### Signature

```php
public function getIsTestDocument(?bool $testDocumentIndicator): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| testDocumentIndicator | bool | :heavy_check_mark: | Returns true if this document is only for test purposes

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentNotes

#### Summary

_Retrieve document notes._

#### Signature

```php
public function getDocumentNotes(?array $notes): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| notes | array | :heavy_check_mark: | __BT-22, From BASIC WL__, __BT-X-5, From EXTENDED__, __BT-21, From BASIC WL__ Returns an array with all document notes. Each array element contains an associative array containing the following keys: _contentcode_, _subjectcode_ and _content_

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSeller

#### Summary

_Get detailed information about the seller (=service provider)._

#### Signature

```php
public function getDocumentSeller(?string $name, ?array $id, ?string $description): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-27, From MINIMUM__ The full formal name under which the seller is registered in the National Register of Legal Entities, Taxable Person or otherwise acting as person(s)
| id | array | :heavy_check_mark: | __BT-29, From BASIC WL__ An array of identifiers of the seller. In many systems, seller identification is key information. Multiple seller IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and seller, e.g. a previously exchanged, buyer-assigned identifier of the seller
| description | string | :heavy_check_mark: | __BT-33, From EN 16931__ Further legal information that is relevant for the seller

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerGlobalId

#### Summary

_Get global identifiers of the seller._

#### Signature

```php
public function getDocumentSellerGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | __BT-29/BT-29-0/BT-29-1, From BASIC WL__ Array of the sellers global ids indexed by the identification scheme.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerTaxRegistration

#### Summary

_Get detailed information on the seller's tax information._

#### Signature

```php
public function getDocumentSellerTaxRegistration(?array $taxReg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxReg | array | :heavy_check_mark: | _BT-31/32, From MINIMUM/EN 16931__ Array of tax numbers indexed by the schemeid (VA, FC, etc.)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerAddress

#### Summary

_Get the address of seller trade party._

#### Signature

```php
public function getDocumentSellerAddress(
  ?string $lineOne,
  ?string $lineTwo,
  ?string $lineThree,
  ?string $postCode,
  ?string $city,
  ?string $country,
  ?array $subDivision,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineOne | string | :heavy_check_mark: | __BT-35, From BASIC WL__ The main line in the seller's address. This is usually the street name and house number or the post office box
| lineTwo | string | :heavy_check_mark: | __BT-36, From BASIC WL__ Line 2 of the seller's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| lineThree | string | :heavy_check_mark: | __BT-162, From BASIC WL__ Line 3 of the seller's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postCode | string | :heavy_check_mark: | __BT-38, From BASIC WL__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BT-37, From BASIC WL__ Usual name of the city or municipality in which the seller's address is located
| country | string | :heavy_check_mark: | __BT-40, From MINIMUM__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subDivision | array | :heavy_check_mark: | __BT-39, From BASIC WL__ The sellers state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerLegalOrganisation

#### Summary

_Get the legal organisation of seller trade party._

#### Signature

```php
public function getDocumentSellerLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): \ZugferdDocumentReader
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

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentSellerContact

#### Summary

_Seek to the first seller contact of the document. Returns true if a first seller contact is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentSellerContact._

#### Signature

```php
public function firstDocumentSellerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSellerContact

#### Summary

_Seek to the next available seller contact of the document. Returns true if another seller contact is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentSellerContact._

#### Signature

```php
public function nextDocumentSellerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSellerContact

#### Summary

_Get detailed information on the seller's contact person._

#### Signature

```php
public function getDocumentSellerContact(
  ?string $contactPersonname,
  ?string $contactDepartmentname,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonname | string | :heavy_check_mark: | __BT-41, From EN 16931__ Such as personal name, name of contact person or department or office
| contactDepartmentname | string | :heavy_check_mark: | __BT-41-0, From EN 16931__ If a contact person is specified, either the name or the department must be transmitted.
| contactPhoneNo | string | :heavy_check_mark: | __BT-42, From EN 16931__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-107, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-43, From EN 16931__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerCommunication

#### Summary

_Get detailed information on the seller's electronic communication information._

#### Signature

```php
public function getDocumentSellerCommunication(?string $uriScheme, ?string $uri): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriScheme | string | :heavy_check_mark: | __BT-34-1, From BASIC WL__ The identifier for the identification scheme of the seller's electronic address
| uri | string | :heavy_check_mark: | __BT-34, From BASIC WL__ Specifies the electronic address of the seller to which the response to the invoice can be sent at application level

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBuyer

#### Summary

_Get detailed information about the buyer (service recipient)._

#### Signature

```php
public function getDocumentBuyer(?string $name, ?array $id, ?string $description): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-44, From MINIMUM__ The full name of the buyer
| id | array | :heavy_check_mark: | __BT-46, From BASIC WL__ An identifier of the buyer. In many systems, buyer identification is key information. Multiple buyer IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and seller, e.g. a previously exchanged, seller-assigned identifier of the buyer
| description | string | :heavy_check_mark: | __BT-X-334, From EXTENDED__ Further legal information about the buyer

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBuyerGlobalId

#### Summary

_Get global identifiers of the buyer._

#### Signature

```php
public function getDocumentBuyerGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | __BT-46-0, BT-46-1, From BASIC WL__ Array of the buyer global ids indexed by the identification scheme.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBuyerTaxRegistration

#### Summary

_Get detailed information on the buyer's tax information._

#### Signature

```php
public function getDocumentBuyerTaxRegistration(?array $taxReg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxReg | array | :heavy_check_mark: | _BT-48, From MINIMUM/EN 16931__ Array of tax numbers indexed by the schemeid (VA, FC, etc.)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBuyerAddress

#### Summary

_Get the address of buyer trade party._

#### Signature

```php
public function getDocumentBuyerAddress(
  ?string $lineOne,
  ?string $lineTwo,
  ?string $lineThree,
  ?string $postCode,
  ?string $city,
  ?string $country,
  ?array $subDivision,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineOne | string | :heavy_check_mark: | __BT-50, From BASIC WL__ The main line in the buyer address. This is usually the street name and house number or the post office box
| lineTwo | string | :heavy_check_mark: | __BT-51, From BASIC WL__ Line 2 of the buyer address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| lineThree | string | :heavy_check_mark: | __BT-163, From BASIC WL__ Line 3 of the buyer address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postCode | string | :heavy_check_mark: | __BT-53, From BASIC WL__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BT-52, From BASIC WL__ Usual name of the city or municipality in which the buyer address is located
| country | string | :heavy_check_mark: | __BT-55, From BASIC WL__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subDivision | array | :heavy_check_mark: | __BT-54, From BASIC WL__ The buyers state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBuyerLegalOrganisation

#### Summary

_Get the legal organisation of buyer trade party._

#### Signature

```php
public function getDocumentBuyerLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalOrgId | string | :heavy_check_mark: | __BT-47, From MINIMUM__ An identifier issued by an official registrar that identifies the buyer as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided, it should be known to the buyer and seller
| legalOrgType | string | :heavy_check_mark: | __BT-47-1, From MINIMUM__ The identifier for the identification scheme of the legal registration of the buyer. If the identification scheme is used, it must be selected from ISO/IEC 6523 list
| legalOrgName | string | :heavy_check_mark: | __BT-45, From EN 16931__ A name by which the buyer is known, if different from the buyer name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentBuyerContact

#### Summary

_Seek to the first buyer contact of the document. Returns true if a first buyer contact is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentBuyerContact_

#### Signature

```php
public function firstDocumentBuyerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerContact

#### Summary

_Seek to the next available Buyer contact of the document. Returns true if another Buyer contact is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentBuyerContact._

#### Signature

```php
public function nextDocumentBuyerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerContact

#### Summary

_Get contact information of buyer trade party._

#### Signature

```php
public function getDocumentBuyerContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): \ZugferdDocumentReader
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

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBuyerCommunication

#### Summary

_Get detailed information on the buyer's electronic communication information._

#### Signature

```php
public function getDocumentBuyerCommunication(?string $uriScheme, ?string $uri): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriScheme | string | :heavy_check_mark: | __BT-49-1, From BASIC WL__ The identifier for the identification scheme of the buyer's electronic address
| uri | string | :heavy_check_mark: | __BT-49, From BASIC WL__ Specifies the buyer's electronic address to which the invoice is sent

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerTaxRepresentative

#### Summary

_Get detailed information about the seller's tax agent._

#### Signature

```php
public function getDocumentSellerTaxRepresentative(
  ?string $name,
  ?array $id,
  ?string $description,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-62, From BASIC WL__ The full name of the seller's tax agent
| id | array | :heavy_check_mark: | __BT-X-116, From EXTENDED__ An array of identifiers of the seller's tax agent.
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the seller's tax agent

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerTaxRepresentativeGlobalId

#### Summary

_Get document seller tax agent global ids._

#### Signature

```php
public function getDocumentSellerTaxRepresentativeGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | __BT-X-117/BT-X-117-1, From EXTENDED__ Returns an array of the seller's tax agent identifiers indexed by the identification scheme.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerTaxRepresentativeTaxRegistration

#### Summary

_Get detailed information on the seller's tax agent tax information._

#### Signature

```php
public function getDocumentSellerTaxRepresentativeTaxRegistration(?array $taxReg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxReg | array | :heavy_check_mark: | __BT-63/BT-63-0, From BASIC WL__ Array of tax numbers indexed by the schemeid (VA, FC, etc.)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerTaxRepresentativeAddress

#### Summary

_Get the address of seller's tax agent._

#### Signature

```php
public function getDocumentSellerTaxRepresentativeAddress(
  ?string $lineOne,
  ?string $lineTwo,
  ?string $lineThree,
  ?string $postCode,
  ?string $city,
  ?string $country,
  ?array $subDivision,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineOne | string | :heavy_check_mark: | __BT-64, From BASIC WL__ The main line in the seller's tax agent address. This is usually the street name and house number or the post office box
| lineTwo | string | :heavy_check_mark: | __BT-65, From BASIC WL__ Line 2 of the seller's tax agent address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| lineThree | string | :heavy_check_mark: | __BT-164, From BASIC WL__ Line 3 of the seller's tax agent address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postCode | string | :heavy_check_mark: | __BT-67, From BASIC WL__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BT-66, From BASIC WL__ Usual name of the city or municipality in which the seller's tax agent address is located
| country | string | :heavy_check_mark: | __BT-69, From BASIC WL__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subDivision | array | :heavy_check_mark: | __BT-68, From BASIC WL__ The seller's tax agent state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerTaxRepresentativeLegalOrganisation

#### Summary

_Get the legal organisation of seller's tax agent._

#### Signature

```php
public function getDocumentSellerTaxRepresentativeLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalOrgId | string | :heavy_check_mark: |  An identifier issued by an official registrar that identifies the seller tax agent as a legal entity or legal person.
| legalOrgType | string | :heavy_check_mark: |  The identifier for the identification scheme of the legal registration of the seller's tax agent. If the identification scheme is used, it must be selected from the ISO/IEC 6523 list
| legalOrgName | string | :heavy_check_mark: |  A name by which the seller's tax agent is known, if different from the seller's tax agent name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentSellerTaxRepresentativeContact

#### Summary

_Seek to the first seller tax representative contact of the document. Returns true if a first Seller Tax Representative contact is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentSellerTaxRepresentativeContact._

#### Signature

```php
public function firstDocumentSellerTaxRepresentativeContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSellerTaxRepresentativeContact

#### Summary

_Seek to the next available seller tax representative contact of the document. Returns true if another seller tax representative contact is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentSellerTaxRepresentativeContact._

#### Signature

```php
public function nextDocumentSellerTaxRepresentativeContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSellerTaxRepresentativeContact

#### Summary

_Get contact information of seller's tax agent._

#### Signature

```php
public function getDocumentSellerTaxRepresentativeContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-120, From EXTENDED__ Such as personal name, name of contact person or department or office
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-121, From EXTENDED__ If a contact person is specified, either the name or the department must be transmitted.
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-122, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-123, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-124, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBuyerTaxRepresentative

#### Summary

_Get information about the buyer's tax representative party BG-X-54._

#### Signature

```php
public function getDocumentBuyerTaxRepresentative(
  ?string $name,
  ?array $id,
  ?string $description,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-X-362, From EXTENDED__ The full name of the buyer's tax representative party
| id | array | :heavy_check_mark: | __BT-X-364, From EXTENDED__ An array of identifiers of the buyer's tax representative
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the buyer's tax representative

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBuyerTaxRepresentativeGlobalId

#### Summary

_Get global identifier of the buyer's tax representative party._

#### Signature

```php
public function getDocumentBuyerTaxRepresentativeGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | __BT-X-365/BT-X-365-0, From EXTENDED__ Returns an array of the buyer's tax representative identifiers indexed by the identification scheme.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBuyerTaxRepresentativeTaxRegistration

#### Summary

_Get tax registration of the buyer's tax representative party._

#### Signature

```php
public function getDocumentBuyerTaxRepresentativeTaxRegistration(?array $taxReg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxReg | array | :heavy_check_mark: | __BT-X-367/BT-X-367-0, From EXTENDED__ Array of tax numbers indexed by the schemeid (VA, FC, etc.)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBuyerTaxRepresentativeAddress

#### Summary

_Get the postal address of the buyer's tax representative party._

#### Signature

```php
public function getDocumentBuyerTaxRepresentativeAddress(
  ?string $lineOne,
  ?string $lineTwo,
  ?string $lineThree,
  ?string $postCode,
  ?string $city,
  ?string $country,
  ?array $subDivision,
): \ZugferdDocumentReader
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
| city | string | :heavy_check_mark: | __BT-X-386, From EXTENDED__ Usual name of the city or municipality
| country | string | :heavy_check_mark: | __BT-X-387, From EXTENDED__ Code used to identify the country (ISO 3166-1)
| subDivision | array | :heavy_check_mark: | __BT-X-388, From EXTENDED__ The buyer's tax representative state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBuyerTaxRepresentativeLegalOrganisation

#### Summary

_Get the legal organisation of the buyer's tax representative party._

#### Signature

```php
public function getDocumentBuyerTaxRepresentativeLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalOrgId | string | :heavy_check_mark: |  An identifier issued by an official registrar
| legalOrgType | string | :heavy_check_mark: |  The identifier for the identification scheme (ISO/IEC 6523)
| legalOrgName | string | :heavy_check_mark: |  A name by which the buyer's tax representative is known, if different from the party name

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentBuyerTaxRepresentativeContact

#### Summary

_Seek to the first buyer tax representative contact of the document. Returns true if a first contact is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentBuyerTaxRepresentativeContact._

#### Signature

```php
public function firstDocumentBuyerTaxRepresentativeContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerTaxRepresentativeContact

#### Summary

_Seek to the next available buyer tax representative contact of the document. Returns true if another contact is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentBuyerTaxRepresentativeContact._

#### Signature

```php
public function nextDocumentBuyerTaxRepresentativeContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerTaxRepresentativeContact

#### Summary

_Get contact information of buyer's tax representative party BG-X-55._

#### Signature

```php
public function getDocumentBuyerTaxRepresentativeContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-369, From EXTENDED__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-370, From EXTENDED__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-372, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-373, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-374, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentProductEndUser

#### Summary

_Get detailed information on the product end user (general information)._

#### Signature

```php
public function getDocumentProductEndUser(?string $name, ?array $id, ?string $description): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-X-128, From EXTENDED__ Name/company name of the end user
| id | array | :heavy_check_mark: | __BT-X-126, From EXTENDED__ An array of identifiers of the product end user
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the product end user

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentProductEndUserGlobalId

#### Summary

_Get global identifier of the product end user._

#### Signature

```php
public function getDocumentProductEndUserGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | __BT-X-127/BT-X-127-0, From EXTENDED__ Array of the product end user's global ids indexed by the identification scheme.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentProductEndUserTaxRegistration

#### Summary

_Get detailed information on the tax number of the product end user._

#### Signature

```php
public function getDocumentProductEndUserTaxRegistration(?array $taxReg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxReg | array | :heavy_check_mark: |  Array of tax numbers indexed by the schemeid (VA, FC, etc.)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentProductEndUserAddress

#### Summary

_Get the address of product end user._

#### Signature

```php
public function getDocumentProductEndUserAddress(
  ?string $lineOne,
  ?string $lineTwo,
  ?string $lineThree,
  ?string $postCode,
  ?string $city,
  ?string $country,
  ?array $subDivision,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineOne | string | :heavy_check_mark: | __BT-X-397, From EXTENDED__ The main line in the product end user's address. This is usually the street name and house number or the post office box
| lineTwo | string | :heavy_check_mark: | __BT-X-398, From EXTENDED__ Line 2 of the product end user's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| lineThree | string | :heavy_check_mark: | __BT-X-399, From EXTENDED__ Line 3 of the product end user's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postCode | string | :heavy_check_mark: | __BT-X-396, From EXTENDED__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BT-X-400, From EXTENDED__ Usual name of the city or municipality in which the product end user's address is located
| country | string | :heavy_check_mark: | __BT-X-401, From EXTENDED__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subDivision | array | :heavy_check_mark: | __BT-X-402, From EXTENDED__ The product end user's state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentProductEndUserLegalOrganisation

#### Summary

_Get the legal organisation of product end user._

#### Signature

```php
public function getDocumentProductEndUserLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalOrgId | string | :heavy_check_mark: | __BT-X-129, From EXTENDED__ An identifier issued by an official registrar that identifies the product end user as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided, it should be known to all trade parties
| legalOrgType | string | :heavy_check_mark: | __BT-X-129-0, From EXTENDED__ The identifier for the identification scheme of the legal registration of the product end user. If the identification scheme is used, it must be selected from ISO/IEC 6523 list
| legalOrgName | string | :heavy_check_mark: | __BT-X-130, From EXTENDED__ A name by which the product end user is known, if different from the product end user's name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentProductEndUserContactContact

#### Summary

_Seek to the first product end-user contact of the document. Returns true if a first product end-user contact is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentProductEndUserContact._

#### Signature

```php
public function firstDocumentProductEndUserContactContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentProductEndUserContactContact

#### Summary

_Seek to the next available product end-user contact of the document. Returns true if another product end-user contact is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentProductEndUserContact._

#### Signature

```php
public function nextDocumentProductEndUserContactContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentProductEndUserContact

#### Summary

_Get detailed information on the product end user's contact person._

#### Signature

```php
public function getDocumentProductEndUserContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): \ZugferdDocumentReader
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

Returns a value of type __\ZugferdDocumentReader__

### getDocumentShipTo

#### Summary

_Get detailed information on the Ship-To party._

#### Signature

```php
public function getDocumentShipTo(?string $name, ?array $id, ?string $description): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-70, From BASIC WL__ The name of the party to whom the goods are being delivered or for whom the services are being performed. Must be used if the recipient of the goods or services is not the same as the buyer.
| id | array | :heavy_check_mark: | __BT-71, From BASIC WL__ An array of identifiers
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the party

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentShipToGlobalId

#### Summary

_Get global identifier for the Ship-To party._

#### Signature

```php
public function getDocumentShipToGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | __BT-71-0/BT-71-1, From BASIC WL__ Array of global ids indexed by the identification scheme.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentShipToTaxRegistration

#### Summary

_Get detailed information on tax details of the Ship-To party._

#### Signature

```php
public function getDocumentShipToTaxRegistration(?array $taxReg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxReg | array | :heavy_check_mark: | __BT-X-161/BT-X-161-0, From EXTENDED__ Array of tax numbers indexed by the schemeid (VA, FC, etc.)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentShipToAddress

#### Summary

_Get the postal address of the Ship-To party._

#### Signature

```php
public function getDocumentShipToAddress(
  ?string $lineOne,
  ?string $lineTwo,
  ?string $lineThree,
  ?string $postCode,
  ?string $city,
  ?string $country,
  ?array $subDivision,
): \ZugferdDocumentReader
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
| subDivision | array | :heavy_check_mark: | __BT-79, From BASIC WL__ The party's state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentShipToLegalOrganisation

#### Summary

_Legal organisation of Ship-To trade party._

#### Signature

```php
public function getDocumentShipToLegalOrganisation(
  ?string $legalOrgid,
  ?string $legalOrgType,
  ?string $legalOrgName,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalOrgid | string | :heavy_check_mark: | __BT-X-153, From EXTENDED__ An identifier issued by an official registrar that identifies the party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided, it should be known to the buyer or seller party
| legalOrgType | string | :heavy_check_mark: | __BT-X-153-0, From EXTENDED__ The identifier for the identification scheme of the legal registration of the party. In particular, the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalOrgName | string | :heavy_check_mark: | __BT-X-154, From EXTENDED__ A name by which the party is known, if different from the party's name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentShipToContact

#### Summary

_Seek to the first Ship-To contact of the document. Returns true if a first ship-to contact is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentShipToContact._

#### Signature

```php
public function firstDocumentShipToContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentShipToContact

#### Summary

_Seek to the next available ship-to contact of the document. Returns true if another ship-to contact is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentShipToContact._

#### Signature

```php
public function nextDocumentShipToContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentShipToContact

#### Summary

_Get detailed information on the contact person of the goods recipient._

#### Signature

```php
public function getDocumentShipToContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): \ZugferdDocumentReader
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

Returns a value of type __\ZugferdDocumentReader__

### getDocumentUltimateShipTo

#### Summary

_Get detailed information on the different end recipient._

#### Signature

```php
public function getDocumentUltimateShipTo(?string $name, ?array $id, ?string $description): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-X-164, From EXTENDED__ Name or company name of the different end recipient
| id | array | :heavy_check_mark: | __BT-X-162, From EXTENDED__ An array of identifiers
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the different end recipient

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentUltimateShipToGlobalId

#### Summary

_Get global identifiers of the different end recipient party._

#### Signature

```php
public function getDocumentUltimateShipToGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | __BT-X-163/BT-X-163-0, From EXTENDED__ Array of global ids indexed by the identification scheme.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentUltimateShipToTaxRegistration

#### Summary

_Get detailed information on tax details of the different end recipient party._

#### Signature

```php
public function getDocumentUltimateShipToTaxRegistration(?array $taxReg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxReg | array | :heavy_check_mark: | __BT-X-180/BT-X-180-0, From EXTENDED__ Array of tax numbers indexed by the schemeid (VA, FC, etc.)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentUltimateShipToAddress

#### Summary

_Get detailed information on the address of the different end recipient party._

#### Signature

```php
public function getDocumentUltimateShipToAddress(
  ?string $lineOne,
  ?string $lineTwo,
  ?string $lineThree,
  ?string $postCode,
  ?string $city,
  ?string $country,
  ?array $subDivision,
): \ZugferdDocumentReader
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
| subDivision | array | :heavy_check_mark: | __BT-X-178, From EXTENDED__ The party's state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentUltimateShipToLegalOrganisation

#### Summary

_Get detailed information about the Legal organisation of the different end recipient party._

#### Signature

```php
public function getDocumentUltimateShipToLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): \ZugferdDocumentReader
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

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentUltimateShipToContact

#### Summary

_Seek to the first contact person of the different end recipient party. Returns true if a first contact person of the different end recipient party is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentUltimateShipToContact._

#### Signature

```php
public function firstDocumentUltimateShipToContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentUltimateShipToContact

#### Summary

_Seek to the next available contact person of the different end recipient party. Returns true if another contact person of the different end recipient party is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentUltimateShipToContact._

#### Signature

```php
public function nextDocumentUltimateShipToContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentUltimateShipToContact

#### Summary

_Get detailed information on the contact person of the different end recipient party._

#### Signature

```php
public function getDocumentUltimateShipToContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): \ZugferdDocumentReader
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

Returns a value of type __\ZugferdDocumentReader__

### getDocumentShipFrom

#### Summary

_Get detailed information of the deviating consignor party._

#### Signature

```php
public function getDocumentShipFrom(?string $name, ?array $id, ?string $description): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-X-183, From EXTENDED__ The name of the party
| id | array | :heavy_check_mark: | __BT-X-181, From EXTENDED__ An array of identifiers
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the party

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentShipFromGlobalId

#### Summary

_Get global identifier of the deviating consignor party._

#### Signature

```php
public function getDocumentShipFromGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | __BT-X-182/BT-X-182-0, From EXTENDED__ Array of global ids indexed by the identification scheme.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentShipFromTaxRegistration

#### Summary

_Get detailed information on tax details of the deviating consignor party._

#### Signature

```php
public function getDocumentShipFromTaxRegistration(?array $taxReg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxReg | array | :heavy_check_mark: |  Array of tax numbers indexed by the schemeid (VA, FC, etc.)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentShipFromAddress

#### Summary

_Get detailed information on the address of the deviating consignor party._

#### Signature

```php
public function getDocumentShipFromAddress(
  ?string $lineOne,
  ?string $lineTwo,
  ?string $lineThree,
  ?string $postCode,
  ?string $city,
  ?string $country,
  ?array $subDivision,
): \ZugferdDocumentReader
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
| subDivision | array | :heavy_check_mark: | __BT-X-197, From EXTENDED__ The party's state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentShipFromLegalOrganisation

#### Summary

_Get information about the legal organisation of the deviating consignor party._

#### Signature

```php
public function getDocumentShipFromLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): \ZugferdDocumentReader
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

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentShipFromContact

#### Summary

_Seek to the first contact information of the deviating consignor party of the document. Returns true if a first contact information of the deviating consignor party is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentShipFromContact._

#### Signature

```php
public function firstDocumentShipFromContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentShipFromContact

#### Summary

_Seek to the next available contact information of the deviating consignor party of the document. Returns true if another contact information of the deviating consignor party is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentShipFromContact._

#### Signature

```php
public function nextDocumentShipFromContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentShipFromContact

#### Summary

_Get contact information of the deviating consignor party._

#### Signature

```php
public function getDocumentShipFromContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): \ZugferdDocumentReader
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

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInvoicer

#### Summary

_Get detailed information of the invoicer party._

#### Signature

```php
public function getDocumentInvoicer(?string $name, ?array $id, ?string $description): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-X-207, From EXTENDED__ The name of the party
| id | array | :heavy_check_mark: | __BT-X-205, From EXTENDED__ An array of identifiers
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the party

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInvoicerGlobalId

#### Summary

_Get global identifier of the invoicer party._

#### Signature

```php
public function getDocumentInvoicerGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | __BT-X-206/BT-X-206-0, From EXTENDED__ Array of global ids indexed by the identification scheme.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInvoicerTaxRegistration

#### Summary

_Get detailed information on tax details of the invoicer party._

#### Signature

```php
public function getDocumentInvoicerTaxRegistration(?array $taxReg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxReg | array | :heavy_check_mark: |  Array of tax numbers indexed by the schemeid (VA, FC, etc.)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInvoicerAddress

#### Summary

_Get detailed information on the address of the invoicer party._

#### Signature

```php
public function getDocumentInvoicerAddress(
  ?string $lineOne,
  ?string $lineTwo,
  ?string $lineThree,
  ?string $postCode,
  ?string $city,
  ?string $country,
  ?array $subDivision,
): \ZugferdDocumentReader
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
| subDivision | array | :heavy_check_mark: | __BT-X-221, From EXTENDED__ The party's state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInvoicerLegalOrganisation

#### Summary

_Get information about the legal organisation of the invoicer party._

#### Signature

```php
public function getDocumentInvoicerLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): \ZugferdDocumentReader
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

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentInvoicerContact

#### Summary

_Seek to the first contact information of the invoicer party of the document. Returns true if a first contact information of the invoicer party is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentInvoicerContact._

#### Signature

```php
public function firstDocumentInvoicerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentInvoicerContact

#### Summary

_Seek to the next available contact information of the invoicer party of the document. Returns true if another contact information of the invoicer party is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentInvoicerContact._

#### Signature

```php
public function nextDocumentInvoicerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentInvoicerContact

#### Summary

_Get contact information of the invoicer party._

#### Signature

```php
public function getDocumentInvoicerContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): \ZugferdDocumentReader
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

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInvoicee

#### Summary

_Get detailed information on the different invoice recipient party._

#### Signature

```php
public function getDocumentInvoicee(?string $name, ?array $id, ?string $description): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-X-226, From EXTENDED__ The name of the party
| id | array | :heavy_check_mark: | __BT-X-224, From EXTENDED__ An array of identifiers
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the party

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInvoiceeGlobalId

#### Summary

_Get global identifier of the different invoice recipient party._

#### Signature

```php
public function getDocumentInvoiceeGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | __BT-X-225/BT-X-225-0, From EXTENDED__ Array of global ids indexed by the identification scheme.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInvoiceeTaxRegistration

#### Summary

_Get detailed information on tax details of the different invoice recipient party._

#### Signature

```php
public function getDocumentInvoiceeTaxRegistration(?array $taxReg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxReg | array | :heavy_check_mark: | __BT-X-242/BT-X-242-0, From EXTENDED__ Array of tax numbers indexed by the schemeid (VA, FC, etc.)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInvoiceeAddress

#### Summary

_Get detailed information on the address of the different invoice recipient party._

#### Signature

```php
public function getDocumentInvoiceeAddress(
  ?string $lineOne,
  ?string $lineTwo,
  ?string $lineThree,
  ?string $postCode,
  ?string $city,
  ?string $country,
  ?array $subDivision,
): \ZugferdDocumentReader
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
| country | string | :heavy_check_mark: | __BT-X-239, From EXTENDED__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their<br/>subdivisions”
| subDivision | array | :heavy_check_mark: | __BT-X-240, From EXTENDED__ The party's state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInvoiceeLegalOrganisation

#### Summary

_Get information about the legal organisation of the different invoice recipient party._

#### Signature

```php
public function getDocumentInvoiceeLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): \ZugferdDocumentReader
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

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentInvoiceeContact

#### Summary

_Seek to the first contact information of the different invoice recipient party of the document. Returns true if a first contact information of the different invoice recipient party is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentInvoiceeContact._

#### Signature

```php
public function firstDocumentInvoiceeContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentInvoiceeContact

#### Summary

_Seek to the next available contact information of the different invoice recipient party of the document. Returns true if another contact information of the different invoice recipient party is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentInvoiceeContact._

#### Signature

```php
public function nextDocumentInvoiceeContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentInvoiceeContact

#### Summary

_Get contact information of the different invoice recipient party._

#### Signature

```php
public function getDocumentInvoiceeContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): \ZugferdDocumentReader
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

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPayee

#### Summary

_Get detailed information about the payee, i.e. about the place that receives the payment._

_The role of the payee may also be performed by a party other than the seller, e.g. by a factoring service._

#### Signature

```php
public function getDocumentPayee(?string $name, ?array $id, ?string $description): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-59, From BASIC WL__ The name of the party. Must be used if the payee is not the same as the seller. However, the name of the payee may match the name of the seller.
| id | array | :heavy_check_mark: | __BT-60, From BASIC WL__ An array of identifiers
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the party

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPayeeGlobalId

#### Summary

_Get global identifier of the payee party._

#### Signature

```php
public function getDocumentPayeeGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | __BT-60-0/BT-60-1, From BASIC WL__ Array of global ids indexed by the identification scheme.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPayeeTaxRegistration

#### Summary

_Get detailed information on tax details of the payee party._

#### Signature

```php
public function getDocumentPayeeTaxRegistration(?array $taxReg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxReg | array | :heavy_check_mark: | __BT-X-257/BT-X-257-0, From EXTENDED__ Array of tax numbers indexed by the schemeid (VA, FC, etc.)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPayeeAddress

#### Summary

_Get detailed information on the address of the payee party._

#### Signature

```php
public function getDocumentPayeeAddress(
  ?string $lineOne,
  ?string $lineTwo,
  ?string $lineThree,
  ?string $postCode,
  ?string $city,
  ?string $country,
  ?array $subDivision,
): \ZugferdDocumentReader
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
| country | string | :heavy_check_mark: | __BT-X-254, From EXTENDED__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their<br/>subdivisions”
| subDivision | array | :heavy_check_mark: | __BT-X-255, From EXTENDED__ The party's state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPayeeLegalOrganisation

#### Summary

_Get information about the legal organisation of the payee party._

#### Signature

```php
public function getDocumentPayeeLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): \ZugferdDocumentReader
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

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPayeeContact

#### Summary

_Seek to the first contact information of the payee party of the document. Returns true if a first contact information of the payee party is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentPayeeContact._

#### Signature

```php
public function firstDocumentPayeeContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPayeeContact

#### Summary

_Seek to the next available contact information of the payee party of the document. Returns true if another contact information of the payee party is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentPayeeContact._

#### Signature

```php
public function nextDocumentPayeeContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPayeeContact

#### Summary

_Get contact information of the payee party._

#### Signature

```php
public function getDocumentPayeeContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): \ZugferdDocumentReader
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

Returns a value of type __\ZugferdDocumentReader__

### getDocumentDeliveryTerms

#### Summary

_Get detailed information on the delivery conditions._

#### Signature

```php
public function getDocumentDeliveryTerms(?string $code): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| code | string | :heavy_check_mark: | __BT-X-145, From EXTENDED__ The code indicating the type of delivery for these commercial delivery terms. To be selected from the entries in the list UNTDID 4053 + INCOTERMS

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerOrderReferencedDocument

#### Summary

_Get details of the associated order confirmation._

#### Signature

```php
public function getDocumentSellerOrderReferencedDocument(
  ?string $issuerAssignedId,
  ?DateTime $issueDate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-14, From EN 16931__ An identifier issued by the seller for a referenced sales order (Order confirmation number)
| issueDate | DateTime | :heavy_check_mark: | __BT-X-146, From EXTENDED__ Order confirmation date

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBuyerOrderReferencedDocument

#### Summary

_Get details of the related buyer order._

#### Signature

```php
public function getDocumentBuyerOrderReferencedDocument(
  ?string $issuerAssignedId,
  ?DateTime $issueDate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-13, From MINIMUM__ An identifier issued by the buyer for a referenced order (order number)
| issueDate | DateTime | :heavy_check_mark: | __BT-X-147, From EXTENDED__ Date of order

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentQuotationReferencedDocument

#### Summary

_Get details of the associated offer._

#### Signature

```php
public function getDocumentQuotationReferencedDocument(
  ?string $issuerAssignedId,
  ?DateTime $issueDate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-X-403, From EXTENDED__ Offer number
| issueDate | DateTime | :heavy_check_mark: | __BT-X-404, From EXTENDED__ Date of offer

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentContractReferencedDocument

#### Summary

_Get details of the associated contract._

#### Signature

```php
public function getDocumentContractReferencedDocument(
  ?string $issuerAssignedId,
  ?DateTime $issueDate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-12, From BASIC WL__ The contract reference should be assigned once in the context of the specific trade relationship and for a defined period of time (contract number)
| issueDate | DateTime | :heavy_check_mark: | __BT-X-26, From EXTENDED__ Contract date

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentAdditionalReferencedDocument

#### Summary

_Get first additional referenced document for the document. Returns true if an additional referenced document is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentAdditionalReferencedDocument._

#### Signature

```php
public function firstDocumentAdditionalReferencedDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentAdditionalReferencedDocument

#### Summary

_Get next additional referenced document for the document. Returns true when another additional referenced document is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentAdditionalReferencedDocument._

#### Signature

```php
public function nextDocumentAdditionalReferencedDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentAdditionalReferencedDocument

#### Summary

_Get information about billing documents that provide evidence of claims made in the bill._

___Notes__<br/>- The documents justifying the invoice can be used to reference a document number, which should be<br/>  known to the recipient, as well as an external document (referenced by a URL) or an embedded document (such<br/>  as a timesheet as a PDF file). The option of linking to an external document is e.g. required when it comes<br/>  to large attachments and / or sensitive information, e.g. for personal services, which must be separated<br/>  from the bill<br/>- Use ZugferdDocumentReader::firstDocumentAdditionalReferencedDocument and<br/>  ZugferdDocumentReader::nextDocumentAdditionalReferencedDocument to seek between multiple additional referenced<br/>  documents_

#### Signature

```php
public function getDocumentAdditionalReferencedDocument(
  ?string $issuerAssignedId,
  ?string $typeCode,
  ?string $uriId,
  ?array $name,
  ?string $refTypeCode,
  ?DateTime $issueDate,
  ?string $binaryDataFilename,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-122, From EN 16931__ The identifier of the tender or lot to which the invoice relates, or an identifier specified by the seller for an object on which the invoice is based, or an identifier of the document on which the invoice is based.
| typeCode | string | :heavy_check_mark: | __BT-122-0, From EN 16931__ Type of referenced document (See codelist UNTDID 1001)<br/>- Code 916 "reference paper" is used to reference the identification of the<br/>document on which the invoice is based - Code 50 "Price / sales catalog response"<br/>is used to reference the tender or the lot - Code 130 "invoice data sheet" is used<br/>to reference an identifier for an object specified by the seller.
| uriId | string | :heavy_check_mark: | __BT-124, From EN 16931__ A means of locating the resource, including the primary access method intended for it, e.g. http:// or ftp://. The storage location of the external document must be used if the buyer requires further information as<br/>supporting documents for the invoiced amounts. External documents are not part of the invoice. Invoice processing should be possible without access to external documents. Access to external documents can entail certain risks.
| name | array | :heavy_check_mark: | __BT-123, From EN 16931__ A description of the document, e.g. Hourly billing, usage or consumption report, etc.
| refTypeCode | string | :heavy_check_mark: |  The identifier for the identification scheme of the identifier of the item invoiced. If it is not clear to the recipient which scheme is used for the identifier, an identifier of the scheme should be used, which must be selected from UNTDID 1153 in accordance with the code list entries.
| issueDate | DateTime | :heavy_check_mark: | __BT-X-149, From EXTENDED__ Document date
| binaryDataFilename | string | :heavy_check_mark: | __BT-125, From EN 16931__ Contains a file name of an attachment document embedded as a binary object

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentAdditionalReferencedDocuments

#### Summary

_Get all additional referenced documents._

#### Signature

```php
public function getDocumentAdditionalReferencedDocuments(?array $refDocs): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| refDocs | array | :heavy_check_mark: | Array contains all additional referenced documents, but without extracting attached binary objects. If you want to access attached binary objects you have to use ZugferdDocumentReader::getDocumentAdditionalReferencedDocument

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentInvoiceReferencedDocument

#### Summary

_Get first reference to the previous invoice. Returns true if an invoice reference document is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentInvoiceReferencedDocument._

#### Signature

```php
public function firstDocumentInvoiceReferencedDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentInvoiceReferencedDocument

#### Summary

_Get next reference to the previous invoice Returns true when another invoice reference document is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentInvoiceReferencedDocument._

#### Signature

```php
public function nextDocumentInvoiceReferencedDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentInvoiceReferencedDocument

#### Summary

_Get reference to the previous invoice._

#### Signature

```php
public function getDocumentInvoiceReferencedDocument(
  ?string $issuerAssignedId,
  ?string $typeCode,
  ?DateTime $issueDate,
): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-25, From BASIC WL__ The identification of an invoice previously sent by the seller
| typeCode | string | :heavy_check_mark: | __BT-X-555, From EXTENDED__ Type of previous invoice (code)
| issueDate | DateTime | :heavy_check_mark: | __BT-26, From BASIC WL__ Date of the previous invoice

### getDocumentInvoiceReferencedDocuments

#### Summary

_Get all references to the previous invoice._

#### Signature

```php
public function getDocumentInvoiceReferencedDocuments(?array $invoiceRefDocs): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| invoiceRefDocs | array | :heavy_check_mark: | <br/>Array contains all invoice referenced documents, but without extracting attached binary objects. If you<br/>want to access attached binary objects you have to use ZugferdDocumentReader::getDocumentInvoiceReferencedDocument

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentProcuringProject

#### Summary

_Get Details of a project reference._

#### Signature

```php
public function getDocumentProcuringProject(?string $id, ?string $name): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :heavy_check_mark: | __BT-11, From EN 16931__ The identifier of the project to which the invoice relates
| name | string | :heavy_check_mark: | __BT-11-0, From EN 16931__  The name of the project to which the invoice relates

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentUltimateCustomerOrderReferencedDocument

#### Summary

_Get first additional referenced document for the document. Returns true if the first position is available, otherwise false._

_Use with getDocumentUltimateCustomerOrderReferencedDocument._

#### Signature

```php
public function firstDocumentUltimateCustomerOrderReferencedDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentUltimateCustomerOrderReferencedDocument

#### Summary

_Get next additional referenced document for the document. Returns true if the first position is available, otherwise false<br/>Use with getDocumentUltimateCustomerOrderReferencedDocument._

#### Signature

```php
public function nextDocumentUltimateCustomerOrderReferencedDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentUltimateCustomerOrderReferencedDocument

#### Summary

_Get details of the ultimate customer order._

#### Signature

```php
public function getDocumentUltimateCustomerOrderReferencedDocument(
  ?string $issuerAssignedId,
  ?DateTime $issueDate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-X-150, From EXTENDED__ Order number of the end customer
| issueDate | DateTime | :heavy_check_mark: | __BT-X-151, From EXTENDED__ Date of the order issued by the end customer

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentUltimateCustomerOrderReferencedDocuments

#### Summary

_Get all ultimate customer order referenced documents._

#### Signature

```php
public function getDocumentUltimateCustomerOrderReferencedDocuments(?array $refDocs): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| refDocs | array | :heavy_check_mark: | Array contains all ultimate customer order referenced documents.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSupplyChainEvent

#### Summary

_Get detailed information on the actual delivery._

#### Signature

```php
public function getDocumentSupplyChainEvent(?DateTime $date): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| date | DateTime | :heavy_check_mark: | __BT-72, From BASIC WL__ Actual delivery time

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentDespatchAdviceReferencedDocument

#### Summary

_Get detailed information on the associated shipping notification._

#### Signature

```php
public function getDocumentDespatchAdviceReferencedDocument(
  ?string $issuerAssignedId,
  ?DateTime $issueDate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-16, From BASIC WL__ Shipping notification reference
| issueDate | DateTime | :heavy_check_mark: | __BT-X-200, From EXTENDED__ Shipping notification date

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentReceivingAdviceReferencedDocument

#### Summary

_Get detailed information on the associated goods receipt notification._

#### Signature

```php
public function getDocumentReceivingAdviceReferencedDocument(
  ?string $issuerAssignedId,
  ?DateTime $issueDate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-15, From EN 16931__ An identifier for a referenced goods receipt notification (Goods receipt number)
| issueDate | DateTime | :heavy_check_mark: | __BT-X-201, From EXTENDED__ Goods receipt date

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentDeliveryNoteReferencedDocument

#### Summary

_Get detailed information on the associated delivery note._

#### Signature

```php
public function getDocumentDeliveryNoteReferencedDocument(
  ?string $issuerAssignedId,
  ?DateTime $issueDate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-X-202, From EXTENDED__ Delivery slip number
| issueDate | DateTime | :heavy_check_mark: | __BT-X-203, From EXTENDED__ Delivery slip date

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstGetDocumentPaymentMeans

#### Summary

_Seek to the first payment means of the document. Returns true if the first payment means is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentPaymentMeans._

#### Signature

```php
public function firstGetDocumentPaymentMeans(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextGetDocumentPaymentMeans

#### Summary

_Seek to the next payment means of the document. Returns true if another payment means is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentPaymentMeans_

#### Signature

```php
public function nextGetDocumentPaymentMeans(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPaymentMeans

#### Summary

_Get detailed information on the payment method._

#### Signature

```php
public function getDocumentPaymentMeans(
  ?string $typeCode,
  ?string $information,
  ?string $cardType,
  ?string $cardId,
  ?string $cardHolderName,
  ?string $buyerIban,
  ?string $payeeIban,
  ?string $payeeAccountName,
  ?string $payeePropId,
  ?string $payeeBic,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| typeCode | string | :heavy_check_mark: | __BT-81, From BASIC WL__ The expected or used means of payment, expressed as a code. The entries from the UNTDID 4461 code list must be used. A distinction should be made between SEPA and non-SEPA payments as well as between credit payments, direct debits, card payments and other means of payment In particular, the following codes can be used:<br/>- 10: cash<br/>- 20: check<br/>- 30: transfer<br/>- 42: Payment to bank account<br/>- 48: Card payment<br/>- 49: direct debit<br/>- 57: Standing order<br/>- 58: SEPA Credit Transfer<br/>- 59: SEPA Direct Debit<br/>- 97: Report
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

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentTax

#### Summary

_Seek to the first document tax. Returns true if a first tax (at document level) is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentTax._

#### Signature

```php
public function firstDocumentTax(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentTax

#### Summary

_Seek to the next document tax. Returns true if another tax (at document level) is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentTax._

#### Signature

```php
public function nextDocumentTax(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentTax

#### Summary

_Get current VAT breakdown (at document level)._

#### Signature

```php
public function getDocumentTax(
  ?string $categoryCode,
  ?string $typeCode,
  ?float $basisAmount,
  ?float $calculatedAmount,
  ?float $rateApplicablePercent,
  ?string $exemptionReason,
  ?string $exemptionReasonCode,
  ?float $lineTotalBasisAmount,
  ?float $allowanceChargeBasisAmount,
  ?DateTime $taxPointDate,
  ?string $dueDateTypeCode,
): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | :heavy_check_mark: | __BT-118, From BASIC WL__ Coded description of a sales tax category
| typeCode | string | :heavy_check_mark: | __BT-118-0, From BASIC WL__ Coded description of a sales tax category. Note: Fixed value = "VAT"
| basisAmount | float | :heavy_check_mark: | __BT-116, From BASIC WL__ Tax base amount, Each sales tax breakdown must show a category-specific tax base amount.
| calculatedAmount | float | :heavy_check_mark: | __BT-117, From BASIC WL__ The total amount to be paid for the relevant VAT category. Note: Calculated by multiplying the amount to be taxed according to the sales tax category by the sales tax rate applicable for the sales tax category concerned
| rateApplicablePercent | float | :heavy_check_mark: | __BT-119, From BASIC WL__ The sales tax rate, expressed as the percentage applicable to the sales tax category in question. Note: The code of the sales tax category and the category-specific sales tax rate must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)
| exemptionReason | string | :heavy_check_mark: | __BT-120, From BASIC WL__ Reason for tax exemption (free text)
| exemptionReasonCode | string | :heavy_check_mark: | __BT-121, From BASIC WL__ Reason given in code form for the exemption of the amount from VAT. Note: Code list issued and maintained by the Connecting Europe Facility.
| lineTotalBasisAmount | float | :heavy_check_mark: | __BT-X-262, From EXTENDED__ An amount used as the basis for calculating sales tax, duty or customs duty
| allowanceChargeBasisAmount | float | :heavy_check_mark: | __BT-X-263, From EXTENDED__ Total amount Additions and deductions to the tax rate at document level
| taxPointDate | DateTime | :heavy_check_mark: | __BT-7-00, From EN 16931__ Date on which tax is due. This is not used in Germany. Instead, the delivery and service date must be specified.
| dueDateTypeCode | string | :heavy_check_mark: | __BT-8, From BASIC WL__ The code for the date on which the VAT becomes relevant for settlement for the seller and for the buyer

### getDocumentBillingPeriod

#### Summary

_Get detailed information on the billing period._

#### Signature

```php
public function getDocumentBillingPeriod(?DateTime $startDate, ?DateTime $endDate): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| startDate | DateTime | :heavy_check_mark: | __BT-73, From BASIC WL__ Start of the billing period
| endDate | DateTime | :heavy_check_mark: | __BT-74, From BASIC WL__ End of the billing period

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentAllowanceCharges

#### Summary

_Get information about surcharges and charges applicable to the bill as a whole, Deductions, such as for withheld taxes may also be specified in this group._

#### Signature

```php
public function getDocumentAllowanceCharges(?array $allowanceCharge): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| allowanceCharge | array | :heavy_check_mark: |

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentAllowanceCharge

#### Summary

_Seek to the first documents allowance charge. Returns true if the first position is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentAllowanceCharge._

#### Signature

```php
public function firstDocumentAllowanceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentAllowanceCharge

#### Summary

_Seek to the next documents allowance charge. Returns true if another position is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentAllowanceCharge._

#### Signature

```php
public function nextDocumentAllowanceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentAllowanceCharge

#### Summary

_Get information about the currently selected surcharges and charges applicable to the bill as a whole, Deductions, such as for withheld taxes may also be specified in this group._

#### Signature

```php
public function getDocumentAllowanceCharge(
  ?float $actualAmount,
  ?bool $isCharge,
  ?string $taxCategoryCode,
  ?string $taxTypeCode,
  ?float $rateApplicablePercent,
  ?float $sequence,
  ?float $calculationPercent,
  ?float $basisAmount,
  ?float $basisQuantity,
  ?string $basisQuantityUnitCode,
  ?string $reasonCode,
  ?string $reason,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | :heavy_check_mark: | __BT-92/BT-99, From BASIC WL__ Amount of the surcharge or discount at document level
| isCharge | bool | :heavy_check_mark: | __BT-20-1/BT-21-1, From BASIC WL__ Switch that indicates whether the following data refer to an surcharge or a discount, true means that this is a charge
| taxCategoryCode | string | :heavy_check_mark: | __BT-95/BT-102, From BASIC WL__ A coded indication of which sales tax category applies to the surcharge or deduction at document level
| taxTypeCode | string | :heavy_check_mark: | __BT-95-0/BT-102-0, From BASIC WL__ Code for the VAT category of the surcharge or charge at document level. Note: Fixed value = "VAT"
| rateApplicablePercent | float | :heavy_check_mark: | __BT-96/BT-103, From BASIC WL__ VAT rate for the surcharge or discount on document level. Note: The code of the sales tax category and the category-specific sales tax rate must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)
| sequence | float | :heavy_check_mark: | __BT-X-265, From EXTENDED__ Calculation order
| calculationPercent | float | :heavy_check_mark: | __BT-94/BT-101, From BASIC WL__ Percentage surcharge or discount at document level
| basisAmount | float | :heavy_check_mark: | __BT-93/BT-100, From BASIC WL__ The base amount that may be used in conjunction with the percentage of the surcharge or discount at document level to calculate the amount of the discount at document level
| basisQuantity | float | :heavy_check_mark: | __BT-X-266, From EXTENDED__ Base quantity of the discount
| basisQuantityUnitCode | string | :heavy_check_mark: | __BT-X-267, From EXTENDED__ Unit of the price base quantity
| reasonCode | string | :heavy_check_mark: | __BT-98/BT-105, From BASIC WL__ The reason given as a code for the surcharge or discount at document level. Note: Use entries from the UNTDID 5189 code list. The code of the reason for the surcharge or discount at document level and the reason for the surcharge or discount at document level must correspond to each other
| reason | string | :heavy_check_mark: | __BT-97/BT-104, From BASIC WL__ The reason given in text form for the surcharge or discount at document level

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentLogisticsServiceCharge

#### Summary

_Seek to the first documents service charge position. Returns true if the first position is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentLogisticsServiceCharge._

#### Signature

```php
public function firstDocumentLogisticsServiceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentLogisticsServiceCharge

#### Summary

_Seek to the next documents service charge position. Returns true if another position is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentLogisticsServiceCharge._

#### Signature

```php
public function nextDocumentLogisticsServiceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentLogisticsServiceCharge

#### Summary

_Get currently selected logistical service fees (On document level)._

#### Signature

```php
public function getDocumentLogisticsServiceCharge(
  ?string $description,
  ?float $appliedAmount,
  ?array $taxTypeCodes,
  ?array $taxCategoryCodes,
  ?array $rateApplicablePercents,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | :heavy_check_mark: | __BT-X-271, From EXTENDED__ Identification of the service fee
| appliedAmount | float | :heavy_check_mark: | __BT-X-272, From EXTENDED__ Amount of the service fee
| taxTypeCodes | array | :heavy_check_mark: | __BT-X-273-0, From EXTENDED__ Code of the Tax type. Note: Fixed value = "VAT"
| taxCategoryCodes | array | :heavy_check_mark: | __BT-X-273, From EXTENDED__ Code of the VAT category
| rateApplicablePercents | array | :heavy_check_mark: | __BT-X-274, From EXTENDED__ The sales tax rate, expressed as the percentage applicable to the sales tax category in question. Note: The code of the sales tax category and the category-specific sales tax rate must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPaymentTerms

#### Summary

_Get all documents payment terms._

#### Signature

```php
public function getDocumentPaymentTerms(?array $paymentTerms): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| paymentTerms | array | :heavy_check_mark: |

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPaymentTerms

#### Summary

_Seek to the first documents payment terms position. Returns true if the first position is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentPaymentTerm._

#### Signature

```php
public function firstDocumentPaymentTerms(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPaymentTerms

#### Summary

_Seek to the next documents payment terms position. Returns true if another position is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentPaymentTerm._

#### Signature

```php
public function nextDocumentPaymentTerms(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPaymentTerm

#### Summary

_Get currently selected payment term._

#### Signature

```php
public function getDocumentPaymentTerm(
  ?string $description,
  ?DateTime $dueDate,
  ?string $directDebitMandateID,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | :heavy_check_mark: | __BT-20, From _BASIC WL__ A text description of the payment terms that apply to the payment amount due (including a description of possible penalties). Note: This element can contain multiple lines and multiple conditions.
| dueDate | DateTime | :heavy_check_mark: | __BT-9, From BASIC WL__ The date by which payment is due Note: The payment due date reflects the net payment due date. In the case of partial payments, this indicates the first due date of a net payment. The corresponding description of more complex payment terms can be given in BT-20.
| directDebitMandateID | string | :heavy_check_mark: | __BT-89, From BASIC WL__ Unique identifier assigned by the payee to reference the direct debit authorization.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDiscountTermsFromPaymentTerm

#### Summary

_Get detailed information on payment discounts._

#### Signature

```php
public function getDiscountTermsFromPaymentTerm(
  ?float $calculationPercent,
  ?DateTime $basisDateTime,
  ?float $basisPeriodMeasureValue,
  ?string $basisPeriodMeasureUnitCode,
  ?float $basisAmount,
  ?float $actualDiscountAmount,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| calculationPercent | float | :heavy_check_mark: | __BT-X-286, From EXTENDED__ Percentage of the down payment
| basisDateTime | DateTime | :heavy_check_mark: | __BT-X-282, From EXTENDED__ Due date reference date
| basisPeriodMeasureValue | float | :heavy_check_mark: | __BT-X-284, From EXTENDED__ Maturity period (basis)
| basisPeriodMeasureUnitCode | string | :heavy_check_mark: | __BT-X-284, From EXTENDED__ Maturity period (unit)
| basisAmount | float | :heavy_check_mark: | __BT-X-284, From EXTENDED__ Base amount of the payment discount
| actualDiscountAmount | float | :heavy_check_mark: | __BT-X-287, From EXTENDED__ Amount of the payment discount

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getPenaltyTermsFromPaymentTerm

#### Summary

_Get detailed information on payment penalties._

#### Signature

```php
public function getPenaltyTermsFromPaymentTerm(
  ?float $calculationPercent,
  ?DateTime $basisDateTime,
  ?float $basisPeriodMeasureValue,
  ?string $basisPeriodMeasureUnitCode,
  ?float $basisAmount,
  ?float $actualPenaltyAmount,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| calculationPercent | float | :heavy_check_mark: | __BT-X-280, From EXTENDED__ Percentage of the payment surcharge
| basisDateTime | DateTime | :heavy_check_mark: | __BT-X-276, From EXTENDED__ Due date reference date
| basisPeriodMeasureValue | float | :heavy_check_mark: | __BT-X-277, From EXTENDED__ Maturity period (basis)
| basisPeriodMeasureUnitCode | string | :heavy_check_mark: | __BT-X-277, From EXTENDED__ Maturity period (unit)
| basisAmount | float | :heavy_check_mark: | __BT-X-279, From EXTENDED__ Basic amount of the payment surcharge
| actualPenaltyAmount | float | :heavy_check_mark: | __BT-X-281, From EXTENDED__ Amount of the payment surcharge

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentReceivableSpecifiedTradeAccountingAccount

#### Summary

_Seek to the first trade accounting account of the document. Returns true if a first account is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentReceivableSpecifiedTradeAccountingAccount._

#### Signature

```php
public function firstDocumentReceivableSpecifiedTradeAccountingAccount(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentReceivableSpecifiedTradeAccountingAccount

#### Summary

_Seek to the next trade accounting account of the document. Returns true if another account is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentReceivableSpecifiedTradeAccountingAccount._

#### Signature

```php
public function nextDocumentReceivableSpecifiedTradeAccountingAccount(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentReceivableSpecifiedTradeAccountingAccount

#### Summary

_Get information on the booking reference (on document level)._

#### Signature

```php
public function getDocumentReceivableSpecifiedTradeAccountingAccount(
  ?string $id,
  ?string $typeCode,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :heavy_check_mark: | __BT-19, From BASIC WL__ Posting reference of the buyer. If required, this reference shall be provided by the Buyer to the Seller prior to the issuing of the Invoice.
| typeCode | string | :heavy_check_mark: | __BT-X-290, From EXTENDED__ Type of the posting reference

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSummation

#### Summary

_Read Document money summation._

#### Signature

```php
public function getDocumentSummation(
  ?float $grandTotalAmount,
  ?float $duePayableAmount,
  ?float $lineTotalAmount,
  ?float $chargeTotalAmount,
  ?float $allowanceTotalAmount,
  ?float $taxBasisTotalAmount,
  ?float $taxTotalAmount,
  ?float $roundingAmount,
  ?float $totalPrepaidAmount,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| grandTotalAmount | float | :heavy_check_mark: | __BT-112, From MINIMUM__ Total invoice amount including sales tax
| duePayableAmount | float | :heavy_check_mark: | __BT-115, From MINIMUM__ Payment amount due
| lineTotalAmount | float | :heavy_check_mark: | __BT-106, From BASIC WL__ Sum of the net amounts of all invoice items
| chargeTotalAmount | float | :heavy_check_mark: | __BT-108, From BASIC WL__ Sum of the surcharges at document level
| allowanceTotalAmount | float | :heavy_check_mark: | __BT-107, From BASIC WL__ Sum of the discounts at document level
| taxBasisTotalAmount | float | :heavy_check_mark: | __BT-109, From MINIMUM__ Total invoice amount excluding sales tax
| taxTotalAmount | float | :heavy_check_mark: | __BT-110/111, From MINIMUM/BASIC WL__ if BT-6 is not null $taxTotalAmount = BT-111. Total amount of the invoice sales tax, Total tax amount in the booking currency
| roundingAmount | float | :heavy_check_mark: | __BT-114, From EN 16931__ Rounding amount
| totalPrepaidAmount | float | :heavy_check_mark: | __BT-113, From BASIC WL__ Prepayment amount

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPosition

#### Summary

_Seek to the first document position. Returns true if the first position is available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionGenerals._

#### Signature

```php
public function firstDocumentPosition(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPosition

#### Summary

_Seek to the next document position. Returns true if another position is available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionGenerals._

#### Signature

```php
public function nextDocumentPosition(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionGenerals

#### Summary

_Get general information of the current position._

#### Signature

```php
public function getDocumentPositionGenerals(
  ?string $lineId,
  ?string $lineStatusCode,
  ?string $lineStatusReasonCode,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineId | string | :heavy_check_mark: | __BT-126, From BASIC__ Identification of the invoice item
| lineStatusCode | string | :heavy_check_mark: | __BT-X-7, From EXTENDED__ Indicates whether the invoice item contains prices that must be taken into account when calculating the invoice amount or whether only information is included.
| lineStatusReasonCode | string | :heavy_check_mark: | __BT-X-8, From EXTENDED__ Adds the type to specify whether the invoice line is:

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPositionNote

#### Summary

_Seek to the first document position. Returns true if the first position is available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionNote._

#### Signature

```php
public function firstDocumentPositionNote(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionNote

#### Summary

_Seek to the next document position. Returns true if the first position is available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionNote._

#### Signature

```php
public function nextDocumentPositionNote(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionNote

#### Summary

_Get detailed information on the free text on the position._

#### Signature

```php
public function getDocumentPositionNote(
  ?string $content,
  ?string $contentCode,
  ?string $subjectCode,
): \ZugferdDocumentReader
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

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionProductDetails

#### Summary

_Get information about the goods and services billed._

#### Signature

```php
public function getDocumentPositionProductDetails(
  ?string $name,
  ?string $description,
  ?string $sellerAssignedID,
  ?string $buyerAssignedID,
  ?string $globalIDType,
  ?string $globalID,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-153, From BASIC__ A name of the item (item name)
| description | string | :heavy_check_mark: | __BT-154, From EN 16931__ A description of the item, the item description makes it possible to describe the item and its properties in more detail than is possible with the item name.
| sellerAssignedID | string | :heavy_check_mark: | __BT-155, From EN 16931__ An identifier assigned to the item by the seller
| buyerAssignedID | string | :heavy_check_mark: | __BT-156, From EN 16931__ An identifier assigned to the item by the buyer. The article number of the buyer is a clear, bilaterally agreed identification of the product. It can, for example, be the customer article number or the article number assigned by the manufacturer.
| globalIDType | string | :heavy_check_mark: | __BT-157-1, From BASIC__ The scheme for $globalID
| globalID | string | :heavy_check_mark: | __BT-157, From BASIC__ Identification of an article according to the registered scheme (Global identifier of the product, GTIN, ...)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionProductDetailsExt

#### Summary

_Get information about the goods and services billed (Enhanced, with Model, Brand, etc.)._

#### Signature

```php
public function getDocumentPositionProductDetailsExt(
  ?string $name,
  ?string $description,
  ?string $sellerAssignedID,
  ?string $buyerAssignedID,
  ?string $globalIDType,
  ?string $globalID,
  ?string $industryAssignedID,
  ?string $modelID,
  ?string $batchID,
  ?string $brandName,
  ?string $modelName,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-153, From BASIC__ A name of the item (item name)
| description | string | :heavy_check_mark: | __BT-154, From EN 16931__ A description of the item, the item description makes it possible to describe the item and its properties in more detail than is possible with the item name.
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

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPositionProductCharacteristic

#### Summary

_Seek to the first document position's product characteristic. Returns true if the first position product characteristic is available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionProductCharacteristic._

#### Signature

```php
public function firstDocumentPositionProductCharacteristic(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionProductCharacteristic

#### Summary

_Seek to the next document position's product characteristic. Returns true if more position product characteristics are available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionProductCharacteristic._

#### Signature

```php
public function nextDocumentPositionProductCharacteristic(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionProductCharacteristic

#### Summary

_Get extra characteristics to the formerly added product. Contains information about the characteristics of the goods and services invoiced._

#### Signature

```php
public function getDocumentPositionProductCharacteristic(
  ?string $description,
  ?string $value,
  ?string $typeCode,
  ?float $valueMeasure,
  ?string $valueMeasureUnitCode,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | :heavy_check_mark: | __BT-160, From EN 16931__ The name of the attribute or property of the product such as "Colour"
| value | string | :heavy_check_mark: | __BT-161, From EN 16931__ The value of the attribute or property of the product such as "Red"
| typeCode | string | :heavy_check_mark: | __BT-X-11, From EXTENDED__ Type of product characteristic (code). The codes must be taken from the UNTDID 6313 codelist.
| valueMeasure | float | :heavy_check_mark: | __BT-X-12, From EXTENDED__ Value of the product property (numerical measured variable)
| valueMeasureUnitCode | string | :heavy_check_mark: | __BT-X-12-0, From EXTENDED__ Unit of measurement code

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPositionProductClassification

#### Summary

_Seek to the first document position's product classification. Returns true if the first position product classification is available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionProductClassification._

#### Signature

```php
public function firstDocumentPositionProductClassification(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionProductClassification

#### Summary

_Seek to the next document position's product classification. Returns true if more position product classifications are available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionProductClassification._

#### Signature

```php
public function nextDocumentPositionProductClassification(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionProductClassification

#### Summary

_Get detailed information on product classification._

#### Signature

```php
public function getDocumentPositionProductClassification(
  ?string $classCode,
  ?string $className,
  ?string $listID,
  ?string $listVersionID,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| classCode | string | :heavy_check_mark: | __BT-158, From EN 16931__ Item classification identifier. Classification codes are used for grouping similar items that can serve different purposes, such as public procurement (according to the Common Procurement Vocabulary ([CPV]), e-commerce (UNSPSC), etc.
| className | string | :heavy_check_mark: | __BT-X-138, From EXTENDED__ Name with which an article can be classified according to type or quality.
| listID | string | :heavy_check_mark: | __BT-158-1, From EN 16931__ The identifier for the identification scheme of the item classification identifier. The identification scheme must be selected from the entries in UNTDID 7143 [6].
| listVersionID | string | :heavy_check_mark: | __BT-158-2, From EN 16931__ The version of the identification scheme

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPositionReferencedProduct

#### Summary

_Seek to the first document position's referenced product. Returns true if the first position referenced product is available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionReferencedProduct._

#### Signature

```php
public function firstDocumentPositionReferencedProduct(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionReferencedProduct

#### Summary

_Seek to the next document position's referenced product. Returns true if more position referenced products are available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionReferencedProduct._

#### Signature

```php
public function nextDocumentPositionReferencedProduct(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionReferencedProduct

#### Summary

_Get detailed information on included products. This information relates to the product that has just been added._

#### Signature

```php
public function getDocumentPositionReferencedProduct(
  ?string $name,
  ?string $description,
  ?string $sellerAssignedID,
  ?string $buyerAssignedID,
  ?array $globalID,
  ?float $unitQuantity,
  ?string $unitCode,
  ?string $industryAssignedID,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-X-18, From EXTENDED__ Name of the referenced product contained
| description | string | :heavy_check_mark: | __BT-X-19, From EXTENDED__ Description of the included referenced product
| sellerAssignedID | string | :heavy_check_mark: | __BT-X-16, From EXTENDED__ ID assigned by the seller of the contained referenced product
| buyerAssignedID | string | :heavy_check_mark: | __BT-X-17, From EXTENDED__ ID of the referenced product assigned by the buyer
| globalID | array | :heavy_check_mark: | __BT-X-15, From EXTENDED__ Array of global ids of the referenced product indexed by the identification scheme.
| unitQuantity | float | :heavy_check_mark: | __BT-X-20, From EXTENDED__ Quantity of the referenced product contained
| unitCode | string | :heavy_check_mark: | __BT-X-20-1, From EXTENDED__ Unit code of Quantity of the referenced product contained
| industryAssignedID | string | :heavy_check_mark: | __BT-X-309, From EXTENDED__ ID of the referenced product contained assigned by the industry

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionProductOriginTradeCountry

#### Summary

_Get the detailed information on the product origin._

#### Signature

```php
public function getDocumentPositionProductOriginTradeCountry(?string $country): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| country | string | :heavy_check_mark: | __BT-159, From EN 16931__ The code indicating the country the goods came from. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionSellerOrderReferencedDocument

#### Summary

_Get details of a related sales order reference._

#### Signature

```php
public function getDocumentPositionSellerOrderReferencedDocument(
  ?string $issuerAssignedId,
  ?string $lineId,
  ?DateTime $issueDate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-X-537, From EXTENDED__ Document number of a sales order reference
| lineId | string | :heavy_check_mark: | __BT-X-538, From EXTENDED__ An identifier for a position within a sales order.
| issueDate | DateTime | :heavy_check_mark: | __BT-X-539, From EXTENDED__ Date of sales order

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionBuyerOrderReferencedDocument

#### Summary

_Get details of the related buyer order position._

#### Signature

```php
public function getDocumentPositionBuyerOrderReferencedDocument(
  ?string $issuerAssignedId,
  ?string $lineId,
  ?DateTime $issueDate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-X-21, From EXTENDED__ An identifier issued by the buyer for a referenced order (order number)
| lineId | string | :heavy_check_mark: | __BT-132, From EN 16931__ An identifier for a position within an order placed by the buyer. Note: Reference is made to the order reference at the document level.
| issueDate | DateTime | :heavy_check_mark: | __BT-X-22, From EXTENDED__ Date of order

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionQuotationReferencedDocument

#### Summary

_Get details of the associated offer position._

#### Signature

```php
public function getDocumentPositionQuotationReferencedDocument(
  ?string $issuerAssignedId,
  ?string $lineId,
  ?DateTime $issueDate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-X-310, From EXTENDED__ Offer number
| lineId | string | :heavy_check_mark: | __BT-X-311, From EXTENDED__ Position identifier within the offer
| issueDate | DateTime | :heavy_check_mark: | __BT-X-312, From EXTENDED__ Date of offer

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionContractReferencedDocument

#### Summary

_Get details of the related contract position._

#### Signature

```php
public function getDocumentPositionContractReferencedDocument(
  ?string $issuerAssignedId,
  ?string $lineId,
  ?DateTime $issueDate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-X-24, From EXTENDED__ The contract reference should be assigned once in the context of the specific trade relationship and for a defined period of time (contract number)
| lineId | string | :heavy_check_mark: | __BT-X-25, From EXTENDED__ Identifier of the according contract position
| issueDate | DateTime | :heavy_check_mark: | __BT-X-26, From EXTENDED__ Contract date

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPositionAdditionalReferencedDocument

#### Summary

_Seek to the first documents position additional referenced document. Returns true if the first position is available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionAdditionalReferencedDocument._

#### Signature

```php
public function firstDocumentPositionAdditionalReferencedDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionAdditionalReferencedDocument

#### Summary

_Seek to the next documents position additional referenced document. Returns true if the first position is available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionAdditionalReferencedDocument._

#### Signature

```php
public function nextDocumentPositionAdditionalReferencedDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionAdditionalReferencedDocument

#### Summary

_Details of an additional Document reference (on position level)._

_- The documents justifying the invoice can be used to reference a document number, which should be<br/>  known to the recipient, as well as an external document (referenced by a URL) or an embedded document (such<br/>  as a timesheet as a PDF file). The option of linking to an external document is e.g. required when it comes<br/>  to large attachments and / or sensitive information, e.g. for personal services, which must be separated<br/>  from the bill<br/>- Use ZugferdDocumentReader::firstDocumentAdditionalReferencedDocument and<br/>  ZugferdDocumentReader::nextDocumentAdditionalReferencedDocument to seek between multiple additional referenced<br/>  documents_

#### Signature

```php
public function getDocumentPositionAdditionalReferencedDocument(
  ?string $issuerAssignedId,
  ?string $typeCode,
  ?string $uriId,
  ?string $lineId,
  ?array $name,
  ?string $refTypeCode,
  ?DateTime $issueDate,
  ?string $binaryDataFilename,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-X-27, From EXTENDED__ The identifier of the tender or lot to which the invoice relates, or an identifier specified by the seller for an object on which the invoice is based, or an identifier of the document on which the invoice is based.
| typeCode | string | :heavy_check_mark: | __BT-X-30, From EXTENDED__ Type of referenced document (See codelist UNTDID 1001)
| uriId | string | :heavy_check_mark: | __BT-X-28, From EXTENDED__ The Uniform Resource Locator (URL) at which the external document is available. A means of finding the resource including the primary access method intended for it, e.g. http: // or ftp: //. The location of the external document must be used if the buyer needs additional information to support the amounts billed. External documents are not part of the invoice. Access to external documents can involve certain risks.
| lineId | string | :heavy_check_mark: | __BT-X-29, From EXTENDED__ The referenced position identifier in the additional document
| name | array | :heavy_check_mark: | __BT-X-299, From EXTENDED__ A description of the document, e.g. Hourly billing, usage or consumption report, etc.
| refTypeCode | string | :heavy_check_mark: | __BT-X-32, From EXTENDED__ The identifier for the identification scheme of the identifier of the item invoiced. If it is not clear to the recipient which scheme is used for the identifier, an identifier of the scheme should be used, which must be selected from UNTDID 1153 in accordance with the code list entries.
| issueDate | DateTime | :heavy_check_mark: | __BT-X-33, From EXTENDED__ Document date
| binaryDataFilename | string | :heavy_check_mark: | __BT-X-31, From EXTENDED__ Contains a file name of an attachment document embedded as a binary object

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPositionUltimateCustomerOrderReferencedDocument

#### Summary

_Seek to the first ultimate customer order referenced document at position level. Returns true if the first position is available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionUltimateCustomerOrderReferencedDocument._

#### Signature

```php
public function firstDocumentPositionUltimateCustomerOrderReferencedDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionUltimateCustomerOrderReferencedDocument

#### Summary

_Seek to the next ultimate customer order referenced document at position level. Returns true if another position is available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionUltimateCustomerOrderReferencedDocument._

#### Signature

```php
public function nextDocumentPositionUltimateCustomerOrderReferencedDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionUltimateCustomerOrderReferencedDocument

#### Summary

_Get details of the ultimate customer order referenced document at position level._

#### Signature

```php
public function getDocumentPositionUltimateCustomerOrderReferencedDocument(
  ?string $issuerAssignedId,
  ?string $lineId,
  ?DateTime $issueDate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-X-43, From EXTENDED__ Order number of the end customer
| lineId | string | :heavy_check_mark: | __BT-X-44, From EXTENDED__ Order item (end customer)
| issueDate | DateTime | :heavy_check_mark: | __BT-X-45, From EXTENDED__ Document date of end customer order

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionGrossPrice

#### Summary

_Get the unit price excluding sales tax before deduction of the discount on the item price._

#### Signature

```php
public function getDocumentPositionGrossPrice(
  ?float $amount,
  ?float $basisQuantity,
  ?string $basisQuantityUnitCode,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| amount | float | :heavy_check_mark: | __BT-148, From BASIC__ The unit price excluding sales tax before deduction of the discount on the item price. If the price is shown according to the net calculation, the price must also be shown according to the gross calculation.
| basisQuantity | float | :heavy_check_mark: | __BT-149-1, From BASIC__ The number of item units for which the price applies (price base quantity)
| basisQuantityUnitCode | string | :heavy_check_mark: | __BT-150-1, From BASIC__ The unit code of the number of item units for which the price applies (price base quantity)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPositionGrossPriceAllowanceCharge

#### Summary

_Seek to the first documents position gross price allowance charge position. Returns true if the first position is available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionGrossPriceAllowanceCharge._

#### Signature

```php
public function firstDocumentPositionGrossPriceAllowanceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionGrossPriceAllowanceCharge

#### Summary

_Seek to the next documents position gross price allowance charge position. Returns true if another position is available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionGrossPriceAllowanceCharge._

#### Signature

```php
public function nextDocumentPositionGrossPriceAllowanceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionGrossPriceAllowanceCharge

#### Summary

_Get detailed information on surcharges and discounts on item gross price._

#### Signature

```php
public function getDocumentPositionGrossPriceAllowanceCharge(
  ?float $actualAmount,
  ?bool $isCharge,
  ?float $calculationPercent,
  ?float $basisAmount,
  ?string $reason,
  ?string $taxTypeCode,
  ?string $taxCategoryCode,
  ?float $rateApplicablePercent,
  ?float $sequence,
  ?float $basisQuantity,
  ?string $basisQuantityUnitCode,
  ?string $reasonCode,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | :heavy_check_mark: | __BT-147, From BASIC__ Discount on the item price. The total discount subtracted from the gross price to calculate the net price. Note: Only applies if the discount is given per unit and is not included in the gross price.
| isCharge | bool | :heavy_check_mark: | __BT-147-02, From BASIC__ Switch for surcharge/discount, if true then it's a charge
| calculationPercent | float | :heavy_check_mark: | __BT-X-34, From EXTENDED__ Discount/surcharge in percent. Up to level EN16931, only the final result of the discount (ActualAmount) is transferred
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

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionNetPrice

#### Summary

_Get detailed information on the net price of the item._

#### Signature

```php
public function getDocumentPositionNetPrice(
  ?float $amount,
  ?float $basisQuantity,
  ?string $basisQuantityUnitCode,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| amount | float | :heavy_check_mark: | __BT-146, From BASIC__ Net price of the item
| basisQuantity | float | :heavy_check_mark: | __BT-149, From BASIC__ Base quantity at the item price
| basisQuantityUnitCode | string | :heavy_check_mark: | __BT-150, From BASIC__ Code of the unit of measurement of the base quantity at the item price

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionNetPriceTax

#### Summary

_Tax included for B2C on position level._

#### Signature

```php
public function getDocumentPositionNetPriceTax(
  ?string $categoryCode,
  ?string $typeCode,
  ?float $rateApplicablePercent,
  ?float $calculatedAmount,
  ?string $exemptionReason,
  ?string $exemptionReasonCode,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | :heavy_check_mark: |  Coded description of a sales tax category
| typeCode | string | :heavy_check_mark: |  Coded description of a sales tax category. Note: Fixed value = "VAT"
| rateApplicablePercent | float | :heavy_check_mark: |  The sales tax rate, expressed as the percentage applicable to the sales tax category in question. Note: The code of the sales tax category and the category-specific sales tax rate must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)
| calculatedAmount | float | :heavy_check_mark: |  The total amount to be paid for the relevant VAT category. Note: Calculated by multiplying the amount to be taxed according to the sales tax category by the sales tax rate applicable for the sales tax category concerned
| exemptionReason | string | :heavy_check_mark: |  Reason for tax exemption (free text)
| exemptionReasonCode | string | :heavy_check_mark: |  Reason given in code form for the exemption of the amount from VAT. Note: Code list issued and maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionQuantity

#### Summary

_Get the position Quantity._

#### Signature

```php
public function getDocumentPositionQuantity(
  ?float $billedQuantity,
  ?string $billedQuantityUnitCode,
  ?float $chargeFreeQuantity,
  ?string $chargeFreeQuantityUnitCode,
  ?float $packageQuantity,
  ?string $packageQuantityUnitCode,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| billedQuantity | float | :heavy_check_mark: | __BT-129, From BASIC__ The quantity of individual items (goods or services) billed in the relevant line
| billedQuantityUnitCode | string | :heavy_check_mark: | __BT-130, From BASIC__ The unit of measure applicable to the amount billed
| chargeFreeQuantity | float | :heavy_check_mark: | __BT-X-46, From EXTENDED__ Quantity, free of charge
| chargeFreeQuantityUnitCode | string | :heavy_check_mark: | __BT-X-46-0, From EXTENDED__ Unit of measure code for the quantity free of charge
| packageQuantity | float | :heavy_check_mark: | __BT-X-47, From EXTENDED__ Number of packages
| packageQuantityUnitCode | string | :heavy_check_mark: | __BT-X-47-0, From EXTENDED__ Unit of measure code for number of packages

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionShipTo

#### Summary

_Get detailed information on the Ship-To party at position level._

#### Signature

```php
public function getDocumentPositionShipTo(?string $name, ?array $id, ?string $description): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-X-50, From EXTENDED__ The name of the party
| id | array | :heavy_check_mark: | __BT-X-48, From EXTENDED__ An array of identifiers
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the party

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionShipToGlobalId

#### Summary

_Get global identifier for the Ship-To party at position level._

#### Signature

```php
public function getDocumentPositionShipToGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | __BT-X-49/BT-X-49-0, From EXTENDED__ Array of global ids indexed by the identification scheme.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionShipToTaxRegistration

#### Summary

_Get detailed information on tax details of the Ship-To party at position level._

#### Signature

```php
public function getDocumentPositionShipToTaxRegistration(?array $taxReg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxReg | array | :heavy_check_mark: | __BT-X-66/BT-X-66-0, From EXTENDED__ Array of tax numbers indexed by the schemeid (VA, FC, etc.)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionShipToAddress

#### Summary

_Get the postal address of the Ship-To party at position level._

#### Signature

```php
public function getDocumentPositionShipToAddress(
  ?string $lineOne,
  ?string $lineTwo,
  ?string $lineThree,
  ?string $postCode,
  ?string $city,
  ?string $country,
  ?array $subDivision,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineOne | string | :heavy_check_mark: | __BG-X-59, From EXTENDED__ The main line in the party's address
| lineTwo | string | :heavy_check_mark: | __BG-X-60, From EXTENDED__ Line 2 of the party's address
| lineThree | string | :heavy_check_mark: | __BG-X-61, From EXTENDED__ Line 3 of the party's address
| postCode | string | :heavy_check_mark: | __BG-X-58, From EXTENDED__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BG-X-62, From EXTENDED__ Usual name of the city or municipality
| country | string | :heavy_check_mark: | __BG-X-63, From EXTENDED__ Code used to identify the country
| subDivision | array | :heavy_check_mark: | __BG-X-64, From EXTENDED__ The party's state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionShipToLegalOrganisation

#### Summary

_Get the legal organisation of the Ship-To party at position level._

#### Signature

```php
public function getDocumentPositionShipToLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalOrgId | string | :heavy_check_mark: | __BT-X-51, From EXTENDED__ An identifier issued by an official registrar that identifies the party as a legal entity or legal person
| legalOrgType | string | :heavy_check_mark: | __BT-X-51-0, From EXTENDED__ The identifier for the identification scheme of the legal registration of the party
| legalOrgName | string | :heavy_check_mark: | __BT-X-52, From EXTENDED__ A name by which the party is known, if different from the party's name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPositionShipToContact

#### Summary

_Seek to the first Ship-To contact at position level. Returns true if a first contact is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentPositionShipToContact._

#### Signature

```php
public function firstDocumentPositionShipToContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionShipToContact

#### Summary

_Seek to the next Ship-To contact at position level. Returns true if another contact is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentPositionShipToContact._

#### Signature

```php
public function nextDocumentPositionShipToContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionShipToContact

#### Summary

_Get detailed information on the contact person of the Ship-To party at position level._

#### Signature

```php
public function getDocumentPositionShipToContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-54, From EXTENDED__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-54-1, From EXTENDED__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-55, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-56, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-57, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionUltimateShipTo

#### Summary

_Get detailed information on the different end recipient at position level._

#### Signature

```php
public function getDocumentPositionUltimateShipTo(
  ?string $name,
  ?array $id,
  ?string $description,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-X-69, From EXTENDED__ The name of the party
| id | array | :heavy_check_mark: | __BT-X-67, From EXTENDED__ An array of identifiers
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the party

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionUltimateShipToGlobalId

#### Summary

_Get global identifier for the different end recipient at position level._

#### Signature

```php
public function getDocumentPositionUltimateShipToGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | __BT-X-68/BT-X-68-0, From EXTENDED__ Array of global ids indexed by the identification scheme.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionUltimateShipToTaxRegistration

#### Summary

_Get detailed information on tax details of the different end recipient at position level._

#### Signature

```php
public function getDocumentPositionUltimateShipToTaxRegistration(?array $taxReg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxReg | array | :heavy_check_mark: | __BT-X-84/BT-X-84-0, From EXTENDED__ Array of tax numbers indexed by the schemeid (VA, FC, etc.)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionUltimateShipToAddress

#### Summary

_Get the postal address of the different end recipient at position level._

#### Signature

```php
public function getDocumentPositionUltimateShipToAddress(
  ?string $lineOne,
  ?string $lineTwo,
  ?string $lineThree,
  ?string $postCode,
  ?string $city,
  ?string $country,
  ?array $subDivision,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineOne | string | :heavy_check_mark: | __BT_X-77, From EXTENDED__ The main line in the party's address
| lineTwo | string | :heavy_check_mark: | __BT_X-78, From EXTENDED__ Line 2 of the party's address
| lineThree | string | :heavy_check_mark: | __BT_X-79, From EXTENDED__ Line 3 of the party's address
| postCode | string | :heavy_check_mark: | __BT_X-76, From EXTENDED__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BT_X-80, From EXTENDED__ Usual name of the city or municipality
| country | string | :heavy_check_mark: | __BT_X-81, From EXTENDED__ Code used to identify the country
| subDivision | array | :heavy_check_mark: | __BT_X-82, From EXTENDED__ The party's state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionUltimateShipToLegalOrganisation

#### Summary

_Get the legal organisation of the different end recipient at position level._

#### Signature

```php
public function getDocumentPositionUltimateShipToLegalOrganisation(
  ?string $legalOrgId,
  ?string $legalOrgType,
  ?string $legalOrgName,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalOrgId | string | :heavy_check_mark: | __BT_X-70, From EXTENDED__ An identifier issued by an official registrar that identifies the party as a legal entity or legal person
| legalOrgType | string | :heavy_check_mark: | __BT_X-70-0, From EXTENDED__ The identifier for the identification scheme of the legal registration of the party
| legalOrgName | string | :heavy_check_mark: | __BT_X-71, From EXTENDED__ A name by which the party is known, if different from the party's name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPositionUltimateShipToContact

#### Summary

_Seek to the first contact person of the different end recipient at position level. Returns true if a first contact is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentPositionUltimateShipToContact._

#### Signature

```php
public function firstDocumentPositionUltimateShipToContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionUltimateShipToContact

#### Summary

_Seek to the next contact person of the different end recipient at position level. Returns true if another contact is available, otherwise false._

_You may use this together with ZugferdDocumentReader::getDocumentPositionUltimateShipToContact._

#### Signature

```php
public function nextDocumentPositionUltimateShipToContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionUltimateShipToContact

#### Summary

_Get detailed information on the contact person of the different end recipient at position level._

#### Signature

```php
public function getDocumentPositionUltimateShipToContact(
  ?string $contactPersonName,
  ?string $contactDepartmentName,
  ?string $contactPhoneNo,
  ?string $contactFaxNo,
  ?string $contactEmailAddress,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactPersonName | string | :heavy_check_mark: | __BT-X-72, From EXTENDED__ Contact point for a legal entity, such as a personal name of the contact person
| contactDepartmentName | string | :heavy_check_mark: | __BT-X-72-1, From EXTENDED__ Contact point for a legal entity, such as a name of the department or office
| contactPhoneNo | string | :heavy_check_mark: | __BT-X-73, From EXTENDED__ A telephone number for the contact point
| contactFaxNo | string | :heavy_check_mark: | __BT-X-74, From EXTENDED__ A fax number of the contact point
| contactEmailAddress | string | :heavy_check_mark: | __BT-X-75, From EXTENDED__ An e-mail address of the contact point

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionSupplyChainEvent

#### Summary

_Get detailed information on the actual delivery (on position level)._

#### Signature

```php
public function getDocumentPositionSupplyChainEvent(?DateTime $date): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| date | DateTime | :heavy_check_mark: | __BT-X-85, From EXTENDED__ Actual delivery date

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionDespatchAdviceReferencedDocument

#### Summary

_Get detailed information on the associated shipping notification (on position level)._

#### Signature

```php
public function getDocumentPositionDespatchAdviceReferencedDocument(
  ?string $issuerAssignedId,
  ?string $lineId,
  ?DateTime $issueDate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-X-86, From EXTENDED__ Shipping notification number
| lineId | string | :heavy_check_mark: | __BT-X-87, From EXTENDED__ Shipping notification position
| issueDate | DateTime | :heavy_check_mark: | __BT-X-88, From EXTENDED__ Date of Shipping notification number

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionReceivingAdviceReferencedDocument

#### Summary

_Detailed information on the associated shipping notification (on position level)._

#### Signature

```php
public function getDocumentPositionReceivingAdviceReferencedDocument(
  ?string $issuerAssignedId,
  ?string $lineId,
  ?DateTime $issueDate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-X-89, From EXTENDED__ Goods receipt number
| lineId | string | :heavy_check_mark: | __BT-X-90, From EXTENDED__ Goods receipt position
| issueDate | DateTime | :heavy_check_mark: | __BT-X-91, From EXTENDED__ Date of Goods receipt

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionDeliveryNoteReferencedDocument

#### Summary

_Detailed information on the associated delivery note on position level._

#### Signature

```php
public function getDocumentPositionDeliveryNoteReferencedDocument(
  ?string $issuerAssignedId,
  ?string $lineId,
  ?DateTime $issueDate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-X-92, From EXTENDED__ Delivery note number
| lineId | string | :heavy_check_mark: | __BT-X-93, From EXTENDED__ Delivery note position
| issueDate | DateTime | :heavy_check_mark: | __BT-X-94, From EXTENDED__ Date of Delivery note

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPositionTax

#### Summary

_Seek to the first document position tax. Returns true if the first tax position is available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionTax._

#### Signature

```php
public function firstDocumentPositionTax(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionTax

#### Summary

_Seek to the next document position tax. Returns true if another tax position is available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionTax._

#### Signature

```php
public function nextDocumentPositionTax(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionTax

#### Summary

_Get information about the sales tax that applies to the goods and services invoiced in the relevant invoice line._

#### Signature

```php
public function getDocumentPositionTax(
  ?string $categoryCode,
  ?string $typeCode,
  ?float $rateApplicablePercent,
  ?float $calculatedAmount,
  ?string $exemptionReason,
  ?string $exemptionReasonCode,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | :heavy_check_mark: | __BT-151, From BASIC__ Coded description of a sales tax category
| typeCode | string | :heavy_check_mark: | __BT-151-0, From BASIC__ In EN 16931 only the tax type “sales tax” with the code “VAT” is supported. Should other types of tax be specified, such as an insurance tax or a mineral oil tax the EXTENDED profile must be used. The code for the tax type must then be taken from the code list UNTDID 5153.
| rateApplicablePercent | float | :heavy_check_mark: | __BT-152, From BASIC__ The VAT rate applicable to the item invoiced and expressed as a percentage. Note: The code of the sales tax category and the category-specific sales tax rate  must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)
| calculatedAmount | float | :heavy_check_mark: |  Tax amount. Information only for taxes that are not VAT (Obsolete)
| exemptionReason | string | :heavy_check_mark: |  Reason for tax exemption (free text) (Obsolete)
| exemptionReasonCode | string | :heavy_check_mark: |  Reason given in code form for the exemption of the amount from VAT. Note: Code list issued and maintained by the Connecting Europe Facility. (Obsolete)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionBillingPeriod

#### Summary

_Get information about the period relevant for the invoice item. Also known as the invoice line delivery period._

#### Signature

```php
public function getDocumentPositionBillingPeriod(?DateTime $startDate, ?DateTime $endDate): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| startDate | DateTime | :heavy_check_mark: | __BT-134, From BASIC__ Start of the billing period
| endDate | DateTime | :heavy_check_mark: | __BT-135, From BASIC__ End of the billing period

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPositionAllowanceCharge

#### Summary

_Seek to the first allowance charge (on position level). Returns true if the first position is available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionAllowanceCharge._

#### Signature

```php
public function firstDocumentPositionAllowanceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionAllowanceCharge

#### Summary

_Seek to the next allowance charge (on position level). Returns true if another position is available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionAllowanceCharge._

#### Signature

```php
public function nextDocumentPositionAllowanceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionAllowanceCharge

#### Summary

_Detailed information on currently selected surcharges and discounts on position level._

#### Signature

```php
public function getDocumentPositionAllowanceCharge(
  ?float $actualAmount,
  ?bool $isCharge,
  ?float $calculationPercent,
  ?float $basisAmount,
  ?string $reason,
  ?string $taxTypeCode,
  ?string $taxCategoryCode,
  ?float $rateApplicablePercent,
  ?float $sequence,
  ?float $basisQuantity,
  ?string $basisQuantityUnitCode,
  ?string $reasonCode,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | :heavy_check_mark: | __BT-136/BT-141, From BASIC__ The surcharge/discount amount excluding sales tax
| isCharge | bool | :heavy_check_mark: | __BT-27-1/BT-28-1, From BASIC__ (true for BT-/ and false for /BT-) Switch that indicates whether the following data refer to an allowance or a discount, true means that it is a surcharge
| calculationPercent | float | :heavy_check_mark: | __BT-138, From BASIC__ The percentage that may be used in conjunction with the base invoice line discount amount to calculate the invoice line discount amount
| basisAmount | float | :heavy_check_mark: | __BT-137, From EN 16931__ The base amount that may be used in conjunction with the invoice line discount percentage to calculate the invoice line discount amount
| reason | string | :heavy_check_mark: | __BT-139/BT-144, From BASIC__ The reason given in text form for the invoice item discount/surcharge
| taxTypeCode | string | :heavy_check_mark: |
| taxCategoryCode | string | :heavy_check_mark: |
| rateApplicablePercent | float | :heavy_check_mark: |
| sequence | float | :heavy_check_mark: |
| basisQuantity | float | :heavy_check_mark: |
| basisQuantityUnitCode | string | :heavy_check_mark: |
| reasonCode | string | :heavy_check_mark: | __BT-140/BT-145, From BASIC__ The reason given as a code for the invoice line discount

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionAllowanceCharge2

#### Summary

_Detailed information on surcharges and discounts on position level (on a simple way)._

_This is the simplified version of ZugferdDocumentReader::getDocumentPositionAllowanceCharge._

#### Signature

```php
public function getDocumentPositionAllowanceCharge2(
  ?float $actualAmount,
  ?bool $isCharge,
  ?float $calculationPercent,
  ?float $basisAmount,
  ?string $reasonCode,
  ?string $reason,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | :heavy_check_mark: | __BT-136/BT-141, From BASIC__ The surcharge/discount amount excluding sales tax
| isCharge | bool | :heavy_check_mark: | __BT-27-1/BT-28-1, From BASIC__ (true for BT-/ and false for /BT-) Switch that indicates whether the following data refer to an allowance or a discount, true means that it is a surcharge
| calculationPercent | float | :heavy_check_mark: | __BT-138, From BASIC__ The percentage that may be used in conjunction with the base invoice line discount amount to calculate the invoice line discount amount
| basisAmount | float | :heavy_check_mark: | __BT-137, From EN 16931__ The base amount that may be used in conjunction with the invoice line discount percentage to calculate the invoice line discount amount
| reasonCode | string | :heavy_check_mark: | __BT-140/BT-145, From BASIC__ The reason given as a code for the invoice line discount
| reason | string | :heavy_check_mark: | __BT-139/BT-144, From BASIC__ The reason given in text form for the invoice item discount/surcharge

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionLineSummation

> [!CAUTION]
> Deprecated 1.0.88

#### Summary

_Get detailed information on item totals._

#### Signature

```php
public function getDocumentPositionLineSummation(
  ?float $lineTotalAmount,
  ?float $totalAllowanceChargeAmount,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineTotalAmount | float | :heavy_check_mark: | __BT-131, From BASIC__ The total amount of the invoice item.
| totalAllowanceChargeAmount | float | :heavy_check_mark: |  Total amount of item surcharges and discounts

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionLineSummationSimple

#### Summary

_Get detailed information on item totals._

#### Signature

```php
public function getDocumentPositionLineSummationSimple(?float $lineTotalAmount): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineTotalAmount | float | :heavy_check_mark: | __BT-131, From BASIC__ The total amount of the invoice item.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionLineSummationExt

#### Summary

_Get detailed information on item totals (with support for EXTENDED profile)._

#### Signature

```php
public function getDocumentPositionLineSummationExt(
  ?float $lineTotalAmount,
  ?float $chargeTotalAmount,
  ?float $allowanceTotalAmount,
  ?float $taxTotalAmount,
  ?float $grandTotalAmount,
  ?float $totalAllowanceChargeAmount,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineTotalAmount | float | :heavy_check_mark: | __BT-131, From BASIC__ The total amount of the invoice item
| chargeTotalAmount | float | :heavy_check_mark: | __BT-X-327, From EXTENDED__ Total amount of item surcharges
| allowanceTotalAmount | float | :heavy_check_mark: | __BT-X-328, From EXTENDED__ Total amount of item discounts
| taxTotalAmount | float | :heavy_check_mark: | __BT-X-329, From EXTENDED__ Total amount of item taxes
| grandTotalAmount | float | :heavy_check_mark: | __BT-X-330, From EXTENDED__ Total gross amount of the item
| totalAllowanceChargeAmount | float | :heavy_check_mark: | __BT-X-98, From EXTENDED__ Total amount of item surcharges and discounts

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionInvoiceReferencedDocument

#### Summary

_Get a Reference to the previous invoice (on position level)._

#### Signature

```php
public function getDocumentPositionInvoiceReferencedDocument(
  ?string $issuerAssignedId,
  ?string $lineid,
  ?string $typeCode,
  ?DateTime $issueDate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-X-331, From EXTENDED__ The identification of an invoice previously sent by the seller
| lineid | string | :heavy_check_mark: | __BT-X-540, From EXTENDED__ Identification of the invoice item
| typeCode | string | :heavy_check_mark: | __BT-X-332, From EXTENDED__ Type of previous invoice (code)
| issueDate | DateTime | :heavy_check_mark: | __BT-X-333, From EXTENDED__ Date of the previous invoice

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPositionAdditionalReferencedObjDocument

#### Summary

_Seek to the first documents position additional referenced document (Object detection at the level of the accounting position). Returns true if the first position is available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionAdditionalReferencedObjDocument._

#### Signature

```php
public function firstDocumentPositionAdditionalReferencedObjDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionAdditionalReferencedObjDocument

#### Summary

_Seek to the next documents position additional referenced document (Object detection at the level of the accounting position). Returns true if the first position is available, otherwise false._

_You may use it together with ZugferdDocumentReader::getDocumentPositionAdditionalReferencedObjDocument._

#### Signature

```php
public function nextDocumentPositionAdditionalReferencedObjDocument(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionAdditionalReferencedObjDocument

#### Summary

_Get additional Document reference on a position (Object detection)._

#### Signature

```php
public function getDocumentPositionAdditionalReferencedObjDocument(
  ?string $issuerAssignedId,
  ?string $typeCode,
  ?string $refTypeCode,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedId | string | :heavy_check_mark: | __BT-128, From EN 16931__ The identifier of the tender or lot to which the invoice relates, or an identifier specified by the seller for an object on which the invoice is based, or an identifier of the document on which the invoice is based.
| typeCode | string | :heavy_check_mark: | __BT-128-0, From EN 16931__ Type of referenced document (See codelist UNTDID 1001)
| refTypeCode | string | :heavy_check_mark: | __BT-128-1, From EN 16931__ The identifier for the identification scheme of the identifier of the item invoiced. If it is not clear to the recipient which scheme is used for the identifier, an identifier of the scheme should be used, which must be selected from UNTDID 1153 in accordance with the code list entries.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionReceivableSpecifiedTradeAccountingAccount

#### Summary

_Get information on the booking reference (on position level)._

#### Signature

```php
public function getDocumentPositionReceivableSpecifiedTradeAccountingAccount(
  ?string $id,
  ?string $typeCode,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :heavy_check_mark: | __BT-133, From EN 16931__ Posting reference of the buyer. If required, this reference shall be provided by the Buyer to the Seller prior to the issuing of the Invoice.
| typeCode | string | :heavy_check_mark: | __BT-X-99, From EXTENDED__ Type of the posting reference

#### Returns

Returns a value of type __\ZugferdDocumentReader__
