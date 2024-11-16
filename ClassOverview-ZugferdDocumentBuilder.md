# horstoeko\zugferd\ZugferdDocumentBuilder

Class representing the document builder for outgoing documents

## Methods

### __toString

```php
public function __toString(): string
{
}

```
Receive the content as XML string


### createNew <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

```php
public static function createNew(int $profileId): \ZugferdDocumentBuilder
{
}

```
Creates a new ZugferdDocumentBuilder with profile $profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| profileId | int | :x: |

### initNewDocument

```php
public function initNewDocument(): \ZugferdDocumentBuilder
{
}

```
Initialized a new document with profile settings


### getContent

```php
public function getContent(): string
{
}

```
Write the content of a CrossIndustryInvoice object to a string


### getContentAsDomDocument

```php
public function getContentAsDomDocument(): \DOMDocument
{
}

```
Write the content of a invoice object to a DOMDocument instance


### getContentAsDomXPath

```php
public function getContentAsDomXPath(): \DOMXpath
{
}

```
Write the content of a invoice object to a DOMXpath instance


### writeFile

```php
public function writeFile(string $xmlfilename): \ZugferdDocument
{
}

```
Write the content of a CrossIndustryInvoice object to a file

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmlfilename | string | :x: |

### setDocumentInformation

```php
public function setDocumentInformation(
	string $documentno,
	string $documenttypecode,
	DateTime $documentdate,
	string $invoiceCurrency,
	?string $documentname = null,
	?string $documentlanguage = null,
	?DateTime $effectiveSpecifiedPeriod = null
): \ZugferdDocumentBuilder {
}

```
Set main information about this document

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentno | string | :x: | __BT-1, From MINIMUM__ The document no issued by the seller
| documenttypecode | string | :x: | __BT-3, From MINIMUM__ The type of the document, See \horstoeko\codelists\ZugferdInvoiceType for details
| documentdate | DateTime | :x: | __BT-2, From MINIMUM__ Date of invoice. The date when the document was issued by the seller
| invoiceCurrency | string | :x: | __BT-5, From MINIMUM__ Code for the invoice currency. The code for the invoice currency
| documentname | string | :heavy_check_mark: | Document Type. The documenttype (free text)
| documentlanguage | string | :heavy_check_mark: | Language indicator. The language code in which the document was written
| effectiveSpecifiedPeriod | DateTime | :heavy_check_mark: | The contractual due date of the invoice

### setDocumentBusinessProcess

```php
public function setDocumentBusinessProcess(string $id): \ZugferdDocumentBuilder
{
}

```
Set grouping of business process information

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | __BT-23, From MINIMUM__ Identifies the context of a business process where the transaction is taking place, thus allowing the buyer to process the invoice in an appropriate manner.<br/>__Note__: These data make it possible to define the purpose of the settlement (invoice of the authorised person, contractual partner, subcontractor, settlement document for a<br/>building contract etc.).

### setDocumentGeneralPaymentInformation

```php
public function setDocumentGeneralPaymentInformation(
	?string $creditorReferenceID = null,
	?string $paymentReference = null
): \ZugferdDocumentBuilder {
}

```
Set general payment information

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| creditorReferenceID | string | :heavy_check_mark: | __BT-90, From BASIC WL__ Identifier of the creditor
| paymentReference | string | :heavy_check_mark: | __BT-83, From BASIC WL__ Intended use for payment

### setIsDocumentCopy

```php
public function setIsDocumentCopy(): \ZugferdDocumentBuilder
{
}

```
Mark document as a copy from the original one


### setIsTestDocument

```php
public function setIsTestDocument(): \ZugferdDocumentBuilder
{
}

```
Mark document as a test document


### setDocumentSummation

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
	?float $totalPrepaidAmount = null
): \ZugferdDocumentBuilder {
}

```
Document money summation

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| grandTotalAmount | float | :x: | __BT-112, From MINIMUM__ Total invoice amount including sales tax
| duePayableAmount | float | :x: | __BT-115, From MINIMUM__ Payment amount due
| lineTotalAmount | float | :heavy_check_mark: | __BT-106, From BASIC WL__ Sum of the net amounts of all invoice items
| chargeTotalAmount | float | :heavy_check_mark: | __BT-108, From BASIC WL__ Sum of the surcharges at document level
| allowanceTotalAmount | float | :heavy_check_mark: | __BT-107, From BASIC WL__ Sum of the discounts at document level
| taxBasisTotalAmount | float | :heavy_check_mark: | __BT-109, From MINIMUM__ Total invoice amount excluding sales tax
| taxTotalAmount | float | :heavy_check_mark: | __BT-110/111, From MINIMUM/BASIC WL__ if BT--6 is not null $taxTotalAmount = BT--111. Total amount of the invoice sales tax, Total tax amount in the booking currency
| roundingAmount | float | :heavy_check_mark: | __BT-114, From EN 16931__ Rounding amount
| totalPrepaidAmount | float | :heavy_check_mark: | __BT-113, From BASIC WL__ Prepayment amount

### initDocumentSummation

```php
public function initDocumentSummation(): \ZugferdDocumentBuilder
{
}

```
Initilize the main document summation


### setForeignCurrency

```php
public function setForeignCurrency(
	string $foreignCurrencyCode,
	float $foreignTaxAmount,
	?float $exchangeRate = null
): \ZugferdDocumentBuilder {
}

```
Sets a foreign currency (code) with the tax amount. The exchange rate<br/>is calculated by tax amounts

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| foreignCurrencyCode | string | :x: | __BT-6, From BASIC WL__ Foreign currency code
| foreignTaxAmount | float | :x: |  Required from EXTENDED Tax total amount in the foreign currency
| exchangeRate | float | :heavy_check_mark: | __BT-X-260, From EXTENDED __ Exchange Rate

### addDocumentNote

```php
public function addDocumentNote(
	string $content,
	?string $contentCode = null,
	?string $subjectCode = null
): \ZugferdDocumentBuilder {
}

```
Add a note to the docuzment

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| content | string | :x: | __BT-22, From BASIC WL__ Free text on the invoice
| contentCode | string | :heavy_check_mark: |  Free text at document level
| subjectCode | string | :heavy_check_mark: | __BT-21, From BASIC WL__ Code to qualify the free text for the invoice

### setDocumentBuyerReference

```php
public function setDocumentBuyerReference(?string $buyerreference): \ZugferdDocumentBuilder
{
}

```
An identifier assigned by the buyer and used for internal routing.

__Note__: The reference is specified by the buyer (e.g. contact details, department, office ID, project code),<br/>but stated by the seller on the invoice.<br/><br/>__Note__: The route ID must be specified in the Buyer Reference (BT--10) in the XRechnung. According to the XRechnung<br/>standard, two syntaxes are permitted for displaying electronic invoices: Universal Business Language (UBL) and UN/CEFACT<br/>Cross Industry Invoice (CII).

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| buyerreference | string | :heavy_check_mark: | __BT-10, From MINIMUM__ An identifier assigned by the buyer and used for internal routing

### setDocumentRoutingId

```php
public function setDocumentRoutingId(string $routingId): \ZugferdDocumentBuilder
{
}

```
Set the routing-id (needed for German XRechnung)<br/>This is an alias-method for setDocumentBuyerReference

__Note__: The route ID must be specified in the Buyer Reference (BT--10) in the XRechnung. According to the XRechnung<br/>standard, two syntaxes are permitted for displaying electronic invoices: Universal Business Language (UBL) and UN/CEFACT<br/>Cross Industry Invoice (CII).

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| routingId | string | :x: |  The routing ID

### setDocumentSeller

```php
public function setDocumentSeller(
	string $name,
	?string $id = null,
	?string $description = null
): \ZugferdDocumentBuilder {
}

```
Detailed information about the seller (=service provider)

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | __BT-27, From MINIMUM__ The full formal name under which the seller is registered in the National Register of Legal Entities, Taxable Person or otherwise acting as person(s)
| id | string | :heavy_check_mark: | __BT-29, From BASIC WL__ An identifier of the seller. In many systems, seller identification is key information. Multiple seller IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and seller, e.g. a previously exchanged, buyer-assigned identifier of the seller
| description | string | :heavy_check_mark: | __BT-33, From EN 16931__ Further legal information that is relevant for the seller

### addDocumentSellerId

```php
public function addDocumentSellerId(string $id): \ZugferdDocumentBuilder
{
}

```
Add an id to the document seller

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | __BT-29, From BASIC WL__ An identifier of the seller. In many systems, seller identification is key information. Multiple seller IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and seller, e.g. a previously exchanged, buyer-assigned identifier of the seller

### addDocumentSellerGlobalId

```php
public function addDocumentSellerGlobalId(
	?string $globalID = null,
	?string $globalIDType = null
): \ZugferdDocumentBuilder {
}

```
Add a global id for the seller

__Notes__<br/><br/>- The Seller's ID identification scheme is a unique identifier<br/>  assigned to a seller by a global registration organization

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | __BT-29/BT--29-0, From BASIC WL__ The seller's identifier identification scheme is an identifier uniquely assigned to a seller by a global registration organization.
| globalIDType | string | :heavy_check_mark: | __BT-29-1, From BASIC WL__ If the identifier is used for the identification scheme, it must be selected from the entries in the list published by the ISO / IEC 6523 Maintenance Agency.

### addDocumentSellerTaxRegistration

```php
public function addDocumentSellerTaxRegistration(
	?string $taxregtype = null,
	?string $taxregid = null
): \ZugferdDocumentBuilder {
}

```
Add detailed information on the seller's tax information

The local identification (defined by the seller's address) of the seller for tax purposes or a reference that enables the seller<br/>to indicate his reporting status for tax purposes The sales tax identification number of the seller<br/>Note: This information may affect how the buyer the invoice settled (such as in relation to social security contributions). So<br/>e.g. In some countries, if the seller is not reported for tax, the buyer will withhold the tax amount and pay it on behalf of the<br/>seller. Sales tax number with a prefixed country code. A supplier registered as subject to VAT must provide his sales tax<br/>identification number, unless he uses a tax agent.

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :heavy_check_mark: | __BT-31-0/BT-32-0, From __ Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | :heavy_check_mark: | __BT-31/32, From MINIMUM/EN 16931__ Tax number of the seller or sales tax identification number of the seller

### setDocumentSellerAddress

```php
public function setDocumentSellerAddress(
	?string $lineone = null,
	?string $linetwo = null,
	?string $linethree = null,
	?string $postcode = null,
	?string $city = null,
	?string $country = null,
	?string $subdivision = null
): \ZugferdDocumentBuilder {
}

```
Sets detailed information on the business address of the seller

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | __BT-35, From BASIC WL__ The main line in the sellers address. This is usually the street name and house number or the post office box
| linetwo | string | :heavy_check_mark: | __BT-36, From BASIC WL__ Line 2 of the seller's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | __BT-162, From BASIC WL__Line 3 of the seller's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | __BT-38, From BASIC WL__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BT-37, From BASIC WL__ Usual name of the city or municipality in which the seller's address is located
| country | string | :heavy_check_mark: | __BT-40, From MINIMUM__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subdivision | string | :heavy_check_mark: | __BT-39, From BASIC WL__ The sellers state

### setDocumentSellerLegalOrganisation

```php
public function setDocumentSellerLegalOrganisation(
	?string $legalorgid,
	?string $legalorgtype,
	?string $legalorgname
): \ZugferdDocumentBuilder {
}

```
Set Organization details

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | __BT-30, From MINIMUM__ An identifier issued by an official registrar that identifies the seller as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided, it should be known to the buyer and seller
| legalorgtype | string | :heavy_check_mark: | __BT-30-1, From MINIMUM__ The identifier for the identification scheme of the legal registration of the seller. If the identification scheme is used, it must be selected from ISO/IEC 6523 list
| legalorgname | string | :heavy_check_mark: | __BT-28, From BASIC WL__ A name by which the seller is known, if different from the seller's name (also known as the company name). Note: This may be used if different from the seller's name.

### setDocumentSellerContact

```php
public function setDocumentSellerContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Set detailed information on the seller's contact person

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | __BT-41, From EN 16931__ Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: |  Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | __BT-42, From EN 16931__ Detailed information on the seller's phone number
| contactfaxno | string | :heavy_check_mark: |  Detailed information on the seller's fax number
| contactemailadd | string | :heavy_check_mark: | __BT-43, From __ Detailed information on the seller's email address

### addDocumentSellerContact

```php
public function addDocumentSellerContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Add additional detailed information on the seller's contact person. Only supported<br/>in EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: |  Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: |  Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: |  Detailed information on the seller's phone number
| contactfaxno | string | :heavy_check_mark: |  Detailed information on the seller's fax number
| contactemailadd | string | :heavy_check_mark: |  Detailed information on the seller's email address

### setDocumentSellerCommunication

```php
public function setDocumentSellerCommunication(?string $uriScheme, ?string $uri): \ZugferdDocumentBuilder
{
}

```
Set Sellers electronic communication information

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriScheme | string | :heavy_check_mark: | __BT-34-1, From BASIC WL__
| uri | string | :heavy_check_mark: | __BT-34, From BASIC WL__

### setDocumentBuyer

```php
public function setDocumentBuyer(
	string $name,
	?string $id = null,
	?string $description = null
): \ZugferdDocumentBuilder {
}

```
Detailed information about the buyer (service recipient)

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | __BT-44, From MINIMUM__ The full name of the buyer
| id | string | :heavy_check_mark: | __BT-46, From BASIC WL__ An identifier of the buyer. In many systems, buyer identification is key information. Multiple buyer IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and buyer, e.g. a previously exchanged, seller-assigned identifier of the buyer
| description | string | :heavy_check_mark: |   Further legal information about the buyer

### addDocumentBuyerId

```php
public function addDocumentBuyerId(string $id): \ZugferdDocumentBuilder
{
}

