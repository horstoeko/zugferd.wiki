## Summary

Class representing the base class of all document descriptors.

Creating them in a simple and common way in EN16931 profile<br/>This class is slightly inspired by the invoicedescriptor of the<br/>__https://github.com/stephanstapel/ZUGFeRD-csharp__ project<br/><br/>This class contains only basic functionality

## Methods

### doCreateNew <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Creates a new ZugferdDocumentBuilder with profile EN16931_

#### Signature

```php
public static function doCreateNew(): \ZugferdQuickDescriptor
{
}

```

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doCreateInvoice

#### Summary

_Create a new invoice_

#### Signature

```php
public function doCreateInvoice(
  string $invoiceNo,
  DateTime $invoiceDate,
  string $currency,
  ?string $invoiceNoReferenceq = null,
): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| invoiceNo | string | :x: | <br/>The document no issued by the seller
| invoiceDate | DateTime | :x: | <br/>The date when the document was issued by the seller
| currency | string | :x: | <br/>The code for the invoice currency
| invoiceNoReferenceq | string | :heavy_check_mark: | <br/>Intended use for payment. If null the number of the invoice is used

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doCreateCreditMemo

#### Summary

_Create a new credit memo_

#### Signature

```php
public function doCreateCreditMemo(
  string $creditMemoNo,
  DateTime $invoiceDate,
  string $currency,
  string $creditMemoNoReference = '',
): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| creditMemoNo | string | :x: | <br/>The document no issued by the seller
| invoiceDate | DateTime | :x: | <br/>The date when the document was issued by the seller
| currency | string | :x: | <br/>The code for the invoice currency
| creditMemoNoReference | string | :x: | <br/>Intended use for refund. If null the number of the credit memo is used

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetPaymentTerms

#### Summary

_Add a payment term_

#### Signature

```php
public function doSetPaymentTerms(string $description, ?DateTime $dueDate = null): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | :x: | <br/>A text description of the payment terms that apply to the payment amount due (including a<br/>description of possible penalties). Note: This element can contain multiple lines and<br/>multiple conditions.
| dueDate | DateTime | :heavy_check_mark: | <br/>The date by which payment is due Note: The payment due date reflects the net payment due<br/>date. In the case of partial payments, this indicates the first due date of a net payment.<br/>The corresponding description of more complex payment terms can be given in BT-20.

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetPaymentMeansForDebitTransfer

#### Summary

_Set payment means to "direct debit"_

_If $isSEPA is true code __31__ wil be useed for payment means code.<br/>If $isSEPA is false code __59__ wil be useed for payment means code._

#### Signature

```php
public function doSetPaymentMeansForDebitTransfer(bool $isSEPA, string $buyerIban): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| isSEPA | bool | :x: | <br/>Is it a SEPA transaction or not
| buyerIban | string | :x: | <br/>Direct debit: ID of the account to be debited

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetPaymentMeansForCreditTransfer

#### Summary

_Set payment means to "credit transfer"_

_If $isSEPA is true code __58__ wil be useed for payment means code.<br/>If $isSEPA is false code __30__ wil be useed for payment means code._

#### Signature

```php
public function doSetPaymentMeansForCreditTransfer(
  bool $isSEPA,
  string $payeeIban,
  ?string $payeeAccountName = null,
  ?string $payeePropId = null,
  ?string $payeeBic = null,
): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| isSEPA | bool | :x: | <br/>Is it a SEPA transaction or not
| payeeIban | string | :x: | <br/>Transfer: A unique identifier for the financial account held with a payment service provider to which<br/>the payment should be made, e.g. Use an IBAN (in the case of a SEPA payment) for a national ProprietaryID<br/>account number
| payeeAccountName | string | :heavy_check_mark: | <br/>The name of the payment account held with a payment service provider to which the payment should be made.<br/>Information only required if different from the name of the payee / seller
| payeePropId | string | :heavy_check_mark: | <br/>National account number (not for SEPA)
| payeeBic | string | :heavy_check_mark: | <br/>Seller's banking institution, An identifier for the payment service provider with whom the payment account<br/>is managed, such as the BIC or a national bank code, if required. No identification scheme is to be used.

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetPaymentMeansForBankCard

#### Summary

_Set payment means to "Bank Card"_

#### Signature

```php
public function doSetPaymentMeansForBankCard(
  string $cardType,
  string $cardId,
  string $cardHolderName,
): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| cardType | string | :x: | <br/>The type of the card
| cardId | string | :x: | <br/>The primary account number (PAN) to which the card used for payment belongs. In accordance with card<br/>payment security standards, an invoice should never contain a full payment card master account number.<br/>The following specification of the PCI Security Standards Council currently applies: The first 6 and<br/>last 4 digits at most are to be displayed
| cardHolderName | string | :x: | <br/>Name of the payment card holder

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetPaymentMeansForCreditCard

