## Summary

Class representing the document reader for incoming XML-Documents with<br/>XML data in BASIC-, EN16931- and EXTENDED profile

## Methods

### readAndGuessFromFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Guess the profile type of a xml file_

#### Signature

```php
public static function readAndGuessFromFile(string $xmlfilename): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmlfilename | string | :x: |

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### readAndGuessFromContent <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Guess the profile type of the readden xml document_

#### Signature

```php
public static function readAndGuessFromContent(string $xmlcontent): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmlcontent | string | :x: | The XML content as a string to read the invoice data from

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### setBinaryDataDirectory

#### Summary

_Set the directory where the attached binary data from<br/>additional referenced documents are temporary stored_

#### Signature

```php
public function setBinaryDataDirectory(string $binarydatadirectory): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| binarydatadirectory | string | :x: |

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInformation

#### Summary

_Read general information about the document_

#### Signature

```php
public function getDocumentInformation(
  ?string $documentno,
  ?string $documenttypecode,
  ?DateTime $documentdate,
  ?string $invoiceCurrency,
  ?string $taxCurrency,
  ?string $documentname,
  ?string $documentlanguage,
  ?DateTime $effectiveSpecifiedPeriod,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentno | string | :heavy_check_mark: | Returns the document no issued by the seller
| documenttypecode | string | :heavy_check_mark: | Returns the type of the document, See \horstoeko\codelists\ZugferdInvoiceType for details
| documentdate | DateTime | :heavy_check_mark: | Returns the date when the document was issued by the seller
| invoiceCurrency | string | :heavy_check_mark: | Returns the code for the invoice currency
| taxCurrency | string | :heavy_check_mark: | Returns the code for the currency of the VAT posting
| documentname | string | :heavy_check_mark: | Returns the document type (free text)
| documentlanguage | string | :heavy_check_mark: | Returns the language code in which the document was written
| effectiveSpecifiedPeriod | DateTime | :heavy_check_mark: | Returns the contractual due date of the invoice

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentGeneralPaymentInformation

#### Summary

_Read general payment information_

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
| creditorReferenceID | string | :heavy_check_mark: | <br/>Returns the identifier of the creditor (SEPA)
| paymentReference | string | :heavy_check_mark: | <br/>Returns the Usage (SEPA)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getIsDocumentCopy

#### Summary

_Read copy indicator_

#### Signature

```php
public function getIsDocumentCopy(?bool $copyindicator): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| copyindicator | bool | :heavy_check_mark: | <br/>Returns true if this document is a copy from the original document

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getIsTestDocument

#### Summary

_Read a test document indicator_

#### Signature

```php
public function getIsTestDocument(?bool $testdocumentindicator): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| testdocumentindicator | bool | :heavy_check_mark: | <br/>Returns true if this document is only for test purposes

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSummation

#### Summary

_Read Document money summation_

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
| grandTotalAmount | float | :heavy_check_mark: | <br/>Returns the total invoice amount including sales tax
| duePayableAmount | float | :heavy_check_mark: | <br/>Returns the Payment amount due
| lineTotalAmount | float | :heavy_check_mark: | <br/>Returns the sum of the net amounts of all invoice lines
| chargeTotalAmount | float | :heavy_check_mark: | <br/>Returns the sum of the surcharges at document level
| allowanceTotalAmount | float | :heavy_check_mark: | <br/>Returns the sum of the discounts at document level
| taxBasisTotalAmount | float | :heavy_check_mark: | <br/>Returns the total invoice amount excluding sales tax
| taxTotalAmount | float | :heavy_check_mark: | <br/>Returns the total amount of the invoice sales tax, total tax amount in the booking currency
| roundingAmount | float | :heavy_check_mark: | <br/>Returns the rounding amount
| totalPrepaidAmount | float | :heavy_check_mark: | <br/>Returns the alreay payed amout

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentNotes

#### Summary

_Retrieve document notes_

#### Signature

```php
public function getDocumentNotes(?array $notes): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| notes | array | :heavy_check_mark: | Returns an array with all document notes. Each array element<br/>contains an assiociative array containing the following keys: _contentcode_, _subjectcode_ and<br/>_content_

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBuyerReference

#### Summary

_Get the identifier assigned by the buyer and used for internal routing._

___Note__: The reference is specified by the buyer (e.g. contact details, department, office ID, project code),<br/>but stated by the seller on the invoice._

#### Signature

```php
public function getDocumentBuyerReference(?string $buyerreference): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| buyerreference | string | :heavy_check_mark: | <br/>An identifier assigned by the buyer and used for internal routing

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSeller

#### Summary

_Get detailed information about the seller (=service provider)_

#### Signature

```php
public function getDocumentSeller(?string $name, ?array $id, ?string $description): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | <br/>The full formal name under which the seller is registered in the<br/>National Register of Legal Entities, Taxable Person or otherwise acting as person(s)
| id | array | :heavy_check_mark: | <br/>An identifier of the seller. In many systems, seller identification<br/>is key information. Multiple seller IDs can be assigned or specified. They can be differentiated<br/>by using different identification schemes. If no scheme is given, it should be known to the buyer<br/>and seller, e.g. a previously exchanged, buyer-assigned identifier of the seller
| description | string | :heavy_check_mark: | <br/>Further legal information that is relevant for the seller

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerGlobalId

#### Summary

_Get global identifier of the seller._

___Notes__<br/><br/>- The Seller's ID identification scheme is a unique identifier<br/>  assigned to a seller by a global registration organization_

#### Signature

```php
public function getDocumentSellerGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | <br/>Array of the sellers global ids indexed by the identification scheme. The identification scheme results<br/>from the list published by the ISO/IEC 6523 Maintenance Agency. In particular, the following scheme<br/>codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerTaxRegistration

#### Summary

_Get detailed information on the seller's tax information._

___Notes__<br/>- The local identification (defined by the seller's address) of the seller for tax purposes or a reference that<br/>  enables the seller to indicate his reporting status for tax purposes. This information may have an impact on how the buyer<br/>  pays the bill (such as regarding social security contributions). So e.g. in some countries, if the seller is not reported<br/>  for tax, the buyer will withhold the tax amount and pay it on behalf of the seller_

#### Signature

```php
public function getDocumentSellerTaxRegistration(?array $taxreg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxreg | array | :heavy_check_mark: | <br/>Array of tax numbers indexed by __FC__ for _Tax number_ and __VA__ for _Sales tax identification number_

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerAddress

#### Summary

_Get the address of seller trade party_

#### Signature

```php
public function getDocumentSellerAddress(
  ?string $lineone,
  ?string $linetwo,
  ?string $linethree,
  ?string $postcode,
  ?string $city,
  ?string $country,
  ?array $subdivision,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | <br/>The main line in the sellers address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | <br/>Line 2 of the seller's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | <br/>Line 3 of the seller's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | <br/>Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | <br/>Usual name of the city or municipality in which the seller's address is located
| country | string | :heavy_check_mark: | <br/>Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | array | :heavy_check_mark: | <br/>The sellers state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerLegalOrganisation

#### Summary

_Get the legal organisation of seller trade party_

#### Signature

```php
public function getDocumentSellerLegalOrganisation(
  ?string $legalorgid,
  ?string $legalorgtype,
  ?string $legalorgname,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | <br/>An identifier issued by an official registrar that identifies the<br/>seller as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to the buyer and seller
| legalorgtype | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the legal<br/>registration of the seller. If the identification scheme is used, it must be selected from<br/>ISO/IEC 6523 list
| legalorgname | string | :heavy_check_mark: | <br/>A name by which the seller is known, if different from the seller's name<br/>(also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentSellerContact

#### Summary

_Seek to the first seller contact of the document._

_Returns true if a first seller contact is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentSellerContact_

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

_Seek to the next available first seller contact of the document._

_Returns true if another seller contact is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentSellerContact_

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

_Get detailed information on the seller's contact person_

#### Signature

```php
public function getDocumentSellerContact(
  ?string $contactpersonname,
  ?string $contactdepartmentname,
  ?string $contactphoneno,
  ?string $contactfaxno,
  ?string $contactemailadd,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | <br/>Contact point for a legal entity,<br/>such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | <br/>Detailed information on the seller's phone number
| contactfaxno | string | :heavy_check_mark: | <br/>Detailed information on the seller's fax number
| contactemailadd | string | :heavy_check_mark: | <br/>Detailed information on the seller's email address

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerCommunication

#### Summary

_Get detailed information on the seller's electronic communication information_

#### Signature

```php
public function getDocumentSellerCommunication(?string $uriScheme, ?string $uri): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriScheme | string | :heavy_check_mark: | __BT-34-1, From BASIC WL__
| uri | string | :heavy_check_mark: | __BT-34, From BASIC WL__

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBuyer

#### Summary

_Get detailed information about the buyer (service recipient)_

#### Signature

```php
public function getDocumentBuyer(?string $name, ?array $id, ?string $description): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | <br/>The full name of the buyer
| id | array | :heavy_check_mark: | <br/>An identifier of the buyer. In many systems, buyer identification is key information. Multiple buyer IDs can be<br/>assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given,<br/>it should be known to the buyer and buyer, e.g. a previously exchanged, seller-assigned identifier of the buyer
| description | string | :heavy_check_mark: | <br/>Further legal information about the buyer

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBuyerGlobalId

#### Summary

_Get global identifier of the buyer._

___Notes__<br/>- The buyers's ID identification scheme is a unique identifier<br/>  assigned to a buyer by a global registration organization_

#### Signature

```php
public function getDocumentBuyerGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | <br/>Array of the buyers global ids indexed by the identification scheme. The identification scheme results<br/>from the list published by the ISO/IEC 6523 Maintenance Agency. In particular, the following scheme<br/>codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBuyerTaxRegistration

#### Summary

_Get detailed information on the buyer's tax information._

___Notes__<br/>- The local identification (defined by the buyer's address) of the buyer for tax purposes or a reference that<br/>  enables the buyer to indicate his reporting status for tax purposes._

#### Signature

```php
public function getDocumentBuyerTaxRegistration(?array $taxreg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxreg | array | :heavy_check_mark: | <br/>Array of tax numbers indexed by __FC__ for _Tax number_ and __VA__ for _Sales tax identification number_

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBuyerAddress

#### Summary

_Get the address of buyer trade party_

#### Signature

```php
public function getDocumentBuyerAddress(
  ?string $lineone,
  ?string $linetwo,
  ?string $linethree,
  ?string $postcode,
  ?string $city,
  ?string $country,
  ?array $subdivision,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | <br/>The main line in the buyers address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | <br/>Line 2 of the buyers address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | <br/>Line 3 of the buyers address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | <br/>Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | <br/>Usual name of the city or municipality in which the buyers address is located
| country | string | :heavy_check_mark: | <br/>Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | array | :heavy_check_mark: | <br/>The buyers state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBuyerLegalOrganisation

#### Summary

_Get the legal organisation of buyer trade party_

#### Signature

```php
public function getDocumentBuyerLegalOrganisation(
  ?string $legalorgid,
  ?string $legalorgtype,
  ?string $legalorgname,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | <br/>An identifier issued by an official registrar that identifies the<br/>buyer as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to the buyer and buyer
| legalorgtype | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the legal<br/>registration of the buyer. If the identification scheme is used, it must be selected from<br/>ISO/IEC 6523 list
| legalorgname | string | :heavy_check_mark: | <br/>A name by which the buyer is known, if different from the buyers name<br/>(also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentBuyerContact

#### Summary

_Seek to the first buyer contact of the document._

_Returns true if a first buyer contact is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentBuyerContact_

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

_Seek to the next available first Buyer contact of the document._

_Returns true if another Buyer contact is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentBuyerContact_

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

_Get contact information of buyer trade party_

#### Signature

```php
public function getDocumentBuyerContact(
  ?string $contactpersonname,
  ?string $contactdepartmentname,
  ?string $contactphoneno,
  ?string $contactfaxno,
  ?string $contactemailadd,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | <br/>Detailed information on the buyer's phone number
| contactfaxno | string | :heavy_check_mark: | <br/>Detailed information on the buyer's fax number
| contactemailadd | string | :heavy_check_mark: | <br/>Detailed information on the buyer's email address

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBuyerCommunication

#### Summary

_Get detailed information on the seller's electronic communication information_

#### Signature

```php
public function getDocumentBuyerCommunication(?string $uriScheme, ?string $uri): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriScheme | string | :heavy_check_mark: | __BT-49-1, From BASIC WL__
| uri | string | :heavy_check_mark: | __BT-49, From BASIC WL__

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerTaxRepresentative

#### Summary

_Get detailed information about the seller's tax agent_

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
| name | string | :heavy_check_mark: | <br/>The full name of the seller's tax agent
| id | array | :heavy_check_mark: | <br/>An identifier of the sellers tax agent.
| description | string | :heavy_check_mark: | <br/>Further legal information that is relevant for the sellers tax agent

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerTaxRepresentativeGlobalId

#### Summary

_Get document seller tax agent global ids_

#### Signature

```php
public function getDocumentSellerTaxRepresentativeGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | <br/>Returns an array of the seller's tax agent identifier. Identification scheme is an identifier uniquely<br/>assigned to a seller's tax agent by a global registration organization. The array key is the scheme id. The scheme results from the<br/>list published by the ISO/IEC 6523 Maintenance Agency. In particular, the following scheme codes are used:<br/>0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerTaxRepresentativeTaxRegistration

#### Summary

_Get detailed information on the seller's tax agent tax information._

___Notes__<br/>- The local identification (defined by the sellers tax agent address) of the tax agent for tax purposes<br/>  or a reference that enables the sellers tax agent to indicate his reporting status for tax purposes._

#### Signature

```php
public function getDocumentSellerTaxRepresentativeTaxRegistration(?array $taxreg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxreg | array | :heavy_check_mark: | <br/>Array of tax numbers indexed by __FC__ for _Tax number_ and __VA__ for _Sales tax identification number_

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerTaxRepresentativeAddress

#### Summary

_Get the address of sellers tax agent_

#### Signature

```php
public function getDocumentSellerTaxRepresentativeAddress(
  ?string $lineone,
  ?string $linetwo,
  ?string $linethree,
  ?string $postcode,
  ?string $city,
  ?string $country,
  ?array $subdivision,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | <br/>The main line in the sellers tax agent address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | <br/>Line 2 of the sellers tax agent address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | <br/>Line 3 of the sellers tax agent address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | <br/>Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | <br/>Usual name of the city or municipality in which the sellers tax agent address is located
| country | string | :heavy_check_mark: | <br/>Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | array | :heavy_check_mark: | <br/>The sellers tax agent state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerTaxRepresentativeLegalOrganisation

#### Summary

_Get the legal organisation of sellers tax agent_

#### Signature

```php
public function getDocumentSellerTaxRepresentativeLegalOrganisation(
  ?string $legalorgid,
  ?string $legalorgtype,
  ?string $legalorgname,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | <br/>An identifier issued by an official registrar that identifies the seller tax agent as<br/>a legal entity or legal person.
| legalorgtype | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the legal registration of the sellers tax<br/>agent. If the identification scheme is used, it must be selected from  ISO/IEC 6523 list
| legalorgname | string | :heavy_check_mark: | <br/>A name by which the sellers tax agent is known, if different from the  sellers tax agent<br/>name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentSellerTaxRepresentativeContact

#### Summary

_Seek to the first Seller Tax Representative contact of the document._

_Returns true if a first Seller Tax Representative contact is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentSellerTaxRepresentativeContact_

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

_Seek to the next available first seller contact of the document._

_Returns true if another seller contact is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentSellerContact_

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

_Get contact information of sellers tax agent_

#### Signature

```php
public function getDocumentSellerTaxRepresentativeContact(
  ?string $contactpersonname,
  ?string $contactdepartmentname,
  ?string $contactphoneno,
  ?string $contactfaxno,
  ?string $contactemailadd,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | <br/>Detailed information on the seller's phone number
| contactfaxno | string | :heavy_check_mark: | <br/>Detailed information on the seller's fax number
| contactemailadd | string | :heavy_check_mark: | <br/>Detailed information on the seller's email address

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentProductEndUser

#### Summary

_Get detailed information on the product end user (general information)_

#### Signature

```php
public function getDocumentProductEndUser(?string $name, ?array $id, ?string $description): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | <br/>The full formal name under which the product end user is registered in the<br/>National Register of Legal Entities, Taxable Person or otherwise acting as person(s)
| id | array | :heavy_check_mark: | <br/>An identifier of the product end user. In many systems, product end user identification<br/>is key information. Multiple product end user IDs can be assigned or specified. They can be differentiated<br/>by using different identification schemes. If no scheme is given, it should be known to all trade<br/>parties, e.g. a previously exchanged
| description | string | :heavy_check_mark: | <br/>Further legal information that is relevant for the product end user

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentProductEndUserGlobalId

#### Summary

_Get global identifier of the product end user._

___Notes__<br/>- The product end users ID identification scheme is a unique identifier<br/>  assigned to a product end user by a global registration organization_

#### Signature

```php
public function getDocumentProductEndUserGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | <br/>Array of the product end users global ids indexed by the identification scheme. The identification scheme results<br/>from the list published by the ISO/IEC 6523 Maintenance Agency. In particular, the following scheme<br/>codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentProductEndUserTaxRegistration

#### Summary

_Get detailed information on the tax number of the product end user_

#### Signature

```php
public function getDocumentProductEndUserTaxRegistration(?array $taxreg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxreg | array | :heavy_check_mark: | <br/>Array of tax numbers indexed by __FC__ for _Tax number_ and __VA__ for _Sales tax identification number_

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentProductEndUserAddress

#### Summary

_Get the address of product end user_

#### Signature

```php
public function getDocumentProductEndUserAddress(
  ?string $lineone,
  ?string $linetwo,
  ?string $linethree,
  ?string $postcode,
  ?string $city,
  ?string $country,
  ?array $subdivision,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | <br/>The main line in the product end users address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | <br/>Line 2 of the product end users address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | <br/>Line 3 of the product end users address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | <br/>Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | <br/>Usual name of the city or municipality in which the product end users address is located
| country | string | :heavy_check_mark: | <br/>Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | array | :heavy_check_mark: | <br/>The product end users state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentProductEndUserLegalOrganisation

#### Summary

_Get the legal organisation of product end user_

#### Signature

```php
public function getDocumentProductEndUserLegalOrganisation(
  ?string $legalorgid,
  ?string $legalorgtype,
  ?string $legalorgname,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | <br/>An identifier issued by an official registrar that identifies the<br/>product end user as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to all trade parties
| legalorgtype | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the legal<br/>registration of the product end user. If the identification scheme is used, it must be selected from<br/>ISO/IEC 6523 list
| legalorgname | string | :heavy_check_mark: | <br/>A name by which the product end user is known, if different from the product<br/>end users name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentProductEndUserContactContact

#### Summary

_Seek to the first product end-user contact of the document._

_Returns true if a first product end-user contact is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentProductEndUserContact_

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

_Seek to the next available first product end-user contact of the document._

_Returns true if another product end-user contact is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentProductEndUserContact_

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

_Get detailed information on the product end user's contact person_

#### Signature

```php
public function getDocumentProductEndUserContact(
  ?string $contactpersonname,
  ?string $contactdepartmentname,
  ?string $contactphoneno,
  ?string $contactfaxno,
  ?string $contactemailadd,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | <br/>Detailed information on the product end user's phone number
| contactfaxno | string | :heavy_check_mark: | <br/>Detailed information on the product end user's fax number
| contactemailadd | string | :heavy_check_mark: | <br/>Detailed information on the product end user's email address

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentShipTo

#### Summary

_Get detailed information on the different ship-to party_

#### Signature

```php
public function getDocumentShipTo(?string $name, ?array $id, ?string $description): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | <br/>The name of the party to whom the goods are being delivered or for whom the services are being<br/>performed. Must be used if the recipient of the goods or services is not the same as the buyer.
| id | array | :heavy_check_mark: | <br/>An identifier for the place where the goods are delivered or where the services are provided.<br/>Multiple IDs can be assigned or specified. They can be differentiated by using different<br/>identification schemes. If no scheme is given, it should be known to the buyer and seller, e.g.<br/>a previously exchanged identifier assigned by the buyer or seller.
| description | string | :heavy_check_mark: | <br/>Further legal information that is relevant for the party

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentShipToGlobalId

#### Summary

_Get global identifier for the delivery location_

#### Signature

```php
public function getDocumentShipToGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | <br/>Array of the delivery location's global ids indexed by the identification scheme. The identification scheme results<br/>from the list published by the ISO/IEC 6523 Maintenance Agency. In particular, the following scheme<br/>codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentShipToTaxRegistration

#### Summary

_Get detailed information on tax details of the goods recipient_

#### Signature

```php
public function getDocumentShipToTaxRegistration(?array $taxreg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxreg | array | :heavy_check_mark: | <br/>Array of tax numbers indexed by __FC__ for _Tax number_ and __VA__ for _Sales tax identification number_

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentShipToAddress

#### Summary

_Get the address to which the invoiced goods are delivered or to which the invoiced services are provided._

___Notes__<br/>- In the event of a collection, the delivery address corresponds to the collection address. In order<br/>  to meet the legal requirements, a sufficient number of components of the address must be entered._

#### Signature

```php
public function getDocumentShipToAddress(
  ?string $lineone,
  ?string $linetwo,
  ?string $linethree,
  ?string $postcode,
  ?string $city,
  ?string $country,
  ?array $subdivision,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | <br/>The main line in the party's address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | <br/>Line 2 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | <br/>Line 3 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | <br/>Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | <br/>Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | <br/>Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | array | :heavy_check_mark: | <br/>The party's state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentShipToLegalOrganisation

#### Summary

_Legal organisation of Ship-To trade party_

#### Signature

```php
public function getDocumentShipToLegalOrganisation(
  ?string $legalorgid,
  ?string $legalorgtype,
  ?string $legalorgname,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | <br/>An identifier issued by an official registrar that identifies the party as a legal entity or legal<br/>person. If no identification scheme ($legalorgtype) is provided, it should be known to the buyer or<br/>seller party
| legalorgtype | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the legal<br/>registration of the party. In particular, the following scheme codes are used: 0021 : SWIFT, 0088 : EAN,<br/>0060 : DUNS, 0177 : ODETTE
| legalorgname | string | :heavy_check_mark: | <br/>A name by which the party is known, if different from the party's name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentShipToContact

#### Summary

_Seek to the first Ship-To contact of the document._

_Returns true if a first ship-to contact is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentShipToContact_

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

_Seek to the next available first ship-to contact of the document._

_Returns true if another ship-to contact is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentShipToContact_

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

_Get detailed information on the contact person of the goods recipient_

#### Signature

```php
public function getDocumentShipToContact(
  ?string $contactpersonname,
  ?string $contactdepartmentname,
  ?string $contactphoneno,
  ?string $contactfaxno,
  ?string $contactemailadd,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | <br/>Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | <br/>Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | <br/>Detailed information on the party's email address

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentUltimateShipTo

#### Summary

_Get detailed information on the different end recipient party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentUltimateShipTo(?string $name, ?array $id, ?string $description): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | <br/>Name or company name of the different end recipient
| id | array | :heavy_check_mark: | <br/>Identification of the different end recipient. Multiple IDs can be assigned or specified. They can be<br/>differentiated by using different identification schemes.
| description | string | :heavy_check_mark: | <br/>Further legal information that is relevant for the different end recipient

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentUltimateShipToGlobalId

#### Summary

_Get global identifiers of the different end recipient party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentUltimateShipToGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | <br/>Array of the party's global ids indexed by the identification scheme. The identification scheme results<br/>from the list published by the ISO/IEC 6523 Maintenance Agency. In particular, the following scheme<br/>codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentUltimateShipToTaxRegistration

#### Summary

_Get detailed information on tax details of the different end recipient party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentUltimateShipToTaxRegistration(?array $taxreg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxreg | array | :heavy_check_mark: | <br/>Array of tax numbers indexed by __FC__ for _Tax number_ and __VA__ for _Sales tax identification number_

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentUltimateShipToAddress

#### Summary

_Get detailed information on the address of the different end recipient party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentUltimateShipToAddress(
  ?string $lineone,
  ?string $linetwo,
  ?string $linethree,
  ?string $postcode,
  ?string $city,
  ?string $country,
  ?array $subdivision,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | <br/>The main line in the party's address. This is usually the street name and house number or<br/>the post office box. For major customer addresses, this field must be filled with "-".
| linetwo | string | :heavy_check_mark: | <br/>Line 2 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | <br/>Line 3 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | <br/>Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | <br/>Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | <br/>Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | array | :heavy_check_mark: | <br/>The party's state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentUltimateShipToLegalOrganisation

#### Summary

_Get detailed information about the Legal organisation of the different end recipient party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentUltimateShipToLegalOrganisation(
  ?string $legalorgid,
  ?string $legalorgtype,
  ?string $legalorgname,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | <br/>An identifier issued by an official registrar that identifies the<br/>party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to the buyer or seller party
| legalorgtype | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the legal registration of the party. In particular,<br/>the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalorgname | string | :heavy_check_mark: | <br/>A name by which the party is known, if different from the party's name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentUltimateShipToContact

#### Summary

_Seek to the first contact person of the different end recipient party<br/>Returns true if a first contact person of the different end recipient party<br/>is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentUltimateShipToContact_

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

_Seek to the next available contact person of the different end recipient party._

_Returns true if another contact person of the different end recipient party<br/>is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentUltimateShipToContact_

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

_Get detailed information on the contact person of the different end recipient party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentUltimateShipToContact(
  ?string $contactpersonname,
  ?string $contactdepartmentname,
  ?string $contactphoneno,
  ?string $contactfaxno,
  ?string $contactemailadd,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | <br/>Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | <br/>Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | <br/>Detailed information on the party's email address

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentShipFrom

#### Summary

_Get detailed information of the deviating consignor party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentShipFrom(?string $name, ?array $id, ?string $description): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | <br/>The name of the party
| id | array | :heavy_check_mark: | <br/>An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using<br/>different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g.<br/>a previously exchanged identifier assigned by the buyer or seller.
| description | string | :heavy_check_mark: | <br/>Further legal information that is relevant for the party

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentShipFromGlobalId

#### Summary

_Get global identifier of the deviating consignor party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentShipFromGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | <br/>Array of the party's global ids indexed by the identification scheme. The identification scheme results<br/>from the list published by the ISO/IEC 6523 Maintenance Agency. In particular, the following scheme<br/>codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentShipFromTaxRegistration

#### Summary

_Get detailed information on tax details of the deviating consignor party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentShipFromTaxRegistration(?array $taxreg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxreg | array | :heavy_check_mark: | <br/>Array of tax numbers indexed by __FC__ for _Tax number_ and __VA__ for _Sales tax identification number_

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentShipFromAddress

#### Summary

_Get Detailed information on the address of the deviating consignor party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentShipFromAddress(
  ?string $lineone,
  ?string $linetwo,
  ?string $linethree,
  ?string $postcode,
  ?string $city,
  ?string $country,
  ?array $subdivision,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | <br/>The main line in the party's address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | <br/>Line 2 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | <br/>Line 3 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | <br/>Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | <br/>Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | <br/>Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | array | :heavy_check_mark: | <br/>The party's state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentShipFromLegalOrganisation

#### Summary

_Get information about the legal organisation of the deviating consignor party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentShipFromLegalOrganisation(
  ?string $legalorgid,
  ?string $legalorgtype,
  ?string $legalorgname,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | <br/>An identifier issued by an official registrar that identifies the<br/>party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to the buyer or seller party
| legalorgtype | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the legal registration of the party. In particular,<br/>the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalorgname | string | :heavy_check_mark: | <br/>A name by which the party is known, if different from the party's name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentShipFromContact

#### Summary

_Seek to the first contact information of the deviating consignor party of the document._

_Returns true if a first contact information of the deviating consignor party is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentShipFromContact_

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

_Seek to the next available first contact information of the deviating consignor party of the document._

_Returns true if another contact information of the deviating consignor party is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentShipFromContact_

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

_Get contact information of the deviating consignor party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentShipFromContact(
  ?string $contactpersonname,
  ?string $contactdepartmentname,
  ?string $contactphoneno,
  ?string $contactfaxno,
  ?string $contactemailadd,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | <br/>Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | <br/>Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | <br/>Detailed information on the party's email address

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInvoicer

#### Summary

_Get detailed information of the invoicer party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentInvoicer(?string $name, ?array $id, ?string $description): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | <br/>The name of the party
| id | array | :heavy_check_mark: | <br/>An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using<br/>different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g.<br/>a previously exchanged identifier assigned by the buyer or seller.
| description | string | :heavy_check_mark: | <br/>Further legal information that is relevant for the party

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInvoicerGlobalId

#### Summary

_Get global identifier of the invoicer party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentInvoicerGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | <br/>Array of the party's global ids indexed by the identification scheme. The identification scheme results<br/>from the list published by the ISO/IEC 6523 Maintenance Agency. In particular, the following scheme<br/>codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInvoicerTaxRegistration

#### Summary

_Get detailed information on tax details of the invoicer party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentInvoicerTaxRegistration(?array $taxreg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxreg | array | :heavy_check_mark: | <br/>Array of tax numbers indexed by __FC__ for _Tax number_ and __VA__ for _Sales tax identification number_

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInvoicerAddress

#### Summary

_Get Detailed information on the address of the invoicer party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentInvoicerAddress(
  ?string $lineone,
  ?string $linetwo,
  ?string $linethree,
  ?string $postcode,
  ?string $city,
  ?string $country,
  ?array $subdivision,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | <br/>The main line in the party's address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | <br/>Line 2 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | <br/>Line 3 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | <br/>Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | <br/>Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | <br/>Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | array | :heavy_check_mark: | <br/>The party's state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInvoicerLegalOrganisation

#### Summary

_Get information about the legal organisation of the invoicer party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentInvoicerLegalOrganisation(
  ?string $legalorgid,
  ?string $legalorgtype,
  ?string $legalorgname,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | <br/>An identifier issued by an official registrar that identifies the<br/>party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to the buyer or seller party
| legalorgtype | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the legal registration of the party. In particular,<br/>the following scheme codes are used: 0021 : SWIFT, 0088 : EAN,* 0060 : DUNS, 0177 : ODETTE
| legalorgname | string | :heavy_check_mark: | <br/>A name by which the party is known, if different from the party's name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentInvoicerContact

#### Summary

_Seek to the first contact information of the invoicer party of the document._

_Returns true if a first contact information of the invoicer party is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentInvoicerContact_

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

_Seek to the next available contact information of the invoicer party of the document._

_Returns true if another contact information of the invoicer party is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentInvoicerContact_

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

_Get contact information of the invoicer party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentInvoicerContact(
  ?string $contactpersonname,
  ?string $contactdepartmentname,
  ?string $contactphoneno,
  ?string $contactfaxno,
  ?string $contactemailadd,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | <br/>Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | <br/>Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | <br/>Detailed information on the party's email address

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInvoicee

#### Summary

_Get detailed information on the different invoice recipient party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentInvoicee(?string $name, ?array $id, ?string $description): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | <br/>The name of the party
| id | array | :heavy_check_mark: | <br/>An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using<br/>different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g.<br/>a previously exchanged identifier assigned by the buyer or seller.
| description | string | :heavy_check_mark: | <br/>Further legal information that is relevant for the party

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInvoiceeGlobalId

#### Summary

_Get global identifier of the different invoice recipient party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentInvoiceeGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | <br/>Array of the party's global ids indexed by the identification scheme. The identification scheme results<br/>from the list published by the ISO/IEC 6523 Maintenance Agency. In particular, the following scheme<br/>codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInvoiceeTaxRegistration

#### Summary

_Get detailed information on tax details of the different invoice recipient party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentInvoiceeTaxRegistration(?array $taxreg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxreg | array | :heavy_check_mark: | <br/>Array of tax numbers indexed by __FC__ for _Tax number_ and __VA__ for _Sales tax identification number_

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInvoiceeAddress

#### Summary

_Get Detailed information on the address of the different invoice recipient party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentInvoiceeAddress(
  ?string $lineone,
  ?string $linetwo,
  ?string $linethree,
  ?string $postcode,
  ?string $city,
  ?string $country,
  ?array $subdivision,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | <br/>The main line in the party's address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | <br/>Line 2 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | <br/>Line 3 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | <br/>Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | <br/>Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | <br/>Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | array | :heavy_check_mark: | <br/>The party's state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentInvoiceeLegalOrganisation

#### Summary

_Get information about the legal organisation of the different invoice recipient party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentInvoiceeLegalOrganisation(
  ?string $legalorgid,
  ?string $legalorgtype,
  ?string $legalorgname,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | <br/>An identifier issued by an official registrar that identifies the<br/>party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to the buyer or seller party
| legalorgtype | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the legal registration of the party. In particular,<br/>the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalorgname | string | :heavy_check_mark: | <br/>A name by which the party is known, if different from the party's name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentInvoiceeContact

#### Summary

_Seek to the first contact information of the different invoice recipient party of the document._

_Returns true if a first contact information of the different invoice recipient party is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentInvoiceeContact_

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

_Seek to the next available first contact information of the different invoice recipient party of the document._

_Returns true if another contact information of the different invoice recipient party is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentInvoiceeContact_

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

_Get contact information of the different invoice recipient party_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentInvoiceeContact(
  ?string $contactpersonname,
  ?string $contactdepartmentname,
  ?string $contactphoneno,
  ?string $contactfaxno,
  ?string $contactemailadd,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | <br/>Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | <br/>Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | <br/>Detailed information on the party's email address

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
| name | string | :heavy_check_mark: | <br/>The name of the party. Must be used if the payee is not the same as the seller. However, the name of the<br/>payee may match the name of the seller.
| id | array | :heavy_check_mark: | <br/>An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using<br/>different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g.<br/>a previously exchanged identifier assigned by the buyer or seller.
| description | string | :heavy_check_mark: | <br/>Further legal information that is relevant for the party

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPayeeGlobalId

#### Summary

_Get global identifier of the payee party_

#### Signature

```php
public function getDocumentPayeeGlobalId(?array $globalID): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | array | :heavy_check_mark: | <br/>Array of the party's global ids indexed by the identification scheme. The identification scheme results<br/>from the list published by the ISO/IEC 6523 Maintenance Agency. In particular, the following scheme<br/>codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPayeeTaxRegistration

#### Summary

_Get detailed information on tax details of the payee party_

#### Signature

```php
public function getDocumentPayeeTaxRegistration(?array $taxreg): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxreg | array | :heavy_check_mark: | <br/>Array of tax numbers indexed by __FC__ for _Tax number_ and __VA__ for _Sales tax identification number_

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPayeeAddress

#### Summary

_Get Detailed information on the address of the payee party_

#### Signature

```php
public function getDocumentPayeeAddress(
  ?string $lineone,
  ?string $linetwo,
  ?string $linethree,
  ?string $postcode,
  ?string $city,
  ?string $country,
  ?array $subdivision,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | <br/>The main line in the party's address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | <br/>Line 2 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | <br/>Line 3 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | <br/>Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | <br/>Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | <br/>Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | array | :heavy_check_mark: | <br/>The party's state

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPayeeLegalOrganisation

#### Summary

_Get information about the legal organisation of the payee party_

#### Signature

```php
public function getDocumentPayeeLegalOrganisation(
  ?string $legalorgid,
  ?string $legalorgtype,
  ?string $legalorgname,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | <br/>An identifier issued by an official registrar that identifies the<br/>party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to the buyer or seller party
| legalorgtype | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the legal registration of the party. In particular,<br/>the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalorgname | string | :heavy_check_mark: | <br/>A name by which the party is known, if different from the party's name (also known as the company name)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPayeeContact

#### Summary

_Seek to the first contact information of the payee party of the document._

_Returns true if a first contact information of the payee party is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentPayeeContact_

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

_Seek to the next available first contact information of the payee party of the document._

_Returns true if another contact information of the payee party is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentPayeeContact_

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

_Get contact information of the payee party_

#### Signature

```php
public function getDocumentPayeeContact(
  ?string $contactpersonname,
  ?string $contactdepartmentname,
  ?string $contactphoneno,
  ?string $contactfaxno,
  ?string $contactemailadd,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | <br/>Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | <br/>Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | <br/>Detailed information on the party's email address

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentDeliveryTerms

#### Summary

_Get detailed information on the delivery conditions_

___Note__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentDeliveryTerms(?string $code): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| code | string | :heavy_check_mark: | <br/>Delivery condition (code)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSellerOrderReferencedDocument

#### Summary

_Get details of the associated order confirmation_

#### Signature

```php
public function getDocumentSellerOrderReferencedDocument(
  ?string $issuerassignedid,
  ?DateTime $issueddate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: | <br/>An identifier issued by the seller for a referenced sales order (Order confirmation number)
| issueddate | DateTime | :heavy_check_mark: | <br/>Order confirmation date

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBuyerOrderReferencedDocument

#### Summary

_Get details of the related buyer order_

#### Signature

```php
public function getDocumentBuyerOrderReferencedDocument(
  ?string $issuerassignedid,
  ?DateTime $issueddate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: | <br/>An identifier issued by the buyer for a referenced order (order number)
| issueddate | DateTime | :heavy_check_mark: | <br/>Date of order

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentContractReferencedDocument

#### Summary

_Get details of the associated contract_

#### Signature

```php
public function getDocumentContractReferencedDocument(
  ?string $issuerassignedid,
  ?DateTime $issueddate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: | <br/>The contract reference should be assigned once in the context of the specific trade relationship and for a<br/>defined period of time (contract number)
| issueddate | DateTime | :heavy_check_mark: | <br/>Contract date

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentAdditionalReferencedDocument

#### Summary

_Get first additional referenced document for the document<br/>Returns true if an additional referenced document is available, otherwise false_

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

_Get next additional referenced document for the document<br/>Returns true when another additional referenced document is available, otherwise false_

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

_Get information about billing documents that provide evidence of claims made in the bill_

___Notes__<br/>- The documents justifying the invoice can be used to reference a document number, which should be<br/>  known to the recipient, as well as an external document (referenced by a URL) or an embedded document (such<br/>  as a timesheet as a PDF file). The option of linking to an external document is e.g. required when it comes<br/>  to large attachments and / or sensitive information, e.g. for personal services, which must be separated<br/>  from the bill<br/>- Use ZugferdDocumentReader::firstDocumentAdditionalReferencedDocument and<br/>  ZugferdDocumentReader::nextDocumentAdditionalReferencedDocument to seek between multiple additional referenced<br/>  documents_

#### Signature

```php
public function getDocumentAdditionalReferencedDocument(
  ?string $issuerassignedid,
  ?string $typecode,
  ?string $uriid = null,
  ?array $name = null,
  ?string $reftypecode = null,
  ?DateTime $issueddate = null,
  ?string $binarydatafilename = null,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: | <br/>The identifier of the tender or lot to which the invoice relates, or an identifier specified by the seller for<br/>an object on which the invoice is based, or an identifier of the document on which the invoice is based.
| typecode | string | :heavy_check_mark: | <br/>Type of referenced document (See codelist UNTDID 1001)<br/> - Code 916 "reference paper" is used to reference the identification of the document on which the invoice is based<br/> - Code 50 "Price / sales catalog response" is used to reference the tender or the lot<br/> - Code 130 "invoice data sheet" is used to reference an identifier for an object specified by the seller.
| uriid | string | :heavy_check_mark: | <br/>The Uniform Resource Locator (URL) at which the external document is available. A means of finding the resource<br/>including the primary access method intended for it, e.g. http: // or ftp: //. The location of the external document<br/>must be used if the buyer needs additional information to support the amounts billed. External documents are not part<br/>of the invoice. Access to external documents can involve certain risks.
| name | array | :heavy_check_mark: | <br/>A description of the document, e.g. Hourly billing, usage or consumption report, etc.
| reftypecode | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the identifier of the item invoiced. If it is not clear to the<br/>recipient which scheme is used for the identifier, an identifier of the scheme should be used, which must be selected<br/>from UNTDID 1153 in accordance with the code list entries.
| issueddate | DateTime | :heavy_check_mark: | <br/>Document date
| binarydatafilename | string | :heavy_check_mark: | <br/>Contains a file name of an attachment document embedded as a binary object or sent with the invoice. Where the<br/>binary attached file is stored can be controlled by using the methud ZugferdDocumentReader::setBinaryDataDirectory()

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentAdditionalReferencedDocuments

#### Summary

_Get all additional referenced documents_

#### Signature

```php
public function getDocumentAdditionalReferencedDocuments(?array $refdocs): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| refdocs | array | :heavy_check_mark: | <br/>Array contains all additional referenced documents, but without extracting attached binary objects. If you<br/>want to access attached binary objects you have to use ZugferdDocumentReader::getDocumentAdditionalReferencedDocument

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentInvoiceReferencedDocument

#### Summary

_Get first reference to the previous invoice<br/>Returns true if an invoice reference document is available, otherwise false_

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

_Get next reference to the previous invoice<br/>Returns true when another invoice reference document is available, otherwise false_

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

_Get reference to the previous invoice_

#### Signature

```php
public function getDocumentInvoiceReferencedDocument(
  ?string $issuerassignedid,
  ?string $typecode,
  ?DateTime $issueddate = null,
): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: | <br/>__BT-X-331__ Reference to the previous invoice
| typecode | string | :heavy_check_mark: | <br/>__BT-X-332__ Type of previous invoice (code)
| issueddate | DateTime | :heavy_check_mark: | <br/>__BT-X-333-00__ Document date

### getDocumentInvoiceReferencedDocuments

#### Summary

_Get all references to the previous invoice_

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

_Get Details of a project reference_

#### Signature

```php
public function getDocumentProcuringProject(?string $id, ?string $name): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :heavy_check_mark: | <br/>Project Data
| name | string | :heavy_check_mark: | <br/>Project Name

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentUltimateCustomerOrderReferencedDocument

#### Summary

_Get first additional referenced document for the document<br/>Returns true if the first position is available, otherwise false_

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

_Get next additional referenced document for the document<br/>Returns true if the first position is available, otherwise false_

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

_Get details of the ultimate customer order_

#### Signature

```php
public function getDocumentUltimateCustomerOrderReferencedDocument(
  ?string $issuerassignedid,
  ?DateTime $issueddate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: |
| issueddate | DateTime | :heavy_check_mark: |

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentUltimateCustomerOrderReferencedDocuments

#### Summary

_Details of the ultimate customer order_

#### Signature

```php
public function getDocumentUltimateCustomerOrderReferencedDocuments(): \ZugferdDocumentReader
{
}

```

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentSupplyChainEvent

#### Summary

_Get detailed information on the actual delivery_

#### Signature

```php
public function getDocumentSupplyChainEvent(?DateTime $date): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| date | DateTime | :heavy_check_mark: | <br/>Actual delivery time. In Germany, the delivery and service date is a mandatory requirement on invoices.<br/>This can be done here or at item level.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentDespatchAdviceReferencedDocument

#### Summary

_Get detailed information on the associated shipping notification_

#### Signature

```php
public function getDocumentDespatchAdviceReferencedDocument(
  ?string $issuerassignedid,
  ?DateTime $issueddate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: | <br/>Shipping notification reference
| issueddate | DateTime | :heavy_check_mark: | <br/>Shipping notification date

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentReceivingAdviceReferencedDocument

#### Summary

_Get detailed information on the associated goods receipt notification_

#### Signature

```php
public function getDocumentReceivingAdviceReferencedDocument(
  ?string $issuerassignedid,
  ?DateTime $issueddate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: | <br/>An identifier for a referenced goods receipt notification (Goods receipt number)
| issueddate | DateTime | :heavy_check_mark: | <br/>Goods receipt date

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentDeliveryNoteReferencedDocument

#### Summary

_Get detailed information on the associated delivery note_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function getDocumentDeliveryNoteReferencedDocument(
  ?string $issuerassignedid,
  ?DateTime $issueddate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: | <br/>Delivery receipt number
| issueddate | DateTime | :heavy_check_mark: | <br/>Delivery receipt date

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstGetDocumentPaymentMeans

#### Summary

_Seek to the first payment means of the document._

_Returns true if a first payment mean is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentPaymentMeans_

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

_Seek to the next payment means of the document<br/>Returns true if another payment mean is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentPaymentMeans_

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

_Get detailed information on the payment method_

___Notes__<br/>- The SpecifiedTradeSettlementPaymentMeans element can only be repeated for each bank account if<br/>  several bank accounts are to be transferred for transfers. The code for the payment method in the Typecode<br/>  element must therefore not differ in the repetitions. The elements ApplicableTradeSettlementFinancialCard<br/>  and PayerPartyDebtorFinancialAccount must not be specified for bank transfers._

#### Signature

```php
public function getDocumentPaymentMeans(
  ?string $typecode,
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
| typecode | string | :heavy_check_mark: | <br/>The expected or used means of payment, expressed as a code. The entries from the UNTDID 4461 code list<br/>must be used. A distinction should be made between SEPA and non-SEPA payments as well as between credit<br/>payments, direct debits, card payments and other means of payment In particular, the following codes can<br/>be used:<br/> - 10: cash<br/> - 20: check<br/> - 30: transfer<br/> - 42: Payment to bank account<br/> - 48: Card payment<br/> - 49: direct debit<br/> - 57: Standing order<br/> - 58: SEPA Credit Transfer<br/> - 59: SEPA Direct Debit<br/> - 97: Report
| information | string | :heavy_check_mark: | <br/>The expected or used means of payment expressed in text form, e.g. cash, bank transfer, direct debit,<br/>credit card, etc.
| cardType | string | :heavy_check_mark: | <br/>The type of the card
| cardId | string | :heavy_check_mark: | <br/>The primary account number (PAN) to which the card used for payment belongs. In accordance with card<br/>payment security standards, an invoice should never contain a full payment card master account number.<br/>The following specification of the PCI Security Standards Council currently applies: The first 6 and<br/>last 4 digits at most are to be displayed
| cardHolderName | string | :heavy_check_mark: | <br/>Name of the payment card holder
| buyerIban | string | :heavy_check_mark: | <br/>Direct debit: ID of the account to be debited
| payeeIban | string | :heavy_check_mark: | <br/>Transfer: A unique identifier for the financial account held with a payment service provider to which<br/>the payment should be made, e.g. Use an IBAN (in the case of a SEPA payment) for a national ProprietaryID<br/>account number
| payeeAccountName | string | :heavy_check_mark: | <br/>The name of the payment account held with a payment service provider to which the payment should be made.<br/>Information only required if different from the name of the payee / seller
| payeePropId | string | :heavy_check_mark: | <br/>National account number (not for SEPA)
| payeeBic | string | :heavy_check_mark: | <br/>Seller's banking institution, An identifier for the payment service provider with whom the payment account<br/>is managed, such as the BIC or a national bank code, if required. No identification scheme is to be used.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentTax

#### Summary

_Seek to the first document tax<br/>Returns true if a first tax (at document level) is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentTax_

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

_Seek to the next document tax<br/>Returns true if another tax (at document level) is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentTax_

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

_Get current VAT breakdown (at document level)_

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
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | :heavy_check_mark: | <br/>Coded description of a sales tax category<br/><br/>The following entries from UNTDID 5305 are used (details in brackets):<br/> - Standard rate (sales tax is due according to the normal procedure)<br/> - Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/> - Tax exempt (USt./IGIC/IPSI)<br/> - Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/> - VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/> - Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/> - Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/> - Canary Islands general indirect tax (IGIC tax applies)<br/> - IPSI (tax for Ceuta / Melilla) applies.<br/><br/>The codes for the VAT category are as follows:<br/> - S = sales tax is due at the normal rate<br/> - Z = goods to be taxed according to the zero rate<br/> - E = tax exempt<br/> - AE = reversal of tax liability<br/> - K = VAT is not shown for intra-community deliveries<br/> - G = tax not levied due to export outside the EU<br/> - O = Outside the tax scope<br/> - L = IGIC (Canary Islands)<br/> - M = IPSI (Ceuta / Melilla)
| typeCode | string | :heavy_check_mark: | <br/>Coded description of a sales tax category. Note: Fixed value = "VAT"
| basisAmount | float | :heavy_check_mark: | <br/>Tax base amount, Each sales tax breakdown must show a category-specific tax base amount.
| calculatedAmount | float | :heavy_check_mark: | <br/>The total amount to be paid for the relevant VAT category. Note: Calculated by multiplying<br/>the amount to be taxed according to the sales tax category by the sales tax rate applicable<br/>for the sales tax category concerned
| rateApplicablePercent | float | :heavy_check_mark: | <br/>The sales tax rate, expressed as the percentage applicable to the sales tax category in<br/>question. Note: The code of the sales tax category and the category-specific sales tax rate<br/>must correspond to one another. The value to be given is the percentage. For example, the<br/>value 20 is given for 20% (and not 0.2)
| exemptionReason | string | :heavy_check_mark: | <br/>Reason for tax exemption (free text)
| exemptionReasonCode | string | :heavy_check_mark: | <br/>Reason given in code form for the exemption of the amount from VAT. Note: Code list issued<br/>and maintained by the Connecting Europe Facility.
| lineTotalBasisAmount | float | :heavy_check_mark: | <br/>Tax rate goods amount
| allowanceChargeBasisAmount | float | :heavy_check_mark: | <br/>Total amount of surcharges and deductions of the tax rate at document level
| taxPointDate | DateTime | :heavy_check_mark: | <br/>Specification of a date, in accordance with the sales tax guideline, on which the sales tax<br/>for the seller and for the buyer becomes relevant for accounting, insofar as this date can be<br/>determined and differs from the invoice date<br/>Note: The tax collection date for VAT purposes is usually the date the goods were delivered or<br/>the service was completed (the base tax date). There are a few variations. For further information,<br/>please refer to Article 226 (7) of Council Directive 2006/112 / EC. This element is required<br/>if the date set for the sales tax return differs from the invoice date. Both the buyer and the<br/>seller should use the delivery date for VAT returns, if provided by the seller.<br/>This is not used in Germany. Instead, the delivery and service date must be specified.
| dueDateTypeCode | string | :heavy_check_mark: | <br/>The code for the date on which sales tax becomes relevant for the seller and the buyer.<br/>The code must distinguish between the following entries from UNTDID 2005:<br/> - date of issue of the invoice document<br/> - actual delivery date<br/> - Date of payment.<br/><br/>The VAT Collection Date Code is used when the VAT Collection Date is not known for VAT purposes<br/>when the invoice is issued.<br/><br/>The semantic values cited in the standard, which are represented by the values 3, 35, 432 in<br/>UNTDID2005, are mapped to the following values of UNTDID2475, which is the relevant code list<br/>supported by CII 16B:<br/> - 5: date of issue of the invoice<br/> - 29: Delivery date, current status<br/> - 72: Paid to date<br/><br/>In Germany, the date of delivery and service is decisive.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentBillingPeriod

#### Summary

_Get detailed information on the billing period_

#### Signature

```php
public function getDocumentBillingPeriod(?DateTime $startdate, ?DateTime $endDate): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| startdate | DateTime | :heavy_check_mark: | <br/>Start of the billing period
| endDate | DateTime | :heavy_check_mark: | <br/>End of the billing period

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentAllowanceCharges

#### Summary

_Get information about surcharges and charges applicable to the bill as a whole, Deductions, such as for<br/>withheld taxes may also be specified in this group_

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

_Seek to the first documents allowance charge. Returns true if the first position is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentAllowanceCharge_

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

_Seek to the next documents allowance charge. Returns true if a other position is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentAllowanceCharge_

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

_Get information about the currently seeked surcharges and charges applicable to the<br/>bill as a whole, Deductions, such as for withheld taxes may also be specified in this group_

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
| actualAmount | float | :heavy_check_mark: | <br/>Amount of the surcharge or discount at document level
| isCharge | bool | :heavy_check_mark: | <br/>Switch that indicates whether the following data refer to an allowance or a discount, true means that<br/>this an charge
| taxCategoryCode | string | :heavy_check_mark: | <br/>A coded indication of which sales tax category applies to the surcharge or deduction at document level<br/><br/>The following entries from UNTDID 5305 are used (details in brackets):<br/> - Standard rate (sales tax is due according to the normal procedure)<br/> - Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/> - Tax exempt (USt./IGIC/IPSI)<br/> - Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/> - VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/> - Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/> - Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/> - Canary Islands general indirect tax (IGIC tax applies)<br/> - IPSI (tax for Ceuta / Melilla) applies.<br/><br/>The codes for the VAT category are as follows:<br/> - S = sales tax is due at the normal rate<br/> - Z = goods to be taxed according to the zero rate<br/> - E = tax exempt<br/> - AE = reversal of tax liability<br/> - K = VAT is not shown for intra-community deliveries<br/> - G = tax not levied due to export outside the EU<br/> - O = Outside the tax scope<br/> - L = IGIC (Canary Islands)<br/> - M = IPSI (Ceuta/Melilla)
| taxTypeCode | string | :heavy_check_mark: | <br/>Code for the VAT category of the surcharge or charge at document level. Note: Fixed value = "VAT"
| rateApplicablePercent | float | :heavy_check_mark: | <br/>VAT rate for the surcharge or discount on document level. Note: The code of the sales tax category<br/>and the category-specific sales tax rate must correspond to one another. The value to be given is<br/>the percentage. For example, the value 20 is given for 20% (and not 0.2)
| sequence | float | :heavy_check_mark: | <br/>Calculation order
| calculationPercent | float | :heavy_check_mark: | <br/>Percentage surcharge or discount at document level
| basisAmount | float | :heavy_check_mark: | <br/>The base amount that may be used in conjunction with the percentage of the surcharge or discount<br/>at document level to calculate the amount of the discount at document level
| basisQuantity | float | :heavy_check_mark: | <br/>Basismenge des Rabatts
| basisQuantityUnitCode | string | :heavy_check_mark: | <br/>Einheit der Preisbasismenge<br/> - Codeliste: Rec. N°20 Vollständige Liste, In Recommendation N°20 Intro 2.a ist beschrieben, dass<br/>   beide Listen kombiniert anzuwenden sind.<br/> - Codeliste: Rec. N°21 Vollständige Liste, In Recommendation N°20 Intro 2.a ist beschrieben, dass<br/>   beide Listen kombiniert anzuwenden sind.
| reasonCode | string | :heavy_check_mark: | <br/>The reason given as a code for the surcharge or discount at document level. Note: Use entries from<br/>the UNTDID 5189 code list. The code of the reason for the surcharge or discount at document level<br/>and the reason for the surcharge or discount at document level must correspond to each other<br/><br/>Code list: UNTDID 7161 Complete list, code list: UNTDID 5189 Restricted<br/>Include PEPPOL subset:<br/> - 41 - Bonus for works ahead of schedule<br/> - 42 - Other bonus<br/> - 60 - Manufacturer’s consumer discount<br/> - 62 - Due to military status<br/> - 63 - Due to work accident<br/> - 64 - Special agreement<br/> - 65 - Production error discount<br/> - 66 - New outlet discount<br/> - 67 - Sample discount<br/> - 68 - End-of-range discount<br/> - 70 - Incoterm discount<br/> - 71 - Point of sales threshold allowance<br/> - 88 - Material surcharge/deduction<br/> - 95 - Discount<br/> - 100 - Special rebate<br/> - 102 - Fixed long term<br/> - 103 - Temporary<br/> - 104 - Standard<br/> - 105 - Yearly turnover
| reason | string | :heavy_check_mark: | <br/>The reason given in text form for the surcharge or discount at document level

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentLogisticsServiceCharge

#### Summary

_Seek to the first documents service charge position<br/>Returns true if the first position is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentLogisticsServiceCharge_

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

_Seek to the next documents service charge position<br/>Returns true if a other position is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentLogisticsServiceCharge_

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

_Get currently seeked logistical service fees (On document level)_

#### Signature

```php
public function getDocumentLogisticsServiceCharge(
  ?string $description,
  ?float $appliedAmount,
  ?array $taxTypeCodes = null,
  ?array $taxCategoryCodes = null,
  ?array $rateApplicablePercents = null,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | :heavy_check_mark: | <br/>Identification of the service fee
| appliedAmount | float | :heavy_check_mark: | <br/>Amount of the service fee
| taxTypeCodes | array | :heavy_check_mark: | <br/>Coded description of a sales tax category. Note: Fixed value = "VAT"
| taxCategoryCodes | array | :heavy_check_mark: | <br/>Coded description of a sales tax category<br/><br/>The following entries from UNTDID 5305 are used (details in brackets):<br/> - Standard rate (sales tax is due according to the normal procedure)<br/> - Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/> - Tax exempt (USt./IGIC/IPSI)<br/> - Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/> - VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/> - Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/> - Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/> - Canary Islands general indirect tax (IGIC tax applies)<br/> - IPSI (tax for Ceuta / Melilla) applies.<br/><br/>The codes for the VAT category are as follows:<br/> - S = sales tax is due at the normal rate<br/> - Z = goods to be taxed according to the zero rate<br/> - E = tax exempt<br/> - AE = reversal of tax liability<br/> - K = VAT is not shown for intra-community deliveries<br/> - G = tax not levied due to export outside the EU<br/> - O = Outside the tax scope<br/> - L = IGIC (Canary Islands)<br/> - M = IPSI (Ceuta / Melilla)
| rateApplicablePercents | array | :heavy_check_mark: | <br/>The sales tax rate, expressed as the percentage applicable to the sales tax category in<br/>question. Note: The code of the sales tax category and the category-specific sales tax rate<br/>must correspond to one another. The value to be given is the percentage. For example, the<br/>value 20 is given for 20% (and not 0.2)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPaymentTerms

#### Summary

_Get all documents payment terms_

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

_Seek to the first documents payment terms position<br/>Returns true if the first position is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentPaymentTerm_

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

_Seek to the next documents payment terms position<br/>Returns true if a other position is available, otherwise false<br/>You may use this together with ZugferdDocumentReader::getDocumentPaymentTerm_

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

_Get currently seeked payment term<br/>This controlled by firstDocumentPaymentTerms and nextDocumentPaymentTerms methods_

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
| description | string | :heavy_check_mark: | <br/>A text description of the payment terms that apply to the payment amount due (including a<br/>description of possible penalties). Note: This element can contain multiple lines and<br/>multiple conditions.
| dueDate | DateTime | :heavy_check_mark: | <br/>The date by which payment is due Note: The payment due date reflects the net payment due<br/>date. In the case of partial payments, this indicates the first due date of a net payment.<br/>The corresponding description of more complex payment terms can be given in BT-20.
| directDebitMandateID | string | :heavy_check_mark: | <br/>Unique identifier assigned by the payee to reference the direct debit authorization.<br/>__Note:__ Used to inform the buyer in advance about a SEPA direct debit. __Synonym:__ mandate reference for SEPA

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDiscountTermsFromPaymentTerm

#### Summary

_Get detailed information on payment discounts_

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
| calculationPercent | float | :heavy_check_mark: | <br/>Percentage of the down payment
| basisDateTime | DateTime | :heavy_check_mark: | <br/>Due date reference date
| basisPeriodMeasureValue | float | :heavy_check_mark: | <br/>Due period
| basisPeriodMeasureUnitCode | string | :heavy_check_mark: | <br/>Due period, unit
| basisAmount | float | :heavy_check_mark: | <br/>Base amount of the down payment
| actualDiscountAmount | float | :heavy_check_mark: | <br/>Amount of the down payment

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPosition

#### Summary

_Seek to the first document position<br/>Returns true if the first position is available, otherwise false<br/>You may use it together with getDocumentPositionGenerals_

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

_Seek to the next document position<br/>Returns true if another position is available, otherwise false<br/>You may use it together with getDocumentPositionGenerals_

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

_Get general information of the current position_

#### Signature

```php
public function getDocumentPositionGenerals(
  ?string $lineid,
  ?string $lineStatusCode,
  ?string $lineStatusReasonCode,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineid | string | :heavy_check_mark: | <br/>A unique identifier for the relevant item within the invoice (item number)
| lineStatusCode | string | :heavy_check_mark: | <br/>Indicates whether the invoice item contains prices that must be taken into account when<br/>calculating the invoice amount, or whether it only contains information.<br/>The following code should be used: TYPE_LINE
| lineStatusReasonCode | string | :heavy_check_mark: | <br/>Adds the type to specify whether the invoice line is:<br/> - detail (normal position)<br/> - Subtotal<br/> - Information only<br/><br/>If the $lineStatusCode field is used, the LineStatusReasonCode field must use the following codes:<br/> - detail<br/> - grouping<br/> - information

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPositionNote

#### Summary

_Seek to the first document position<br/>Returns true if the first position is available, otherwise false<br/>You may use it together with getDocumentPositionNote_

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

_Seek to the next document position<br/>Returns true if the first position is available, otherwise false<br/>You may use it together with getDocumentPositionNote_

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

_Get detailed information on the free text on the position_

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
| content | string | :heavy_check_mark: | <br/>A free text that contains unstructured information that is relevant to the invoice item
| contentCode | string | :heavy_check_mark: | <br/>Text modules agreed bilaterally, which are transmitted here as code.
| subjectCode | string | :heavy_check_mark: | <br/>Free text for the position (code for the type)<br/>__Codelist:__ UNTDID 4451

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionProductDetails

#### Summary

_Get information about the goods and services billed_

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
| name | string | :heavy_check_mark: | <br/>A name of the item (item name)
| description | string | :heavy_check_mark: | <br/>A description of the item, the item description makes it possible to describe the item and its<br/>properties in more detail than is possible with the item name.
| sellerAssignedID | string | :heavy_check_mark: | <br/>An identifier assigned to the item by the seller
| buyerAssignedID | string | :heavy_check_mark: | <br/>An identifier assigned to the item by the buyer. The article number of the buyer is a clear,<br/>bilaterally agreed identification of the product. It can, for example, be the customer article<br/>number or the article number assigned by the manufacturer.
| globalIDType | string | :heavy_check_mark: | <br/>The scheme for $globalID
| globalID | string | :heavy_check_mark: | <br/>Identification of an article according to the registered scheme (Global identifier of the product,<br/>GTIN, ...)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionProductDetailsExt

#### Summary

_Get information about the goods and services billed (Enhanced, with Model, Brand, etc.)_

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
| name | string | :heavy_check_mark: | <br/>A name of the item (item name)
| description | string | :heavy_check_mark: | <br/>A description of the item, the item description makes it possible to describe the item and its<br/>properties in more detail than is possible with the item name.
| sellerAssignedID | string | :heavy_check_mark: | <br/>An identifier assigned to the item by the seller
| buyerAssignedID | string | :heavy_check_mark: | <br/>An identifier assigned to the item by the buyer. The article number of the buyer is a clear,<br/>bilaterally agreed identification of the product. It can, for example, be the customer article<br/>number or the article number assigned by the manufacturer.
| globalIDType | string | :heavy_check_mark: | <br/>The scheme for $globalID
| globalID | string | :heavy_check_mark: | <br/>Identification of an article according to the registered scheme (Global identifier of the product,<br/>GTIN, ...)
| industryAssignedID | string | :heavy_check_mark: | <br/>D assigned by the industry to the contained referenced product
| modelID | string | :heavy_check_mark: | <br/>A unique model identifier for this product
| batchID | string | :heavy_check_mark: | <br/>Identification of the batch (lot) of the product
| brandName | string | :heavy_check_mark: | <br/>The brand name, expressed as text, for this product
| modelName | string | :heavy_check_mark: | <br/>Model designation of the product

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionBuyerOrderReferencedDocument

#### Summary

_Get details of the related buyer order position_

#### Signature

```php
public function getDocumentPositionBuyerOrderReferencedDocument(
  ?string $issuerassignedid,
  ?string $lineid,
  ?DateTime $issueddate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: | <br/>An identifier issued by the buyer for a referenced order (order number)
| lineid | string | :heavy_check_mark: | <br/>An identifier for a position within an order placed by the buyer. Note: Reference is made to the order<br/>reference at the document level.
| issueddate | DateTime | :heavy_check_mark: | <br/>Date of order

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionContractReferencedDocument

#### Summary

_Get details of the related contract position_

#### Signature

```php
public function getDocumentPositionContractReferencedDocument(
  ?string $issuerassignedid,
  ?string $lineid,
  ?DateTime $issueddate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: | <br/>The contract reference should be assigned once in the context of the specific trade relationship and for a<br/>defined period of time (contract number)
| lineid | string | :heavy_check_mark: | <br/>Identifier of the according contract position
| issueddate | DateTime | :heavy_check_mark: | <br/>Contract date

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPositionAdditionalReferencedDocument

#### Summary

_Seek to the first documents position additional referenced document<br/>Returns true if the first position is available, otherwise false<br/>You may use it together with getDocumentPositionAdditionalReferencedDocument_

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

_Seek to the next documents position additional referenced document<br/>Returns true if the first position is available, otherwise false<br/>You may use it together with getDocumentPositionAdditionalReferencedDocument_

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

_Details of an additional Document reference (on position level)_

___Notes__<br/>- The documents justifying the invoice can be used to reference a document number, which should be<br/>  known to the recipient, as well as an external document (referenced by a URL) or an embedded document (such<br/>  as a timesheet as a PDF file). The option of linking to an external document is e.g. required when it comes<br/>  to large attachments and / or sensitive information, e.g. for personal services, which must be separated<br/>  from the bill<br/>- Use ZugferdDocumentReader::firstDocumentAdditionalReferencedDocument and<br/>  ZugferdDocumentReader::nextDocumentAdditionalReferencedDocument to seek between multiple additional referenced<br/>  documents_

#### Signature

```php
public function getDocumentPositionAdditionalReferencedDocument(
  ?string $issuerassignedid,
  ?string $typecode,
  ?string $uriid,
  ?string $lineid,
  ?string $name,
  ?string $reftypecode,
  ?DateTime $issueddate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: | <br/>The identifier of the tender or lot to which the invoice relates, or an identifier specified by the seller for<br/>an object on which the invoice is based, or an identifier of the document on which the invoice is based.
| typecode | string | :heavy_check_mark: | <br/>Type of referenced document (See codelist UNTDID 1001)<br/> - Code 916 "reference paper" is used to reference the identification of the document on which the invoice is based<br/> - Code 50 "Price / sales catalog response" is used to reference the tender or the lot<br/> - Code 130 "invoice data sheet" is used to reference an identifier for an object specified by the seller.
| uriid | string | :heavy_check_mark: | <br/>The Uniform Resource Locator (URL) at which the external document is available. A means of finding the resource<br/>including the primary access method intended for it, e.g. http: // or ftp: //. The location of the external document<br/>must be used if the buyer needs additional information to support the amounts billed. External documents are not part<br/>of the invoice. Access to external documents can involve certain risks.
| lineid | string | :heavy_check_mark: | <br/>The referenced position identifier in the additional document
| name | string | :heavy_check_mark: | <br/>A description of the document, e.g. Hourly billing, usage or consumption report, etc.
| reftypecode | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the identifier of the item invoiced. If it is not clear to the<br/>recipient which scheme is used for the identifier, an identifier of the scheme should be used, which must be selected<br/>from UNTDID 1153 in accordance with the code list entries.
| issueddate | DateTime | :heavy_check_mark: | <br/>Document date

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
| amount | float | :heavy_check_mark: | <br/>The unit price excluding sales tax before deduction of the discount on the item price.<br/>Note: If the price is shown according to the net calculation, the price must also be shown<br/>according to the gross calculation.
| basisQuantity | float | :heavy_check_mark: | <br/>The number of item units for which the price applies (price base quantity)
| basisQuantityUnitCode | string | :heavy_check_mark: | <br/>The unit code of the number of item units for which the price applies (price base quantity)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPositionGrossPriceAllowanceCharge

#### Summary

_Seek to the first documents position gross price allowance charge position<br/>Returns true if the first position is available, otherwise false<br/>You may use it together with getDocumentPositionGrossPriceAllowanceCharge_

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

_Seek to the next documents position gross price allowance charge position<br/>Returns true if a other position is available, otherwise false<br/>You may use it together with getDocumentPositionGrossPriceAllowanceCharge_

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

_Get detailed information on surcharges and discounts_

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
| actualAmount | float | :heavy_check_mark: | <br/>Discount on the item price. The total discount subtracted from the gross price to calculate the<br/>net price. Note: Only applies if the discount is given per unit and is not included in the gross price.
| isCharge | bool | :heavy_check_mark: | <br/>Switch for surcharge/discount, if true then its an charge
| calculationPercent | float | :heavy_check_mark: | <br/>Discount/surcharge in percent. Up to level EN16931, only the final result of the discount (ActualAmount)<br/>is transferred
| basisAmount | float | :heavy_check_mark: | <br/>Base amount of the discount/surcharge
| reason | string | :heavy_check_mark: | <br/>Reason for surcharge/discount (free text)
| taxTypeCode | string | :heavy_check_mark: |
| taxCategoryCode | string | :heavy_check_mark: |
| rateApplicablePercent | float | :heavy_check_mark: |
| sequence | float | :heavy_check_mark: |
| basisQuantity | float | :heavy_check_mark: |
| basisQuantityUnitCode | string | :heavy_check_mark: |
| reasonCode | string | :heavy_check_mark: |

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionNetPrice

#### Summary

_Get detailed information on the net price of the item_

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
| amount | float | :heavy_check_mark: | <br/>Net price of the item
| basisQuantity | float | :heavy_check_mark: | <br/>Base quantity at the item price
| basisQuantityUnitCode | string | :heavy_check_mark: | <br/>Code of the unit of measurement of the base quantity at the item price

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionNetPriceTax

#### Summary

_Tax included for B2C on position level_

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
| categoryCode | string | :heavy_check_mark: | <br/>Coded description of a sales tax category<br/><br/>The following entries from UNTDID 5305 are used (details in brackets):<br/> - Standard rate (sales tax is due according to the normal procedure)<br/> - Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/> - Tax exempt (USt./IGIC/IPSI)<br/> - Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/> - VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/> - Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/> - Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/> - Canary Islands general indirect tax (IGIC tax applies)<br/> - IPSI (tax for Ceuta / Melilla) applies.<br/><br/>The codes for the VAT category are as follows:<br/> - S = sales tax is due at the normal rate<br/> - Z = goods to be taxed according to the zero rate<br/> - E = tax exempt<br/> - AE = reversal of tax liability<br/> - K = VAT is not shown for intra-community deliveries<br/> - G = tax not levied due to export outside the EU<br/> - O = Outside the tax scope<br/> - L = IGIC (Canary Islands)<br/> - M = IPSI (Ceuta / Melilla)
| typeCode | string | :heavy_check_mark: | <br/>Coded description of a sales tax category. Note: Fixed value = "VAT"
| rateApplicablePercent | float | :heavy_check_mark: | <br/>The sales tax rate, expressed as the percentage applicable to the sales tax category in<br/>question. Note: The code of the sales tax category and the category-specific sales tax rate<br/>must correspond to one another. The value to be given is the percentage. For example, the<br/>value 20 is given for 20% (and not 0.2)
| calculatedAmount | float | :heavy_check_mark: | <br/>The total amount to be paid for the relevant VAT category. Note: Calculated by multiplying<br/>the amount to be taxed according to the sales tax category by the sales tax rate applicable<br/>for the sales tax category concerned
| exemptionReason | string | :heavy_check_mark: | <br/>Reason for tax exemption (free text)
| exemptionReasonCode | string | :heavy_check_mark: | <br/>Reason given in code form for the exemption of the amount from VAT. Note: Code list issued<br/>and maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionQuantity

#### Summary

_Get the position Quantity_

#### Signature

```php
public function getDocumentPositionQuantity(
  ?float $billedQuantity,
  ?string $billedQuantityUnitCode,
  ?float $chargeFreeQuantity,
  ?string $chargeFreeQuantityUnitCpde,
  ?float $packageQuantity,
  ?string $packageQuantityUnitCode,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| billedQuantity | float | :heavy_check_mark: | <br/>The quantity of individual items (goods or services) billed in the relevant line
| billedQuantityUnitCode | string | :heavy_check_mark: | <br/>The unit of measure applicable to the amount billed. Note: The unit of measurement must be taken from the<br/>lists from UN / ECE Recommendation No. 20 "Codes for Units of Measure Used in International Trade" and<br/>UN / ECE Recommendation No. 21 "Codes for Passengers, Types of Cargo, Packages and Packaging Materials<br/>(with Complementary Codes for Package Names)" using the UN / ECE Rec No. 20 Intro 2.a) can be selected.<br/>It should be noted that in most cases it is not necessary for buyers and sellers to fully implement these<br/>lists in their software. Sellers only need to support the entities necessary for their goods and services;<br/>Buyers only need to verify that the units used in the invoice match those in other documents (such as in<br/>Contracts, catalogs, orders and shipping notifications) match the units used.
| chargeFreeQuantity | float | :heavy_check_mark: | <br/>Quantity, free of charge
| chargeFreeQuantityUnitCpde | string | :heavy_check_mark: | <br/>Unit of measure code for the quantity free of charge
| packageQuantity | float | :heavy_check_mark: | <br/>Number of packages
| packageQuantityUnitCode | string | :heavy_check_mark: | <br/>Unit of measure code for number of packages

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionSupplyChainEvent

#### Summary

_Get detailed information on the actual delivery (on position level)_

#### Signature

```php
public function getDocumentPositionSupplyChainEvent(?DateTime $date): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| date | DateTime | :heavy_check_mark: | <br/>Actual delivery time. In Germany, the delivery and service date is a mandatory requirement on invoices.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionDespatchAdviceReferencedDocument

#### Summary

_Get detailed information on the associated shipping notification (on position level)_

#### Signature

```php
public function getDocumentPositionDespatchAdviceReferencedDocument(
  ?string $issuerassignedid,
  ?string $lineid = null,
  ?DateTime $issueddate = null,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: | <br/>Shipping notification reference
| lineid | string | :heavy_check_mark: | <br/>Shipping notification position reference date
| issueddate | DateTime | :heavy_check_mark: | <br/>Shipping notification date

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionReceivingAdviceReferencedDocument

#### Summary

_Detailed information on the associated shipping notification (on position level)_

#### Signature

```php
public function getDocumentPositionReceivingAdviceReferencedDocument(
  ?string $issuerassignedid,
  ?string $lineid,
  ?DateTime $issueddate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: |
| lineid | string | :heavy_check_mark: |
| issueddate | DateTime | :heavy_check_mark: |

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionDeliveryNoteReferencedDocument

#### Summary

_Detailed information on the associated delivery note on position level_

#### Signature

```php
public function getDocumentPositionDeliveryNoteReferencedDocument(
  ?string $issuerassignedid,
  ?string $lineid,
  ?DateTime $issueddate,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: |
| lineid | string | :heavy_check_mark: |
| issueddate | DateTime | :heavy_check_mark: |

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPositionTax

#### Summary

_Seek to the first document position tax<br/>Returns true if the first tax position is available, otherwise false<br/>You may use it together with ZugferdDocumentReader::getDocumentPositionTax_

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

_Seek to the next document position tax<br/>Returns true if another tax position is available, otherwise false<br/>You may use it together with ZugferdDocumentReader::getDocumentPositionTax_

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

_Get information about the sales tax that applies to the goods and services invoiced<br/>in the relevant invoice line_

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
| categoryCode | string | :heavy_check_mark: | <br/>Coded description of a sales tax category<br/><br/>The following entries from UNTDID 5305 are used (details in brackets):<br/> - Standard rate (sales tax is due according to the normal procedure)<br/> - Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/> - Tax exempt (USt./IGIC/IPSI)<br/> - Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/> - VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/> - Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/> - Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/> - Canary Islands general indirect tax (IGIC tax applies)<br/> - IPSI (tax for Ceuta / Melilla) applies.<br/><br/>The codes for the VAT category are as follows:<br/> - S = sales tax is due at the normal rate<br/> - Z = goods to be taxed according to the zero rate<br/> - E = tax exempt<br/> - AE = reversal of tax liability<br/> - K = VAT is not shown for intra-community deliveries<br/> - G = tax not levied due to export outside the EU<br/> - O = Outside the tax scope<br/> - L = IGIC (Canary Islands)<br/> - M = IPSI (Ceuta / Melilla)
| typeCode | string | :heavy_check_mark: | <br/>Coded description of a sales tax category. Note: Fixed value = "VAT"<br/>In EN 16931 only the tax type “sales tax” with the code “VAT” is supported. If other types of tax are<br/>to be specified, such as an insurance tax or a mineral oil tax, the EXTENDED profile must be used. The<br/>code for the tax type must then be taken from the code list UNTDID 5153.
| rateApplicablePercent | float | :heavy_check_mark: | <br/>The VAT rate applicable to the item invoiced and expressed as a percentage. Note: The code of the sales<br/>tax category and the category-specific sales tax rate  must correspond to one another. The value to be<br/>given is the percentage. For example, the value 20 is given for 20% (and not 0.2)
| calculatedAmount | float | :heavy_check_mark: | <br/>Tax amount. Information only for taxes that are not VAT.
| exemptionReason | string | :heavy_check_mark: | <br/>Reason for tax exemption (free text)
| exemptionReasonCode | string | :heavy_check_mark: | <br/>Reason given in code form for the exemption of the amount from VAT. Note: Code list issued<br/>and maintained by the Connecting Europe Facility.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionBillingPeriod

#### Summary

_Get information about the period relevant for the invoice item._

_Note: Also known as the invoice line delivery period._

#### Signature

```php
public function getDocumentPositionBillingPeriod(?DateTime $startDate, ?DateTime $endDate): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| startDate | DateTime | :heavy_check_mark: | <br/>Start of the billing period
| endDate | DateTime | :heavy_check_mark: | <br/>End of the billing period

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPositionAllowanceCharge

#### Summary

_Seek to the first allowance charge (on position level)<br/>Returns true if the first position is available, otherwise false<br/>You may use it together with ZugferdDocumentReader::getDocumentPositionAllowanceCharge_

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

_Seek to the next allowance charge (on position level)<br/>Returns true if another position is available, otherwise false<br/>You may use it together with ZugferdDocumentReader::getDocumentPositionAllowanceCharge_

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

_Detailed information on currentley seeked surcharges and discounts on position level_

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
| actualAmount | float | :heavy_check_mark: | <br/>The surcharge / discount amount excluding sales tax
| isCharge | bool | :heavy_check_mark: | <br/>Switch that indicates whether the following data refer to an allowance or a discount,<br/>true means that
| calculationPercent | float | :heavy_check_mark: | <br/>The percentage that may be used in conjunction with the base invoice line discount<br/>amount to calculate the invoice line discount amount
| basisAmount | float | :heavy_check_mark: | <br/>The base amount that may be used in conjunction with the invoice line discount percentage<br/>to calculate the invoice line discount amount
| reason | string | :heavy_check_mark: | <br/>The reason given in text form for the invoice item discount/surcharge<br/><br/>__Notes__<br/> - The invoice line discount reason code (BT-140) and the invoice line discount reason<br/>   (BT-139) must show the same allowance type.<br/> - Each line item discount (BG-27) must include a corresponding line discount reason<br/>   (BT-139) or an appropriate line discount reason code (BT-140), or both.<br/> - The code for the reason for the charge at the invoice line level (BT-145) and the<br/>   reason for the invoice line discount (BT-144) must show the same discount type
| taxTypeCode | string | :heavy_check_mark: | <br/>Not used, this is only a dummy
| taxCategoryCode | string | :heavy_check_mark: | <br/>Not used, this is only a dummy
| rateApplicablePercent | float | :heavy_check_mark: | <br/>Not used, this is only a dummy
| sequence | float | :heavy_check_mark: | <br/>Not used, this is only a dummy
| basisQuantity | float | :heavy_check_mark: | <br/>Not used, this is only a dummy
| basisQuantityUnitCode | string | :heavy_check_mark: | <br/>Not used, this is only a dummy
| reasonCode | string | :heavy_check_mark: | <br/>The reason given as a code for the invoice line discount<br/><br/>__Notes__<br/> - Use entries from the UNTDID 5189 code list (discounts) or the UNTDID 7161 code list<br/>   (surcharges). The invoice line discount reason code and the invoice line discount reason must<br/>   match.<br/> - In the case of a discount, the code list UNTDID 5189 must be used.<br/> - In the event of a surcharge, the code list UNTDID 7161 must be used.<br/><br/>In particular, the following codes can be used:<br/> - AA = Advertising<br/> - ABL = Additional packaging<br/> - ADR = Other services<br/> - ADT = Pick-up<br/> - FC = Freight service<br/> - FI = Financing<br/> - LA = Labelling<br/><br/>Include PEPPOL subset:<br/> - 41 - Bonus for works ahead of schedule<br/> - 42 - Other bonus<br/> - 60 - Manufacturer’s consumer discount<br/> - 62 - Due to military status<br/> - 63 - Due to work accident<br/> - 64 - Special agreement<br/> - 65 - Production error discount<br/> - 66 - New outlet discount<br/> - 67 - Sample discount<br/> - 68 - End-of-range discount<br/> - 70 - Incoterm discount<br/> - 71 - Point of sales threshold allowance<br/> - 88 - Material surcharge/deduction<br/> - 95 - Discount<br/> - 100 - Special rebate<br/> - 102 - Fixed long term<br/> - 103 - Temporary<br/> - 104 - Standard<br/> - 105 - Yearly turnover<br/><br/>Codelists: UNTDID 7161 (Complete list), UNTDID 5189 (Restricted)

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionAllowanceCharge2

#### Summary

_Detailed information on surcharges and discounts on position level (on a simple way)<br/>This is the simplified version of ZugferdDocumentReader::getDocumentPositionAllowanceCharge_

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
| actualAmount | float | :heavy_check_mark: | <br/>The surcharge / discount amount excluding sales tax
| isCharge | bool | :heavy_check_mark: | <br/>Switch that indicates whether the following data refer to an allowance or a discount,<br/>true means that
| calculationPercent | float | :heavy_check_mark: | <br/>The percentage that may be used in conjunction with the base invoice line discount<br/>amount to calculate the invoice line discount amount
| basisAmount | float | :heavy_check_mark: | <br/>The base amount that may be used in conjunction with the invoice line discount percentage<br/>to calculate the invoice line discount amount
| reasonCode | string | :heavy_check_mark: | <br/>The reason given as a code for the invoice line discount<br/><br/>__Notes__<br/><br/> - Use entries from the UNTDID 5189 code list (discounts) or the UNTDID 7161 code list<br/>   (surcharges). The invoice line discount reason code and the invoice line discount reason must<br/>   match.<br/> - In the case of a discount, the code list UNTDID 5189 must be used.<br/> - In the event of a surcharge, the code list UNTDID 7161 must be used.<br/><br/>In particular, the following codes can be used:<br/> - AA = Advertising<br/> - ABL = Additional packaging<br/> - ADR = Other services<br/> - ADT = Pick-up<br/> - FC = Freight service<br/> - FI = Financing<br/> - LA = Labelling<br/><br/>Include PEPPOL subset:<br/> - 41 - Bonus for works ahead of schedule<br/> - 42 - Other bonus<br/> - 60 - Manufacturer’s consumer discount<br/> - 62 - Due to military status<br/> - 63 - Due to work accident<br/> - 64 - Special agreement<br/> - 65 - Production error discount<br/> - 66 - New outlet discount<br/> - 67 - Sample discount<br/> - 68 - End-of-range discount<br/> - 70 - Incoterm discount<br/> - 71 - Point of sales threshold allowance<br/> - 88 - Material surcharge/deduction<br/> - 95 - Discount<br/> - 100 - Special rebate<br/> - 102 - Fixed long term<br/> - 103 - Temporary<br/> - 104 - Standard<br/> - 105 - Yearly turnover<br/><br/>Codelists: UNTDID 7161 (Complete list), UNTDID 5189 (Restricted)
| reason | string | :heavy_check_mark: | <br/>The reason given in text form for the invoice item discount / surcharge<br/><br/>__Notes__<br/> - The invoice line discount reason code (BT-140) and the invoice line discount reason<br/>   (BT-139) must show the same allowance type.<br/> - Each line item discount (BG-27) must include a corresponding line discount reason<br/>   or an appropriate line discount reason code (BT-140), or both.<br/> - The code for the reason for the charge at the invoice line level (BT-145) and the<br/>   reason for the invoice line discount (BT-144) must show the same discount type

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getDocumentPositionLineSummation

#### Summary

_Get detailed information on item totals_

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
| lineTotalAmount | float | :heavy_check_mark: | <br/>The total amount of the invoice item.<br/>__Note:__ This is the "net" amount, that is, excluding sales tax, but including all surcharges<br/>and discounts applicable to the item level, as well as other taxes.
| totalAllowanceChargeAmount | float | :heavy_check_mark: | <br/>Total amount of item surcharges and discounts

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPositionProductCharacteristic

#### Summary

_Seek to the first document position's product characteristic<br/>Returns true if the first position propduct characteristic is available, otherwise false<br/>You may use it together with getDocumentPositionProductCharacteristic_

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

_Seek to the next document position's product characteristic<br/>Returns true if more position propduct characteristics are available, otherwise false<br/>You may use it together with getDocumentPositionProductCharacteristic_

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

_Get extra characteristics to the formerly added product._

_Contains information about the characteristics of the goods and services invoiced_

#### Signature

```php
public function getDocumentPositionProductCharacteristic(
  ?string $description,
  ?string $value,
  ?string $typecode,
  ?float $valueMeasure,
  ?string $valueMeasureUnitCode,
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | :heavy_check_mark: | <br/>The name of the attribute or property of the product such as "Colour"
| value | string | :heavy_check_mark: | <br/>The value of the attribute or property of the product such as "Red"
| typecode | string | :heavy_check_mark: | <br/>Type of product property (code). The codes must be taken from the<br/>UNTDID 6313 codelist. Available only in the Extended-Profile
| valueMeasure | float | :heavy_check_mark: | <br/>Value of the product property (numerical measurand)
| valueMeasureUnitCode | string | :heavy_check_mark: | <br/>Unit of measurement of the measurand<br/> - Codeliste: Rec. N°20 Vollständige Liste, In Recommendation N°20 Intro 2.a ist beschrieben, dass<br/>   beide Listen kombiniert anzuwenden sind.<br/> - Codeliste: Rec. N°21 Vollständige Liste, In Recommendation N°20 Intro 2.a ist beschrieben, dass<br/>   beide Listen kombiniert anzuwenden sind.

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPositionProductClassification

#### Summary

_Seek to the first document position's product classification<br/>Returns true if the first position propduct classification is available, otherwise false<br/>You may use it together with getDocumentPositionProductClassification_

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

_Seek to the next document position's product classification<br/>Returns true if more position propduct classifications are available, otherwise false<br/>You may use it together with getDocumentPositionProductClassification_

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

_Get detailed information on product classification_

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
| classCode | string | :heavy_check_mark: | <br/>A code for classifying the item by type or nature or essence or condition.<br/>__Note__: Classification codes are used to group similar items for different purposes, such as public<br/>procurement (using the Common Procurement Vocabulary [CPV]), e-commerce (UNSPSC), etc.
| className | string | :heavy_check_mark: | <br/>Classification name
| listID | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the identifier of the article classification<br/>__Note__: The identification scheme must be selected from the entries from UNTDID 7143.
| listVersionID | string | :heavy_check_mark: | <br/>The version of the identification scheme

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### firstDocumentPositionReferencedProduct

#### Summary

_Seek to the first document position's referenced product<br/>Returns true if the first position referenced product is available, otherwise false<br/>You may use it together with getDocumentPositionReferencedProduct_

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

_Seek to the next document position's referenced product<br/>Returns true if more position referenced products are available, otherwise false<br/>You may use it together with getDocumentPositionReferencedProduct_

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

_Get detailed information on included products. This information relates to the<br/>product that has just been added_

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
): \ZugferdDocumentReader
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | <br/>Item name
| description | string | :heavy_check_mark: | <br/>Item description
| sellerAssignedID | string | :heavy_check_mark: | <br/>Item number of the seller
| buyerAssignedID | string | :heavy_check_mark: | <br/>Item number of the buyer<br/>__Note__: The identifier of the product is a unique, bilaterally agreed identification of the<br/>product. It can, for example, be the customer article number or the article number assigned by<br/>the manufacturer.
| globalID | array | :heavy_check_mark: | <br/>Array of the global ids indexed by the identification scheme. The identification scheme results<br/>from the list published by the ISO/IEC 6523 Maintenance Agency. In particular, the following scheme<br/>codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| unitQuantity | float | :heavy_check_mark: | <br/>Included quantity
| unitCode | string | :heavy_check_mark: | <br/>Unit of measurement of the included quantity

#### Returns

Returns a value of type __\ZugferdDocumentReader__

### getProfileId

#### Summary

_Returns the selected profile id_

#### Signature

```php
public function getProfileId(): int
{
}

```

#### Returns

Returns a value of type __int__

### getProfileDefinition

#### Summary

_Returns the profile definition_

#### Signature

```php
public function getProfileDefinition(): array
{
}

```

#### Returns

Returns a value of type __array__

### getProfileDefinitionParameter

#### Summary

_Get a parameter from profile definition_

#### Signature

```php
public function getProfileDefinitionParameter(string $parameterName): mixed
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| parameterName | string | :x: |

#### Returns

Returns a value of type __mixed__

### deserialize

#### Summary

_Deserialize XML content to internal invoice object_

#### Signature

```php
public function deserialize(
  mixed $xmlContent,
): \horstoeko\zugferd\entities\basic\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\basicwl\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\en16931\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\extended\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\minimum\rsm\CrossIndustryInvoice
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmlContent | mixed | :x: |

#### Returns

Returns a value of type __\horstoeko\zugferd\entities\basic\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\basicwl\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\en16931\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\extended\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\minimum\rsm\CrossIndustryInvoice__

### serializeAsXml

#### Summary

_Serialize internal invoice object as XML_

#### Signature

```php
public function serializeAsXml(): string
{
}

```

#### Returns

Returns a value of type __string__

### serializeAsJson

#### Summary

_Serialize internal invoice object as JSON_

#### Signature

```php
public function serializeAsJson(): string
{
}

```

#### Returns

Returns a value of type __string__