```
Add an id to the document buyer

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | __BT-46, From BASIC WL__ An identifier of the buyer. In many systems, buyer identification is key information. Multiple buyer IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and buyer, e.g. a previously exchanged, seller-assigned identifier of the buyer

### addDocumentBuyerGlobalId

```php
public function addDocumentBuyerGlobalId(
	?string $globalID = null,
	?string $globalIDType = null
): \ZugferdDocumentBuilder {
}

```
Add a global id for the buyer

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | __BT-46/BT-46-0, From BASIC WL__ The buyers's identifier identification scheme is an identifier uniquely assigned to a buyer by a global registration organization.
| globalIDType | string | :heavy_check_mark: | __BT-46-1__ If the identifier is used for the identification scheme, it must be selected from the entries in the list published by the ISO / IEC 6523 Maintenance Agency.

### addDocumentBuyerTaxRegistration

```php
public function addDocumentBuyerTaxRegistration(
	?string $taxregtype = null,
	?string $taxregid = null
): \ZugferdDocumentBuilder {
}

```
Add detailed information on the buyers's tax information

The local identification (defined by the buyers's address) of the buyers for tax purposes or a reference that enables the buyers<br/>to indicate his reporting status for tax purposes The sales tax identification number of the buyers<br/>Note: This information may affect how the buyer the invoice settled (such as in relation to social security contributions). So<br/>e.g. In some countries, if the buyers is not reported for tax, the buyer will withhold the tax amount and pay it on behalf of the<br/>buyers. Sales tax number with a prefixed country code. A supplier registered as subject to VAT must provide his sales tax<br/>identification number, unless he uses a tax agent.

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :heavy_check_mark: | __BT-48-0, From BASIC WL__ Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | :heavy_check_mark: | __BT-48, From BASIC WL__ Tax number of the seller or sales tax identification number of the seller. Tax number of the seller or sales tax identification number of the (FC = Tax number, VA = Sales tax number)

### setDocumentBuyerAddress

```php
public function setDocumentBuyerAddress(
	?string $lineone = null,
	?string $linetwo = null,
	?string $linethree = null,
	?string $postcode = null,
	?string $city = null,
	?string $country = null,
	?string $subdivision = null
): \ZugferdDocumentBuilder {
}

```
Sets detailed information on the business address of the buyer

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | __BT-50, From BASIC WL__ The main line in the buyers address. This is usually the street name and house number or the post office box
| linetwo | string | :heavy_check_mark: | __BT-51, From BASIC WL__ Line 2 of the buyers address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | __BT-163, From BASIC WL__ Line 3 of the buyers address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | __BT-53, From BASIC WL__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BT-52, From BASIC WL__ Usual name of the city or municipality in which the buyers address is located
| country | string | :heavy_check_mark: | __BT-55, From BASIC WL__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subdivision | string | :heavy_check_mark: | __BT-54, From BASIC WL__ The buyers state

### setDocumentBuyerLegalOrganisation

```php
public function setDocumentBuyerLegalOrganisation(
	?string $legalorgid,
	?string $legalorgtype,
	?string $legalorgname
): \ZugferdDocumentBuilder {
}

```
Set legal organisation of the buyer party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | __BT-47, From MINIMUM__ An identifier issued by an official registrar that identifies the buyer as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided, it should be known to the buyer and buyer
| legalorgtype | string | :heavy_check_mark: | __BT-47-1, From MINIMUM__ The identifier for the identification scheme of the legal registration of the buyer. If the identification scheme is used, it must be selected from ISO/IEC 6523 list
| legalorgname | string | :heavy_check_mark: | __BT-45, From EN 16931__ A name by which the buyer is known, if different from the buyers name (also known as the company name)

### setDocumentBuyerContact

```php
public function setDocumentBuyerContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Set contact of the buyer party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | __BT-56, From EN 16931__ Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: |  Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | __BT-57, From EN 16931__ Detailed information on the buyer's phone number
| contactfaxno | string | :heavy_check_mark: |  Detailed information on the buyer's fax number
| contactemailadd | string | :heavy_check_mark: | __BT-58, From EN 16931__ Detailed information on the buyer's email address

### addDocumentBuyerContact

```php
public function addDocumentBuyerContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Add additional contact of the buyer party. This only supported in the<br/>EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: |  Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: |  Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: |  Detailed information on the buyer's phone number
| contactfaxno | string | :heavy_check_mark: |  Detailed information on the buyer's fax number
| contactemailadd | string | :heavy_check_mark: |  Detailed information on the buyer's email address

### setDocumentBuyerCommunication

```php
public function setDocumentBuyerCommunication(?string $uriScheme, ?string $uri): \ZugferdDocumentBuilder
{
}

```
Set Buyers electronic communication information

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriScheme | string | :heavy_check_mark: | __BT-49-1, From BASIC WL__
| uri | string | :heavy_check_mark: | __BT-49, From BASIC WL__

### setDocumentSellerTaxRepresentativeTradeParty

```php
public function setDocumentSellerTaxRepresentativeTradeParty(
	string $name,
	?string $id = null,
	?string $description = null
): \ZugferdDocumentBuilder {
}

```
Sets the sellers tax representative trade party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | __BT-62, From BASIC WL__ The full name of the seller's tax agent
| id | string | :heavy_check_mark: |  An identifier of the sellers tax agent.
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the sellers tax agent

### addDocumentSellerTaxRepresentativeGlobalId

```php
public function addDocumentSellerTaxRepresentativeGlobalId(
	?string $globalID = null,
	?string $globalIDType = null
): \ZugferdDocumentBuilder {
}

```
Add a global id for the Tax representative party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | The seller's tax agent identifier identification scheme is an identifier uniquely assigned to a seller by a<br/>global registration organization.
| globalIDType | string | :heavy_check_mark: | If the identifier is used for the identification scheme, it must be selected from the entries in<br/>the list published by the ISO / IEC 6523 Maintenance Agency.

### addDocumentSellerTaxRepresentativeTaxRegistration

```php
public function addDocumentSellerTaxRepresentativeTaxRegistration(
	?string $taxregtype = null,
	?string $taxregid = null
): \ZugferdDocumentBuilder {
}

```
Add Tax registration to tax representative party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :heavy_check_mark: | __BT-63-0, From BASIC WL__ Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | :heavy_check_mark: | __BT-63, From BASIC WL__ Tax number of the seller or sales tax identification number of the seller

### setDocumentSellerTaxRepresentativeAddress

```php
public function setDocumentSellerTaxRepresentativeAddress(
	?string $lineone = null,
	?string $linetwo = null,
	?string $linethree = null,
	?string $postcode = null,
	?string $city = null,
	?string $country = null,
	?string $subdivision = null
): \ZugferdDocumentBuilder {
}

```
Sets the postal address of the tax representative party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | __BT-64, From BASIC WL__ The main line in the sellers tax agent address. This is usually the street name and house number or the post office box
| linetwo | string | :heavy_check_mark: | __BT-65, From BASIC WL__ Line 2 of the sellers tax agent address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | __BT-164, From BASIC WL__ Line 3 of the sellers tax agent address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | __BT-67, From BASIC WL__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BT-66, From BASIC WL__ Usual name of the city or municipality in which the sellers tax agent address is located
| country | string | :heavy_check_mark: | __BT-69, From BASIC WL__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subdivision | string | :heavy_check_mark: | __BT-68, From BASIC WL__ The sellers tax agent state

### setDocumentSellerTaxRepresentativeLegalOrganisation

```php
public function setDocumentSellerTaxRepresentativeLegalOrganisation(
	?string $legalorgid,
	?string $legalorgtype,
	?string $legalorgname
): \ZugferdDocumentBuilder {
}

```
Set legal organisation of the tax representative party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | An identifier issued by an official registrar that identifies the seller tax agent as<br/>a legal entity or legal person.
| legalorgtype | string | :heavy_check_mark: | The identifier for the identification scheme of the legal registration of the sellers tax<br/>agent. If the identification scheme is used, it must be selected from  ISO/IEC 6523 list
| legalorgname | string | :heavy_check_mark: | A name by which the sellers tax agent is known, if different from the  sellers tax agent<br/>name (also known as the company name)

### setDocumentSellerTaxRepresentativeContact

```php
public function setDocumentSellerTaxRepresentativeContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Set contact of the tax representative party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | Detailed information on the seller's phone number
| contactfaxno | string | :heavy_check_mark: | Detailed information on the seller's fax number
| contactemailadd | string | :heavy_check_mark: | Detailed information on the seller's email address

### addDocumentSellerTaxRepresentativeContact

```php
public function addDocumentSellerTaxRepresentativeContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Add an additional contact to the tax representative party. This is only supported in<br/>EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | Detailed information on the seller's phone number
| contactfaxno | string | :heavy_check_mark: | Detailed information on the seller's fax number
| contactemailadd | string | :heavy_check_mark: | Detailed information on the seller's email address

### setDocumentProductEndUser

```php
public function setDocumentProductEndUser(
	string $name,
	?string $id = null,
	?string $description = null
): \ZugferdDocumentBuilder {
}

```
Detailed information on the product end user (general information)

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | The full formal name under which the product end user is registered in the<br/>National Register of Legal Entities, Taxable Person or otherwise acting as person(s)
| id | string | :heavy_check_mark: | An identifier of the product end user. In many systems, product end user identification<br/>is key information. Multiple product end user IDs can be assigned or specified. They can be differentiated<br/>by using different identification schemes. If no scheme is given, it should be known to all trade<br/>parties, e.g. a previously exchanged
| description | string | :heavy_check_mark: | Further legal information that is relevant for the product end user

### addDocumentProductEndUserGlobalId

```php
public function addDocumentProductEndUserGlobalId(
	?string $globalID = null,
	?string $globalIDType = null
): \ZugferdDocumentBuilder {
}

```
Add a global id for the Product Enduser Trade Party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | The identifier is uniquely assigned to a party by a global registration organization.
| globalIDType | string | :heavy_check_mark: | If the identifier is used for the identification scheme, it must be selected from the entries in<br/>the list published by the ISO / IEC 6523 Maintenance Agency.

### addDocumentProductEndUserTaxRegistration

```php
public function addDocumentProductEndUserTaxRegistration(
	?string $taxregtype = null,
	?string $taxregid = null
): \ZugferdDocumentBuilder {
}

```
Add Tax registration to Product Enduser Trade Party

The local identification (defined by the party's address) of the party for tax purposes or a reference that enables the party<br/>to indicate his reporting status for tax purposes The sales tax identification number of the party<br/>Note: This information may affect how the buyer the invoice settled (such as in relation to social security contributions). So<br/>e.g. In some countries, if the party is not reported for tax, the buyer will withhold the tax amount and pay it on behalf of the<br/>party. Sales tax number with a prefixed country code. A supplier registered as subject to VAT must provide his sales tax<br/>identification number, unless he uses a tax agent.

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :heavy_check_mark: | Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | :heavy_check_mark: | Tax number of the seller or sales tax identification number of the seller

### setDocumentProductEndUserAddress

```php
public function setDocumentProductEndUserAddress(
	?string $lineone = null,
	?string $linetwo = null,
	?string $linethree = null,
	?string $postcode = null,
	?string $city = null,
	?string $country = null,
	?string $subdivision = null
): \ZugferdDocumentBuilder {
}

```
Sets the postal address of the Product Enduser party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | The main line in the product end users address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | Line 2 of the product end users address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | Line 3 of the product end users address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | Usual name of the city or municipality in which the product end users address is located
| country | string | :heavy_check_mark: | Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | string | :heavy_check_mark: | The product end users state

### setDocumentProductEndUserLegalOrganisation

```php
public function setDocumentProductEndUserLegalOrganisation(
	?string $legalorgid,
	?string $legalorgtype,
	?string $legalorgname
): \ZugferdDocumentBuilder {
}

```
Set legal organisation of the Product Enduser party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | An identifier issued by an official registrar that identifies the<br/>product end user as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to all trade parties
| legalorgtype | string | :heavy_check_mark: | The identifier for the identification scheme of the legal<br/>registration of the product end user. If the identification scheme is used, it must be selected from<br/>ISO/IEC 6523 list
| legalorgname | string | :heavy_check_mark: | A name by which the product end user is known, if different from the product<br/>end users name (also known as the company name)

### setDocumentProductEndUserContact

```php
public function setDocumentProductEndUserContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Set contact of the Product Enduser party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | Detailed information on the product end user's phone number
| contactfaxno | string | :heavy_check_mark: | Detailed information on the product end user's fax number
| contactemailadd | string | :heavy_check_mark: | Detailed information on the product end user's email address

### addDocumentProductEndUserContact

```php
public function addDocumentProductEndUserContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Add an additional contact to the Product Enduser party. This is only supported in<br/>EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | Detailed information on the product end user's phone number
| contactfaxno | string | :heavy_check_mark: | Detailed information on the product end user's fax number
| contactemailadd | string | :heavy_check_mark: | Detailed information on the product end user's email address

### setDocumentShipTo

```php
public function setDocumentShipTo(
	?string $name,
	?string $id = null,
	?string $description = null
): \ZugferdDocumentBuilder {
}

```
Ship-To

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | __BT-70, From BASIC WL__ The name of the party to whom the goods are being delivered or for whom the services are being performed. Must be used if the recipient of the goods or services is not the same as the buyer.
| id | string | :heavy_check_mark: | __BT-71, From BASIC WL__ An identifier for the place where the goods are delivered or where the services are provided. Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and seller, e.g. a previously exchanged identifier assigned by the buyer or seller.
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the party

### addDocumentShipTolId

```php
public function addDocumentShipTolId(string $id): \ZugferdDocumentBuilder
{
}