#### Summary

_Set payment means to "Credit Card"_

#### Signature

```php
public function doSetPaymentMeansForCreditCard(
  string $cardType,
  string $cardId,
  string $cardHolderName,
): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| cardType | string | :x: | <br/>The type of the card
| cardId | string | :x: | <br/>The primary account number (PAN) to which the card used for payment belongs. In accordance with card<br/>payment security standards, an invoice should never contain a full payment card master account number.<br/>The following specification of the PCI Security Standards Council currently applies: The first 6 and<br/>last 4 digits at most are to be displayed
| cardHolderName | string | :x: | <br/>Name of the payment card holder

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetPaymentMeansForDebitCard

#### Summary

_Set payment means to "Debit Card"_

#### Signature

```php
public function doSetPaymentMeansForDebitCard(
  string $cardType,
  string $cardId,
  string $cardHolderName,
): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| cardType | string | :x: | <br/>The type of the card
| cardId | string | :x: | <br/>The primary account number (PAN) to which the card used for payment belongs. In accordance with card<br/>payment security standards, an invoice should never contain a full payment card master account number.<br/>The following specification of the PCI Security Standards Council currently applies: The first 6 and<br/>last 4 digits at most are to be displayed
| cardHolderName | string | :x: | <br/>Name of the payment card holder

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doAddNote

#### Summary

_Add note to the document_

#### Signature

```php
public function doAddNote(
  string $note,
  ?string $subjectCode = null,
  ?string $contentCode = null,
): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| note | string | :x: | <br/>Free text on the invoice
| subjectCode | string | :heavy_check_mark: | <br/>Code to qualify the free text for the invoice
| contentCode | string | :heavy_check_mark: | <br/>Free text at document level

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetBuyerOrderReferenceDocument

#### Summary

_Set details of the related buyer order_

#### Signature

```php
public function doSetBuyerOrderReferenceDocument(string $orderNo, DateTime $orderDate): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| orderNo | string | :x: | <br/>An identifier issued by the buyer for a referenced order (order number)
| orderDate | DateTime | :x: | <br/>Date of order

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doAddAdditionalReferencedDocument

#### Summary

_Set information about billing documents that provide evidence of claims made in the bill_

___Notes__<br/>- The documents justifying the invoice can be used to reference a document number, which should be<br/>  known to the recipient, as well as an external document (referenced by a URL) or an embedded document (such<br/>  as a timesheet as a PDF file). The option of linking to an external document is e.g. required when it comes<br/>  to large attachments and / or sensitive information, e.g. for personal services, which must be separated<br/>  from the bill<br/>- Use ZugferdDocumentReader::firstDocumentAdditionalReferencedDocument and<br/>  ZugferdDocumentReader::nextDocumentAdditionalReferencedDocument to seek between multiple additional referenced<br/>  documents_

#### Signature

