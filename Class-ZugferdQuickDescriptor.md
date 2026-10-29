## Summary

Class representing the base class of all document descriptors.

Creating them in a simple and common way in EN16931 profile<br/>This class is slightly inspired by the invoicedescriptor of the<br/>__https://github.com/stephanstapel/ZUGFeRD-csharp__ project<br/><br/>This class contains only basic functionality

## Methods

### doCreateNew <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Creates a new ZugferdDocumentBuilder with profile EN16931_

#### Signature

```php
public static function doCreateNew(): horstoeko\zugferd\quick\ZugferdQuickDescriptor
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
  ?string $invoiceNoReference = null,
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| invoiceNo | string | :x: | __BT-1, From MINIMUM__ The document no issued by the seller
| invoiceDate | DateTime | :x: | __BT-2, From MINIMUM__ Date of invoice. The date when the document was issued by the seller
| currency | string | :x: | __BT-5, From MINIMUM__ Code for the invoice currency
| invoiceNoReference | string | :heavy_check_mark: | __BT-83, From BASIC WL__ Intended use for payment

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
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| creditMemoNo | string | :x: | __BT-1, From MINIMUM__ The document no issued by the seller
| invoiceDate | DateTime | :x: | __BT-2, From MINIMUM__ Date of invoice. The date when the document was issued by the seller
| currency | string | :x: | __BT-5, From MINIMUM__ Code for the invoice currency
| creditMemoNoReference | string | :x: | __BT-83, From BASIC WL__ Intended use for refund. If null the number of the credit memo is used

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetPaymentTerms

#### Summary

_Add a payment term_

#### Signature

```php
public function doSetPaymentTerms(
  string $description,
  ?DateTime $dueDate = null,
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | :x: | __BT-20, From _BASIC WL__ A text description of the payment terms that apply to the payment amount due (including a description of possible penalties). Note: This element can contain multiple lines and multiple conditions.
| dueDate | DateTime | :heavy_check_mark: | __BT-9, From BASIC WL__ The date by which payment is due Note: The payment due date reflects the net payment due date. In the case of partial payments, this indicates the first due date of a net payment. The corresponding description of more complex payment terms can be given in BT-20.

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetPaymentMeansForDebitTransfer

#### Summary

_Set payment means to "direct debit"_

_If $isSEPA is true code __31__ wil be useed for payment means code.<br/>If $isSEPA is false code __59__ wil be useed for payment means code._

#### Signature

```php
public function doSetPaymentMeansForDebitTransfer(
  bool $isSEPA,
  string $buyerIban,
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| isSEPA | bool | :x: | __BT-81, From BASIC WL__ The expected or used means of payment, expressed as a code. The entries from the UNTDID 4461 code list must be used. A distinction should be made between SEPA and non-SEPA payments as well as between credit payments, direct debits, card payments and other means of payment In particular, the following codes can be used:
| buyerIban | string | :x: | __BT-91, From BASIC WL__ The account to be debited by the direct debit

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
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| isSEPA | bool | :x: | __BT-81, From BASIC WL__ The expected or used means of payment, expressed as a code. The entries from the UNTDID 4461 code list must be used. A distinction should be made between SEPA and non-SEPA payments as well as between credit payments, direct debits, card payments and other means of payment In particular, the following codes can be used:
| payeeIban | string | :x: | __BT-84, From BASIC WL__ A unique identifier for the financial account held with a payment service provider to which the payment should be made
| payeeAccountName | string | :heavy_check_mark: | __BT-85, From BASIC WL__ The name of the payment account held with a payment service provider to which the payment should be made
| payeePropId | string | :heavy_check_mark: | __BT-BT-84-0, From BASIC WL__ National account number (not for SEPA)
| payeeBic | string | :heavy_check_mark: | __BT-86, From EN 16931__ An identifier for the payment service provider with which the payment account is held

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
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| cardType | string | :x: |  The type of the card
| cardId | string | :x: | __BT-87, From EN 16931__ The primary account number (PAN) to which the card used for payment belongs. In accordance with card payment security standards, an invoice should never contain a full payment card master account number. The following specification of the PCI Security Standards Council currently applies: The first 6 and last 4 digits at most are to be displayed
| cardHolderName | string | :x: | __BT-88, From EN 16931__ Name of the payment card holder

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
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| cardType | string | :x: |  The type of the card
| cardId | string | :x: | __BT-87, From EN 16931__ The primary account number (PAN) to which the card used for payment belongs. In accordance with card payment security standards, an invoice should never contain a full payment card master account number. The following specification of the PCI Security Standards Council currently applies: The first 6 and last 4 digits at most are to be displayed
| cardHolderName | string | :x: | __BT-88, From EN 16931__ Name of the payment card holder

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
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| cardType | string | :x: |  The type of the card
| cardId | string | :x: | __BT-87, From EN 16931__ The primary account number (PAN) to which the card used for payment belongs. In accordance with card payment security standards, an invoice should never contain a full payment card master account number. The following specification of the PCI Security Standards Council currently applies: The first 6 and last 4 digits at most are to be displayed
| cardHolderName | string | :x: | __BT-88, From EN 16931__ Name of the payment card holder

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
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| note | string | :x: | __BT-22, From BASIC WL__ A free text containing unstructured information that is relevant to the invoice as a whole
| subjectCode | string | :heavy_check_mark: | __BT-21, From BASIC WL__ The qualification of the free text for the invoice from BT-22
| contentCode | string | :heavy_check_mark: | __BT-X-5, From EXTENDED__ A code to classify the content of the free text of the invoice

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetBuyerOrderReferenceDocument

#### Summary

_Set details of the related buyer order_

#### Signature

```php
public function doSetBuyerOrderReferenceDocument(
  string $orderNo,
  DateTime $orderDate,
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| orderNo | string | :x: | __BT-13, From MINIMUM__ An identifier issued by the buyer for a referenced order (order number)
| orderDate | DateTime | :x: | __BT-X-147, From EXTENDED__ Date of order

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doAddAdditionalReferencedDocument

#### Summary

_Set information about billing documents that provide evidence of claims made in the bill_

___Notes__<br/>- The documents justifying the invoice can be used to reference a document number, which should be<br/>  known to the recipient, as well as an external document (referenced by a URL) or an embedded document (such<br/>  as a timesheet as a PDF file). The option of linking to an external document is e.g. required when it comes<br/>  to large attachments and / or sensitive information, e.g. for personal services, which must be separated<br/>  from the bill_

#### Signature

```php
public function doAddAdditionalReferencedDocument(
  string $issuerAssignedID,
  ?DateTime $issueDateTime = null,
  ?string $typeCode = null,
  ?string $name = null,
  ?string $referenceTypeCode = null,
  ?string $filename = null,
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerAssignedID | string | :x: | __BT-122, From EN 16931__ The identifier of the tender or lot to which the invoice relates, or an identifier specified by the seller for an object on which the invoice is based, or an identifier of the document on which the invoice is based
| issueDateTime | DateTime | :heavy_check_mark: | __BT-X-149, From EXTENDED__ Document date
| typeCode | string | :heavy_check_mark: | __BT-122-0, From EN 16931__ Type of referenced document (See codelist UNTDID 1001)<br/>- Code 916 "reference paper" is used to reference the identification of the<br/>document on which the invoice is based - Code 50 "Price / sales catalog response"<br/>is used to reference the tender or the lot - Code 130 "invoice data sheet" is used<br/>to reference an identifier for an object specified by the seller
| name | string | :heavy_check_mark: | __BT-123, From EN 16931__ A description of the document, e.g. Hourly billing, usage or consumption report, etc.
| referenceTypeCode | string | :heavy_check_mark: |  The identifier for the identification scheme of the identifier of the item invoiced. If it is not clear to the recipient which scheme is used for the identifier, an identifier of the scheme should be used, which must be selected from UNTDID 1153 in accordance with the code list entries.
| filename | string | :heavy_check_mark: | __BT-125, From EN 16931__ Contains a file name of an attachment document embedded as a binary object

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetDeliveryNoteReferenceDocument

#### Summary

_Set detailed information on the associated delivery note_

#### Signature

```php
public function doSetDeliveryNoteReferenceDocument(
  string $deliveryNoteNo,
  DateTime $deliveryNoteDate,
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| deliveryNoteNo | string | :x: | __BT-X-202, From EXTENDED__ Delivery slip number
| deliveryNoteDate | DateTime | :x: | __BT-X-203, From EXTENDED__ Delivery slip date

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetInvoiceReferencedDocument

#### Summary

_Set a Reference to the previous invoice_

___Note__: To be used if:<br/>- a previous invoice is corrected<br/>- reference is made to previous partial invoices from a final invoice<br/>- Reference is made to previous invoices for advance payments from a final invoice_

#### Signature

```php
public function doSetInvoiceReferencedDocument(
  string $id,
  ?DateTime $issueDateTime = null,
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | __BT-25, From BASIC WL__ The identification of an invoice previously sent by the seller
| issueDateTime | DateTime | :heavy_check_mark: | __BT-26, From BASIC WL__ Date of the previous invoice

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetSpecifiedProcuringProject

#### Summary

_Set Details of a project reference_

#### Signature

```php
public function doSetSpecifiedProcuringProject(
  string $id,
  string $name,
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | :x: | __BT-11, From EN 16931__ The identifier of the project to which the invoice relates
| name | string | :x: | __BT-11-0, From EN 16931__  The name of the project to which the invoice relates

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetSupplyChainEvent

#### Summary

_Set detailed information on the actual delivery_

#### Signature

```php
public function doSetSupplyChainEvent(?DateTime $date): horstoeko\zugferd\quick\ZugferdQuickDescriptor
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
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | __BT-44, From MINIMUM__ The full name of the buyer
| postcode | string | :x: | __BT-53, From BASIC WL__ Identifier for a group of properties, such as a zip code
| city | string | :x: | __BT-52, From BASIC WL__ Usual name of the city or municipality in which the buyers address is located
| street | string | :x: | __BT-50, From BASIC WL__ The main line in the buyers address. This is usually the street name and house number or the post office box
| country | string | :x: | __BT-55, From BASIC WL__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their<br/>subdivisions”
| buyerReference | string | :heavy_check_mark: | __BT-10, From MINIMUM__ An identifier assigned by the buyer and used for internal routing
| id | string | :heavy_check_mark: | __BT-46, From BASIC WL__ An identifier of the buyer. In many systems, buyer identification is key information. Multiple buyer IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and buyer, e.g. a previously exchanged, seller-assigned identifier of the buyer
| globalID | string | :heavy_check_mark: | __BT-46-0, From BASIC WL__ The buyers's identifier identification scheme is an identifier uniquely assigned to a buyer by a global registration organization
| globalIDscheme | string | :heavy_check_mark: | __BT-46-1, From BASIC WL__ If the identifier is used for the identification scheme, it must be selected from the entries in the list published by the ISO / IEC 6523 Maintenance Agency

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetBuyerContact

#### Summary

_Set contact of the buyer party_

_For EN 16931-compliant CII output, `$name` and `$orgunit` must not both be populated (CII-SR-466).<br/>Since `$name` is mandatory in this convenience method, `$orgunit` must remain null for compliant CII output._

#### Signature

```php
public function doSetBuyerContact(
  string $name,
  ?string $orgunit = null,
  ?string $emailAddress = null,
  ?string $phoneno = null,
  ?string $faxno = null,
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | __BT-56, From EN 16931__ Contact point for a legal entity, such as a personal name of the contact person
| orgunit | string | :heavy_check_mark: | __BT-56-0, From EN 16931__ Contact point for a legal entity, such as a name of the department or office
| emailAddress | string | :heavy_check_mark: | __BT-58, From EN 16931__ An e-mail address of the contact point
| phoneno | string | :heavy_check_mark: | __BT-57, From EN 16931__ A telephone number for the contact point
| faxno | string | :heavy_check_mark: | __BT-X-115, From EXTENDED__ A fax number of the contact point

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doAddBuyerTaxRegistration

#### Summary

_Add detailed information on the buyers's tax information_

_The local identification (defined by the buyers's address) of the buyers for tax purposes or a reference that enables the buyers<br/>to indicate his reporting status for tax purposes The sales tax identification number of the buyers<br/>Note: This information may affect how the buyer the invoice settled (such as in relation to social security contributions). So<br/>e.g. In some countries, if the buyers is not reported for tax, the buyer will withhold the tax amount and pay it on behalf of the<br/>buyers. Sales tax number with a prefixed country code. A supplier registered as subject to VAT must provide his sales tax<br/>identification number, unless he uses a tax agent._

#### Signature

```php
public function doAddBuyerTaxRegistration(
  string $no,
  string $schemeID,
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| no | string | :x: | __BT-48-0, From BASIC WL__ Type of tax number (FC = Tax number, VA = Sales tax identification number)
| schemeID | string | :x: | __BT-48, From BASIC WL__ Tax number or sales tax identification number

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetBuyerElectronicCommunication

#### Summary

_Set Buyers electronic communication information_

#### Signature

```php
public function doSetBuyerElectronicCommunication(
  string $uri,
  string $uriScheme = 'EM',
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uri | string | :x: | __BT-49, From BASIC WL__ Specifies the buyer's electronic address to which the invoice is sent
| uriScheme | string | :x: | __BT-49-1, From BASIC WL__ The identifier for the identification scheme of the buyer's electronic address (Default: EM)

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
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | __BT-27, From MINIMUM__ The full formal name under which the seller is registered in the National Register of Legal Entities, Taxable Person or otherwise acting as person(s)
| postcode | string | :x: | __BT-38, From BASIC WL__ Identifier for a group of properties, such as a zip code
| city | string | :x: | __BT-37, From BASIC WL__ Usual name of the city or municipality in which the seller's address is located
| street | string | :x: | __BT-35, From BASIC WL__ The main line in the sellers address. This is usually the street name and house number or the post office box
| country | string | :x: | __BT-40, From MINIMUM__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their<br/>subdivisions”
| id | string | :heavy_check_mark: | __BT-29, From BASIC WL__ An identifier of the seller. In many systems, seller identification is key information. Multiple seller IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and seller, e.g. a previously exchanged, buyer-assigned identifier of the seller
| globalID | string | :heavy_check_mark: | __BT-29/BT-29-0, From BASIC WL__ The seller's identifier identification scheme is an identifier uniquely assigned to a seller by a global registration organization
| globalIDscheme | string | :heavy_check_mark: | __BT-29-1, From BASIC WL__ If the identifier is used for the identification scheme, it must be selected from the entries in the list published by the ISO / IEC 6523 Maintenance Agency

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetSellerContact

#### Summary

_Set contact of the seller party_

_For EN 16931-compliant CII output, `$name` and `$orgunit` must not both be populated (CII-SR-465).<br/>Since `$name` is mandatory in this convenience method, `$orgunit` must remain null for compliant CII output._

#### Signature

```php
public function doSetSellerContact(
  string $name,
  ?string $orgunit = null,
  ?string $emailAddress = null,
  ?string $phoneno = null,
  ?string $faxno = null,
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: | __BT-41, From EN 16931__ Such as personal name, name of contact person or department or office
| orgunit | string | :heavy_check_mark: | __BT-41-0, From EN 16931__ If a contact person is specified, either the name or the department must be transmitted
| emailAddress | string | :heavy_check_mark: | __BT-43, From EN 16931__ An e-mail address of the contact point
| phoneno | string | :heavy_check_mark: | __BT-42, From EN 16931__ A telephone number for the contact point
| faxno | string | :heavy_check_mark: | __BT-X-107, From EXTENDED__ A fax number of the contact point

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doAddSellerTaxRegistration

#### Summary

_Add detailed information on the seller's tax information_

_The local identification (defined by the seller's address) of the seller for tax purposes or a reference that enables the seller<br/>to indicate his reporting status for tax purposes The sales tax identification number of the seller<br/>Note: This information may affect how the buyer the invoice settled (such as in relation to social security contributions). So<br/>e.g. In some countries, if the seller is not reported for tax, the buyer will withhold the tax amount and pay it on behalf of the<br/>seller. Sales tax number with a prefixed country code. A supplier registered as subject to VAT must provide his sales tax<br/>identification number, unless he uses a tax agent._

#### Signature

```php
public function doAddSellerTaxRegistration(
  string $no,
  string $schemeID,
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| no | string | :x: | __BT-31-0/BT-32-0, From MINIMUM/EN 16931__ Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| schemeID | string | :x: | __BT-31/32, From MINIMUM/EN 16931__ Tax number of the seller or sales tax identification number of the seller

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetSellerElectronicCommunication

#### Summary

_Set Sellers electronic communication information_

#### Signature

```php
public function doSetSellerElectronicCommunication(
  string $uri,
  string $uriScheme = 'EM',
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uri | string | :x: | __BT-34, From BASIC WL__ Specifies the electronic address of the seller to which the response to the invoice can be sent at application level
| uriScheme | string | :x: | __BT-34-1, From BASIC WL__ The identifier for the identification scheme of the seller's electronic address (Default: EM)

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doAddTradeLineCommentItem

> [!CAUTION]
> Deprecated 1.0.75

#### Summary

_Add a new text position_

#### Signature

```php
public function doAddTradeLineCommentItem(
  string $lineId,
  string $comment,
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineId | string | :x: | __BT-126, From BASIC__ Identification of the invoice item
| comment | string | :x: | __BT-127, From BASIC__ A free text that contains unstructured information that is relevant to the invoice item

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
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineId | string | :x: | __BT-126, From BASIC__ Identification of the invoice item
| productName | string | :x: | __BT-153, From BASIC__ A name of the item (item name)
| unitPrice | float | :x: | __BT-146, From BASIC__ Net price of the item
| quantity | float | :x: | __BT-129, From BASIC__ The quantity of individual items (goods or services) billed in the relevant line
| unitCode | string | :x: | __BT-130, From BASIC__ The unit of measure applicable to the amount billed
| allowanceChargeAmount | float | :x: | __BT-136/BT-141, From BASIC__ The surcharge/discount amount excluding sales tax
| allowanceChargeReason | string | :x: | __BT-139/BT-144, From BASIC__ The reason given in text form for the invoice item discount/surcharge
| taxCategoryCode | string | :x: | __BT-151, From BASIC__ Coded description of a sales tax category
| taxTypeCode | string | :x: | __BT-151-0, From BASIC__ In EN 16931 only the tax type “sales tax” with the code “VAT” is supported. Should other types of tax be specified, such as an insurance tax or a mineral oil tax the EXTENDED profile must be used. The code for the tax type must then be taken from the code list<br/>UNTDID 5153.
| taxPercent | float | :x: | __BT-152, From BASIC__ The VAT rate applicable to the item invoiced and expressed as a percentage. Note: The code of the sales tax category and the category-specific sales tax rate  must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetDocumentPositionNote

#### Summary

_Add detailed information on the free text on the position_

#### Signature

```php
public function doSetDocumentPositionNote(string $content): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| content | string | :x: | __BT-127, From BASIC__ A free text that contains unstructured information that is relevant to the invoice item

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
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineId | string | :x: | __BT-126, From BASIC__ Identification of the invoice item
| productName | string | :x: | __BT-153, From BASIC__ A name of the item (item name)
| unitPrice | float | :x: | __BT-146, From BASIC__ Net price of the item
| chargeAmount | float | :x: | __BT-136/BT-141, From BASIC__ The surcharge amount excluding sales tax
| chargeReason | string | :x: | __BT-139/BT-144, From BASIC__ The reason given in text form for the invoice item surcharge
| quantity | float | :x: | __BT-129, From BASIC__ The quantity of individual items (goods or services) billed in the relevant line
| unitCode | string | :x: | __BT-130, From BASIC__ The unit of measure applicable to the amount billed
| taxCategoryCode | string | :x: | __BT-151, From BASIC__ Coded description of a sales tax category
| taxTypeCode | string | :x: | __BT-151-0, From BASIC__ In EN 16931 only the tax type “sales tax” with the code “VAT” is supported. Should other types of tax be specified, such as an insurance tax or a mineral oil tax the EXTENDED profile must be used. The code for the tax type must then be taken from the code list<br/>UNTDID 5153.
| taxPercent | float | :x: | __BT-152, From BASIC__ The VAT rate applicable to the item invoiced and expressed as a percentage. Note: The code of the sales tax category and the category-specific sales tax rate  must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doAddTradeLineItemWithDiscount

#### Summary

_Adds a new position (line) to document with a discount amount_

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
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineId | string | :x: | __BT-126, From BASIC__ Identification of the invoice item
| productName | string | :x: | __BT-153, From BASIC__ A name of the item (item name)
| unitPrice | float | :x: | __BT-146, From BASIC__ Net price of the item
| discountAmount | float | :x: | __BT-136/BT-141, From BASIC__ The discount amount excluding sales tax
| discountReason | string | :x: | __BT-139/BT-144, From BASIC__ The reason given in text form for the invoice item discount
| quantity | float | :x: | __BT-129, From BASIC__ The quantity of individual items (goods or services) billed in the relevant line
| unitCode | string | :x: | __BT-130, From BASIC__ The unit of measure applicable to the amount billed
| taxCategoryCode | string | :x: | __BT-151, From BASIC__ Coded description of a sales tax category
| taxTypeCode | string | :x: | __BT-151-0, From BASIC__ In EN 16931 only the tax type “sales tax” with the code “VAT” is supported. Should other types of tax be specified, such as an insurance tax or a mineral oil tax the EXTENDED profile must be used. The code for the tax type must then be taken from the code list<br/>UNTDID 5153.
| taxPercent | float | :x: | __BT-152, From BASIC__ The VAT rate applicable to the item invoiced and expressed as a percentage. Note: The code of the sales tax category and the category-specific sales tax rate  must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doAddLogisticsServiceCharge

#### Summary

_Add a logistical service fees (On document level)_

#### Signature

```php
public function doAddLogisticsServiceCharge(
  float $amount,
  string $description,
  string $taxTypeCode,
  string $taxCategoryCode,
  float $taxPercent,
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| amount | float | :x: | __BT-X-272, From EXTENDED__ Amount of the service fee
| description | string | :x: | __BT-X-271, From EXTENDED__ Identification of the service fee
| taxTypeCode | string | :x: | __BT-X-273-0, From EXTENDED__ Code of the Tax type. Note: Fixed value = "VAT"
| taxCategoryCode | string | :x: | __BT-X-273, From EXTENDED__ Code of the VAT category
| taxPercent | float | :x: | __BT-X-274, From EXTENDED__ The sales tax rate, expressed as the percentage applicable to the sales tax category in question. Note: The code of the sales tax category and the category-specific sales tax rate must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)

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
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | :x: | __BT-92/BT-99, From BASIC WL__ Amount of the surcharge or discount at document level
| reason | string | :x: | __BT-97/BT-104, From BASIC WL__ The reason given in text form for the surcharge or discount at document level
| taxCategoryCode | string | :x: | __BT-95/BT-102, From BASIC WL__ A coded indication of which sales tax category applies to the surcharge or deduction at document level
| taxTypeCode | string | :x: | __BT-95-0/BT-102-0, From BASIC WL__ Code for the VAT category of the surcharge or charge at document level. Note: Fixed value = "VAT"
| taxPercent | float | :x: | __BT-96/BT-103, From BASIC WL__ VAT rate for the surcharge or discount on document level. Note: The code of the sales tax category and the category-specific sales tax rate must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)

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
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| basisAmount | float | :x: | __BT-116, From BASIC WL__ Tax base amount, Each sales tax breakdown must show a category-specific tax base amount
| percent | float | :x: | __BT-119, From BASIC WL__ The sales tax rate, expressed as the percentage applicable to the sales tax category in question. Note: The code of the sales tax category and the category-specific sales tax rate must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)
| categoryCode | string | :x: | __BT-118, From BASIC WL__ Coded description of a sales tax category
| typeCode | string | :heavy_check_mark: | __BT-118-0, From BASIC WL__ Coded description of a sales tax category. Note: Fixed value = "VAT"
| allowanceChargeBasisAmount | float | :heavy_check_mark: | __BT-X-263, From EXTENDED__ Total amount Additions and deductions to the tax rate at document level
| exemptionReasonCode | string | :heavy_check_mark: | __BT-121, From BASIC WL__ Reason given in code form for the exemption of the amount from VAT. Note: Code list issued and maintained by the Connecting Europe Facility.
| exemptionReason | string | :heavy_check_mark: | __BT-120, From BASIC WL__ Reason for tax exemption (free text)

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
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| basisAmount | float | :x: | __BT-116, From BASIC WL__ Tax base amount, Each sales tax breakdown must show a category-specific tax base amount
| calculatedAmount | float | :x: | __BT-117, From BASIC WL__ The total amount to be paid for the relevant VAT category. Note: Calculated by multiplying the amount to be taxed according to the sales tax category by the sales tax rate applicable for the sales tax category concerned
| categoryCode | string | :x: | __BT-118, From BASIC WL__ Coded description of a sales tax category
| typeCode | string | :heavy_check_mark: | __BT-118-0, From BASIC WL__ Coded description of a sales tax category. Note: Fixed value = "VAT"
| allowanceChargeBasisAmount | float | :heavy_check_mark: | __BT-X-263, From EXTENDED__ Total amount Additions and deductions to the tax rate at document level
| exemptionReasonCode | string | :heavy_check_mark: | __BT-121, From BASIC WL__ Reason given in code form for the exemption of the amount from VAT. Note: Code list issued and maintained by the Connecting Europe Facility.
| exemptionReason | string | :heavy_check_mark: | __BT-120, From BASIC WL__ Reason for tax exemption (free text)

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__

### doSetVatExemptionReason

#### Summary

_Set VAT Exceptions_

#### Signature

```php
public function doSetVatExemptionReason(
  string $taxCategoryCode,
  string $taxTypeCode,
  float $taxPercent,
  string $taxExemptionReasonCode,
  string $taxExemptionReason,
): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxCategoryCode | string | :x: |
| taxTypeCode | string | :x: |
| taxPercent | float | :x: |
| taxExemptionReasonCode | string | :x: |
| taxExemptionReason | string | :x: |

#### Returns

Returns a value of type __self__

### doSetPrepaidAmount

#### Summary

_Sets the prepaid amount_

#### Signature

```php
public function doSetPrepaidAmount(float $totalPrepaidAmount = 0.0): horstoeko\zugferd\quick\ZugferdQuickDescriptor
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| totalPrepaidAmount | float | :x: | __BT-113, From BASIC WL__ Prepayment amount

#### Returns

Returns a value of type __\ZugferdQuickDescriptor__