```
Add an id to the Ship-to Trade Party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | __BT-71, From BASIC WL__ An identifier for the place where the goods are delivered or where the services are provided. Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and seller, e.g. a previously exchanged identifier assigned by the buyer or seller.

### addDocumentShipToGlobalId

```php
public function addDocumentShipToGlobalId(
	?string $globalID = null,
	?string $globalIDType = null
): \ZugferdDocumentBuilder {
}

```
Add a global id for the Ship-to Trade Party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | __BT-71-0, From __ Global identifier of the goods recipient
| globalIDType | string | :heavy_check_mark: | __BT-71-1, From __ Type of global identification number, must be selected from the entries in the list published by the ISO / IEC 6523 Maintenance Agency.

### addDocumentShipToTaxRegistration

```php
public function addDocumentShipToTaxRegistration(
	?string $taxregtype = null,
	?string $taxregid = null
): \ZugferdDocumentBuilder {
}

```
Add Tax registration to Ship-To Trade party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :heavy_check_mark: |  Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | :heavy_check_mark: |  Tax number of the seller or sales tax identification number of the seller

### setDocumentShipToAddress

```php
public function setDocumentShipToAddress(
	?string $lineone = null,
	?string $linetwo = null,
	?string $linethree = null,
	?string $postcode = null,
	?string $city = null,
	?string $country = null,
	?string $subdivision = null
): \ZugferdDocumentBuilder {
}

```
Sets the postal address of the Ship-To party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | __BT-75, From BASIC WL__ The main line in the party's address. This is usually the street name and house number or the post office box
| linetwo | string | :heavy_check_mark: | __BT-76, From BASIC WL__ Line 2 of the party's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | __BT-165, From BASIC WL__ Line 3 of the party's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | __BT-78, From BASIC WL__ Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | __BT-77, From BASIC WL__ Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | __BT-80, From BASIC WL__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subdivision | string | :heavy_check_mark: | __BT-79, From BASIC WL__ The party's state

### setDocumentShipToLegalOrganisation

```php
public function setDocumentShipToLegalOrganisation(
	?string $legalorgid,
	?string $legalorgtype,
	?string $legalorgname
): \ZugferdDocumentBuilder {
}

```
Set legal organisation of the Ship-To party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | An identifier issued by an official registrar that identifies the<br/>party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to the buyer or seller party
| legalorgtype | string | :heavy_check_mark: | The identifier for the identification scheme of the legal<br/>registration of the party. In particular, the following scheme codes are used: 0021 : SWIFT, 0088 : EAN,<br/>0060 : DUNS, 0177 : ODETTE
| legalorgname | string | :heavy_check_mark: | A name by which the party is known, if different from the party's name<br/>(also known as the company name)

### setDocumentShipToContact

```php
public function setDocumentShipToContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Set contact of the Ship-To party. All formerly assigned contacts will be<br/>overwritten

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | Detailed information on the party's email address

### addDocumentShipToContact

```php
public function addDocumentShipToContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Add a contact to the Ship-To party. This is actually only possible in<br/>the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | Detailed information on the party's email address

### setDocumentUltimateShipTo

```php
public function setDocumentUltimateShipTo(
	string $name,
	?string $id = null,
	?string $description = null
): \ZugferdDocumentBuilder {
}

```
Detailed information on the different end recipient

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | Name or company name of the different end recipient
| id | string | :heavy_check_mark: | Identification of the different end recipient. Multiple IDs can be assigned or specified. They can be<br/>differentiated by using different identification schemes.
| description | string | :heavy_check_mark: | Further legal information that is relevant for the different end recipient

### addDocumentUltimateShipToId

```php
public function addDocumentUltimateShipToId(string $id): \ZugferdDocumentBuilder
{
}

```
Add an id to the different end recipient party

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | Identification of the different end recipient. Multiple IDs can be assigned or specified. They can be<br/>differentiated by using different identification schemes.

### addDocumentUltimateShipToGlobalId

```php
public function addDocumentUltimateShipToGlobalId(
	?string $globalID = null,
	?string $globalIDType = null
): \ZugferdDocumentBuilder {
}

```
Add a global id for the different end recipient party

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | Global identifier of the goods recipient
| globalIDType | string | :heavy_check_mark: | Type of global identification number, must be selected from the entries in<br/>the list published by the ISO / IEC 6523 Maintenance Agency.

### addDocumentUltimateShipToTaxRegistration

```php
public function addDocumentUltimateShipToTaxRegistration(
	?string $taxregtype = null,
	?string $taxregid = null
): \ZugferdDocumentBuilder {
}

```
Add Tax registration to the different end recipient party

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :heavy_check_mark: | Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | :heavy_check_mark: | Tax number of the seller or sales tax identification number of the seller

### setDocumentUltimateShipToAddress

```php
public function setDocumentUltimateShipToAddress(
	?string $lineone = null,
	?string $linetwo = null,
	?string $linethree = null,
	?string $postcode = null,
	?string $city = null,
	?string $country = null,
	?string $subdivision = null
): \ZugferdDocumentBuilder {
}

```
Sets the postal address of the different end recipient

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | The main line in the party's address. This is usually the street name and house number or<br/>the post office box. For major customer addresses, this field must be filled with "-".
| linetwo | string | :heavy_check_mark: | Line 2 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | Line 3 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | string | :heavy_check_mark: | The party's state

### setDocumentUltimateShipToLegalOrganisation

```php
public function setDocumentUltimateShipToLegalOrganisation(
	?string $legalorgid,
	?string $legalorgtype,
	?string $legalorgname
): \ZugferdDocumentBuilder {
}

```
Set legal organisation of the different end recipient

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | An identifier issued by an official registrar that identifies the<br/>party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to the buyer or seller party
| legalorgtype | string | :heavy_check_mark: | The identifier for the identification scheme of the legal registration of the party. In particular,<br/>the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalorgname | string | :heavy_check_mark: | A name by which the party is known, if different from the party's name (also known as the company name)

### setDocumentUltimateShipToContact

```php
public function setDocumentUltimateShipToContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Set contact of the different end recipient

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | Detailed information on the party's email address

### addDocumentUltimateShipToContact

```php
public function addDocumentUltimateShipToContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Add an additional contact to the different end recipient. This is only supported in the<br/>EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | Detailed information on the party's email address

### setDocumentShipFrom

```php
public function setDocumentShipFrom(
	string $name,
	?string $id = null,
	?string $description = null
): \ZugferdDocumentBuilder {
}

```
Set detailed information of the deviating consignor party

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | The name of the party
| id | string | :heavy_check_mark: | An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using<br/>different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g.<br/>a previously exchanged identifier assigned by the buyer or seller.
| description | string | :heavy_check_mark: | Further legal information that is relevant for the party

### addDocumentShipFromId

```php
public function addDocumentShipFromId(string $id): \ZugferdDocumentBuilder
{
}

```
Add an id to the deviating consignor party

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using<br/>different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g.<br/>a previously exchanged identifier assigned by the buyer or seller.

### addDocumentShipFromGlobalId

```php
public function addDocumentShipFromGlobalId(
	?string $globalID = null,
	?string $globalIDType = null
): \ZugferdDocumentBuilder {
}

```
Add a global id for the deviating consignor party

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | Global identifier of the goods recipient
| globalIDType | string | :heavy_check_mark: | Type of global identification number, must be selected from the entries in<br/>the list published by the ISO / IEC 6523 Maintenance Agency.

### addDocumentShipFromTaxRegistration

```php
public function addDocumentShipFromTaxRegistration(
	?string $taxregtype = null,
	?string $taxregid = null
): \ZugferdDocumentBuilder {
}

```
Add Tax registration to the deviating consignor party

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :heavy_check_mark: | Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | :heavy_check_mark: | Tax number of the seller or sales tax identification number of the seller

### setDocumentShipFromAddress

```php
public function setDocumentShipFromAddress(
	?string $lineone = null,
	?string $linetwo = null,
	?string $linethree = null,
	?string $postcode = null,
	?string $city = null,
	?string $country = null,
	?string $subdivision = null
): \ZugferdDocumentBuilder {
}

```
Sets the postal address of the deviating consignor party

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | The main line in the party's address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | Line 2 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | Line 3 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | string | :heavy_check_mark: | The party's state

### setDocumentShipFromLegalOrganisation

```php
public function setDocumentShipFromLegalOrganisation(
	?string $legalorgid,
	?string $legalorgtype,
	?string $legalorgname
): \ZugferdDocumentBuilder {
}

```
Set legal organisation of the deviating consignor party

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | An identifier issued by an official registrar that identifies the<br/>party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to the buyer or seller party
| legalorgtype | string | :heavy_check_mark: | The identifier for the identification scheme of the legal registration of the party. In particular,<br/>the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalorgname | string | :heavy_check_mark: | A name by which the party is known, if different from the party's name (also known as the company name)

### setDocumentShipFromContact

```php
public function setDocumentShipFromContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Set contact of the deviating consignor party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | Detailed information on the party's email address

### addDocumentShipFromContact

```php
public function addDocumentShipFromContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Add an additional contact to the deviating consignor party. This is only supported in the<br/>EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | Detailed information on the party's email address

### setDocumentInvoicer

```php
public function setDocumentInvoicer(
	string $name,
	?string $id = null,
	?string $description = null
): \ZugferdDocumentBuilder {
}

```
Invoicer (Rechnungssteller)

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | The name of the party
| id | string | :heavy_check_mark: | An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using<br/>different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g.<br/>a previously exchanged identifier assigned by the buyer or seller.
| description | string | :heavy_check_mark: | Further legal information that is relevant for the party

### addDocumentInvoicerId

```php
public function addDocumentInvoicerId(string $id): \ZugferdDocumentBuilder
{
}

```
Add an id to the Invoicer Trade Party

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using<br/>different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g.<br/>a previously exchanged identifier assigned by the buyer or seller.

### addDocumentInvoicerGlobalId

```php
public function addDocumentInvoicerGlobalId(
	?string $globalID = null,
	?string $globalIDType = null
): \ZugferdDocumentBuilder {
}

```
Add a global id for the Invoicer Trade Party

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | Global identifier of the goods recipient
| globalIDType | string | :heavy_check_mark: | Type of global identification number, must be selected from the entries in<br/>the list published by the ISO / IEC 6523 Maintenance Agency.

### addDocumentInvoicerTaxRegistration

```php
public function addDocumentInvoicerTaxRegistration(
	?string $taxregtype = null,
	?string $taxregid = null
): \ZugferdDocumentBuilder {
}

```
Add Tax registration to Invoicer Trade Party

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :heavy_check_mark: | Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | :heavy_check_mark: | Tax number of the seller or sales tax identification number of the seller

### setDocumentInvoicerAddress

```php
public function setDocumentInvoicerAddress(
	?string $lineone = null,
	?string $linetwo = null,
	?string $linethree = null,
	?string $postcode = null,
	?string $city = null,
	?string $country = null,
	?string $subdivision = null
): \ZugferdDocumentBuilder {
}

```
Sets the postal address of the ultimate Ship-from party

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | The main line in the party's address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | Line 2 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | Line 3 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | string | :heavy_check_mark: | The party's state

### setDocumentInvoicerLegalOrganisation

```php
public function setDocumentInvoicerLegalOrganisation(
	?string $legalorgid,
	?string $legalorgtype,
	?string $legalorgname
): \ZugferdDocumentBuilder {
}

```
Set legal organisation of the ultimate Ship-from party

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | An identifier issued by an official registrar that identifies the<br/>party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to the buyer or seller party
| legalorgtype | string | :heavy_check_mark: | The identifier for the identification scheme of the legal registration of the party. In particular,<br/>the following scheme codes are used: 0021 : SWIFT, 0088 : EAN,* 0060 : DUNS, 0177 : ODETTE
| legalorgname | string | :heavy_check_mark: | A name by which the party is known, if different from the party's name (also known as the company name)

### setDocumentInvoicerContact

```php
public function setDocumentInvoicerContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Set contact of the ultimate Ship-from party

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | Detailed information on the party's email address

### addDocumentInvoicerContact

```php
public function addDocumentInvoicerContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Add an additional contact to the ultimate Ship-from party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | Detailed information on the party's email address

### setDocumentInvoicee

```php
public function setDocumentInvoicee(
	string $name,
	?string $id = null,
	?string $description = null
): \ZugferdDocumentBuilder {
}

```
Set detailed information on the different invoice recipient,

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | The name of the party
| id | string | :heavy_check_mark: | An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using<br/>different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g.<br/>a previously exchanged identifier assigned by the buyer or seller.
| description | string | :heavy_check_mark: | Further legal information that is relevant for the party

### addDocumentInvoiceeId

```php
public function addDocumentInvoiceeId(string $id): \ZugferdDocumentBuilder
{
}

```
Add an id to the Invoicee Trade Party

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using<br/>different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g.<br/>a previously exchanged identifier assigned by the buyer or seller.

### addDocumentInvoiceeGlobalId

```php
public function addDocumentInvoiceeGlobalId(
	?string $globalID = null,
	?string $globalIDType = null
): \ZugferdDocumentBuilder {
}

```
Add a global id for the Invoicee Trade Party

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | Global identification number
| globalIDType | string | :heavy_check_mark: | Type of global identification number, must be selected from the entries in<br/>the list published by the ISO / IEC 6523 Maintenance Agency.

### addDocumentInvoiceeTaxRegistration

```php
public function addDocumentInvoiceeTaxRegistration(
	?string $taxregtype = null,
	?string $taxregid = null
): \ZugferdDocumentBuilder {
}