```php
public function doAddAdditionalReferencedDocument(
  string $issuerAssignedID,
  ?DateTime $issueDateTime = null,
  ?string $typeCode = null,
  ?string $name = null,
  ?string $referenceTypeCode = null,
  ?string $filename = null,
): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedID | string | :x: | <br/>The identifier of the tender or lot to which the invoice relates, or an identifier specified by the seller for<br/>an object on which the invoice is based, or an identifier of the document on which the invoice is based.
| issueDateTime | DateTime | :heavy_check_mark: | <br/>Document date
| typeCode | string | :heavy_check_mark: | <br/>Type of referenced document (See codelist UNTDID 1001)<br/> - Code 916 "reference paper" is used to reference the identification of the document on which the invoice is based<br/> - Code 50 "Price / sales catalog response" is used to reference the tender or the lot<br/> - Code 130 "invoice data sheet" is used to reference an identifier for an object specified by the seller.
| name | string | :heavy_check_mark: | <br/>A description of the document, e.g. Hourly billing, usage or consumption report, etc.
| referenceTypeCode | string | :heavy_check_mark: | <br/>The identifier for the identification scheme of the identifier of the item invoiced. If it is not clear to the<br/>recipient which scheme is used for the identifier, an identifier of the scheme should be used, which must be selected<br/>from UNTDID 1153 in accordance with the code list entries.
| filename | string | :heavy_check_mark: | <br/>Contains a file name of an attachment document embedded as a binary object

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetDeliveryNoteReferenceDocument

#### Summary

_Set detailed information on the associated delivery note_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function doSetDeliveryNoteReferenceDocument(
  string $deliveryNoteNo,
  DateTime $deliveryNoteDate,
): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| deliveryNoteNo | string | :x: | <br/>Delivery receipt number
| deliveryNoteDate | DateTime | :x: | <br/>Delivery receipt date

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetInvoiceReferencedDocument

#### Summary

_Set a Reference to the previous invoice_

___Note__: To be used if:<br/>- a previous invoice is corrected<br/>- reference is made to previous partial invoices from a final invoice<br/>- Reference is made to previous invoices for advance payments from a final invoice_

#### Signature

```php
public function doSetInvoiceReferencedDocument(string $id, ?DateTime $issueDateTime = null): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | <br/>Number of the previous invoice
| issueDateTime | DateTime | :heavy_check_mark: | <br/>Date of the previous invoice

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetSpecifiedProcuringProject

#### Summary

_Set Details of a project reference_

#### Signature

```php
public function doSetSpecifiedProcuringProject(string $id, string $name): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | <br/>Project Data
| name | string | :x: | <br/>Project Name

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetSupplyChainEvent

#### Summary

_Set detailed information on the actual delivery_

#### Signature

```php
public function doSetSupplyChainEvent(?DateTime $date): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| date | DateTime | :heavy_check_mark: | __BT-72, From BASIC WL__ Actual delivery time

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetBuyer

#### Summary

_Detailed information about the buyer (service recipient)_

#### Signature

```php
public function doSetBuyer(
  string $name,
  string $postcode,
  string $city,
  string $street,
  string $country,
  ?string $buyerReference = null,
  ?string $id = null,
  ?string $globalID = null,
  ?string $globalIDscheme = null,
): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | <br/>The full name of the buyer
| postcode | string | :x: | <br/>Identifier for a group of properties, such as a zip code
| city | string | :x: | <br/>Usual name of the city or municipality in which the buyers address is located
| street | string | :x: | <br/>The main line in the buyers address. This is usually the street name and house number or<br/>the post office box
| country | string | :x: | <br/>Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| buyerReference | string | :heavy_check_mark: | <br/>An identifier assigned by the buyer and used for internal routing
| id | string | :heavy_check_mark: | <br/>An identifier of the buyer. In many systems, buyer identification is key information. Multiple buyer IDs can be<br/>assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given,<br/>it should be known to the buyer and buyer, e.g. a previously exchanged, seller-assigned identifier of the buyer
| globalID | string | :heavy_check_mark: | <br/>The buyers's identifier identification scheme is an identifier uniquely assigned to a buyer by a<br/>global registration organization.
| globalIDscheme | string | :heavy_check_mark: | <br/>If the identifier is used for the identification scheme, it must be selected from the entries in<br/>the list published by the ISO / IEC 6523 Maintenance Agency.

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetBuyerContact

#### Summary

_Set contact of the buyer party_

#### Signature

```php
public function doSetBuyerContact(
  string $name,
  ?string $orgunit = null,
  ?string $emailAddress = null,
  ?string $phoneno = null,
  ?string $faxno = null,
): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | <br/>Contact point for a legal entity, such as a personal name of the contact person
| orgunit | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a name of the department or office
| emailAddress | string | :heavy_check_mark: | <br/>Detailed information on the buyer's phone number
| phoneno | string | :heavy_check_mark: | <br/>Detailed information on the buyer's phone number
| faxno | string | :heavy_check_mark: | <br/>Detailed information on the buyer's fax number

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doAddBuyerTaxRegistration

#### Summary

_Add detailed information on the buyers's tax information_