```
Add Tax registration to Invoicer Trade Party

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :heavy_check_mark: | Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | :heavy_check_mark: | Tax number of the seller or sales tax identification number of the seller

### setDocumentInvoiceeAddress

```php
public function setDocumentInvoiceeAddress(
	?string $lineone = null,
	?string $linetwo = null,
	?string $linethree = null,
	?string $postcode = null,
	?string $city = null,
	?string $country = null,
	?string $subdivision = null
): \ZugferdDocumentBuilder {
}

```
Sets the postal address of the ultimate Ship-from party

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | The main line in the party's address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | Line 2 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | Line 3 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | string | :heavy_check_mark: | The party's state

### setDocumentInvoiceeLegalOrganisation

```php
public function setDocumentInvoiceeLegalOrganisation(
	?string $legalorgid,
	?string $legalorgtype,
	?string $legalorgname
): \ZugferdDocumentBuilder {
}

```
Set legal organisation of the ultimate Ship-from party

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | An identifier issued by an official registrar that identifies the<br/>party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to the buyer or seller party
| legalorgtype | string | :heavy_check_mark: | The identifier for the identification scheme of the legal registration of the party. In particular,<br/>the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalorgname | string | :heavy_check_mark: | A name by which the party is known, if different from the party's name (also known as the company name)

### setDocumentInvoiceeContact

```php
public function setDocumentInvoiceeContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Set contact of the ultimate Ship-from party

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | Detailed information on the party's email address

### addDocumentInvoiceeContact

```php
public function addDocumentInvoiceeContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Add an additional contact to the ultimate Ship-from party. This is only supported in the<br/>EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | Detailed information on the party's email address

### setDocumentPayee

```php
public function setDocumentPayee(
	string $name,
	?string $id = null,
	?string $description = null
): \ZugferdDocumentBuilder {
}

```
Set detailed information about the payee, i.e. about the place that receives the payment.

The role of the payee may also be performed by a party other than the seller, e.g. by a factoring service.

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | __BT-59, From BASIC WL__ The name of the party. Must be used if the payee is not the same as the seller. However, the name of the payee may match the name of the seller.
| id | string | :heavy_check_mark: | __BT-60, From BASIC WL__ An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g. a previously exchanged identifier assigned by the buyer or seller.
| description | string | :heavy_check_mark: |  Further legal information that is relevant for the party

### addDocumentPayeeId

```php
public function addDocumentPayeeId(string $id): \ZugferdDocumentBuilder
{
}

```
Add an id to the payee trade party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | __BT-60, From BASIC WL__ An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g. a previously exchanged identifier assigned by the buyer or seller.

### addDocumentPayeeGlobalId

```php
public function addDocumentPayeeGlobalId(
	?string $globalID = null,
	?string $globalIDType = null
): \ZugferdDocumentBuilder {
}

```
Add a global id for the payee trade party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | Global identification number
| globalIDType | string | :heavy_check_mark: | Type of global identification number, must be selected from the entries in<br/>the list published by the ISO / IEC 6523 Maintenance Agency.

### addDocumentPayeeTaxRegistration

```php
public function addDocumentPayeeTaxRegistration(
	?string $taxregtype = null,
	?string $taxregid = null
): \ZugferdDocumentBuilder {
}

```
Add Tax registration to payee trade party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :heavy_check_mark: | __BT-??, From BASIC WL__ Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | :heavy_check_mark: | __BT-60, From BASIC WL__ Tax number of the seller or sales tax identification number of the seller

### setDocumentPayeeAddress

```php
public function setDocumentPayeeAddress(
	?string $lineone = null,
	?string $linetwo = null,
	?string $linethree = null,
	?string $postcode = null,
	?string $city = null,
	?string $country = null,
	?string $subdivision = null
): \ZugferdDocumentBuilder {
}

```
Sets the postal address of the payee trade party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | The main line in the party's address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | Line 2 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | Line 3 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | string | :heavy_check_mark: | The party's state

### setDocumentPayeeLegalOrganisation

```php
public function setDocumentPayeeLegalOrganisation(
	?string $legalorgid,
	?string $legalorgtype,
	?string $legalorgname
): \ZugferdDocumentBuilder {
}

```
Set legal organisation of the payee trade party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | __BT-61, From BASIC WL__ An identifier issued by an official registrar that identifies the party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided, it should be known to the buyer or seller party
| legalorgtype | string | :heavy_check_mark: |  The identifier for the identification scheme of the legal registration of the party. In particular, the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalorgname | string | :heavy_check_mark: |  A name by which the party is known, if different from the party's name (also known as the company name)

### setDocumentPayeeContact

```php
public function setDocumentPayeeContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Set contact of the payee trade party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | Detailed information on the party's email address

### addDocumentPayeeContact

```php
public function addDocumentPayeeContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Add an additional contact to the payee trade party. Note this is only supported in the<br/>EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | Detailed information on the party's email address

### setDocumentDeliveryTerms

```php
public function setDocumentDeliveryTerms(?string $code): \ZugferdDocumentBuilder
{
}

```
Set information on the delivery conditions

__Note__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| code | string | :heavy_check_mark: |

### setDocumentSellerOrderReferencedDocument

```php
public function setDocumentSellerOrderReferencedDocument(
	string $issuerassignedid,
	?DateTime $issueddate = null
): \ZugferdDocumentBuilder {
}

```
Set details of the associated order confirmation

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :x: | __BT-14, From EN 16931__ An identifier issued by the seller for a referenced sales order (Order confirmation number)
| issueddate | DateTime | :heavy_check_mark: |  Order confirmation date

### setDocumentBuyerOrderReferencedDocument

```php
public function setDocumentBuyerOrderReferencedDocument(
	?string $issuerassignedid,
	?DateTime $issueddate = null
): \ZugferdDocumentBuilder {
}

```
Set details of the related buyer order

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: | __BT-13, From MINIMUM__ An identifier issued by the buyer for a referenced order (order number)
| issueddate | DateTime | :heavy_check_mark: |  Date of order

### setDocumentContractReferencedDocument

```php
public function setDocumentContractReferencedDocument(
	?string $issuerassignedid,
	?DateTime $issueddate = null
): \ZugferdDocumentBuilder {
}

```
Set details of the associated contract

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: | __BT-12, From BASIC WL__ The contract reference should be assigned once in the context of the specific trade relationship and for a defined period of time (contract number)
| issueddate | DateTime | :heavy_check_mark: |  Contract date

### addDocumentAdditionalReferencedDocument

```php
public function addDocumentAdditionalReferencedDocument(
	string $issuerassignedid,
	string $typecode,
	?string $uriid = null,
	mixed $name = null,
	?string $reftypecode = null,
	?DateTime $issueddate = null,
	?string $binarydatafilename = null
): \ZugferdDocumentBuilder {
}

```
Set information about billing documents that provide evidence of claims made in the bill

__Notes__<br/>- The documents justifying the invoice can be used to reference a document number, which should be<br/>  known to the recipient, as well as an external document (referenced by a URL) or an embedded document (such<br/>  as a timesheet as a PDF file). The option of linking to an external document is e.g. required when it comes<br/>  to large attachments and / or sensitive information, e.g. for personal services, which must be separated<br/>  from the bill<br/>- Use ZugferdDocumentReader::firstDocumentAdditionalReferencedDocument and<br/>  ZugferdDocumentReader::nextDocumentAdditionalReferencedDocument to seek between multiple additional referenced<br/>  documents

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :x: | The identifier of the tender or lot to which the invoice relates, or an identifier specified by the seller for<br/>an object on which the invoice is based, or an identifier of the document on which the invoice is based.
| typecode | string | :x: | Type of referenced document (See codelist UNTDID 1001)<br/>- Code 916 "reference paper" is used to reference the identification of the document on which the invoice is based<br/>- Code 50 "Price / sales catalog response" is used to reference the tender or the lot<br/>- Code 130 "invoice data sheet" is used to reference an identifier for an object specified by the seller.
| uriid | string | :heavy_check_mark: | The Uniform Resource Locator (URL) at which the external document is available. A means of finding the resource<br/>including the primary access method intended for it, e.g. http: // or ftp: //. The location of the external document<br/>must be used if the buyer needs additional information to support the amounts billed. External documents are not part<br/>of the invoice. Access to external documents can involve certain risks.
| name | mixed | :x: | A description of the document, e.g. Hourly billing, usage or consumption report, etc.
| reftypecode | string | :heavy_check_mark: | The identifier for the identification scheme of the identifier of the item invoiced. If it is not clear to the<br/>recipient which scheme is used for the identifier, an identifier of the scheme should be used, which must be selected<br/>from UNTDID 1153 in accordance with the code list entries.
| issueddate | DateTime | :heavy_check_mark: | Document date
| binarydatafilename | string | :heavy_check_mark: | Contains a file name of an attachment document embedded as a binary object

### setDocumentInvoiceReferencedDocument

```php
public function setDocumentInvoiceReferencedDocument(
	string $issuerassignedid,
	?string $typecode = null,
	?DateTime $issueddate = null
): \ZugferdDocumentBuilder {
}

```
Set a Reference to the previous invoice

To be used if:<br/>- a previous invoice is corrected<br/>- reference is made from a final invoice to previous partial invoices<br/>- reference is made from a final invoice to previous invoices for advance payments.     *

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :x: | __BT-25, From BASIC WL__ The identification of an invoice previously sent by the seller
| typecode | string | :heavy_check_mark: | Type of previous invoice (code)
| issueddate | DateTime | :heavy_check_mark: | __BT-26, From BASIC WL__ Date of the previous invoice

### addDocumentInvoiceReferencedDocument

```php
public function addDocumentInvoiceReferencedDocument(
	string $issuerassignedid,
	?string $typecode = null,
	?DateTime $issueddate = null
): \ZugferdDocumentBuilder {
}

```
Add a Reference to the previous invoice

To be used if:<br/>- a previous invoice is corrected<br/>- reference is made from a final invoice to previous partial invoices<br/>- reference is made from a final invoice to previous invoices for advance payments.     *

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :x: | __BT-25, From BASIC WL__ The identification of an invoice previously sent by the seller
| typecode | string | :heavy_check_mark: | Type of previous invoice (code)
| issueddate | DateTime | :heavy_check_mark: | __BT-26, From BASIC WL__ Date of the previous invoice

### setDocumentProcuringProject

```php
public function setDocumentProcuringProject(string $id, string $name = 'Project Reference'): \ZugferdDocumentBuilder
{
}

```
Set Details of a project reference

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | __BT-11, From EN 16931__ Project Data
| name | string | :x: |  Project Name

### addDocumentUltimateCustomerOrderReferencedDocument

```php
public function addDocumentUltimateCustomerOrderReferencedDocument(
	string $issuerassignedid,
	?DateTime $issueddate = null
): \ZugferdDocumentBuilder {
}

```
Add a reference of the ultimate customer order

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :x: |
| issueddate | DateTime | :heavy_check_mark: |

### setDocumentSupplyChainEvent

```php
public function setDocumentSupplyChainEvent(?DateTime $date): \ZugferdDocumentBuilder
{
}

```
Set detailed information on the actual delivery

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| date | DateTime | :heavy_check_mark: | __BT-72, From BASIC WL__ Actual delivery time

### setDocumentDespatchAdviceReferencedDocument

```php
public function setDocumentDespatchAdviceReferencedDocument(
	?string $issuerassignedid,
	?DateTime $issueddate = null
): \ZugferdDocumentBuilder {
}

```
Set detailed information on the associated shipping notification

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :heavy_check_mark: | __BT-16, From BASIC WL__ Shipping notification reference
| issueddate | DateTime | :heavy_check_mark: |  Shipping notification date

### setDocumentReceivingAdviceReferencedDocument

```php
public function setDocumentReceivingAdviceReferencedDocument(
	string $issuerassignedid,
	?DateTime $issueddate = null
): \ZugferdDocumentBuilder {
}

```
Set detailed information on the associated goods receipt notification

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :x: | __BT-15, From EN 16931__ An identifier for a referenced goods receipt notification (Goods receipt number)
| issueddate | DateTime | :heavy_check_mark: |  Goods receipt date

### setDocumentDeliveryNoteReferencedDocument

```php
public function setDocumentDeliveryNoteReferencedDocument(
	string $issuerassignedid,
	?DateTime $issueddate = null
): \ZugferdDocumentBuilder {
}

```
Set detailed information on the associated delivery note

__Notes__<br/>- This is only available in the EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :x: | Delivery receipt number
| issueddate | DateTime | :heavy_check_mark: | Delivery receipt date

### addDocumentPaymentMean

```php
public function addDocumentPaymentMean(
	string $typecode,
	?string $information = null,
	?string $cardType = null,
	?string $cardId = null,
	?string $cardHolderName = null,
	?string $buyerIban = null,
	?string $payeeIban = null,
	?string $payeeAccountName = null,
	?string $payeePropId = null,
	?string $payeeBic = null
): \ZugferdDocumentBuilder {
}