_The local identification (defined by the buyer's address) of the buyer for tax purposes or a reference that enables the buyer<br/>to indicate his reporting status for tax purposes The sales tax identification number of the buyer<br/>Note: This information may affect how the buyer the invoice settled (such as in relation to social security contributions). So<br/>e.g. In some countries, if the buyer is not reported for tax, the buyer will withhold the tax amount and pay it on behalf of the<br/>buyer. Sales tax number with a prefixed country code. A supplier registered as subject to VAT must provide his sales tax<br/>identification number, unless he uses a tax agent._

#### Signature

```php
public function doAddBuyerTaxRegistration(string $no, string $schemeID): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| no | string | :x: | <br/>Tax number of the buyers
| schemeID | string | :x: | <br/>Tax number of the buyers or sales tax identification number of the (FC = Tax number, VA = Sales tax number)

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetBuyerElectronicCommunication

#### Summary

_Set Buyers electronic communication information_

#### Signature

```php
public function doSetBuyerElectronicCommunication(string $uri, string $uriScheme = 'EM'): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uri | string | :x: |
| uriScheme | string | :x: |

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetSeller

#### Summary

_Detailed information about the seller (=service provider)_

#### Signature

```php
public function doSetSeller(
  string $name,
  string $postcode,
  string $city,
  string $street,
  string $country,
  ?string $id = null,
  ?string $globalID = null,
  ?string $globalIDscheme = null,
): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | <br/>The full formal name under which the seller is registered in the<br/>National Register of Legal Entities, Taxable Person or otherwise acting as person(s)
| postcode | string | :x: | <br/>Identifier for a group of properties, such as a zip code
| city | string | :x: | <br/>Usual name of the city or municipality in which the seller's address is located
| street | string | :x: | <br/>The main line in the sellers address. This is usually the street name and house number or<br/>the post office box
| country | string | :x: | <br/>Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax<br/>is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the<br/>representation of names of countries and their subdivisions”
| id | string | :heavy_check_mark: | <br/>An identifier of the seller. In many systems, seller identification<br/>is key information. Multiple seller IDs can be assigned or specified. They can be differentiated<br/>by using different identification schemes. If no scheme is given, it should be known to the buyer<br/>and seller, e.g. a previously exchanged, buyer-assigned identifier of the seller
| globalID | string | :heavy_check_mark: | <br/>The seller's identifier identification scheme is an identifier uniquely assigned to a seller by a<br/>global registration organization.
| globalIDscheme | string | :heavy_check_mark: | <br/>If the identifier is used for the identification scheme, it must be selected from the entries in<br/>the list published by the ISO / IEC 6523 Maintenance Agency.

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetSellerContact

#### Summary

_Set contact of the seller party_

#### Signature

```php
public function doSetSellerContact(
  string $name,
  ?string $orgunit = null,
  ?string $emailAddress = null,
  ?string $phoneno = null,
  ?string $faxno = null,
): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | <br/>Contact point for a legal entity, such as a personal name of the contact person
| orgunit | string | :heavy_check_mark: | <br/>Contact point for a legal entity, such as a name of the department or office
| emailAddress | string | :heavy_check_mark: | <br/>Detailed information on the seller's phone number
| phoneno | string | :heavy_check_mark: | <br/>Detailed information on the seller's phone number
| faxno | string | :heavy_check_mark: | <br/>Detailed information on the seller's fax number

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doAddSellerTaxRegistration

#### Summary

_Add detailed information on the seller's tax information_

_The local identification (defined by the seller's address) of the seller for tax purposes or a reference that enables the seller<br/>to indicate his reporting status for tax purposes The sales tax identification number of the seller<br/>Note: This information may affect how the buyer the invoice settled (such as in relation to social security contributions). So<br/>e.g. In some countries, if the seller is not reported for tax, the buyer will withhold the tax amount and pay it on behalf of the<br/>seller. Sales tax number with a prefixed country code. A supplier registered as subject to VAT must provide his sales tax<br/>identification number, unless he uses a tax agent._

#### Signature

```php
public function doAddSellerTaxRegistration(string $no, string $schemeID): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| no | string | :x: | <br/>Tax number of the seller
| schemeID | string | :x: | <br/>Tax number of the seller or sales tax identification number of the (FC = Tax number, VA = Sales tax number)

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetSellerElectronicCommunication

#### Summary

_Set Sellers electronic communication information_

#### Signature

```php
public function doSetSellerElectronicCommunication(string $uri, string $uriScheme = 'EM'): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uri | string | :x: |
| uriScheme | string | :x: |

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doAddTradeLineCommentItem

#### Summary

_Add a new text position_

#### Signature

```php
public function doAddTradeLineCommentItem(string $lineId, string $comment): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineId | string | :x: | <br/>A unique identifier for the relevant item within the invoice (item number)
| comment | string | :x: | <br/>A free text that contains unstructured information that is relevant to the invoice item

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doAddTradeLineItem

#### Summary

_Adds a new position (line) to document_

#### Signature

```php
public function doAddTradeLineItem(
  string $lineId,
  string $productName,
  float $unitPrice,
  float $quantity,
  string $unitCode,
  float $allowanceChargeAmount,
  string $allowanceChargeReason,
  string $taxCategoryCode,
  string $taxTypeCode,
  float $taxPercent,
): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineId | string | :x: | <br/>A unique identifier for the relevant item within the invoice (item number)
| productName | string | :x: | <br/>A name of the item (item name)
| unitPrice | float | :x: | <br/>Net price of the item
| quantity | float | :x: | <br/>The quantity of individual items (goods or services) billed in the relevant line
| unitCode | string | :x: | <br/>The unit of measure applicable to the amount billed. Note: The unit of measurement must be taken from the<br/>lists from UN / ECE Recommendation No. 20 "Codes for Units of Measure Used in International Trade" and<br/>UN / ECE Recommendation No. 21 "Codes for Passengers, Types of Cargo, Packages and Packaging Materials<br/>(with Complementary Codes for Package Names)" using the UN / ECE Rec No. 20 Intro 2.a) can be selected.<br/>It should be noted that in most cases it is not necessary for buyers and sellers to fully implement these<br/>lists in their software. Sellers only need to support the entities necessary for their goods and services;<br/>Buyers only need to verify that the units used in the invoice match those in other documents (such as in<br/>Contracts, catalogs, orders and shipping notifications) match the units used.
| allowanceChargeAmount | float | :x: | <br/>The surcharge/discount amount excluding sales tax. If negative then its an allowance, if positive then<br/>it's a charge
| allowanceChargeReason | string | :x: | <br/>The reason given in text form for the invoice item discount/surcharge
| taxCategoryCode | string | :x: | <br/>Coded description of a sales tax category<br/><br/>The following entries from UNTDID 5305 are used (details in brackets):<br/> - Standard rate (sales tax is due according to the normal procedure)<br/> - Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/> - Tax exempt (USt./IGIC/IPSI)<br/> - Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/> - VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/> - Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/> - Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/> - Canary Islands general indirect tax (IGIC tax applies)<br/> - IPSI (tax for Ceuta / Melilla) applies.<br/><br/>The codes for the VAT category are as follows:<br/> - S = sales tax is due at the normal rate<br/> - Z = goods to be taxed according to the zero rate<br/> - E = tax exempt<br/> - AE = reversal of tax liability<br/> - K = VAT is not shown for intra-community deliveries<br/> - G = tax not levied due to export outside the EU<br/> - O = Outside the tax scope<br/> - L = IGIC (Canary Islands)<br/> - M = IPSI (Ceuta / Melilla)
| taxTypeCode | string | :x: | <br/>In EN 16931 only the tax type “sales tax” with the code “VAT” is supported. Should other types of tax be<br/>specified, such as an insurance tax or a mineral oil tax the EXTENDED profile must be used. The code for<br/>the tax type must then be taken from the code list UNTDID 5153.
| taxPercent | float | :x: | <br/>The VAT rate applicable to the item invoiced and expressed as a percentage. Note: The code of the sales<br/>tax category and the category-specific sales tax rate  must correspond to one another. The value to be<br/>given is the percentage. For example, the value 20 is given for 20% (and not 0.2)

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetDocumentPositionNote

#### Summary

_Add detailed information on the free text on the position_

#### Signature

```php
public function doSetDocumentPositionNote(string $content): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| content | string | :x: | <br/>A free text that contains unstructured information that is relevant to the invoice item

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doAddTradeLineItemWithSurcharge

#### Summary

_Adds a new position (line) to document with a surcharge amount_

#### Signature

```php
public function doAddTradeLineItemWithSurcharge(
  string $lineId,
  string $productName,
  float $unitPrice,
  float $chargeAmount,
  string $chargeReason,
  float $quantity,
  string $unitCode,
  string $taxCategoryCode,
  string $taxTypeCode,
  float $taxPercent,
): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineId | string | :x: | <br/>A unique identifier for the relevant item within the invoice (item number)
| productName | string | :x: | <br/>A name of the item (item name)
| unitPrice | float | :x: | <br/>Net price of the item
| chargeAmount | float | :x: | <br/>The surcharge amount excluding sales tax
| chargeReason | string | :x: | <br/>The reason given in text form for the invoice item discount/surcharge
| quantity | float | :x: | <br/>The quantity of individual items (goods or services) billed in the relevant line
| unitCode | string | :x: | <br/>The unit of measure applicable to the amount billed. Note: The unit of measurement must be taken from the<br/>lists from UN / ECE Recommendation No. 20 "Codes for Units of Measure Used in International Trade" and<br/>UN / ECE Recommendation No. 21 "Codes for Passengers, Types of Cargo, Packages and Packaging Materials<br/>(with Complementary Codes for Package Names)" using the UN / ECE Rec No. 20 Intro 2.a) can be selected.<br/>It should be noted that in most cases it is not necessary for buyers and sellers to fully implement these<br/>lists in their software. Sellers only need to support the entities necessary for their goods and services;<br/>Buyers only need to verify that the units used in the invoice match those in other documents (such as in<br/>Contracts, catalogs, orders and shipping notifications) match the units used.
| taxCategoryCode | string | :x: | <br/>Coded description of a sales tax category<br/><br/>The following entries from UNTDID 5305 are used (details in brackets):<br/> - Standard rate (sales tax is due according to the normal procedure)<br/> - Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/> - Tax exempt (USt./IGIC/IPSI)<br/> - Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/> - VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/> - Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/> - Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/> - Canary Islands general indirect tax (IGIC tax applies)<br/> - IPSI (tax for Ceuta / Melilla) applies.<br/><br/>The codes for the VAT category are as follows:<br/> - S = sales tax is due at the normal rate<br/> - Z = goods to be taxed according to the zero rate<br/> - E = tax exempt<br/> - AE = reversal of tax liability<br/> - K = VAT is not shown for intra-community deliveries<br/> - G = tax not levied due to export outside the EU<br/> - O = Outside the tax scope<br/> - L = IGIC (Canary Islands)<br/> - M = IPSI (Ceuta / Melilla)
| taxTypeCode | string | :x: | <br/>In EN 16931 only the tax type “sales tax” with the code “VAT” is supported. Should other types of tax be<br/>specified, such as an insurance tax or a mineral oil tax the EXTENDED profile must be used. The code for<br/>the tax type must then be taken from the code list UNTDID 5153.
| taxPercent | float | :x: | <br/>The VAT rate applicable to the item invoiced and expressed as a percentage. Note: The code of the sales<br/>tax category and the category-specific sales tax rate  must correspond to one another. The value to be<br/>given is the percentage. For example, the value 20 is given for 20% (and not 0.2)

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doAddTradeLineItemWithDiscount