```
Add detailed information on the payment method

__Notes__<br/>- The SpecifiedTradeSettlementPaymentMeans element can only be repeated for each bank account if<br/>  several bank accounts are to be transferred for transfers. The code for the payment method in the Typecode<br/>  element must therefore not differ in the repetitions. The elements ApplicableTradeSettlementFinancialCard<br/>  and PayerPartyDebtorFinancialAccount must not be specified for bank transfers.

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| typecode | string | :x: | __BT-81, From BASIC WL__ The expected or used means of payment, expressed as a code. The entries from the UNTDID 4461 code list must be used. A distinction should be made between SEPA and non-SEPA payments as well as between credit payments, direct debits, card payments and other means of payment In particular, the following codes can be used:<br/>- 10: cash - 20: check - 30: transfer - 42: Payment to bank account - 48: Card payment - 49: direct debit - 57: Standing order - 58: SEPA Credit Transfer - 59: SEPA Direct Debit - 97: Report
| information | string | :heavy_check_mark: | __BT-82, From EN 16931__ The expected or used means of payment expressed in text form, e.g. cash, bank transfer, direct debit, credit card, etc.
| cardType | string | :heavy_check_mark: |  The type of the card
| cardId | string | :heavy_check_mark: | __BT-84, From BASIC WL__ The primary account number (PAN) to which the card used for payment belongs. In accordance with card payment security standards, an invoice should never contain a full payment card master account number. The following specification of the PCI Security Standards Council currently applies: The first 6 and last 4 digits at most are to be displayed
| cardHolderName | string | :heavy_check_mark: |  Name of the payment card holder
| buyerIban | string | :heavy_check_mark: | __BT-91, From BASIC WL__ Direct debit: ID of the account to be debited
| payeeIban | string | :heavy_check_mark: |  Transfer: A unique identifier for the financial account held with a payment service provider to which the payment should be made, e.g. Use an IBAN (in the case of a SEPA payment) for a national ProprietaryID account number
| payeeAccountName | string | :heavy_check_mark: |  The name of the payment account held with a payment service provider to which the payment should be made. Information only required if different from the name of the payee / seller
| payeePropId | string | :heavy_check_mark: |  National account number (not for SEPA)
| payeeBic | string | :heavy_check_mark: |  Seller's banking institution, An identifier for the payment service provider with whom the payment account is managed, such as the BIC or a national bank code, if required. No identification scheme is to be used.

### addDocumentPaymentMeanToCreditTransfer

```php
public function addDocumentPaymentMeanToCreditTransfer(
	string $payeeIban,
	?string $payeeAccountName = null,
	?string $payeePropId = null,
	?string $payeeBic = null,
	?string $paymentReference = null
): \ZugferdDocumentBuilder {
}

```
Sets the document payment means to _SEPA Credit Transfer_<br/>German translation: _Überweisung_

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| payeeIban | string | :x: | Transfer: A unique identifier for the financial account held with a payment service provider to which<br/>the payment should be made, e.g. Use an IBAN (in the case of a SEPA payment) for a national ProprietaryID<br/>account number
| payeeAccountName | string | :heavy_check_mark: | The name of the payment account held with a payment service provider to which the payment should be made.<br/>Information only required if different from the name of the payee / seller
| payeePropId | string | :heavy_check_mark: | National account number (not for SEPA)
| payeeBic | string | :heavy_check_mark: | Seller's banking institution, An identifier for the payment service provider with whom the payment account<br/>is managed, such as the BIC or a national bank code, if required. No identification scheme is to be used.
| paymentReference | string | :heavy_check_mark: | Intended use for payment. It can also be set using `setDocumentGeneralPaymentInformation()`.

### addDocumentPaymentMeanToDirectDebit

```php
public function addDocumentPaymentMeanToDirectDebit(
	string $buyerIban,
	?string $creditorReferenceID = null
): \ZugferdDocumentBuilder {
}

```
Sets the document payment means to _SEPA Direct Debit_

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| buyerIban | string | :x: | Direct debit: ID of the account to be debited
| creditorReferenceID | string | :heavy_check_mark: | Identifier of the creditor (German: "Gläubiger ID").<br/>It can also be set using `setDocumentGeneralPaymentInformation()`.

### addDocumentPaymentMeanToPaymentCard

```php
public function addDocumentPaymentMeanToPaymentCard(
	string $cardType,
	string $cardId,
	?string $cardHolderName = null
): \ZugferdDocumentBuilder {
}

```
Sets the document payment means to _Payment card_

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| cardType | string | :x: | The type of the card, such as VISA, American Express, Master Card.
| cardId | string | :x: | The primary account number (PAN) to which the card used for payment belongs. In accordance with card<br/>payment security standards, an invoice should never contain a full payment card master account number.<br/>The following specification of the PCI Security Standards Council currently applies: The first 6 and<br/>last 4 digits at most are to be displayed
| cardHolderName | string | :heavy_check_mark: | Name of the payment card holder

### addDocumentTax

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
	?DateTime $taxPointDate = null,
	?string $dueDateTypeCode = null
): \ZugferdDocumentBuilder {
}

```
Add a VAT breakdown (at document level)

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | :x: | __BT-118, From BASIC WL__ Coded description of a sales tax category<br/>The following entries from UNTDID 5305 are used (details in brackets):<br/>- Standard rate (sales tax is due according to the normal procedure)<br/>- Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/>- Tax exempt (USt./IGIC/IPSI)<br/>- Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/>- VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/>- Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/>- Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/>- Canary Islands general indirect tax (IGIC tax applies)<br/>- IPSI (tax for Ceuta / Melilla) applies.<br/><br/>The codes for the VAT category are as follows:<br/>- S = sales tax is due at the normal rate<br/>- Z = goods to be taxed according to the zero rate<br/>- E = tax exempt<br/>- AE = reversal of tax liability<br/>- K = VAT is not shown for intra-community deliveries<br/>- G = tax not levied due to export outside the EU<br/>- O = Outside the tax scope<br/>- L = IGIC (Canary Islands)<br/>- M = IPSI (Ceuta / Melilla)
| typeCode | string | :x: | __BT-118-0, From BASIC WL__ Coded description of a sales tax category. Note: Fixed value = "VAT"
| basisAmount | float | :x: | __BT-116, From BASIC WL__ Tax base amount, Each sales tax breakdown must show a category-specific tax base amount.
| calculatedAmount | float | :x: | __BT-117, From BASIC WL__ The total amount to be paid for the relevant VAT category. Note: Calculated by multiplying the amount to be taxed according to the sales tax category by the sales tax rate applicable for the sales tax category concerned
| rateApplicablePercent | float | :heavy_check_mark: | __BT-119, From BASIC WL__ The sales tax rate, expressed as the percentage applicable to the sales tax category in question. Note: The code of the sales tax category and the category-specific sales tax rate must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)
| exemptionReason | string | :heavy_check_mark: | __BT-120, From BASIC WL__ Reason for tax exemption (free text)
| exemptionReasonCode | string | :heavy_check_mark: | __BT-121, From BASIC WL__ Reason given in code form for the exemption of the amount from VAT. Note: Code list issued and maintained by the Connecting Europe Facility.
| lineTotalBasisAmount | float | :heavy_check_mark: |  Tax rate goods amount
| allowanceChargeBasisAmount | float | :heavy_check_mark: |  Total amount of surcharges and deductions of the tax rate at document level
| taxPointDate | DateTime | :heavy_check_mark: |  Specification of a date, in accordance with the sales tax guideline, on which the sales tax for the seller and for the buyer becomes relevant for accounting, insofar as this date can be determined and differs from the invoice date<br/>Note: The tax collection date for VAT purposes is usually the date the goods were delivered or the service was completed (the base tax date). There are a few variations. For further information, please refer to Article 226 (7) of Council Directive 2006/112 / EC. This element is required if the<br/>date set for the sales tax return differs from the invoice date. Both the buyer and the seller should use the delivery date for VAT returns, if provided by the seller. This is not used in Germany. Instead, the delivery and service date must be specified.
| dueDateTypeCode | string | :heavy_check_mark: | __BT-8, From BASIC WL__ The code for the date on which sales tax becomes relevant for the seller and the buyer.<br/>The code must distinguish between the following entries from UNTDID 2005:<br/>- date of issue of the invoice document<br/>- actual delivery date<br/>- Date of payment.<br/>The VAT Collection Date Code is used when the VAT Collection Date is not known for VAT purposes<br/>when the invoice is issued.<br/>The semantic values cited in the standard, which are represented by the values 3, 35, 432 in<br/>UNTDID2005, are mapped to the following values of UNTDID2475, which is the relevant code list<br/>supported by CII 16B:<br/>- 5: date of issue of the invoice<br/>- 29: Delivery date, current status<br/>- 72: Paid to date<br/>In Germany, the date of delivery and service is decisive.

### addDocumentTaxSimple

```php
public function addDocumentTaxSimple(
	string $categoryCode,
	string $typeCode,
	float $basisAmount,
	float $calculatedAmount,
	?float $rateApplicablePercent = null
): \ZugferdDocumentBuilder {
}

```
Add a VAT breakdown (at document level) in a more simple way

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | :x: | Coded description of a sales tax category<br/><br/>The following entries from UNTDID 5305 are used (details in brackets):<br/> - Standard rate (sales tax is due according to the normal procedure)<br/> - Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/> - Tax exempt (USt./IGIC/IPSI)<br/> - Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/> - VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/> - Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/> - Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/> - Canary Islands general indirect tax (IGIC tax applies)<br/> - IPSI (tax for Ceuta / Melilla) applies.<br/><br/>The codes for the VAT category are as follows:<br/> - S = sales tax is due at the normal rate<br/> - Z = goods to be taxed according to the zero rate<br/> - E = tax exempt<br/> - AE = reversal of tax liability<br/> - K = VAT is not shown for intra-community deliveries<br/> - G = tax not levied due to export outside the EU<br/> - O = Outside the tax scope<br/> - L = IGIC (Canary Islands)<br/> - M = IPSI (Ceuta / Melilla)
| typeCode | string | :x: | Coded description of a sales tax category. Note: Fixed value = "VAT"
| basisAmount | float | :x: | Tax base amount, Each sales tax breakdown must show a category-specific tax base amount.
| calculatedAmount | float | :x: | The total amount to be paid for the relevant VAT category. Note: Calculated by multiplying<br/>the amount to be taxed according to the sales tax category by the sales tax rate applicable<br/>for the sales tax category concerned
| rateApplicablePercent | float | :heavy_check_mark: | The sales tax rate, expressed as the percentage applicable to the sales tax category in<br/>question. Note: The code of the sales tax category and the category-specific sales tax rate<br/>must correspond to one another. The value to be given is the percentage. For example, the<br/>value 20 is given for 20% (and not 0.2)

### setDocumentBillingPeriod

```php
public function setDocumentBillingPeriod(
	?DateTime $startdate,
	?DateTime $endDate,
	?string $description
): \ZugferdDocumentBuilder {
}

```
Get detailed information on the billing period

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| startdate | DateTime | :heavy_check_mark: | __BT-73, From BASIC WL__ Start of the billing period
| endDate | DateTime | :heavy_check_mark: | __BT-74, From BASIC WL__ End of the billing period
| description | string | :heavy_check_mark: |  Further information of the billing period

### addDocumentAllowanceCharge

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
	?string $reason = null
): \ZugferdDocumentBuilder {
}

```
Add information about surcharges and charges applicable to the bill as a whole, Deductions,<br/>such as for withheld taxes may also be specified in this group

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | :x: | __BT-92/BT-99, From BASIC WL__ Amount of the surcharge or discount at document level
| isCharge | bool | :x: | __BT-20-1/BT-21-1, From BASIC WL__ Switch that indicates whether the following data refer to an surcharge or a discount, true means that this an charge
| taxCategoryCode | string | :x: | __BT-95/BT-102, From BASIC WL__ A coded indication of which sales tax category applies to the surcharge or deduction at document level<br/>The following entries from UNTDID 5305 are used (details in brackets):<br/>- Standard rate (sales tax is due according to the normal procedure)<br/>- Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/>- Tax exempt (USt./IGIC/IPSI)<br/>- Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/>- VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/>- Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/>- Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/>- Canary Islands general indirect tax (IGIC tax applies)<br/>- IPSI (tax for Ceuta / Melilla) applies.<br/>The codes for the VAT category are as follows:<br/>- S = sales tax is due at the normal rate<br/>- Z = goods to be taxed according to the zero rate<br/>- E = tax exempt<br/>- AE = reversal of tax liability<br/>- K = VAT is not shown for intra-community deliveries<br/>- G = tax not levied due to export outside the EU<br/>- O = Outside the tax scope<br/>- L = IGIC (Canary Islands)<br/>- M = IPSI (Ceuta/Melilla)
| taxTypeCode | string | :x: | __BT-95-0/BT-102-0, From BASIC WL__ Code for the VAT category of the surcharge or charge at document level. Note: Fixed value = "VAT"
| rateApplicablePercent | float | :heavy_check_mark: | __BT-96/BT-103, From BASIC WL__ VAT rate for the surcharge or discount on document level. Note: The code of the sales tax category and the category-specific sales tax rate must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)
| sequence | float | :heavy_check_mark: |  Calculation order
| calculationPercent | float | :heavy_check_mark: | __BT-94/BT-101, From BASIC WL__ Percentage surcharge or discount at document level
| basisAmount | float | :heavy_check_mark: | __BT-93/BT-100, From BASIC WL__ The base amount that may be used in conjunction with the percentage of the surcharge or discount at document level to calculate the amount of the discount at document level
| basisQuantity | float | :heavy_check_mark: |  Basismenge des Rabatts
| basisQuantityUnitCode | string | :heavy_check_mark: |  Einheit der Preisbasismenge<br/>- Codeliste: Rec. N°20 Vollständige Liste, In Recommendation N°20 Intro 2.a ist beschrieben, dass<br/>beide Listen kombiniert anzuwenden sind.<br/>- Codeliste: Rec. N°21 Vollständige Liste, In Recommendation N°20 Intro 2.a ist beschrieben, dass<br/>beide Listen kombiniert anzuwenden sind.
| reasonCode | string | :heavy_check_mark: | __BT-98/BT-105, From BASIC WL__ The reason given as a code for the surcharge or discount at document level. Note: Use entries from the UNTDID 5189 code list. The code of the reason for the surcharge or discount at document level and the reason for the surcharge or discount at document level must correspond to each other<br/>Code list: UNTDID 7161 Complete list, code list: UNTDID 5189 Restricted<br/>Include PEPPOL subset:<br/>- 41 - Bonus for works ahead of schedule<br/>- 42 - Other bonus<br/>- 60 - Manufacturer’s consumer discount<br/>- 62 - Due to military status<br/>- 63 - Due to work accident<br/>- 64 - Special agreement<br/>- 65 - Production error discount<br/>- 66 - New outlet discount<br/>- 67 - Sample discount<br/>- 68 - End-of-range discount<br/>- 70 - Incoterm discount<br/>- 71 - Point of sales threshold allowance<br/>- 88 - Material surcharge/deduction<br/>- 95 - Discount<br/>- 100 - Special rebate<br/>- 102 - Fixed long term<br/>- 103 - Temporary<br/>- 104 - Standard<br/>- 105 - Yearly turnover
| reason | string | :heavy_check_mark: | __BT-97/BT-104, From BASIC WL__ The reason given in text form for the surcharge or discount at document level

### addDocumentLogisticsServiceCharge

```php
public function addDocumentLogisticsServiceCharge(
	string $description,
	float $appliedAmount,
	?array $taxTypeCodes = null,
	?array $taxCategoryCodes = null,
	?array $rateApplicablePercents = null
): \ZugferdDocumentBuilder {
}

```
Add a logistical service fees (On document level)

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | :x: | Identification of the service fee
| appliedAmount | float | :x: | Amount of the service fee
| taxTypeCodes | array | :heavy_check_mark: | Coded description of a sales tax category. Note: Fixed value = "VAT"
| taxCategoryCodes | array | :heavy_check_mark: | Coded description of a sales tax category<br/><br/>The following entries from UNTDID 5305 are used (details in brackets):<br/> - Standard rate (sales tax is due according to the normal procedure)<br/> - Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/> - Tax exempt (USt./IGIC/IPSI)<br/> - Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/> - VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/> - Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/> - Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/> - Canary Islands general indirect tax (IGIC tax applies)<br/> - IPSI (tax for Ceuta / Melilla) applies.<br/><br/>The codes for the VAT category are as follows:<br/> - S = sales tax is due at the normal rate<br/> - Z = goods to be taxed according to the zero rate<br/> - E = tax exempt<br/> - AE = reversal of tax liability<br/> - K = VAT is not shown for intra-community deliveries<br/> - G = tax not levied due to export outside the EU<br/> - O = Outside the tax scope<br/> - L = IGIC (Canary Islands)<br/> - M = IPSI (Ceuta / Melilla)
| rateApplicablePercents | array | :heavy_check_mark: | The sales tax rate, expressed as the percentage applicable to the sales tax category in<br/>question. Note: The code of the sales tax category and the category-specific sales tax rate<br/>must correspond to one another. The value to be given is the percentage. For example, the<br/>value 20 is given for 20% (and not 0.2)

### addDocumentPaymentTerm

```php
public function addDocumentPaymentTerm(
	?string $description = null,
	?DateTime $dueDate = null,
	?string $directDebitMandateID = null
): \ZugferdDocumentBuilder {
}

```
Add a payment term

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | :heavy_check_mark: | __BT-20, From _BASIC WL__ A text description of the payment terms that apply to the payment amount due (including a description of possible penalties). Note: This element can contain multiple lines and multiple conditions.
| dueDate | DateTime | :heavy_check_mark: | __BT-9, From BASIC WL__ The date by which payment is due Note: The payment due date reflects the net payment due date. In the case of partial payments, this indicates the first due date of a net payment. The corresponding description of more complex payment terms can be given in BT--20.
| directDebitMandateID | string | :heavy_check_mark: | __BT-89, From BASIC WL__ Unique identifier assigned by the payee to reference the direct debit authorization.<br/>__Note:__ Used to inform the buyer in advance about a SEPA direct debit. __Synonym:__ mandate reference for SEPA

### addDiscountTermsToPaymentTerms

```php
public function addDiscountTermsToPaymentTerms(
	?float $calculationPercent = null,
	?DateTime $basisDateTime = null,
	?float $basisPeriodMeasureValue = null,
	?string $basisPeriodMeasureUnitCode = null,
	?float $basisAmount = null,
	?float $actualDiscountAmount = null
): \ZugferdDocumentBuilder {
}

```
Add discount Terms to last added payment term

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| calculationPercent | float | :heavy_check_mark: | Percentage of the down payment
| basisDateTime | DateTime | :heavy_check_mark: | Due date reference date
| basisPeriodMeasureValue | float | :heavy_check_mark: | Due period
| basisPeriodMeasureUnitCode | string | :heavy_check_mark: | Due period, unit
| basisAmount | float | :heavy_check_mark: | Base amount of the down payment
| actualDiscountAmount | float | :heavy_check_mark: | Amount of the down payment

### addDocumentReceivableSpecifiedTradeAccountingAccount

```php
public function addDocumentReceivableSpecifiedTradeAccountingAccount(
	?string $id,
	?string $typeCode
): \ZugferdDocumentBuilder {
}

```
Add an AccountingAccount<br/>Detailinformationen zur Buchungsreferenz

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :heavy_check_mark: | __BT-19, From BASIC WL__ Posting reference of the byuer. If required, this reference shall be provided by the Buyer to the Seller prior to the issuing of the Invoice.
| typeCode | string | :heavy_check_mark: | __BT-X-290, From EXTENDED__ Type of the posting reference<br/>Allowed values:<br/>- 1 Financial<br/>- 2 Subsidiary<br/>- 3 Budget<br/>- 4 Cost Accounting<br/>- 5 Payable<br/>- 6 Job Cose Accounting

### addNewPosition

```php
public function addNewPosition(
	string $lineid,
	?string $lineStatusCode = null,
	?string $lineStatusReasonCode = null
): \ZugferdDocumentBuilder {
}

```
Adds a new position (line) to document

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineid | string | :x: | __BT-126, From BASIC__ A unique identifier for the relevant item within the invoice (item number)
| lineStatusCode | string | :heavy_check_mark: | __BT-??, From BASIC__ Indicates whether the invoice item contains prices that must be taken into account when calculating the invoice amount, or whether it only contains information. The following code should be used: TYPE_LINE
| lineStatusReasonCode | string | :heavy_check_mark: | __BT-??, From BASIC__ Adds the type to specify whether the invoice line is:<br/>- detail (normal position)<br/>- Subtotal<br/>- Information only<br/><br/>If the $lineStatusCode field is used, the LineStatusReasonCode field must use the following codes:<br/>- detail<br/>- grouping<br/>- information

### addNewTextPosition

```php
public function addNewTextPosition(
	string $lineid,
	?string $lineStatusCode = null,
	?string $lineStatusReasonCode = null
): \ZugferdDocumentBuilder {
}

```
Adds a new text-only position (line) to document

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineid | string | :x: | A unique identifier for the relevant item within the invoice (item number)
| lineStatusCode | string | :heavy_check_mark: | Indicates whether the invoice item contains prices that must be taken into account when<br/>calculating the invoice amount, or whether it only contains information.<br/>The following code should be used: TYPE_LINE
| lineStatusReasonCode | string | :heavy_check_mark: | Adds the type to specify whether the invoice line is:<br/> - detail (normal position)<br/> - Subtotal<br/> - Information only<br/>If the $lineStatusCode field is used, the LineStatusReasonCode field must use the following codes:<br/> - detail<br/> - grouping<br/> - information

### setDocumentPositionNote

```php
public function setDocumentPositionNote(
	?string $content,
	?string $contentCode = null,
	?string $subjectCode = null
): \ZugferdDocumentBuilder {
}

```
Add detailed information on the free text on the position

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| content | string | :heavy_check_mark: | __BT-127, From BASIC__ A free text that contains unstructured information that is relevant to the invoice item
| contentCode | string | :heavy_check_mark: |  Text modules agreed bilaterally, which are transmitted here as code.
| subjectCode | string | :heavy_check_mark: |  Free text for the position (code for the type)<br/>__Codelist:__ UNTDID 4451

### setDocumentPositionProductDetails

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
	?string $modelName = null
): \ZugferdDocumentBuilder {
}

```
Adds product details to the last created position (line) in the document

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | __BT-153, From BASIC__ A name of the item (item name)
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

### addDocumentPositionProductCharacteristic

```php
public function addDocumentPositionProductCharacteristic(
	string $description,
	string $value,
	?string $typecode = null,
	?float $valueMeasure = null,
	?string $valueMeasureUnitCode = null
): \ZugferdDocumentBuilder {
}

```
Add extra characteristics to the formerly added product.

Contains information about the characteristics of the goods and services invoiced

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | :x: | The name of the attribute or property of the product such as "Colour"
| value | string | :x: | The value of the attribute or property of the product such as "Red"
| typecode | string | :heavy_check_mark: | Type of product property (code). The codes must be taken from the<br/>UNTDID 6313 codelist. Available only in the Extended-Profile
| valueMeasure | float | :heavy_check_mark: | Value of the product property (numerical measurand)
| valueMeasureUnitCode | string | :heavy_check_mark: | Unit of measurement of the measurand<br/>- Codeliste: Rec. N°20 Vollständige Liste, In Recommendation N°20 Intro 2.a ist beschrieben, dass<br/>  beide Listen kombiniert anzuwenden sind.<br/>- Codeliste: Rec. N°21 Vollständige Liste, In Recommendation N°20 Intro 2.a ist beschrieben, dass<br/>  beide Listen kombiniert anzuwenden sind.

### addDocumentPositionProductClassification

```php
public function addDocumentPositionProductClassification(
	string $classCode,
	?string $className = null,
	?string $listID = null,
	?string $listVersionID = null
): \ZugferdDocumentBuilder {
}

```
Add detailed information on product classification

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| classCode | string | :x: | A code for classifying the item by type or nature or essence or condition.<br/>__Note__: Classification codes are used to group similar items for different purposes, such as public<br/>procurement (using the Common Procurement Vocabulary [CPV]), e-commerce (UNSPSC), etc.
| className | string | :heavy_check_mark: | Classification name
| listID | string | :heavy_check_mark: | The identifier for the identification scheme of the identifier of the article classification<br/>__Note__: The identification scheme must be selected from the entries from UNTDID 7143.
| listVersionID | string | :heavy_check_mark: | The version of the identification scheme

### setDocumentPositionProductOriginTradeCountry

```php
public function setDocumentPositionProductOriginTradeCountry(string $country): \ZugferdDocumentBuilder
{
}

```
Sets the detailed information on the product origin

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| country | string | :x: | __BT-159, From EN 16931__ The code indicating the country the goods came from<br/>__Note__: The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”.

### addDocumentPositionReferencedProduct

```php
public function addDocumentPositionReferencedProduct(
	string $name,
	?string $description = null,
	?string $sellerAssignedID = null,
	?string $buyerAssignedID = null,
	?string $globalID = null,
	?string $globalIDType = null,
	?float $unitQuantity = null,
	?string $unitCode = null
): \ZugferdDocumentBuilder {
}

```
Add detailed information on included products. This information relates to the<br/>product that has just been added

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | Item name
| description | string | :heavy_check_mark: | Item description
| sellerAssignedID | string | :heavy_check_mark: | Item number of the seller
| buyerAssignedID | string | :heavy_check_mark: | Item number of the buyer<br/>__Note__: The identifier of the product is a unique, bilaterally agreed identification of the<br/>product. It can, for example, be the customer article number or the article number assigned by<br/>the manufacturer.
| globalID | string | :heavy_check_mark: | Global identifier of the product<br/>__Note__: The global identifier of the product is a label uniquely assigned by the manufacturer,<br/>which is based on the rules of a global registration organization.
| globalIDType | string | :heavy_check_mark: | Type of global item number<br/>In particular, the following codes can be used:<br/> * 0021: SWIFT<br/> * 0088: EAN<br/> * 0060: DUNS<br/> * 0177: ODETTE
| unitQuantity | float | :heavy_check_mark: | Included quantity
| unitCode | string | :heavy_check_mark: | Unit of measurement of the included quantity

### setDocumentPositionBuyerOrderReferencedDocument

```php
public function setDocumentPositionBuyerOrderReferencedDocument(
	string $issuerassignedid,
	string $lineid,
	?DateTime $issueddate = null
): \ZugferdDocumentBuilder {
}

```
Set details of the related buyer order position

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :x: | __BT-13, From MINIMUM__ An identifier issued by the buyer for a referenced order (order number)
| lineid | string | :x: | __BT-132, From EN 16931__ An identifier for a position within an order placed by the buyer. Note: Reference is made to the order reference at the document level.
| issueddate | DateTime | :heavy_check_mark: |  Date of order

### setDocumentPositionContractReferencedDocument

```php
public function setDocumentPositionContractReferencedDocument(
	string $issuerassignedid,
	string $lineid,
	?DateTime $issueddate = null
): \ZugferdDocumentBuilder {
}

```
Set details of the related contract position

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :x: | The contract reference should be assigned once in the context of the specific trade relationship and for a<br/>defined period of time (contract number)
| lineid | string | :x: | Identifier of the according contract position
| issueddate | DateTime | :heavy_check_mark: | Contract date

### addDocumentPositionAdditionalReferencedDocument