#### Summary

_Adds a new position (line) to document with a surcharge amount_

#### Signature

```php
public function doAddTradeLineItemWithDiscount(
  string $lineId,
  string $productName,
  float $unitPrice,
  float $discountAmount,
  string $discountReason,
  float $quantity,
  string $unitCode,
  string $taxCategoryCode,
  string $taxTypeCode,
  float $taxPercent,
): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineId | string | :x: | <br/>A unique identifier for the relevant item within the invoice (item number)
| productName | string | :x: | <br/>A name of the item (item name)
| unitPrice | float | :x: | <br/>Net price of the item
| discountAmount | float | :x: | <br/>The discount amount excluding sales tax
| discountReason | string | :x: | <br/>The reason given in text form for the invoice item discount/surcharge
| quantity | float | :x: | <br/>The quantity of individual items (goods or services) billed in the relevant line
| unitCode | string | :x: | <br/>The unit of measure applicable to the amount billed. Note: The unit of measurement must be taken from the<br/>lists from UN / ECE Recommendation No. 20 "Codes for Units of Measure Used in International Trade" and<br/>UN / ECE Recommendation No. 21 "Codes for Passengers, Types of Cargo, Packages and Packaging Materials<br/>(with Complementary Codes for Package Names)" using the UN / ECE Rec No. 20 Intro 2.a) can be selected.<br/>It should be noted that in most cases it is not necessary for buyers and sellers to fully implement these<br/>lists in their software. Sellers only need to support the entities necessary for their goods and services;<br/>Buyers only need to verify that the units used in the invoice match those in other documents (such as in<br/>Contracts, catalogs, orders and shipping notifications) match the units used.
| taxCategoryCode | string | :x: | <br/>Coded description of a sales tax category<br/><br/>The following entries from UNTDID 5305 are used (details in brackets):<br/> - Standard rate (sales tax is due according to the normal procedure)<br/> - Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/> - Tax exempt (USt./IGIC/IPSI)<br/> - Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/> - VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/> - Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/> - Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/> - Canary Islands general indirect tax (IGIC tax applies)<br/> - IPSI (tax for Ceuta / Melilla) applies.<br/><br/>The codes for the VAT category are as follows:<br/> - S = sales tax is due at the normal rate<br/> - Z = goods to be taxed according to the zero rate<br/> - E = tax exempt<br/> - AE = reversal of tax liability<br/> - K = VAT is not shown for intra-community deliveries<br/> - G = tax not levied due to export outside the EU<br/> - O = Outside the tax scope<br/> - L = IGIC (Canary Islands)<br/> - M = IPSI (Ceuta / Melilla)
| taxTypeCode | string | :x: | <br/>In EN 16931 only the tax type “sales tax” with the code “VAT” is supported. Should other types of tax be<br/>specified, such as an insurance tax or a mineral oil tax the EXTENDED profile must be used. The code for<br/>the tax type must then be taken from the code list UNTDID 5153.
| taxPercent | float | :x: | <br/>The VAT rate applicable to the item invoiced and expressed as a percentage. Note: The code of the sales<br/>tax category and the category-specific sales tax rate  must correspond to one another. The value to be<br/>given is the percentage. For example, the value 20 is given for 20% (and not 0.2)

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doAddLogisticsServiceCharge

#### Summary

_Add a logistical service fees (On document level)_

___Notes__<br/>- This is only available in the EXTENDED profile_

#### Signature

```php
public function doAddLogisticsServiceCharge(
  float $amount,
  string $description,
  string $taxTypeCode,
  string $taxCategoryCode,
  float $taxPercent,
): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| amount | float | :x: | <br/>Amount of the service fee
| description | string | :x: | <br/>Identification of the service fee
| taxTypeCode | string | :x: | <br/>Coded description of a sales tax category. Note: Fixed value = "VAT"
| taxCategoryCode | string | :x: | <br/>Coded description of a sales tax category<br/><br/>The following entries from UNTDID 5305 are used (details in brackets):<br/> - Standard rate (sales tax is due according to the normal procedure)<br/> - Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/> - Tax exempt (USt./IGIC/IPSI)<br/> - Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/> - VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/> - Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/> - Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/> - Canary Islands general indirect tax (IGIC tax applies)<br/> - IPSI (tax for Ceuta / Melilla) applies.<br/><br/>The codes for the VAT category are as follows:<br/> - S = sales tax is due at the normal rate<br/> - Z = goods to be taxed according to the zero rate<br/> - E = tax exempt<br/> - AE = reversal of tax liability<br/> - K = VAT is not shown for intra-community deliveries<br/> - G = tax not levied due to export outside the EU<br/> - O = Outside the tax scope<br/> - L = IGIC (Canary Islands)<br/> - M = IPSI (Ceuta / Melilla)
| taxPercent | float | :x: | <br/>The sales tax rate, expressed as the percentage applicable to the sales tax category in<br/>question. Note: The code of the sales tax category and the category-specific sales tax rate<br/>must correspond to one another. The value to be given is the percentage. For example, the<br/>value 20 is given for 20% (and not 0.2)

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doAddTradeAllowanceCharge