```php
public function addDocumentPositionAdditionalReferencedDocument(
	string $issuerassignedid,
	string $typecode,
	?string $uriid = null,
	?string $lineid = null,
	?string $name = null,
	?string $reftypecode = null,
	?DateTime $issueddate = null,
	?string $binarydatafilename = null
): \ZugferdDocumentBuilder {
}

```
Add an additional Document reference on a position

__Notes__<br/>- The documents justifying the invoice can be used to reference a document number, which should be<br/>  known to the recipient, as well as an external document (referenced by a URL) or an embedded document (such<br/>  as a timesheet as a PDF file). The option of linking to an external document is e.g. required when it comes<br/>  to large attachments and / or sensitive information, e.g. for personal services, which must be separated<br/>  from the bill<br/>- Use ZugferdDocumentReader::firstDocumentAdditionalReferencedDocument and<br/>  ZugferdDocumentReader::nextDocumentAdditionalReferencedDocument to seek between multiple additional referenced<br/>  documents

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :x: | The identifier of the tender or lot to which the invoice relates, or an identifier specified by the seller for<br/>an object on which the invoice is based, or an identifier of the document on which the invoice is based.
| typecode | string | :x: | Type of referenced document (See codelist UNTDID 1001)<br/>- Code 916 "reference paper" is used to reference the identification of the document on which the invoice is based<br/>- Code 50 "Price / sales catalog response" is used to reference the tender or the lot<br/>- Code 130 "invoice data sheet" is used to reference an identifier for an object specified by the seller.
| uriid | string | :heavy_check_mark: | The Uniform Resource Locator (URL) at which the external document is available. A means of finding the resource<br/>including the primary access method intended for it, e.g. http: // or ftp: //. The location of the external document<br/>must be used if the buyer needs additional information to support the amounts billed. External documents are not part<br/>of the invoice. Access to external documents can involve certain risks.
| lineid | string | :heavy_check_mark: | The referenced position identifier in the additional document
| name | string | :heavy_check_mark: | A description of the document, e.g. Hourly billing, usage or consumption report, etc.
| reftypecode | string | :heavy_check_mark: | The identifier for the identification scheme of the identifier of the item invoiced. If it is not clear to the<br/>recipient which scheme is used for the identifier, an identifier of the scheme should be used, which must be selected<br/>from UNTDID 1153 in accordance with the code list entries.
| issueddate | DateTime | :heavy_check_mark: | Document date
| binarydatafilename | string | :heavy_check_mark: | Contains a file name of an attachment document embedded as a binary object

### addDocumentPositionUltimateCustomerOrderReferencedDocument

```php
public function addDocumentPositionUltimateCustomerOrderReferencedDocument(
	string $issuerassignedid,
	string $lineid,
	?DateTime $issueddate = null
): \ZugferdDocumentBuilder {
}

```
Add a referennce to a ultimate customer order referenced document

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :x: |
| lineid | string | :x: |
| issueddate | DateTime | :heavy_check_mark: |

### setDocumentPositionGrossPrice

```php
public function setDocumentPositionGrossPrice(
	float $amount,
	?float $basisQuantity = null,
	?string $basisQuantityUnitCode = null
): \ZugferdDocumentBuilder {
}

```
Set the unit price excluding sales tax before deduction of the discount on the item price.

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| amount | float | :x: | __BT-148, From BASIC__ The unit price excluding sales tax before deduction of the discount on the item price.<br/>Note: If the price is shown according to the net calculation, the price must also be shown according to the gross calculation.
| basisQuantity | float | :heavy_check_mark: | __BT-149-1, From BASIC__ The number of item units for which the price applies (price base quantity)
| basisQuantityUnitCode | string | :heavy_check_mark: | __BT-150-1, From BASIC__ The unit code of the number of item units for which the price applies (price base quantity)

### addDocumentPositionGrossPriceAllowanceCharge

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
	?string $reasonCode = null
): \ZugferdDocumentBuilder {
}

```
Detailed information on surcharges and discounts on item gross price

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | :x: | __BT-147, From BASIC__ Discount on the item price. The total discount subtracted from the gross price to calculate the net price. Note: Only applies if the discount is given per unit and is not included in the gross price.
| isCharge | bool | :x: | __BT-147-02, From BASIC__ Switch for surcharge/discount, if true then its an charge
| calculationPercent | float | :heavy_check_mark: | __BT-??, From BASIC__Discount/surcharge in percent. Up to level EN16931, only the final result of the discount (ActualAmount) is transferred
| basisAmount | float | :heavy_check_mark: | __BT-??, From BASIC__ Base amount of the discount/surcharge
| reason | string | :heavy_check_mark: | __BT-??, From BASIC__ Reason for surcharge/discount (free text)
| taxTypeCode | string | :heavy_check_mark: | __BT-??, From BASIC__
| taxCategoryCode | string | :heavy_check_mark: | __BT-??, From BASIC__
| rateApplicablePercent | float | :heavy_check_mark: | __BT-??, From BASIC__
| sequence | float | :heavy_check_mark: | __BT-??, From BASIC__
| basisQuantity | float | :heavy_check_mark: | __BT-??, From BASIC__
| basisQuantityUnitCode | string | :heavy_check_mark: | __BT-??, From BASIC__
| reasonCode | string | :heavy_check_mark: | __BT-??, From BASIC__

### setDocumentPositionNetPrice

```php
public function setDocumentPositionNetPrice(
	float $amount,
	?float $basisQuantity = null,
	?string $basisQuantityUnitCode = null
): \ZugferdDocumentBuilder {
}

```
Set detailed information on the net price of the item

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| amount | float | :x: | __BT-146, From BASIC__ Net price of the item
| basisQuantity | float | :heavy_check_mark: | __BT-149, From BASIC__ Base quantity at the item price
| basisQuantityUnitCode | string | :heavy_check_mark: | __BT-150, From BASIC__ Code of the unit of measurement of the base quantity at the item price

### setDocumentPositionNetPriceTax

```php
public function setDocumentPositionNetPriceTax(
	string $categoryCode,
	string $typeCode,
	float $rateApplicablePercent,
	float $calculatedAmount,
	?string $exemptionReason = null,
	?string $exemptionReasonCode = null
): \ZugferdDocumentBuilder {
}

```
Tax included for B2C on position level

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | :x: |  Coded description of a sales tax category<br/><br/>The following entries from UNTDID 5305 are used (details in brackets):<br/>- Standard rate (sales tax is due according to the normal procedure)<br/>- Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/>- Tax exempt (USt./IGIC/IPSI)<br/>- Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/>- VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/>- Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/>- Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/>- Canary Islands general indirect tax (IGIC tax applies)<br/>- IPSI (tax for Ceuta / Melilla) applies.<br/><br/>The codes for the VAT category are as follows:<br/>- S = sales tax is due at the normal rate<br/>- Z = goods to be taxed according to the zero rate<br/>- E = tax exempt<br/>- AE = reversal of tax liability<br/>- K = VAT is not shown for intra-community deliveries<br/>- G = tax not levied due to export outside the EU<br/>- O = Outside the tax scope<br/>- L = IGIC (Canary Islands)<br/>- M = IPSI (Ceuta / Melilla)
| typeCode | string | :x: |  Coded description of a sales tax category. Note: Fixed value = "VAT"
| rateApplicablePercent | float | :x: |  The sales tax rate, expressed as the percentage applicable to the sales tax category in question. Note: The code of the sales tax category and the category-specific sales tax rate must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)
| calculatedAmount | float | :x: |  The total amount to be paid for the relevant VAT category. Note: Calculated by multiplying the amount to be taxed according to the sales tax category by the sales tax rate applicable for the sales tax category concerned
| exemptionReason | string | :heavy_check_mark: |  Reason for tax exemption (free text)
| exemptionReasonCode | string | :heavy_check_mark: |  Reason given in code form for the exemption of the amount from VAT. Note: Code list issued and maintained by the Connecting Europe Facility.

### setDocumentPositionQuantity

```php
public function setDocumentPositionQuantity(
	float $billedQuantity,
	string $billedQuantityUnitCode,
	?float $chargeFreeQuantity = null,
	?string $chargeFreeQuantityUnitCpde = null,
	?float $packageQuantity = null,
	?string $packageQuantityUnitCode = null
): \ZugferdDocumentBuilder {
}

```
Set the position Quantity

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| billedQuantity | float | :x: | __BT-129, From BASIC__ The quantity of individual items (goods or services) billed in the relevant line
| billedQuantityUnitCode | string | :x: | __BT-130, From BASIC__ The unit of measure applicable to the amount billed. Note: The unit of measurement must be taken from the lists from UN / ECE Recommendation No. 20 "Codes for Units of Measure Used in International Trade" and UN / ECE Recommendation No. 21 "Codes for Passengers, Types of Cargo, Packages and Packaging Materials (with Complementary Codes for Package Names)" using the UN / ECE Rec No. 20 Intro 2.a) can be selected.<br/>It should be noted that in most cases it is not necessary for buyers and sellers to fully implement these lists in their software. Sellers only need to support the entities necessary for their goods and services; Buyers only need to verify that the units used in the invoice match those in other documents (such as in Contracts, catalogs, orders and shipping notifications) match the units used.
| chargeFreeQuantity | float | :heavy_check_mark: |  Quantity, free of charge
| chargeFreeQuantityUnitCpde | string | :heavy_check_mark: |  Unit of measure code for the quantity free of charge
| packageQuantity | float | :heavy_check_mark: |  Number of packages
| packageQuantityUnitCode | string | :heavy_check_mark: |  Unit of measure code for number of packages

### setDocumentPositionShipTo

```php
public function setDocumentPositionShipTo(
	string $name,
	?string $id = null,
	?string $description = null
): \ZugferdDocumentBuilder {
}

```
Set detailed information on the different ship-to party at item level

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | The name of the party to whom the goods are being delivered or for whom the services are being<br/>performed. Must be used if the recipient of the goods or services is not the same as the buyer.
| id | string | :heavy_check_mark: | An identifier for the place where the goods are delivered or where the services are provided.<br/>Multiple IDs can be assigned or specified. They can be differentiated by using different<br/>identification schemes. If no scheme is given, it should be known to the buyer and seller, e.g.<br/>a previously exchanged identifier assigned by the buyer or seller.
| description | string | :heavy_check_mark: | Further legal information that is relevant for the party

### addDocumentPositionShipToGlobalId

```php
public function addDocumentPositionShipToGlobalId(
	?string $globalID = null,
	?string $globalIDType = null
): \ZugferdDocumentBuilder {
}

```
Add a global id for the Ship-to Trade Party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | The identifier is uniquely assigned to a party by a global registration organization.
| globalIDType | string | :heavy_check_mark: | If the identifier is used for the identification scheme, it must be selected from the entries in<br/>the list published by the ISO / IEC 6523 Maintenance Agency.

### addDocumentPositionShipToTaxRegistration

```php
public function addDocumentPositionShipToTaxRegistration(
	?string $taxregtype = null,
	?string $taxregid = null
): \ZugferdDocumentBuilder {
}

```
Add Tax registration to Ship-To Trade party

The local identification (defined by the party's address) of the party for tax purposes or a reference that enables the party<br/>to indicate his reporting status for tax purposes The sales tax identification number of the party<br/>Note: This information may affect how the buyer the invoice settled (such as in relation to social security contributions). So<br/>e.g. In some countries, if the party is not reported for tax, the buyer will withhold the tax amount and pay it on behalf of the<br/>party. Sales tax number with a prefixed country code. A supplier registered as subject to VAT must provide his sales tax<br/>identification number, unless he uses a tax agent.

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :heavy_check_mark: | Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | :heavy_check_mark: | Tax number of the seller or sales tax identification number of the seller

### setDocumentPositionShipToAddress

```php
public function setDocumentPositionShipToAddress(
	?string $lineone = null,
	?string $linetwo = null,
	?string $linethree = null,
	?string $postcode = null,
	?string $city = null,
	?string $country = null,
	?string $subdivision = null
): \ZugferdDocumentBuilder {
}

```
Sets the postal address of the Ship-To party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | The main line in the product end users address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | Line 2 of the product end users address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | Line 3 of the product end users address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | Usual name of the city or municipality in which the product end users address is located
| country | string | :heavy_check_mark: | Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | string | :heavy_check_mark: | The product end users state

### setDocumentPositionShipToLegalOrganisation

```php
public function setDocumentPositionShipToLegalOrganisation(
	?string $legalorgid,
	?string $legalorgtype,
	?string $legalorgname
): \ZugferdDocumentBuilder {
}

```
Set legal organisation of the Ship-To party on item level

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | An identifier issued by an official registrar that identifies the<br/>party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to the buyer or seller party
| legalorgtype | string | :heavy_check_mark: | registration of the party. In particular, the following scheme codes are used: 0021 : SWIFT, 0088 : EAN,<br/>0060 : DUNS, 0177 : ODETTE
| legalorgname | string | :heavy_check_mark: | A name by which the party is known, if different from the party's name<br/>(also known as the company name)

### setDocumentPositionShipToContact

```php
public function setDocumentPositionShipToContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Set contact of the Ship-To party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | Detailed information on the party's email address

### addDocumentPositionShipToContact

```php
public function addDocumentPositionShipToContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Add an additional contact to the Ship-To party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | Detailed information on the party's email address

### setDocumentPositionUltimateShipTo

```php
public function setDocumentPositionUltimateShipTo(
	string $name,
	?string $id = null,
	?string $description = null
): \ZugferdDocumentBuilder {
}

```
Detailed information on the different end recipient

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | The name of the party to whom the goods are being delivered or for whom the services are being<br/>performed. Must be used if the recipient of the goods or services is not the same as the buyer.
| id | string | :heavy_check_mark: | An identifier for the party Multiple IDs can be assigned or specified. They can be differentiated<br/>by using different identification schemes. If no scheme is given, it should be known to the buyer<br/>and seller, e.g. a previously exchanged identifier assigned by the buyer or seller.
| description | string | :heavy_check_mark: | Further legal information that is relevant for the party

### addDocumentPositionUltimateShipToGlobalId

```php
public function addDocumentPositionUltimateShipToGlobalId(
	?string $globalID = null,
	?string $globalIDType = null
): \ZugferdDocumentBuilder {
}

```
Add a global id for the Ship-to Trade Party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | :heavy_check_mark: | Global identifier of the parfty
| globalIDType | string | :heavy_check_mark: | Type of global identification number, must be selected from the entries in<br/>the list published by the ISO / IEC 6523 Maintenance Agency.

### addDocumentPositionUltimateShipToTaxRegistration

```php
public function addDocumentPositionUltimateShipToTaxRegistration(
	?string $taxregtype = null,
	?string $taxregid = null
): \ZugferdDocumentBuilder {
}

```
Add Tax registration to Ship-To Trade party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | :heavy_check_mark: | Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | :heavy_check_mark: | Tax number of the seller or sales tax identification number of the seller

### setDocumentPositionUltimateShipToAddress

```php
public function setDocumentPositionUltimateShipToAddress(
	?string $lineone = null,
	?string $linetwo = null,
	?string $linethree = null,
	?string $postcode = null,
	?string $city = null,
	?string $country = null,
	?string $subdivision = null
): \ZugferdDocumentBuilder {
}

```
Sets the postal address of the Ship-To party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | :heavy_check_mark: | The main line in the party's address. This is usually the street name and house number or<br/>the post office box
| linetwo | string | :heavy_check_mark: | Line 2 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| linethree | string | :heavy_check_mark: | Line 3 of the party's address. This is an additional address line in an address that can be<br/>used to provide additional details in addition to the main line
| postcode | string | :heavy_check_mark: | Identifier for a group of properties, such as a zip code
| city | string | :heavy_check_mark: | Usual name of the city or municipality in which the party's address is located
| country | string | :heavy_check_mark: | Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| subdivision | string | :heavy_check_mark: | The party's state

### setDocumentPositionUltimateShipToLegalOrganisation

```php
public function setDocumentPositionUltimateShipToLegalOrganisation(
	?string $legalorgid,
	?string $legalorgtype,
	?string $legalorgname
): \ZugferdDocumentBuilder {
}

```
Set legal organisation of the Ship-To party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | :heavy_check_mark: | An identifier issued by an official registrar that identifies the<br/>party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,<br/>it should be known to the buyer or seller party
| legalorgtype | string | :heavy_check_mark: | The identifier for the identification scheme of the legal<br/>registration of the party. In particular, the following scheme codes are used: 0021 : SWIFT, 0088 : EAN,<br/>0060 : DUNS, 0177 : ODETTE
| legalorgname | string | :heavy_check_mark: | A name by which the party is known, if different from the party's name<br/>(also known as the company name)

### setDocumentPositionUltimateShipToContact

```php
public function setDocumentPositionUltimateShipToContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Set contact of the Ship-To party

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | Detailed information on the party's email address

### addDocumentPositionUltimateShipToContact

```php
public function addDocumentPositionUltimateShipToContact(
	?string $contactpersonname,
	?string $contactdepartmentname,
	?string $contactphoneno,
	?string $contactfaxno,
	?string $contactemailadd
): \ZugferdDocumentBuilder {
}

```
Add an additional contact of the Ship-To party. This is only supported in the<br/>EXTENDED profile

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | :heavy_check_mark: | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | :heavy_check_mark: | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | :heavy_check_mark: | Detailed information on the party's phone number
| contactfaxno | string | :heavy_check_mark: | Detailed information on the party's fax number
| contactemailadd | string | :heavy_check_mark: | Detailed information on the party's email address

### setDocumentPositionSupplyChainEvent

```php
public function setDocumentPositionSupplyChainEvent(?DateTime $date): \ZugferdDocumentBuilder
{
}

```
Detailed information on the actual delivery on item level

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| date | DateTime | :heavy_check_mark: |

### setDocumentPositionDespatchAdviceReferencedDocument

```php
public function setDocumentPositionDespatchAdviceReferencedDocument(
	string $issuerassignedid,
	?string $lineid = null,
	?DateTime $issueddate = null
): \ZugferdDocumentBuilder {
}

```
Detailed information on the associated shipping notification on item level

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :x: |
| lineid | string | :heavy_check_mark: |
| issueddate | DateTime | :heavy_check_mark: |

### setDocumentPositionReceivingAdviceReferencedDocument

```php
public function setDocumentPositionReceivingAdviceReferencedDocument(
	string $issuerassignedid,
	?string $lineid = null,
	?DateTime $issueddate = null
): \ZugferdDocumentBuilder {
}

```
Detailed information on the associated shipping notification on item level

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :x: |
| lineid | string | :heavy_check_mark: |
| issueddate | DateTime | :heavy_check_mark: |

### setDocumentPositionDeliveryNoteReferencedDocument

```php
public function setDocumentPositionDeliveryNoteReferencedDocument(
	string $issuerassignedid,
	?string $lineid = null,
	?DateTime $issueddate = null
): \ZugferdDocumentBuilder {
}

```
Detailed information on the associated delivery note on item level

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | :x: |
| lineid | string | :heavy_check_mark: |
| issueddate | DateTime | :heavy_check_mark: |

### addDocumentPositionTax

```php
public function addDocumentPositionTax(
	string $categoryCode,
	string $typeCode,
	?float $rateApplicablePercent,
	?float $calculatedAmount = null,
	?string $exemptionReason = null,
	?string $exemptionReasonCode = null
): \ZugferdDocumentBuilder {
}

```
Add information about the sales tax that applies to the goods and services invoiced<br/>in the relevant invoice line

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | :x: | __BT-151, From BASIC__ Coded description of a sales tax category<br/>The following entries from UNTDID 5305 are used (details in brackets):<br/>- Standard rate (sales tax is due according to the normal procedure)<br/>- Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/>- Tax exempt (USt./IGIC/IPSI)<br/>- Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/>- VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/>- Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/>- Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/>- Canary Islands general indirect tax (IGIC tax applies)<br/>- IPSI (tax for Ceuta / Melilla) applies.<br/><br/>The codes for the VAT category are as follows:<br/>- S = sales tax is due at the normal rate<br/>- Z = goods to be taxed according to the zero rate<br/>- E = tax exempt<br/>- AE = reversal of tax liability<br/>- K = VAT is not shown for intra-community deliveries<br/>- G = tax not levied due to export outside the EU<br/>- O = Outside the tax scope<br/>- L = IGIC (Canary Islands)<br/>- M = IPSI (Ceuta / Melilla)
| typeCode | string | :x: | __BT-151-0, From BASIC__ In EN 16931 only the tax type “sales tax” with the code “VAT” is supported. Should other types of tax be specified, such as an insurance tax or a mineral oil tax the EXTENDED profile must be used. The code for the tax type must then be taken from the code list UNTDID 5153.
| rateApplicablePercent | float | :heavy_check_mark: | __BT-152, From BASIC__ The VAT rate applicable to the item invoiced and expressed as a percentage. Note: The code of the sales tax category and the category-specific sales tax rate  must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)
| calculatedAmount | float | :heavy_check_mark: |  Tax amount. Information only for taxes that are not VAT.
| exemptionReason | string | :heavy_check_mark: |  Reason for tax exemption (free text)
| exemptionReasonCode | string | :heavy_check_mark: |  Reason given in code form for the exemption of the amount from VAT. Note: Code list issued and maintained by the Connecting Europe Facility.

### setDocumentPositionBillingPeriod

```php
public function setDocumentPositionBillingPeriod(?DateTime $startdate, ?DateTime $endDate): \ZugferdDocumentBuilder
{
}

```
Set information about the period relevant for the invoice item.

Note: Also known as the invoice line delivery period.

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| startdate | DateTime | :heavy_check_mark: | __BT-134, From BASIC__ Start of the billing period
| endDate | DateTime | :heavy_check_mark: | __BT-135, From BASIC__ End of the billing period

### addDocumentPositionAllowanceCharge

```php
public function addDocumentPositionAllowanceCharge(
	float $actualAmount,
	bool $isCharge,
	?float $calculationPercent = null,
	?float $basisAmount = null,
	?string $reasonCode = null,
	?string $reason = null
): \ZugferdDocumentBuilder {
}

```
Add surcharges and discounts on position level

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | :x: | __BT-136/BT-141, From BASIC__ The surcharge/discount amount excluding sales tax
| isCharge | bool | :x: | __BT-27-1/BT-28-1, From BASIC__ (true for BT-/ and false for /BT-) Switch that indicates whether the following data refer to an allowance or a discount,<br/>true means that
| calculationPercent | float | :heavy_check_mark: | __BT-??, From BASIC__ The percentage that may be used in conjunction with the base invoice line discount amount to calculate the invoice line discount amount
| basisAmount | float | :heavy_check_mark: | __BT-??, From BASIC__ The base amount that may be used in conjunction with the invoice line discount percentage to calculate the invoice line discount amount
| reasonCode | string | :heavy_check_mark: | __BT-140/BT-145, From BASIC__ The reason given as a code for the invoice line discount<br/>__Notes__<br/>- Use entries from the UNTDID 5189 code list (discounts) or the UNTDID 7161 code list<br/>(surcharges). The invoice line discount reason code and the invoice line discount reason must<br/>match.<br/>- In the case of a discount, the code list UNTDID 5189 must be used.<br/>- In the event of a surcharge, the code list UNTDID 7161 must be used.<br/><br/>In particular, the following codes can be used:<br/>- AA = Advertising<br/>- ABL = Additional packaging<br/>- ADR = Other services<br/>- ADT = Pick-up<br/>- FC = Freight service<br/>- FI = Financing<br/>- LA = Labelling<br/><br/>Include PEPPOL subset:<br/>- 41 - Bonus for works ahead of schedule<br/>- 42 - Other bonus<br/>- 60 - Manufacturer’s consumer discount<br/>- 62 - Due to military status<br/>- 63 - Due to work accident<br/>- 64 - Special agreement<br/>- 65 - Production error discount<br/>- 66 - New outlet discount<br/>- 67 - Sample discount<br/>- 68 - End-of-range discount<br/>- 70 - Incoterm discount<br/>- 71 - Point of sales threshold allowance<br/>- 88 - Material surcharge/deduction<br/>- 95 - Discount<br/>- 100 - Special rebate<br/>- 102 - Fixed long term<br/>- 103 - Temporary<br/>- 104 - Standard<br/>- 105 - Yearly turnover<br/><br/>Codelists: UNTDID 7161 (Complete list), UNTDID 5189 (Restricted)
| reason | string | :heavy_check_mark: | __BT-139/BT-144, From BASIC__ The reason given in text form for the invoice item discount/surcharge<br/>__Notes__<br/>- The invoice line discount reason code (BT--140) and the invoice line discount reason<br/>(BT--139) must show the same allowance type.<br/>- Each line item discount (BG-27) must include a corresponding line discount reason<br/>(BT--139) or an appropriate line discount reason code (BT--140), or both.<br/>- The code for the reason for the charge at the invoice line level (BT--145) and the<br/>reason for the invoice line discount (BT--144) must show the same discount type

### setDocumentPositionLineSummation

```php
public function setDocumentPositionLineSummation(
	float $lineTotalAmount,
	?float $totalAllowanceChargeAmount = null
): \ZugferdDocumentBuilder {
}

```
Set information on item totals

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineTotalAmount | float | :x: | __BT-131, From BASIC__ The total amount of the invoice item.<br/>__Note:__ This is the "net" amount, that is, excluding sales tax, but including all surcharges and discounts applicable to the item level, as well as other taxes.
| totalAllowanceChargeAmount | float | :heavy_check_mark: |  Total amount of item surcharges and discounts

### addDocumentPositionReceivableSpecifiedTradeAccountingAccount

```php
public function addDocumentPositionReceivableSpecifiedTradeAccountingAccount(
	string $id,
	?string $typeCode
): \ZugferdDocumentBuilder {
}

```
Add an AccountingAccount on item level<br/>Detailinformationen zur Buchungsreferenz

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | __BT-133, From COMFORT__ Posting reference of the byuer. If required, this reference shall be provided by the Buyer to the Seller prior to the issuing of the Invoice.
| typeCode | string | :heavy_check_mark: | __BT-X-99, From EXTENDED__ Type of the posting reference<br/>Allowed values:<br/>- 1 Financial<br/>- 2 Subsidiary<br/>- 3 Budget<br/>- 4 Cost Accounting<br/>- 5 Payable<br/>- 6 Job Cose Accounting

### getProfileId

```php
public function getProfileId(): int
{
}

```
Returns the selected profile id


### getProfileDefinition

```php
public function getProfileDefinition(): array
{
}

```
Returns the profile definition


### getProfileDefinitionParameter

```php
public function getProfileDefinitionParameter(string $parameterName): mixed
{
}

```
Get a parameter from profile definition

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| parameterName | string | :x: |

### deserialize

```php
public function deserialize(mixed $xmlContent): \horstoeko\zugferd\entities\basic\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\basicwl\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\en16931\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\extended\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\minimum\rsm\CrossIndustryInvoice
{
}

```
Deserialize XML content to internal invoice object

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmlContent | mixed | :x: |

### serializeAsXml

```php
public function serializeAsXml(): string
{
}

```
Serialize internal invoice object as XML


### serializeAsJson

```php
public function serializeAsJson(): string
{
}

```
Serialize internal invoice object as JSON