#### Summary

_Add information about surcharges and charges applicable to the bill as a whole, Deductions,<br/>such as for withheld taxes may also be specified in this group_

#### Signature

```php
public function doAddTradeAllowanceCharge(
  float $actualAmount,
  string $reason,
  string $taxCategoryCode,
  string $taxTypeCode,
  float $taxPercent,
): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | :x: | <br/>Amount of the surcharge or discount at document level
| reason | string | :x: |
| taxCategoryCode | string | :x: |
| taxTypeCode | string | :x: |
| taxPercent | float | :x: |

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doAddApplicableTradeTax

#### Summary

_Add a VAT breakdown (at document level)_

#### Signature

```php
public function doAddApplicableTradeTax(
  float $basisAmount,
  float $percent,
  string $categoryCode,
  ?string $typeCode = null,
  ?float $allowanceChargeBasisAmount = null,
  ?string $exemptionReasonCode = null,
  ?string $exemptionReason = null,
): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| basisAmount | float | :x: | <br/>Tax base amount, Each sales tax breakdown must show a category-specific tax base amount.
| percent | float | :x: | <br/>The sales tax rate, expressed as the percentage applicable to the sales tax category in<br/>question. Note: The code of the sales tax category and the category-specific sales tax rate<br/>must correspond to one another. The value to be given is the percentage. For example, the<br/>value 20 is given for 20% (and not 0.2)
| categoryCode | string | :x: | <br/>Coded description of a sales tax category<br/><br/>The following entries from UNTDID 5305 are used (details in brackets):<br/> - Standard rate (sales tax is due according to the normal procedure)<br/> - Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/> - Tax exempt (USt./IGIC/IPSI)<br/> - Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/> - VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/> - Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/> - Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/> - Canary Islands general indirect tax (IGIC tax applies)<br/> - IPSI (tax for Ceuta / Melilla) applies.<br/><br/>The codes for the VAT category are as follows:<br/> - S = sales tax is due at the normal rate<br/> - Z = goods to be taxed according to the zero rate<br/> - E = tax exempt<br/> - AE = reversal of tax liability<br/> - K = VAT is not shown for intra-community deliveries<br/> - G = tax not levied due to export outside the EU<br/> - O = Outside the tax scope<br/> - L = IGIC (Canary Islands)<br/> - M = IPSI (Ceuta / Melilla)
| typeCode | string | :heavy_check_mark: | <br/>Coded description of a sales tax category. Note: Fixed value = "VAT"
| allowanceChargeBasisAmount | float | :heavy_check_mark: | <br/>Total amount of surcharges and deductions of the tax rate at document level
| exemptionReasonCode | string | :heavy_check_mark: | <br/>Reason given in code form for the exemption of the amount from VAT. Note: Code list issued<br/>and maintained by the Connecting Europe Facility.
| exemptionReason | string | :heavy_check_mark: | <br/>Reason for tax exemption (free text)

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doAddApplicableTradeTax2

#### Summary

_Add a VAT breakdown (at document level)_

#### Signature

```php
public function doAddApplicableTradeTax2(
  float $basisAmount,
  float $calculatedAmount,
  string $categoryCode,
  ?string $typeCode = null,
  ?float $allowanceChargeBasisAmount = null,
  ?string $exemptionReasonCode = null,
  ?string $exemptionReason = null,
): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| basisAmount | float | :x: | <br/>Tax base amount, Each sales tax breakdown must show a category-specific tax base amount.
| calculatedAmount | float | :x: | <br/>The total amount to be paid for the relevant VAT category. Note: Calculated by multiplying<br/>the amount to be taxed according to the sales tax category by the sales tax rate applicable<br/>for the sales tax category concerned
| categoryCode | string | :x: | <br/>Coded description of a sales tax category<br/><br/>The following entries from UNTDID 5305 are used (details in brackets):<br/> - Standard rate (sales tax is due according to the normal procedure)<br/> - Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)<br/> - Tax exempt (USt./IGIC/IPSI)<br/> - Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)<br/> - VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)<br/> - Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)<br/> - Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)<br/> - Canary Islands general indirect tax (IGIC tax applies)<br/> - IPSI (tax for Ceuta / Melilla) applies.<br/><br/>The codes for the VAT category are as follows:<br/> - S = sales tax is due at the normal rate<br/> - Z = goods to be taxed according to the zero rate<br/> - E = tax exempt<br/> - AE = reversal of tax liability<br/> - K = VAT is not shown for intra-community deliveries<br/> - G = tax not levied due to export outside the EU<br/> - O = Outside the tax scope<br/> - L = IGIC (Canary Islands)<br/> - M = IPSI (Ceuta / Melilla)
| typeCode | string | :heavy_check_mark: | <br/>Coded description of a sales tax category. Note: Fixed value = "VAT"
| allowanceChargeBasisAmount | float | :heavy_check_mark: | <br/>Total amount of surcharges and deductions of the tax rate at document level
| exemptionReasonCode | string | :heavy_check_mark: | <br/>Reason given in code form for the exemption of the amount from VAT. Note: Code list issued<br/>and maintained by the Connecting Europe Facility.
| exemptionReason | string | :heavy_check_mark: | <br/>Reason for tax exemption (free text)

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetPrepaidAmount

#### Summary

_Sets the prepaid amount_

#### Signature

```php
public function doSetPrepaidAmount(float $totalPrepaidAmount = 0.0): \ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| totalPrepaidAmount | float | :x: |

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__
