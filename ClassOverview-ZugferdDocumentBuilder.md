# horstoeko\zugferd\ZugferdDocumentBuilder

## __toString

Receive the content as XML string

__Returns__ string


## createNew

Creates a new ZugferdDocumentBuilder with profile $profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| profileId | int | No | 

## initNewDocument

Initialized a new document with profile settings

__Returns__ \ZugferdDocumentBuilder


## getContent

Write the content of a CrossIndustryInvoice object to a string

__Returns__ string


## getContentAsDomDocument

Write the content of a invoice object to a DOMDocument instance

__Returns__ \DOMDocument


## getContentAsDomXPath

Write the content of a invoice object to a DOMXpath instance

__Returns__ \DOMXpath


## writeFile

Write the content of a CrossIndustryInvoice object to a file

__Returns__ \ZugferdDocument

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmlfilename | string | No | 

## setDocumentInformation

Set main information about this document

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentno | string | No | __BT-1, From MINIMUM__ The document no issued by the seller
| documenttypecode | string | No | __BT-3, From MINIMUM__ The type of the document, See \horstoeko\codelists\ZugferdInvoiceType for details
| documentdate | DateTime | No | __BT-2, From MINIMUM__ Date of invoice. The date when the document was issued by the seller
| invoiceCurrency | string | No | __BT-5, From MINIMUM__ Code for the invoice currency. The code for the invoice currency
| documentname | string | Yes | Document Type. The documenttype (free text)
| documentlanguage | string | Yes | Language indicator. The language code in which the document was written
| effectiveSpecifiedPeriod | DateTime | Yes | The contractual due date of the invoice

## setDocumentBusinessProcess

Set grouping of business process information

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | No | __BT-23, From MINIMUM__ Identifies the context of a business process where the transaction is taking place, thus allowing the buyer to process the invoice in an appropriate manner.__Note__: These data make it possible to define the purpose of the settlement (invoice of the authorised person, contractual partner, subcontractor, settlement document for abuilding contract etc.).

## setDocumentGeneralPaymentInformation

Set general payment information

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| creditorReferenceID | string | Yes | __BT-90, From BASIC WL__ Identifier of the creditor
| paymentReference | string | Yes | __BT-83, From BASIC WL__ Intended use for payment

## setIsDocumentCopy

Mark document as a copy from the original one

__Returns__ \ZugferdDocumentBuilder


## setIsTestDocument

Mark document as a test document

__Returns__ \ZugferdDocumentBuilder


## setDocumentSummation

Document money summation

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| grandTotalAmount | float | No | __BT-112, From MINIMUM__ Total invoice amount including sales tax
| duePayableAmount | float | No | __BT-115, From MINIMUM__ Payment amount due
| lineTotalAmount | float | Yes | __BT-106, From BASIC WL__ Sum of the net amounts of all invoice items
| chargeTotalAmount | float | Yes | __BT-108, From BASIC WL__ Sum of the surcharges at document level
| allowanceTotalAmount | float | Yes | __BT-107, From BASIC WL__ Sum of the discounts at document level
| taxBasisTotalAmount | float | Yes | __BT-109, From MINIMUM__ Total invoice amount excluding sales tax
| taxTotalAmount | float | Yes | __BT-110/111, From MINIMUM/BASIC WL__ if BT--6 is not null $taxTotalAmount = BT--111. Total amount of the invoice sales tax, Total tax amount in the booking currency
| roundingAmount | float | Yes | __BT-114, From EN 16931__ Rounding amount
| totalPrepaidAmount | float | Yes | __BT-113, From BASIC WL__ Prepayment amount

## initDocumentSummation

Initilize the main document summation

__Returns__ \ZugferdDocumentBuilder


## setForeignCurrency

Sets a foreign currency (code) with the tax amount. The exchange rateis calculated by tax amounts

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| foreignCurrencyCode | string | No | __BT-6, From BASIC WL__ Foreign currency code
| foreignTaxAmount | float | No | __BT-, From __ Required from EXTENDED Tax total amount in the foreign currency
| exchangeRate | float | Yes | __BT-X-260, From EXTENDED __ Exchange Rate

## addDocumentNote

Add a note to the docuzment

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| content | string | No | __BT-22, From BASIC WL__ Free text on the invoice
| contentCode | string | Yes | __BT-, From __ Free text at document level
| subjectCode | string | Yes | __BT-21, From BASIC WL__ Code to qualify the free text for the invoice

## setDocumentBuyerReference

An identifier assigned by the buyer and used for internal routing.

__Note__: The reference is specified by the buyer (e.g. contact details, department, office ID, project code),but stated by the seller on the invoice.__Note__: The route ID must be specified in the Buyer Reference (BT--10) in the XRechnung. According to the XRechnungstandard, two syntaxes are permitted for displaying electronic invoices: Universal Business Language (UBL) and UN/CEFACTCross Industry Invoice (CII).

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| buyerreference | string | Yes | __BT-10, From MINIMUM__ An identifier assigned by the buyer and used for internal routing

## setDocumentRoutingId

Set the routing-id (needed for German XRechnung)This is an alias-method for setDocumentBuyerReference

__Note__: The route ID must be specified in the Buyer Reference (BT--10) in the XRechnung. According to the XRechnungstandard, two syntaxes are permitted for displaying electronic invoices: Universal Business Language (UBL) and UN/CEFACTCross Industry Invoice (CII).

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| routingId | string | No | __BT-, From __ The routing ID

## setDocumentSeller

Detailed information about the seller (=service provider)

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | No | __BT-27, From MINIMUM__ The full formal name under which the seller is registered in the National Register of Legal Entities, Taxable Person or otherwise acting as person(s)
| id | string | Yes | __BT-29, From BASIC WL__ An identifier of the seller. In many systems, seller identification is key information. Multiple seller IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and seller, e.g. a previously exchanged, buyer-assigned identifier of the seller
| description | string | Yes | __BT-33, From EN 16931__ Further legal information that is relevant for the seller

## addDocumentSellerId

Add an id to the document seller

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | No | __BT-29, From BASIC WL__ An identifier of the seller. In many systems, seller identification is key information. Multiple seller IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and seller, e.g. a previously exchanged, buyer-assigned identifier of the seller

## addDocumentSellerGlobalId

Add a global id for the seller

__Notes__- The Seller's ID identification scheme is a unique identifier  assigned to a seller by a global registration organization

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | Yes | __BT-29/BT--29-0, From BASIC WL__ The seller's identifier identification scheme is an identifier uniquely assigned to a seller by a global registration organization.
| globalIDType | string | Yes | __BT-29-1, From BASIC WL__ If the identifier is used for the identification scheme, it must be selected from the entries in the list published by the ISO / IEC 6523 Maintenance Agency.

## addDocumentSellerTaxRegistration

Add detailed information on the seller's tax information

The local identification (defined by the seller's address) of the seller for tax purposes or a reference that enables the sellerto indicate his reporting status for tax purposes The sales tax identification number of the sellerNote: This information may affect how the buyer the invoice settled (such as in relation to social security contributions). Soe.g. In some countries, if the seller is not reported for tax, the buyer will withhold the tax amount and pay it on behalf of theseller. Sales tax number with a prefixed country code. A supplier registered as subject to VAT must provide his sales taxidentification number, unless he uses a tax agent.

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | Yes | __BT-31-0/BT-32-0, From __ Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | Yes | __BT-31/32, From MINIMUM/EN 16931__ Tax number of the seller or sales tax identification number of the seller

## setDocumentSellerAddress

Sets detailed information on the business address of the seller

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | Yes | __BT-35, From BASIC WL__ The main line in the sellers address. This is usually the street name and house number or the post office box
| linetwo | string | Yes | __BT-36, From BASIC WL__ Line 2 of the seller's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line used to provide additional details in addition to the main line
| linethree | string | Yes | __BT-162, From BASIC WL__Line 3 of the seller's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postcode | string | Yes | __BT-38, From BASIC WL__ Identifier for a group of properties, such as a zip code
| city | string | Yes | __BT-37, From BASIC WL__ Usual name of the city or municipality in which the seller's address is located
| country | string | Yes | __BT-40, From MINIMUM__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subdivision | string | Yes | __BT-39, From BASIC WL__ The sellers state

## setDocumentSellerLegalOrganisation

Set Organization details

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | Yes | __BT-30, From MINIMUM__ An identifier issued by an official registrar that identifies the seller as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided, it should be known to the buyer and seller
| legalorgtype | string | Yes | __BT-30-1, From MINIMUM__ The identifier for the identification scheme of the legal registration of the seller. If the identification scheme is used, it must be selected from ISO/IEC 6523 list
| legalorgname | string | Yes | __BT-28, From BASIC WL__ A name by which the seller is known, if different from the seller's name (also known as the company name). Note: This may be used if different from the seller's name.

## setDocumentSellerContact

Set detailed information on the seller's contact person

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | __BT-41, From EN 16931__ Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | __BT-, From __ Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | __BT-42, From EN 16931__ Detailed information on the seller's phone number
| contactfaxno | string | Yes | __BT-, From __ Detailed information on the seller's fax number
| contactemailadd | string | Yes | __BT-43, From __ Detailed information on the seller's email address

## addDocumentSellerContact

Add additional detailed information on the seller's contact person. Only supportedin EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | __BT-, From __ Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | __BT-, From __ Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | __BT-, From __ Detailed information on the seller's phone number
| contactfaxno | string | Yes | __BT-, From __ Detailed information on the seller's fax number
| contactemailadd | string | Yes | __BT-, From __ Detailed information on the seller's email address

## setDocumentSellerCommunication

Set Sellers electronic communication information

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriScheme | string | Yes | __BT-34-1, From BASIC WL__
| uri | string | Yes | __BT-34, From BASIC WL__

## setDocumentBuyer

Detailed information about the buyer (service recipient)

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | No | __BT-44, From MINIMUM__ The full name of the buyer
| id | string | Yes | __BT-46, From BASIC WL__ An identifier of the buyer. In many systems, buyer identification is key information. Multiple buyer IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and buyer, e.g. a previously exchanged, seller-assigned identifier of the buyer
| description | string | Yes | __BT-, From __  Further legal information about the buyer

## addDocumentBuyerId

Add an id to the document buyer

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | No | __BT-46, From BASIC WL__ An identifier of the buyer. In many systems, buyer identification is key information. Multiple buyer IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and buyer, e.g. a previously exchanged, seller-assigned identifier of the buyer

## addDocumentBuyerGlobalId

Add a global id for the buyer

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | Yes | __BT-46/BT-46-0, From BASIC WL__ The buyers's identifier identification scheme is an identifier uniquely assigned to a buyer by a global registration organization.
| globalIDType | string | Yes | __BT-46-1__ If the identifier is used for the identification scheme, it must be selected from the entries in the list published by the ISO / IEC 6523 Maintenance Agency.

## addDocumentBuyerTaxRegistration

Add detailed information on the buyers's tax information

The local identification (defined by the buyers's address) of the buyers for tax purposes or a reference that enables the buyersto indicate his reporting status for tax purposes The sales tax identification number of the buyersNote: This information may affect how the buyer the invoice settled (such as in relation to social security contributions). Soe.g. In some countries, if the buyers is not reported for tax, the buyer will withhold the tax amount and pay it on behalf of thebuyers. Sales tax number with a prefixed country code. A supplier registered as subject to VAT must provide his sales taxidentification number, unless he uses a tax agent.

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | Yes | __BT-48-0, From BASIC WL__ Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | Yes | __BT-48, From BASIC WL__ Tax number of the seller or sales tax identification number of the seller. Tax number of the seller or sales tax identification number of the (FC = Tax number, VA = Sales tax number)

## setDocumentBuyerAddress

Sets detailed information on the business address of the buyer

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | Yes | __BT-50, From BASIC WL__ The main line in the buyers address. This is usually the street name and house number or the post office box
| linetwo | string | Yes | __BT-51, From BASIC WL__ Line 2 of the buyers address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| linethree | string | Yes | __BT-163, From BASIC WL__ Line 3 of the buyers address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postcode | string | Yes | __BT-53, From BASIC WL__ Identifier for a group of properties, such as a zip code
| city | string | Yes | __BT-52, From BASIC WL__ Usual name of the city or municipality in which the buyers address is located
| country | string | Yes | __BT-55, From BASIC WL__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subdivision | string | Yes | __BT-54, From BASIC WL__ The buyers state

## setDocumentBuyerLegalOrganisation

Set legal organisation of the buyer party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | Yes | __BT-47, From MINIMUM__ An identifier issued by an official registrar that identifies the buyer as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided, it should be known to the buyer and buyer
| legalorgtype | string | Yes | __BT-47-1, From MINIMUM__ The identifier for the identification scheme of the legal registration of the buyer. If the identification scheme is used, it must be selected from ISO/IEC 6523 list
| legalorgname | string | Yes | __BT-45, From EN 16931__ A name by which the buyer is known, if different from the buyers name (also known as the company name)

## setDocumentBuyerContact

Set contact of the buyer party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | __BT-56, From EN 16931__ Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | __BT-, From __ Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | __BT-57, From EN 16931__ Detailed information on the buyer's phone number
| contactfaxno | string | Yes | __BT-, From __ Detailed information on the buyer's fax number
| contactemailadd | string | Yes | __BT-58, From EN 16931__ Detailed information on the buyer's email address

## addDocumentBuyerContact

Add additional contact of the buyer party. This only supported in theEXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | __BT-, From __ Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | __BT-, From __ Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | __BT-, From __ Detailed information on the buyer's phone number
| contactfaxno | string | Yes | __BT-, From __ Detailed information on the buyer's fax number
| contactemailadd | string | Yes | __BT-, From __ Detailed information on the buyer's email address

## setDocumentBuyerCommunication

Set Buyers electronic communication information

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| uriScheme | string | Yes | __BT-49-1, From BASIC WL__
| uri | string | Yes | __BT-49, From BASIC WL__

## setDocumentSellerTaxRepresentativeTradeParty

Sets the sellers tax representative trade party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | No | __BT-62, From BASIC WL__ The full name of the seller's tax agent
| id | string | Yes | __BT-, From __ An identifier of the sellers tax agent.
| description | string | Yes | __BT-, From __ Further legal information that is relevant for the sellers tax agent

## addDocumentSellerTaxRepresentativeGlobalId

Add a global id for the Tax representative party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | Yes | The seller's tax agent identifier identification scheme is an identifier uniquely assigned to a seller by aglobal registration organization.
| globalIDType | string | Yes | If the identifier is used for the identification scheme, it must be selected from the entries inthe list published by the ISO / IEC 6523 Maintenance Agency.

## addDocumentSellerTaxRepresentativeTaxRegistration

Add Tax registration to tax representative party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | Yes | __BT-63-0, From BASIC WL__ Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | Yes | __BT-63, From BASIC WL__ Tax number of the seller or sales tax identification number of the seller

## setDocumentSellerTaxRepresentativeAddress

Sets the postal address of the tax representative party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | Yes | __BT-64, From BASIC WL__ The main line in the sellers tax agent address. This is usually the street name and house number or the post office box
| linetwo | string | Yes | __BT-65, From BASIC WL__ Line 2 of the sellers tax agent address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| linethree | string | Yes | __BT-164, From BASIC WL__ Line 3 of the sellers tax agent address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postcode | string | Yes | __BT-67, From BASIC WL__ Identifier for a group of properties, such as a zip code
| city | string | Yes | __BT-66, From BASIC WL__ Usual name of the city or municipality in which the sellers tax agent address is located
| country | string | Yes | __BT-69, From BASIC WL__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subdivision | string | Yes | __BT-68, From BASIC WL__ The sellers tax agent state

## setDocumentSellerTaxRepresentativeLegalOrganisation

Set legal organisation of the tax representative party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | Yes | An identifier issued by an official registrar that identifies the seller tax agent asa legal entity or legal person.
| legalorgtype | string | Yes | The identifier for the identification scheme of the legal registration of the sellers taxagent. If the identification scheme is used, it must be selected from  ISO/IEC 6523 list
| legalorgname | string | Yes | A name by which the sellers tax agent is known, if different from the  sellers tax agentname (also known as the company name)

## setDocumentSellerTaxRepresentativeContact

Set contact of the tax representative party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | Detailed information on the seller's phone number
| contactfaxno | string | Yes | Detailed information on the seller's fax number
| contactemailadd | string | Yes | Detailed information on the seller's email address

## addDocumentSellerTaxRepresentativeContact

Add an additional contact to the tax representative party. This is only supported inEXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | Detailed information on the seller's phone number
| contactfaxno | string | Yes | Detailed information on the seller's fax number
| contactemailadd | string | Yes | Detailed information on the seller's email address

## setDocumentProductEndUser

Detailed information on the product end user (general information)

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | No | The full formal name under which the product end user is registered in theNational Register of Legal Entities, Taxable Person or otherwise acting as person(s)
| id | string | Yes | An identifier of the product end user. In many systems, product end user identificationis key information. Multiple product end user IDs can be assigned or specified. They can be differentiatedby using different identification schemes. If no scheme is given, it should be known to all tradeparties, e.g. a previously exchanged
| description | string | Yes | Further legal information that is relevant for the product end user

## addDocumentProductEndUserGlobalId

Add a global id for the Product Enduser Trade Party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | Yes | The identifier is uniquely assigned to a party by a global registration organization.
| globalIDType | string | Yes | If the identifier is used for the identification scheme, it must be selected from the entries inthe list published by the ISO / IEC 6523 Maintenance Agency.

## addDocumentProductEndUserTaxRegistration

Add Tax registration to Product Enduser Trade Party

The local identification (defined by the party's address) of the party for tax purposes or a reference that enables the partyto indicate his reporting status for tax purposes The sales tax identification number of the partyNote: This information may affect how the buyer the invoice settled (such as in relation to social security contributions). Soe.g. In some countries, if the party is not reported for tax, the buyer will withhold the tax amount and pay it on behalf of theparty. Sales tax number with a prefixed country code. A supplier registered as subject to VAT must provide his sales taxidentification number, unless he uses a tax agent.

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | Yes | Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | Yes | Tax number of the seller or sales tax identification number of the seller

## setDocumentProductEndUserAddress

Sets the postal address of the Product Enduser party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | Yes | The main line in the product end users address. This is usually the street name and house number orthe post office box
| linetwo | string | Yes | Line 2 of the product end users address. This is an additional address line in an address that can beused to provide additional details in addition to the main line
| linethree | string | Yes | Line 3 of the product end users address. This is an additional address line in an address that can beused to provide additional details in addition to the main line
| postcode | string | Yes | Identifier for a group of properties, such as a zip code
| city | string | Yes | Usual name of the city or municipality in which the product end users address is located
| country | string | Yes | Code used to identify the country. If no tax agent is specified, this is the country in which the sales taxis due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for therepresentation of names of countries and their subdivisions”
| subdivision | string | Yes | The product end users state

## setDocumentProductEndUserLegalOrganisation

Set legal organisation of the Product Enduser party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | Yes | An identifier issued by an official registrar that identifies theproduct end user as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,it should be known to all trade parties
| legalorgtype | string | Yes | The identifier for the identification scheme of the legalregistration of the product end user. If the identification scheme is used, it must be selected fromISO/IEC 6523 list
| legalorgname | string | Yes | A name by which the product end user is known, if different from the productend users name (also known as the company name)

## setDocumentProductEndUserContact

Set contact of the Product Enduser party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | Detailed information on the product end user's phone number
| contactfaxno | string | Yes | Detailed information on the product end user's fax number
| contactemailadd | string | Yes | Detailed information on the product end user's email address

## addDocumentProductEndUserContact

Add an additional contact to the Product Enduser party. This is only supported inEXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | Detailed information on the product end user's phone number
| contactfaxno | string | Yes | Detailed information on the product end user's fax number
| contactemailadd | string | Yes | Detailed information on the product end user's email address

## setDocumentShipTo

Ship-To

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | Yes | __BT-70, From BASIC WL__ The name of the party to whom the goods are being delivered or for whom the services are being performed. Must be used if the recipient of the goods or services is not the same as the buyer.
| id | string | Yes | __BT-71, From BASIC WL__ An identifier for the place where the goods are delivered or where the services are provided. Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and seller, e.g. a previously exchanged identifier assigned by the buyer or seller.
| description | string | Yes | __BT-, From __ Further legal information that is relevant for the party

## addDocumentShipTolId

Add an id to the Ship-to Trade Party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | No | __BT-71, From BASIC WL__ An identifier for the place where the goods are delivered or where the services are provided. Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should be known to the buyer and seller, e.g. a previously exchanged identifier assigned by the buyer or seller.

## addDocumentShipToGlobalId

Add a global id for the Ship-to Trade Party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | Yes | __BT-71-0, From __ Global identifier of the goods recipient
| globalIDType | string | Yes | __BT-71-1, From __ Type of global identification number, must be selected from the entries in the list published by the ISO / IEC 6523 Maintenance Agency.

## addDocumentShipToTaxRegistration

Add Tax registration to Ship-To Trade party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | Yes | __BT-, From __ Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | Yes | __BT-, From __ Tax number of the seller or sales tax identification number of the seller

## setDocumentShipToAddress

Sets the postal address of the Ship-To party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | Yes | __BT-75, From BASIC WL__ The main line in the party's address. This is usually the street name and house number or the post office box
| linetwo | string | Yes | __BT-76, From BASIC WL__ Line 2 of the party's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| linethree | string | Yes | __BT-165, From BASIC WL__ Line 3 of the party's address. This is an additional address line in an address that can be used to provide additional details in addition to the main line
| postcode | string | Yes | __BT-78, From BASIC WL__ Identifier for a group of properties, such as a zip code
| city | string | Yes | __BT-77, From BASIC WL__ Usual name of the city or municipality in which the party's address is located
| country | string | Yes | __BT-80, From BASIC WL__ Code used to identify the country. If no tax agent is specified, this is the country in which the sales tax is due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”
| subdivision | string | Yes | __BT-79, From BASIC WL__ The party's state

## setDocumentShipToLegalOrganisation

Set legal organisation of the Ship-To party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | Yes | An identifier issued by an official registrar that identifies theparty as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,it should be known to the buyer or seller party
| legalorgtype | string | Yes | The identifier for the identification scheme of the legalregistration of the party. In particular, the following scheme codes are used: 0021 : SWIFT, 0088 : EAN,0060 : DUNS, 0177 : ODETTE
| legalorgname | string | Yes | A name by which the party is known, if different from the party's name(also known as the company name)

## setDocumentShipToContact

Set contact of the Ship-To party. All formerly assigned contacts will beoverwritten

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | Detailed information on the party's phone number
| contactfaxno | string | Yes | Detailed information on the party's fax number
| contactemailadd | string | Yes | Detailed information on the party's email address

## addDocumentShipToContact

Add a contact to the Ship-To party. This is actually only possible inthe EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | Detailed information on the party's phone number
| contactfaxno | string | Yes | Detailed information on the party's fax number
| contactemailadd | string | Yes | Detailed information on the party's email address

## setDocumentUltimateShipTo

Detailed information on the different end recipient

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | No | Name or company name of the different end recipient
| id | string | Yes | Identification of the different end recipient. Multiple IDs can be assigned or specified. They can bedifferentiated by using different identification schemes.
| description | string | Yes | Further legal information that is relevant for the different end recipient

## addDocumentUltimateShipToId

Add an id to the different end recipient party

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | No | Identification of the different end recipient. Multiple IDs can be assigned or specified. They can bedifferentiated by using different identification schemes.

## addDocumentUltimateShipToGlobalId

Add a global id for the different end recipient party

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | Yes | Global identifier of the goods recipient
| globalIDType | string | Yes | Type of global identification number, must be selected from the entries inthe list published by the ISO / IEC 6523 Maintenance Agency.

## addDocumentUltimateShipToTaxRegistration

Add Tax registration to the different end recipient party

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | Yes | Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | Yes | Tax number of the seller or sales tax identification number of the seller

## setDocumentUltimateShipToAddress

Sets the postal address of the different end recipient

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | Yes | The main line in the party's address. This is usually the street name and house number orthe post office box. For major customer addresses, this field must be filled with "-".
| linetwo | string | Yes | Line 2 of the party's address. This is an additional address line in an address that can beused to provide additional details in addition to the main line
| linethree | string | Yes | Line 3 of the party's address. This is an additional address line in an address that can beused to provide additional details in addition to the main line
| postcode | string | Yes | Identifier for a group of properties, such as a zip code
| city | string | Yes | Usual name of the city or municipality in which the party's address is located
| country | string | Yes | Code used to identify the country. If no tax agent is specified, this is the country in which the sales taxis due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for therepresentation of names of countries and their subdivisions”
| subdivision | string | Yes | The party's state

## setDocumentUltimateShipToLegalOrganisation

Set legal organisation of the different end recipient

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | Yes | An identifier issued by an official registrar that identifies theparty as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,it should be known to the buyer or seller party
| legalorgtype | string | Yes | The identifier for the identification scheme of the legal registration of the party. In particular,the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalorgname | string | Yes | A name by which the party is known, if different from the party's name (also known as the company name)

## setDocumentUltimateShipToContact

Set contact of the different end recipient

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | Detailed information on the party's phone number
| contactfaxno | string | Yes | Detailed information on the party's fax number
| contactemailadd | string | Yes | Detailed information on the party's email address

## addDocumentUltimateShipToContact

Add an additional contact to the different end recipient. This is only supported in theEXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | Detailed information on the party's phone number
| contactfaxno | string | Yes | Detailed information on the party's fax number
| contactemailadd | string | Yes | Detailed information on the party's email address

## setDocumentShipFrom

Set detailed information of the deviating consignor party

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | No | The name of the party
| id | string | Yes | An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by usingdifferent identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g.a previously exchanged identifier assigned by the buyer or seller.
| description | string | Yes | Further legal information that is relevant for the party

## addDocumentShipFromId

Add an id to the deviating consignor party

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | No | An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by usingdifferent identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g.a previously exchanged identifier assigned by the buyer or seller.

## addDocumentShipFromGlobalId

Add a global id for the deviating consignor party

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | Yes | Global identifier of the goods recipient
| globalIDType | string | Yes | Type of global identification number, must be selected from the entries inthe list published by the ISO / IEC 6523 Maintenance Agency.

## addDocumentShipFromTaxRegistration

Add Tax registration to the deviating consignor party

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | Yes | Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | Yes | Tax number of the seller or sales tax identification number of the seller

## setDocumentShipFromAddress

Sets the postal address of the deviating consignor party

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | Yes | The main line in the party's address. This is usually the street name and house number orthe post office box
| linetwo | string | Yes | Line 2 of the party's address. This is an additional address line in an address that can beused to provide additional details in addition to the main line
| linethree | string | Yes | Line 3 of the party's address. This is an additional address line in an address that can beused to provide additional details in addition to the main line
| postcode | string | Yes | Identifier for a group of properties, such as a zip code
| city | string | Yes | Usual name of the city or municipality in which the party's address is located
| country | string | Yes | Code used to identify the country. If no tax agent is specified, this is the country in which the sales taxis due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for therepresentation of names of countries and their subdivisions”
| subdivision | string | Yes | The party's state

## setDocumentShipFromLegalOrganisation

Set legal organisation of the deviating consignor party

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | Yes | An identifier issued by an official registrar that identifies theparty as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,it should be known to the buyer or seller party
| legalorgtype | string | Yes | The identifier for the identification scheme of the legal registration of the party. In particular,the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalorgname | string | Yes | A name by which the party is known, if different from the party's name (also known as the company name)

## setDocumentShipFromContact

Set contact of the deviating consignor party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | Detailed information on the party's phone number
| contactfaxno | string | Yes | Detailed information on the party's fax number
| contactemailadd | string | Yes | Detailed information on the party's email address

## addDocumentShipFromContact

Add an additional contact to the deviating consignor party. This is only supported in theEXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | Detailed information on the party's phone number
| contactfaxno | string | Yes | Detailed information on the party's fax number
| contactemailadd | string | Yes | Detailed information on the party's email address

## setDocumentInvoicer

Invoicer (Rechnungssteller)

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | No | The name of the party
| id | string | Yes | An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by usingdifferent identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g.a previously exchanged identifier assigned by the buyer or seller.
| description | string | Yes | Further legal information that is relevant for the party

## addDocumentInvoicerId

Add an id to the Invoicer Trade Party

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | No | An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by usingdifferent identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g.a previously exchanged identifier assigned by the buyer or seller.

## addDocumentInvoicerGlobalId

Add a global id for the Invoicer Trade Party

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | Yes | Global identifier of the goods recipient
| globalIDType | string | Yes | Type of global identification number, must be selected from the entries inthe list published by the ISO / IEC 6523 Maintenance Agency.

## addDocumentInvoicerTaxRegistration

Add Tax registration to Invoicer Trade Party

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | Yes | Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | Yes | Tax number of the seller or sales tax identification number of the seller

## setDocumentInvoicerAddress

Sets the postal address of the ultimate Ship-from party

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | Yes | The main line in the party's address. This is usually the street name and house number orthe post office box
| linetwo | string | Yes | Line 2 of the party's address. This is an additional address line in an address that can beused to provide additional details in addition to the main line
| linethree | string | Yes | Line 3 of the party's address. This is an additional address line in an address that can beused to provide additional details in addition to the main line
| postcode | string | Yes | Identifier for a group of properties, such as a zip code
| city | string | Yes | Usual name of the city or municipality in which the party's address is located
| country | string | Yes | Code used to identify the country. If no tax agent is specified, this is the country in which the sales taxis due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for therepresentation of names of countries and their subdivisions”
| subdivision | string | Yes | The party's state

## setDocumentInvoicerLegalOrganisation

Set legal organisation of the ultimate Ship-from party

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | Yes | An identifier issued by an official registrar that identifies theparty as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,it should be known to the buyer or seller party
| legalorgtype | string | Yes | The identifier for the identification scheme of the legal registration of the party. In particular,the following scheme codes are used: 0021 : SWIFT, 0088 : EAN,* 0060 : DUNS, 0177 : ODETTE
| legalorgname | string | Yes | A name by which the party is known, if different from the party's name (also known as the company name)

## setDocumentInvoicerContact

Set contact of the ultimate Ship-from party

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | Detailed information on the party's phone number
| contactfaxno | string | Yes | Detailed information on the party's fax number
| contactemailadd | string | Yes | Detailed information on the party's email address

## addDocumentInvoicerContact

Add an additional contact to the ultimate Ship-from party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | Detailed information on the party's phone number
| contactfaxno | string | Yes | Detailed information on the party's fax number
| contactemailadd | string | Yes | Detailed information on the party's email address

## setDocumentInvoicee

Set detailed information on the different invoice recipient,

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | No | The name of the party
| id | string | Yes | An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by usingdifferent identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g.a previously exchanged identifier assigned by the buyer or seller.
| description | string | Yes | Further legal information that is relevant for the party

## addDocumentInvoiceeId

Add an id to the Invoicee Trade Party

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | No | An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by usingdifferent identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g.a previously exchanged identifier assigned by the buyer or seller.

## addDocumentInvoiceeGlobalId

Add a global id for the Invoicee Trade Party

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | Yes | Global identification number
| globalIDType | string | Yes | Type of global identification number, must be selected from the entries inthe list published by the ISO / IEC 6523 Maintenance Agency.

## addDocumentInvoiceeTaxRegistration

Add Tax registration to Invoicer Trade Party

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | Yes | Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | Yes | Tax number of the seller or sales tax identification number of the seller

## setDocumentInvoiceeAddress

Sets the postal address of the ultimate Ship-from party

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | Yes | The main line in the party's address. This is usually the street name and house number orthe post office box
| linetwo | string | Yes | Line 2 of the party's address. This is an additional address line in an address that can beused to provide additional details in addition to the main line
| linethree | string | Yes | Line 3 of the party's address. This is an additional address line in an address that can beused to provide additional details in addition to the main line
| postcode | string | Yes | Identifier for a group of properties, such as a zip code
| city | string | Yes | Usual name of the city or municipality in which the party's address is located
| country | string | Yes | Code used to identify the country. If no tax agent is specified, this is the country in which the sales taxis due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for therepresentation of names of countries and their subdivisions”
| subdivision | string | Yes | The party's state

## setDocumentInvoiceeLegalOrganisation

Set legal organisation of the ultimate Ship-from party

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | Yes | An identifier issued by an official registrar that identifies theparty as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,it should be known to the buyer or seller party
| legalorgtype | string | Yes | The identifier for the identification scheme of the legal registration of the party. In particular,the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalorgname | string | Yes | A name by which the party is known, if different from the party's name (also known as the company name)

## setDocumentInvoiceeContact

Set contact of the ultimate Ship-from party

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | Detailed information on the party's phone number
| contactfaxno | string | Yes | Detailed information on the party's fax number
| contactemailadd | string | Yes | Detailed information on the party's email address

## addDocumentInvoiceeContact

Add an additional contact to the ultimate Ship-from party. This is only supported in theEXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | Detailed information on the party's phone number
| contactfaxno | string | Yes | Detailed information on the party's fax number
| contactemailadd | string | Yes | Detailed information on the party's email address

## setDocumentPayee

Set detailed information about the payee, i.e. about the place that receives the payment.

The role of the payee may also be performed by a party other than the seller, e.g. by a factoring service.

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | No | __BT-59, From BASIC WL__ The name of the party. Must be used if the payee is not the same as the seller. However, the name of the payee may match the name of the seller.
| id | string | Yes | __BT-60, From BASIC WL__ An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g. a previously exchanged identifier assigned by the buyer or seller.
| description | string | Yes | __BT-, From __ Further legal information that is relevant for the party

## addDocumentPayeeId

Add an id to the payee trade party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | No | __BT-60, From BASIC WL__ An identifier for the party. Multiple IDs can be assigned or specified. They can be differentiated by using different identification schemes. If no scheme is given, it should  be known to the buyer and seller, e.g. a previously exchanged identifier assigned by the buyer or seller.

## addDocumentPayeeGlobalId

Add a global id for the payee trade party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | Yes | Global identification number
| globalIDType | string | Yes | Type of global identification number, must be selected from the entries inthe list published by the ISO / IEC 6523 Maintenance Agency.

## addDocumentPayeeTaxRegistration

Add Tax registration to payee trade party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | Yes | __BT-, From BASIC WL__ Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | Yes | __BT-60, From BASIC WL__ Tax number of the seller or sales tax identification number of the seller

## setDocumentPayeeAddress

Sets the postal address of the payee trade party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | Yes | The main line in the party's address. This is usually the street name and house number orthe post office box
| linetwo | string | Yes | Line 2 of the party's address. This is an additional address line in an address that can beused to provide additional details in addition to the main line
| linethree | string | Yes | Line 3 of the party's address. This is an additional address line in an address that can beused to provide additional details in addition to the main line
| postcode | string | Yes | Identifier for a group of properties, such as a zip code
| city | string | Yes | Usual name of the city or municipality in which the party's address is located
| country | string | Yes | Code used to identify the country. If no tax agent is specified, this is the country in which the sales taxis due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for therepresentation of names of countries and their subdivisions”
| subdivision | string | Yes | The party's state

## setDocumentPayeeLegalOrganisation

Set legal organisation of the payee trade party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | Yes | __BT-61, From BASIC WL__ An identifier issued by an official registrar that identifies the party as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided, it should be known to the buyer or seller party
| legalorgtype | string | Yes | __BT-, From __ The identifier for the identification scheme of the legal registration of the party. In particular, the following scheme codes are used: 0021 : SWIFT, 0088 : EAN, 0060 : DUNS, 0177 : ODETTE
| legalorgname | string | Yes | __BT-, From __ A name by which the party is known, if different from the party's name (also known as the company name)

## setDocumentPayeeContact

Set contact of the payee trade party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | Detailed information on the party's phone number
| contactfaxno | string | Yes | Detailed information on the party's fax number
| contactemailadd | string | Yes | Detailed information on the party's email address

## addDocumentPayeeContact

Add an additional contact to the payee trade party. Note this is only supported in theEXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | Detailed information on the party's phone number
| contactfaxno | string | Yes | Detailed information on the party's fax number
| contactemailadd | string | Yes | Detailed information on the party's email address

## setDocumentDeliveryTerms

Set information on the delivery conditions

__Note__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| code | string | Yes | 

## setDocumentSellerOrderReferencedDocument

Set details of the associated order confirmation

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | No | __BT-14, From EN 16931__ An identifier issued by the seller for a referenced sales order (Order confirmation number)
| issueddate | DateTime | Yes | __BT-, From __ Order confirmation date

## setDocumentBuyerOrderReferencedDocument

Set details of the related buyer order

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | Yes | __BT-13, From MINIMUM__ An identifier issued by the buyer for a referenced order (order number)
| issueddate | DateTime | Yes | __BT-, From __ Date of order

## setDocumentContractReferencedDocument

Set details of the associated contract

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | Yes | __BT-12, From BASIC WL__ The contract reference should be assigned once in the context of the specific trade relationship and for a defined period of time (contract number)
| issueddate | DateTime | Yes | __BT-, From __ Contract date

## addDocumentAdditionalReferencedDocument

Set information about billing documents that provide evidence of claims made in the bill

__Notes__- The documents justifying the invoice can be used to reference a document number, which should be  known to the recipient, as well as an external document (referenced by a URL) or an embedded document (such  as a timesheet as a PDF file). The option of linking to an external document is e.g. required when it comes  to large attachments and / or sensitive information, e.g. for personal services, which must be separated  from the bill- Use ZugferdDocumentReader::firstDocumentAdditionalReferencedDocument and  ZugferdDocumentReader::nextDocumentAdditionalReferencedDocument to seek between multiple additional referenced  documents

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | No | The identifier of the tender or lot to which the invoice relates, or an identifier specified by the seller foran object on which the invoice is based, or an identifier of the document on which the invoice is based.
| typecode | string | No | Type of referenced document (See codelist UNTDID 1001)- Code 916 "reference paper" is used to reference the identification of the document on which the invoice is based- Code 50 "Price / sales catalog response" is used to reference the tender or the lot- Code 130 "invoice data sheet" is used to reference an identifier for an object specified by the seller.
| uriid | string | Yes | The Uniform Resource Locator (URL) at which the external document is available. A means of finding the resourceincluding the primary access method intended for it, e.g. http: // or ftp: //. The location of the external documentmust be used if the buyer needs additional information to support the amounts billed. External documents are not partof the invoice. Access to external documents can involve certain risks.
| name | mixed | No | A description of the document, e.g. Hourly billing, usage or consumption report, etc.
| reftypecode | string | Yes | The identifier for the identification scheme of the identifier of the item invoiced. If it is not clear to therecipient which scheme is used for the identifier, an identifier of the scheme should be used, which must be selectedfrom UNTDID 1153 in accordance with the code list entries.
| issueddate | DateTime | Yes | Document date
| binarydatafilename | string | Yes | Contains a file name of an attachment document embedded as a binary object

## setDocumentInvoiceReferencedDocument

Set a Reference to the previous invoice

To be used if:- a previous invoice is corrected- reference is made from a final invoice to previous partial invoices- reference is made from a final invoice to previous invoices for advance payments.     *

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | No | __BT-25, From BASIC WL__ The identification of an invoice previously sent by the seller
| typecode | string | Yes | Type of previous invoice (code)
| issueddate | DateTime | Yes | __BT-26, From BASIC WL__ Date of the previous invoice

## addDocumentInvoiceReferencedDocument

Add a Reference to the previous invoice

To be used if:- a previous invoice is corrected- reference is made from a final invoice to previous partial invoices- reference is made from a final invoice to previous invoices for advance payments.     *

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | No | __BT-25, From BASIC WL__ The identification of an invoice previously sent by the seller
| typecode | string | Yes | Type of previous invoice (code)
| issueddate | DateTime | Yes | __BT-26, From BASIC WL__ Date of the previous invoice

## setDocumentProcuringProject

Set Details of a project reference

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | No | __BT-11, From EN 16931__ Project Data
| name | string | No | __BT-, From __ Project Name

## addDocumentUltimateCustomerOrderReferencedDocument

Add a reference of the ultimate customer order

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | No | 
| issueddate | DateTime | Yes | 

## setDocumentSupplyChainEvent

Set detailed information on the actual delivery

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| date | DateTime | Yes | __BT-72, From BASIC WL__ Actual delivery time

## setDocumentDespatchAdviceReferencedDocument

Set detailed information on the associated shipping notification

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | Yes | __BT-16, From BASIC WL__ Shipping notification reference
| issueddate | DateTime | Yes | __BT-, From __ Shipping notification date

## setDocumentReceivingAdviceReferencedDocument

Set detailed information on the associated goods receipt notification

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | No | __BT-15, From EN 16931__ An identifier for a referenced goods receipt notification (Goods receipt number)
| issueddate | DateTime | Yes | __BT-, From __ Goods receipt date

## setDocumentDeliveryNoteReferencedDocument

Set detailed information on the associated delivery note

__Notes__- This is only available in the EXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | No | Delivery receipt number
| issueddate | DateTime | Yes | Delivery receipt date

## addDocumentPaymentMean

Add detailed information on the payment method

__Notes__- The SpecifiedTradeSettlementPaymentMeans element can only be repeated for each bank account if  several bank accounts are to be transferred for transfers. The code for the payment method in the Typecode  element must therefore not differ in the repetitions. The elements ApplicableTradeSettlementFinancialCard  and PayerPartyDebtorFinancialAccount must not be specified for bank transfers.

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| typecode | string | No | __BT-81, From BASIC WL__ The expected or used means of payment, expressed as a code. The entries from the UNTDID 4461 code list must be used. A distinction should be made between SEPA and non-SEPA payments as well as between credit payments, direct debits, card payments and other means of payment In particular, the following codes can be used:- 10: cash - 20: check - 30: transfer - 42: Payment to bank account - 48: Card payment - 49: direct debit - 57: Standing order - 58: SEPA Credit Transfer - 59: SEPA Direct Debit - 97: Report
| information | string | Yes | __BT-82, From EN 16931__ The expected or used means of payment expressed in text form, e.g. cash, bank transfer, direct debit, credit card, etc.
| cardType | string | Yes | __BT-, From __ The type of the card
| cardId | string | Yes | __BT-84, From BASIC WL__ The primary account number (PAN) to which the card used for payment belongs. In accordance with card payment security standards, an invoice should never contain a full payment card master account number. The following specification of the PCI Security Standards Council currently applies: The first 6 and last 4 digits at most are to be displayed
| cardHolderName | string | Yes | __BT-, From __ Name of the payment card holder
| buyerIban | string | Yes | __BT-91, From BASIC WL__ Direct debit: ID of the account to be debited
| payeeIban | string | Yes | __BT-, From __ Transfer: A unique identifier for the financial account held with a payment service provider to which the payment should be made, e.g. Use an IBAN (in the case of a SEPA payment) for a national ProprietaryID account number
| payeeAccountName | string | Yes | __BT-, From __ The name of the payment account held with a payment service provider to which the payment should be made. Information only required if different from the name of the payee / seller
| payeePropId | string | Yes | __BT-, From __ National account number (not for SEPA)
| payeeBic | string | Yes | __BT-, From __ Seller's banking institution, An identifier for the payment service provider with whom the payment account is managed, such as the BIC or a national bank code, if required. No identification scheme is to be used.

## addDocumentPaymentMeanToCreditTransfer

Sets the document payment means to _SEPA Credit Transfer_German translation: _Überweisung_

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| payeeIban | string | No | Transfer: A unique identifier for the financial account held with a payment service provider to whichthe payment should be made, e.g. Use an IBAN (in the case of a SEPA payment) for a national ProprietaryIDaccount number
| payeeAccountName | string | Yes | The name of the payment account held with a payment service provider to which the payment should be made.Information only required if different from the name of the payee / seller
| payeePropId | string | Yes | National account number (not for SEPA)
| payeeBic | string | Yes | Seller's banking institution, An identifier for the payment service provider with whom the payment accountis managed, such as the BIC or a national bank code, if required. No identification scheme is to be used.
| paymentReference | string | Yes | Intended use for payment. It can also be set using `setDocumentGeneralPaymentInformation()`.

## addDocumentPaymentMeanToDirectDebit

Sets the document payment means to _SEPA Direct Debit_

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| buyerIban | string | No | Direct debit: ID of the account to be debited
| creditorReferenceID | string | Yes | Identifier of the creditor (German: "Gläubiger ID").It can also be set using `setDocumentGeneralPaymentInformation()`.

## addDocumentPaymentMeanToPaymentCard

Sets the document payment means to _Payment card_

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| cardType | string | No | The type of the card, such as VISA, American Express, Master Card.
| cardId | string | No | The primary account number (PAN) to which the card used for payment belongs. In accordance with cardpayment security standards, an invoice should never contain a full payment card master account number.The following specification of the PCI Security Standards Council currently applies: The first 6 andlast 4 digits at most are to be displayed
| cardHolderName | string | Yes | Name of the payment card holder

## addDocumentTax

Add a VAT breakdown (at document level)

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | No | __BT-118, From BASIC WL__ Coded description of a sales tax categoryThe following entries from UNTDID 5305 are used (details in brackets):- Standard rate (sales tax is due according to the normal procedure)- Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)- Tax exempt (USt./IGIC/IPSI)- Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)- VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)- Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)- Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)- Canary Islands general indirect tax (IGIC tax applies)- IPSI (tax for Ceuta / Melilla) applies.The codes for the VAT category are as follows:- S = sales tax is due at the normal rate- Z = goods to be taxed according to the zero rate- E = tax exempt- AE = reversal of tax liability- K = VAT is not shown for intra-community deliveries- G = tax not levied due to export outside the EU- O = Outside the tax scope- L = IGIC (Canary Islands)- M = IPSI (Ceuta / Melilla)
| typeCode | string | No | __BT-118-0, From BASIC WL__ Coded description of a sales tax category. Note: Fixed value = "VAT"
| basisAmount | float | No | __BT-116, From BASIC WL__ Tax base amount, Each sales tax breakdown must show a category-specific tax base amount.
| calculatedAmount | float | No | __BT-117, From BASIC WL__ The total amount to be paid for the relevant VAT category. Note: Calculated by multiplying the amount to be taxed according to the sales tax category by the sales tax rate applicable for the sales tax category concerned
| rateApplicablePercent | float | Yes | __BT-119, From BASIC WL__ The sales tax rate, expressed as the percentage applicable to the sales tax category in question. Note: The code of the sales tax category and the category-specific sales tax rate must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)
| exemptionReason | string | Yes | __BT-120, From BASIC WL__ Reason for tax exemption (free text)
| exemptionReasonCode | string | Yes | __BT-121, From BASIC WL__ Reason given in code form for the exemption of the amount from VAT. Note: Code list issued and maintained by the Connecting Europe Facility.
| lineTotalBasisAmount | float | Yes | __BT-, From __ Tax rate goods amount
| allowanceChargeBasisAmount | float | Yes | __BT-, From __ Total amount of surcharges and deductions of the tax rate at document level
| taxPointDate | DateTime | Yes | __BT-, From __ Specification of a date, in accordance with the sales tax guideline, on which the sales tax for the seller and for the buyer becomes relevant for accounting, insofar as this date can be determined and differs from the invoice dateNote: The tax collection date for VAT purposes is usually the date the goods were delivered or the service was completed (the base tax date). There are a few variations. For further information, please refer to Article 226 (7) of Council Directive 2006/112 / EC. This element is required if thedate set for the sales tax return differs from the invoice date. Both the buyer and the seller should use the delivery date for VAT returns, if provided by the seller. This is not used in Germany. Instead, the delivery and service date must be specified.
| dueDateTypeCode | string | Yes | __BT-8, From BASIC WL__ The code for the date on which sales tax becomes relevant for the seller and the buyer.The code must distinguish between the following entries from UNTDID 2005:- date of issue of the invoice document- actual delivery date- Date of payment.The VAT Collection Date Code is used when the VAT Collection Date is not known for VAT purposeswhen the invoice is issued.The semantic values cited in the standard, which are represented by the values 3, 35, 432 inUNTDID2005, are mapped to the following values of UNTDID2475, which is the relevant code listsupported by CII 16B:- 5: date of issue of the invoice- 29: Delivery date, current status- 72: Paid to dateIn Germany, the date of delivery and service is decisive.

## addDocumentTaxSimple

Add a VAT breakdown (at document level) in a more simple way

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | No | Coded description of a sales tax categoryThe following entries from UNTDID 5305 are used (details in brackets): - Standard rate (sales tax is due according to the normal procedure) - Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero) - Tax exempt (USt./IGIC/IPSI) - Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply) - VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries) - Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU) - Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI) - Canary Islands general indirect tax (IGIC tax applies) - IPSI (tax for Ceuta / Melilla) applies.The codes for the VAT category are as follows: - S = sales tax is due at the normal rate - Z = goods to be taxed according to the zero rate - E = tax exempt - AE = reversal of tax liability - K = VAT is not shown for intra-community deliveries - G = tax not levied due to export outside the EU - O = Outside the tax scope - L = IGIC (Canary Islands) - M = IPSI (Ceuta / Melilla)
| typeCode | string | No | Coded description of a sales tax category. Note: Fixed value = "VAT"
| basisAmount | float | No | Tax base amount, Each sales tax breakdown must show a category-specific tax base amount.
| calculatedAmount | float | No | The total amount to be paid for the relevant VAT category. Note: Calculated by multiplyingthe amount to be taxed according to the sales tax category by the sales tax rate applicablefor the sales tax category concerned
| rateApplicablePercent | float | Yes | The sales tax rate, expressed as the percentage applicable to the sales tax category inquestion. Note: The code of the sales tax category and the category-specific sales tax ratemust correspond to one another. The value to be given is the percentage. For example, thevalue 20 is given for 20% (and not 0.2)

## setDocumentBillingPeriod

Get detailed information on the billing period

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| startdate | DateTime | Yes | __BT-73, From BASIC WL__ Start of the billing period
| endDate | DateTime | Yes | __BT-74, From BASIC WL__ End of the billing period
| description | string | Yes | __BT-, From __ Further information of the billing period

## addDocumentAllowanceCharge

Add information about surcharges and charges applicable to the bill as a whole, Deductions,such as for withheld taxes may also be specified in this group

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | No | __BT-92/BT-99, From BASIC WL__ Amount of the surcharge or discount at document level
| isCharge | bool | No | __BT-20-1/BT-21-1, From BASIC WL__ Switch that indicates whether the following data refer to an surcharge or a discount, true means that this an charge
| taxCategoryCode | string | No | __BT-95/BT-102, From BASIC WL__ A coded indication of which sales tax category applies to the surcharge or deduction at document levelThe following entries from UNTDID 5305 are used (details in brackets):- Standard rate (sales tax is due according to the normal procedure)- Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)- Tax exempt (USt./IGIC/IPSI)- Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)- VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)- Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)- Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)- Canary Islands general indirect tax (IGIC tax applies)- IPSI (tax for Ceuta / Melilla) applies.The codes for the VAT category are as follows:- S = sales tax is due at the normal rate- Z = goods to be taxed according to the zero rate- E = tax exempt- AE = reversal of tax liability- K = VAT is not shown for intra-community deliveries- G = tax not levied due to export outside the EU- O = Outside the tax scope- L = IGIC (Canary Islands)- M = IPSI (Ceuta/Melilla)
| taxTypeCode | string | No | __BT-95-0/BT-102-0, From BASIC WL__ Code for the VAT category of the surcharge or charge at document level. Note: Fixed value = "VAT"
| rateApplicablePercent | float | Yes | __BT-96/BT-103, From BASIC WL__ VAT rate for the surcharge or discount on document level. Note: The code of the sales tax category and the category-specific sales tax rate must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)
| sequence | float | Yes | __BT-, From __ Calculation order
| calculationPercent | float | Yes | __BT-94/BT-101, From BASIC WL__ Percentage surcharge or discount at document level
| basisAmount | float | Yes | __BT-93/BT-100, From BASIC WL__ The base amount that may be used in conjunction with the percentage of the surcharge or discount at document level to calculate the amount of the discount at document level
| basisQuantity | float | Yes | __BT-, From __ Basismenge des Rabatts
| basisQuantityUnitCode | string | Yes | __BT-, From __ Einheit der Preisbasismenge- Codeliste: Rec. N°20 Vollständige Liste, In Recommendation N°20 Intro 2.a ist beschrieben, dassbeide Listen kombiniert anzuwenden sind.- Codeliste: Rec. N°21 Vollständige Liste, In Recommendation N°20 Intro 2.a ist beschrieben, dassbeide Listen kombiniert anzuwenden sind.
| reasonCode | string | Yes | __BT-98/BT-105, From BASIC WL__ The reason given as a code for the surcharge or discount at document level. Note: Use entries from the UNTDID 5189 code list. The code of the reason for the surcharge or discount at document level and the reason for the surcharge or discount at document level must correspond to each otherCode list: UNTDID 7161 Complete list, code list: UNTDID 5189 RestrictedInclude PEPPOL subset:- 41 - Bonus for works ahead of schedule- 42 - Other bonus- 60 - Manufacturer’s consumer discount- 62 - Due to military status- 63 - Due to work accident- 64 - Special agreement- 65 - Production error discount- 66 - New outlet discount- 67 - Sample discount- 68 - End-of-range discount- 70 - Incoterm discount- 71 - Point of sales threshold allowance- 88 - Material surcharge/deduction- 95 - Discount- 100 - Special rebate- 102 - Fixed long term- 103 - Temporary- 104 - Standard- 105 - Yearly turnover
| reason | string | Yes | __BT-97/BT-104, From BASIC WL__ The reason given in text form for the surcharge or discount at document level

## addDocumentLogisticsServiceCharge

Add a logistical service fees (On document level)

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | No | Identification of the service fee
| appliedAmount | float | No | Amount of the service fee
| taxTypeCodes | array | Yes | Coded description of a sales tax category. Note: Fixed value = "VAT"
| taxCategoryCodes | array | Yes | Coded description of a sales tax categoryThe following entries from UNTDID 5305 are used (details in brackets): - Standard rate (sales tax is due according to the normal procedure) - Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero) - Tax exempt (USt./IGIC/IPSI) - Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply) - VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries) - Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU) - Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI) - Canary Islands general indirect tax (IGIC tax applies) - IPSI (tax for Ceuta / Melilla) applies.The codes for the VAT category are as follows: - S = sales tax is due at the normal rate - Z = goods to be taxed according to the zero rate - E = tax exempt - AE = reversal of tax liability - K = VAT is not shown for intra-community deliveries - G = tax not levied due to export outside the EU - O = Outside the tax scope - L = IGIC (Canary Islands) - M = IPSI (Ceuta / Melilla)
| rateApplicablePercents | array | Yes | The sales tax rate, expressed as the percentage applicable to the sales tax category inquestion. Note: The code of the sales tax category and the category-specific sales tax ratemust correspond to one another. The value to be given is the percentage. For example, thevalue 20 is given for 20% (and not 0.2)

## addDocumentPaymentTerm

Add a payment term

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | Yes | __BT-20, From _BASIC WL__ A text description of the payment terms that apply to the payment amount due (including a description of possible penalties). Note: This element can contain multiple lines and multiple conditions.
| dueDate | DateTime | Yes | __BT-9, From BASIC WL__ The date by which payment is due Note: The payment due date reflects the net payment due date. In the case of partial payments, this indicates the first due date of a net payment. The corresponding description of more complex payment terms can be given in BT--20.
| directDebitMandateID | string | Yes | __BT-89, From BASIC WL__ Unique identifier assigned by the payee to reference the direct debit authorization.__Note:__ Used to inform the buyer in advance about a SEPA direct debit. __Synonym:__ mandate reference for SEPA

## addDiscountTermsToPaymentTerms

Add discount Terms to last added payment term

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| calculationPercent | float | Yes | Percentage of the down payment
| basisDateTime | DateTime | Yes | Due date reference date
| basisPeriodMeasureValue | float | Yes | Due period
| basisPeriodMeasureUnitCode | string | Yes | Due period, unit
| basisAmount | float | Yes | Base amount of the down payment
| actualDiscountAmount | float | Yes | Amount of the down payment

## addDocumentReceivableSpecifiedTradeAccountingAccount

Add an AccountingAccountDetailinformationen zur Buchungsreferenz

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | Yes | __BT-19, From BASIC WL__ Posting reference of the byuer. If required, this reference shall be provided by the Buyer to the Seller prior to the issuing of the Invoice.
| typeCode | string | Yes | __BT-X-290, From EXTENDED__ Type of the posting referenceAllowed values:- 1 Financial- 2 Subsidiary- 3 Budget- 4 Cost Accounting- 5 Payable- 6 Job Cose Accounting

## addNewPosition

Adds a new position (line) to document

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineid | string | No | __BT-126, From BASIC__ A unique identifier for the relevant item within the invoice (item number)
| lineStatusCode | string | Yes | __BT-, From BASIC__ Indicates whether the invoice item contains prices that must be taken into account when calculating the invoice amount, or whether it only contains information. The following code should be used: TYPE_LINE
| lineStatusReasonCode | string | Yes | __BT-, From BASIC__ Adds the type to specify whether the invoice line is:- detail (normal position)- Subtotal- Information onlyIf the $lineStatusCode field is used, the LineStatusReasonCode field must use the following codes:- detail- grouping- information

## addNewTextPosition

Adds a new text-only position (line) to document

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineid | string | No | A unique identifier for the relevant item within the invoice (item number)
| lineStatusCode | string | Yes | Indicates whether the invoice item contains prices that must be taken into account whencalculating the invoice amount, or whether it only contains information.The following code should be used: TYPE_LINE
| lineStatusReasonCode | string | Yes | Adds the type to specify whether the invoice line is: - detail (normal position) - Subtotal - Information onlyIf the $lineStatusCode field is used, the LineStatusReasonCode field must use the following codes: - detail - grouping - information

## setDocumentPositionNote

Add detailed information on the free text on the position

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| content | string | Yes | __BT-127, From BASIC__ A free text that contains unstructured information that is relevant to the invoice item
| contentCode | string | Yes | __BT-, From __ Text modules agreed bilaterally, which are transmitted here as code.
| subjectCode | string | Yes | __BT-, From __ Free text for the position (code for the type)__Codelist:__ UNTDID 4451

## setDocumentPositionProductDetails

Adds product details to the last created position (line) in the document

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | No | __BT-153, From BASIC__ A name of the item (item name)
| description | string | Yes | __BT-154, From EN 16931__ A description of the item, the item description makes it possible to describe the item and its properties in more detail than is possible with the item name.
| sellerAssignedID | string | Yes | __BT-155, From EN 16931__ An identifier assigned to the item by the seller
| buyerAssignedID | string | Yes | __BT-156, From EN 16931__ An identifier assigned to the item by the buyer. The article number of the buyer is a clear, bilaterally agreed identification of the product. It can, for example, be the customer article number or the article number assigned by the manufacturer.
| globalIDType | string | Yes | __BT-157-1, From BASIC__ The scheme for $globalID
| globalID | string | Yes | __BT-157, From BASIC__ Identification of an article according to the registered scheme (Global identifier of the product, GTIN, ...)
| industryAssignedID | string | Yes | __BT-X-309, From EXTENDED__ ID assigned by the industry to the contained referenced product
| modelID | string | Yes | __BT-X-533, From EXTENDED__ A unique model identifier for this product
| batchID | string | Yes | __BT-X-534. From EXTENDED__ Identification of the batch (lot) of the product
| brandName | string | Yes | __BT-X-535. From EXTENDED__ The brand name, expressed as text, for this product
| modelName | string | Yes | __BT-X-536. From EXTENDED__ Model designation of the product

## addDocumentPositionProductCharacteristic

Add extra characteristics to the formerly added product.

Contains information about the characteristics of the goods and services invoiced

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | No | The name of the attribute or property of the product such as "Colour"
| value | string | No | The value of the attribute or property of the product such as "Red"
| typecode | string | Yes | Type of product property (code). The codes must be taken from theUNTDID 6313 codelist. Available only in the Extended-Profile
| valueMeasure | float | Yes | Value of the product property (numerical measurand)
| valueMeasureUnitCode | string | Yes | Unit of measurement of the measurand- Codeliste: Rec. N°20 Vollständige Liste, In Recommendation N°20 Intro 2.a ist beschrieben, dass  beide Listen kombiniert anzuwenden sind.- Codeliste: Rec. N°21 Vollständige Liste, In Recommendation N°20 Intro 2.a ist beschrieben, dass  beide Listen kombiniert anzuwenden sind.

## addDocumentPositionProductClassification

Add detailed information on product classification

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| classCode | string | No | A code for classifying the item by type or nature or essence or condition.__Note__: Classification codes are used to group similar items for different purposes, such as publicprocurement (using the Common Procurement Vocabulary [CPV]), e-commerce (UNSPSC), etc.
| className | string | Yes | Classification name
| listID | string | Yes | The identifier for the identification scheme of the identifier of the article classification__Note__: The identification scheme must be selected from the entries from UNTDID 7143.
| listVersionID | string | Yes | The version of the identification scheme

## setDocumentPositionProductOriginTradeCountry

Sets the detailed information on the product origin

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| country | string | No | __BT-159, From EN 16931__ The code indicating the country the goods came from__Note__: The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for the representation of names of countries and their subdivisions”.

## addDocumentPositionReferencedProduct

Add detailed information on included products. This information relates to theproduct that has just been added

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | No | Item name
| description | string | Yes | Item description
| sellerAssignedID | string | Yes | Item number of the seller
| buyerAssignedID | string | Yes | Item number of the buyer__Note__: The identifier of the product is a unique, bilaterally agreed identification of theproduct. It can, for example, be the customer article number or the article number assigned bythe manufacturer.
| globalID | string | Yes | Global identifier of the product__Note__: The global identifier of the product is a label uniquely assigned by the manufacturer,which is based on the rules of a global registration organization.
| globalIDType | string | Yes | Type of global item numberIn particular, the following codes can be used: * 0021: SWIFT * 0088: EAN * 0060: DUNS * 0177: ODETTE
| unitQuantity | float | Yes | Included quantity
| unitCode | string | Yes | Unit of measurement of the included quantity

## setDocumentPositionBuyerOrderReferencedDocument

Set details of the related buyer order position

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | No | __BT-13, From MINIMUM__ An identifier issued by the buyer for a referenced order (order number)
| lineid | string | No | __BT-132, From EN 16931__ An identifier for a position within an order placed by the buyer. Note: Reference is made to the order reference at the document level.
| issueddate | DateTime | Yes | __BT-, From __ Date of order

## setDocumentPositionContractReferencedDocument

Set details of the related contract position

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | No | The contract reference should be assigned once in the context of the specific trade relationship and for adefined period of time (contract number)
| lineid | string | No | Identifier of the according contract position
| issueddate | DateTime | Yes | Contract date

## addDocumentPositionAdditionalReferencedDocument

Add an additional Document reference on a position

__Notes__- The documents justifying the invoice can be used to reference a document number, which should be  known to the recipient, as well as an external document (referenced by a URL) or an embedded document (such  as a timesheet as a PDF file). The option of linking to an external document is e.g. required when it comes  to large attachments and / or sensitive information, e.g. for personal services, which must be separated  from the bill- Use ZugferdDocumentReader::firstDocumentAdditionalReferencedDocument and  ZugferdDocumentReader::nextDocumentAdditionalReferencedDocument to seek between multiple additional referenced  documents

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | No | The identifier of the tender or lot to which the invoice relates, or an identifier specified by the seller foran object on which the invoice is based, or an identifier of the document on which the invoice is based.
| typecode | string | No | Type of referenced document (See codelist UNTDID 1001)- Code 916 "reference paper" is used to reference the identification of the document on which the invoice is based- Code 50 "Price / sales catalog response" is used to reference the tender or the lot- Code 130 "invoice data sheet" is used to reference an identifier for an object specified by the seller.
| uriid | string | Yes | The Uniform Resource Locator (URL) at which the external document is available. A means of finding the resourceincluding the primary access method intended for it, e.g. http: // or ftp: //. The location of the external documentmust be used if the buyer needs additional information to support the amounts billed. External documents are not partof the invoice. Access to external documents can involve certain risks.
| lineid | string | Yes | The referenced position identifier in the additional document
| name | string | Yes | A description of the document, e.g. Hourly billing, usage or consumption report, etc.
| reftypecode | string | Yes | The identifier for the identification scheme of the identifier of the item invoiced. If it is not clear to therecipient which scheme is used for the identifier, an identifier of the scheme should be used, which must be selectedfrom UNTDID 1153 in accordance with the code list entries.
| issueddate | DateTime | Yes | Document date
| binarydatafilename | string | Yes | Contains a file name of an attachment document embedded as a binary object

## addDocumentPositionUltimateCustomerOrderReferencedDocument

Add a referennce to a ultimate customer order referenced document

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | No | 
| lineid | string | No | 
| issueddate | DateTime | Yes | 

## setDocumentPositionGrossPrice

Set the unit price excluding sales tax before deduction of the discount on the item price.

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| amount | float | No | __BT-148, From BASIC__ The unit price excluding sales tax before deduction of the discount on the item price.Note: If the price is shown according to the net calculation, the price must also be shown according to the gross calculation.
| basisQuantity | float | Yes | __BT-149-1, From BASIC__ The number of item units for which the price applies (price base quantity)
| basisQuantityUnitCode | string | Yes | __BT-150-1, From BASIC__ The unit code of the number of item units for which the price applies (price base quantity)

## addDocumentPositionGrossPriceAllowanceCharge

Detailed information on surcharges and discounts on item gross price

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | No | __BT-147, From BASIC__ Discount on the item price. The total discount subtracted from the gross price to calculate the net price. Note: Only applies if the discount is given per unit and is not included in the gross price.
| isCharge | bool | No | __BT-147-02, From BASIC__ Switch for surcharge/discount, if true then its an charge
| calculationPercent | float | Yes | __BT-, From BASIC__Discount/surcharge in percent. Up to level EN16931, only the final result of the discount (ActualAmount) is transferred
| basisAmount | float | Yes | __BT-, From BASIC__ Base amount of the discount/surcharge
| reason | string | Yes | __BT-, From BASIC__ Reason for surcharge/discount (free text)
| taxTypeCode | string | Yes | __BT-, From BASIC__
| taxCategoryCode | string | Yes | __BT-, From BASIC__
| rateApplicablePercent | float | Yes | __BT-, From BASIC__
| sequence | float | Yes | __BT-, From BASIC__
| basisQuantity | float | Yes | __BT-, From BASIC__
| basisQuantityUnitCode | string | Yes | __BT-, From BASIC__
| reasonCode | string | Yes | __BT-, From BASIC__

## setDocumentPositionNetPrice

Set detailed information on the net price of the item

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| amount | float | No | __BT-146, From BASIC__ Net price of the item
| basisQuantity | float | Yes | __BT-149, From BASIC__ Base quantity at the item price
| basisQuantityUnitCode | string | Yes | __BT-150, From BASIC__ Code of the unit of measurement of the base quantity at the item price

## setDocumentPositionNetPriceTax

Tax included for B2C on position level

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | No | __BT-, From __ Coded description of a sales tax categoryThe following entries from UNTDID 5305 are used (details in brackets):- Standard rate (sales tax is due according to the normal procedure)- Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)- Tax exempt (USt./IGIC/IPSI)- Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)- VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)- Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)- Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)- Canary Islands general indirect tax (IGIC tax applies)- IPSI (tax for Ceuta / Melilla) applies.The codes for the VAT category are as follows:- S = sales tax is due at the normal rate- Z = goods to be taxed according to the zero rate- E = tax exempt- AE = reversal of tax liability- K = VAT is not shown for intra-community deliveries- G = tax not levied due to export outside the EU- O = Outside the tax scope- L = IGIC (Canary Islands)- M = IPSI (Ceuta / Melilla)
| typeCode | string | No | __BT-, From __ Coded description of a sales tax category. Note: Fixed value = "VAT"
| rateApplicablePercent | float | No | __BT-, From __ The sales tax rate, expressed as the percentage applicable to the sales tax category in question. Note: The code of the sales tax category and the category-specific sales tax rate must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)
| calculatedAmount | float | No | __BT-, From __ The total amount to be paid for the relevant VAT category. Note: Calculated by multiplying the amount to be taxed according to the sales tax category by the sales tax rate applicable for the sales tax category concerned
| exemptionReason | string | Yes | __BT-, From __ Reason for tax exemption (free text)
| exemptionReasonCode | string | Yes | __BT-, From __ Reason given in code form for the exemption of the amount from VAT. Note: Code list issued and maintained by the Connecting Europe Facility.

## setDocumentPositionQuantity

Set the position Quantity

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| billedQuantity | float | No | __BT-129, From BASIC__ The quantity of individual items (goods or services) billed in the relevant line
| billedQuantityUnitCode | string | No | __BT-130, From BASIC__ The unit of measure applicable to the amount billed. Note: The unit of measurement must be taken from the lists from UN / ECE Recommendation No. 20 "Codes for Units of Measure Used in International Trade" and UN / ECE Recommendation No. 21 "Codes for Passengers, Types of Cargo, Packages and Packaging Materials (with Complementary Codes for Package Names)" using the UN / ECE Rec No. 20 Intro 2.a) can be selected.It should be noted that in most cases it is not necessary for buyers and sellers to fully implement these lists in their software. Sellers only need to support the entities necessary for their goods and services; Buyers only need to verify that the units used in the invoice match those in other documents (such as in Contracts, catalogs, orders and shipping notifications) match the units used.
| chargeFreeQuantity | float | Yes | __BT-, From __ Quantity, free of charge
| chargeFreeQuantityUnitCpde | string | Yes | __BT-, From __ Unit of measure code for the quantity free of charge
| packageQuantity | float | Yes | __BT-, From __ Number of packages
| packageQuantityUnitCode | string | Yes | __BT-, From __ Unit of measure code for number of packages

## setDocumentPositionShipTo

Set detailed information on the different ship-to party at item level

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | No | The name of the party to whom the goods are being delivered or for whom the services are beingperformed. Must be used if the recipient of the goods or services is not the same as the buyer.
| id | string | Yes | An identifier for the place where the goods are delivered or where the services are provided.Multiple IDs can be assigned or specified. They can be differentiated by using differentidentification schemes. If no scheme is given, it should be known to the buyer and seller, e.g.a previously exchanged identifier assigned by the buyer or seller.
| description | string | Yes | Further legal information that is relevant for the party

## addDocumentPositionShipToGlobalId

Add a global id for the Ship-to Trade Party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | Yes | The identifier is uniquely assigned to a party by a global registration organization.
| globalIDType | string | Yes | If the identifier is used for the identification scheme, it must be selected from the entries inthe list published by the ISO / IEC 6523 Maintenance Agency.

## addDocumentPositionShipToTaxRegistration

Add Tax registration to Ship-To Trade party

The local identification (defined by the party's address) of the party for tax purposes or a reference that enables the partyto indicate his reporting status for tax purposes The sales tax identification number of the partyNote: This information may affect how the buyer the invoice settled (such as in relation to social security contributions). Soe.g. In some countries, if the party is not reported for tax, the buyer will withhold the tax amount and pay it on behalf of theparty. Sales tax number with a prefixed country code. A supplier registered as subject to VAT must provide his sales taxidentification number, unless he uses a tax agent.

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | Yes | Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | Yes | Tax number of the seller or sales tax identification number of the seller

## setDocumentPositionShipToAddress

Sets the postal address of the Ship-To party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | Yes | The main line in the product end users address. This is usually the street name and house number orthe post office box
| linetwo | string | Yes | Line 2 of the product end users address. This is an additional address line in an address that can beused to provide additional details in addition to the main line
| linethree | string | Yes | Line 3 of the product end users address. This is an additional address line in an address that can beused to provide additional details in addition to the main line
| postcode | string | Yes | Identifier for a group of properties, such as a zip code
| city | string | Yes | Usual name of the city or municipality in which the product end users address is located
| country | string | Yes | Code used to identify the country. If no tax agent is specified, this is the country in which the sales taxis due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for therepresentation of names of countries and their subdivisions”
| subdivision | string | Yes | The product end users state

## setDocumentPositionShipToLegalOrganisation

Set legal organisation of the Ship-To party on item level

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | Yes | An identifier issued by an official registrar that identifies theparty as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,it should be known to the buyer or seller party
| legalorgtype | string | Yes | registration of the party. In particular, the following scheme codes are used: 0021 : SWIFT, 0088 : EAN,0060 : DUNS, 0177 : ODETTE
| legalorgname | string | Yes | A name by which the party is known, if different from the party's name(also known as the company name)

## setDocumentPositionShipToContact

Set contact of the Ship-To party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | Detailed information on the party's phone number
| contactfaxno | string | Yes | Detailed information on the party's fax number
| contactemailadd | string | Yes | Detailed information on the party's email address

## addDocumentPositionShipToContact

Add an additional contact to the Ship-To party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | Detailed information on the party's phone number
| contactfaxno | string | Yes | Detailed information on the party's fax number
| contactemailadd | string | Yes | Detailed information on the party's email address

## setDocumentPositionUltimateShipTo

Detailed information on the different end recipient

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | No | The name of the party to whom the goods are being delivered or for whom the services are beingperformed. Must be used if the recipient of the goods or services is not the same as the buyer.
| id | string | Yes | An identifier for the party Multiple IDs can be assigned or specified. They can be differentiatedby using different identification schemes. If no scheme is given, it should be known to the buyerand seller, e.g. a previously exchanged identifier assigned by the buyer or seller.
| description | string | Yes | Further legal information that is relevant for the party

## addDocumentPositionUltimateShipToGlobalId

Add a global id for the Ship-to Trade Party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| globalID | string | Yes | Global identifier of the parfty
| globalIDType | string | Yes | Type of global identification number, must be selected from the entries inthe list published by the ISO / IEC 6523 Maintenance Agency.

## addDocumentPositionUltimateShipToTaxRegistration

Add Tax registration to Ship-To Trade party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| taxregtype | string | Yes | Type of tax number of the seller (FC = Tax number, VA = Sales tax identification number)
| taxregid | string | Yes | Tax number of the seller or sales tax identification number of the seller

## setDocumentPositionUltimateShipToAddress

Sets the postal address of the Ship-To party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineone | string | Yes | The main line in the party's address. This is usually the street name and house number orthe post office box
| linetwo | string | Yes | Line 2 of the party's address. This is an additional address line in an address that can beused to provide additional details in addition to the main line
| linethree | string | Yes | Line 3 of the party's address. This is an additional address line in an address that can beused to provide additional details in addition to the main line
| postcode | string | Yes | Identifier for a group of properties, such as a zip code
| city | string | Yes | Usual name of the city or municipality in which the party's address is located
| country | string | Yes | Code used to identify the country. If no tax agent is specified, this is the country in which the sales taxis due. The lists of approved countries are maintained by the EN ISO 3166-1 Maintenance Agency “Codes for therepresentation of names of countries and their subdivisions”
| subdivision | string | Yes | The party's state

## setDocumentPositionUltimateShipToLegalOrganisation

Set legal organisation of the Ship-To party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| legalorgid | string | Yes | An identifier issued by an official registrar that identifies theparty as a legal entity or legal person. If no identification scheme ($legalorgtype) is provided,it should be known to the buyer or seller party
| legalorgtype | string | Yes | The identifier for the identification scheme of the legalregistration of the party. In particular, the following scheme codes are used: 0021 : SWIFT, 0088 : EAN,0060 : DUNS, 0177 : ODETTE
| legalorgname | string | Yes | A name by which the party is known, if different from the party's name(also known as the company name)

## setDocumentPositionUltimateShipToContact

Set contact of the Ship-To party

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | Detailed information on the party's phone number
| contactfaxno | string | Yes | Detailed information on the party's fax number
| contactemailadd | string | Yes | Detailed information on the party's email address

## addDocumentPositionUltimateShipToContact

Add an additional contact of the Ship-To party. This is only supported in theEXTENDED profile

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| contactpersonname | string | Yes | Contact point for a legal entity, such as a personal name of the contact person
| contactdepartmentname | string | Yes | Contact point for a legal entity, such as a name of the department or office
| contactphoneno | string | Yes | Detailed information on the party's phone number
| contactfaxno | string | Yes | Detailed information on the party's fax number
| contactemailadd | string | Yes | Detailed information on the party's email address

## setDocumentPositionSupplyChainEvent

Detailed information on the actual delivery on item level

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| date | DateTime | Yes | 

## setDocumentPositionDespatchAdviceReferencedDocument

Detailed information on the associated shipping notification on item level

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | No | 
| lineid | string | Yes | 
| issueddate | DateTime | Yes | 

## setDocumentPositionReceivingAdviceReferencedDocument

Detailed information on the associated shipping notification on item level

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | No | 
| lineid | string | Yes | 
| issueddate | DateTime | Yes | 

## setDocumentPositionDeliveryNoteReferencedDocument

Detailed information on the associated delivery note on item level

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| issuerassignedid | string | No | 
| lineid | string | Yes | 
| issueddate | DateTime | Yes | 

## addDocumentPositionTax

Add information about the sales tax that applies to the goods and services invoicedin the relevant invoice line

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| categoryCode | string | No | __BT-151, From BASIC__ Coded description of a sales tax categoryThe following entries from UNTDID 5305 are used (details in brackets):- Standard rate (sales tax is due according to the normal procedure)- Goods to be taxed according to the zero rate (sales tax is charged with a percentage of zero)- Tax exempt (USt./IGIC/IPSI)- Reversal of the tax liability (the rules for reversing the tax liability at USt./IGIC/IPSI apply)- VAT exempt for intra-community deliveries of goods (USt./IGIC/IPSI not levied due to rules on intra-community deliveries)- Free export item, tax not levied (VAT / IGIC/IPSI not levied due to export outside the EU)- Services outside the tax scope (sales are not subject to VAT / IGIC/IPSI)- Canary Islands general indirect tax (IGIC tax applies)- IPSI (tax for Ceuta / Melilla) applies.The codes for the VAT category are as follows:- S = sales tax is due at the normal rate- Z = goods to be taxed according to the zero rate- E = tax exempt- AE = reversal of tax liability- K = VAT is not shown for intra-community deliveries- G = tax not levied due to export outside the EU- O = Outside the tax scope- L = IGIC (Canary Islands)- M = IPSI (Ceuta / Melilla)
| typeCode | string | No | __BT-151-0, From BASIC__ In EN 16931 only the tax type “sales tax” with the code “VAT” is supported. Should other types of tax be specified, such as an insurance tax or a mineral oil tax the EXTENDED profile must be used. The code for the tax type must then be taken from the code list UNTDID 5153.
| rateApplicablePercent | float | Yes | __BT-152, From BASIC__ The VAT rate applicable to the item invoiced and expressed as a percentage. Note: The code of the sales tax category and the category-specific sales tax rate  must correspond to one another. The value to be given is the percentage. For example, the value 20 is given for 20% (and not 0.2)
| calculatedAmount | float | Yes | __BT-, From __ Tax amount. Information only for taxes that are not VAT.
| exemptionReason | string | Yes | __BT-, From __ Reason for tax exemption (free text)
| exemptionReasonCode | string | Yes | __BT-, From __ Reason given in code form for the exemption of the amount from VAT. Note: Code list issued and maintained by the Connecting Europe Facility.

## setDocumentPositionBillingPeriod

Set information about the period relevant for the invoice item.

Note: Also known as the invoice line delivery period.

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| startdate | DateTime | Yes | __BT-134, From BASIC__ Start of the billing period
| endDate | DateTime | Yes | __BT-135, From BASIC__ End of the billing period

## addDocumentPositionAllowanceCharge

Add surcharges and discounts on position level

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| actualAmount | float | No | __BT-136/BT-141, From BASIC__ The surcharge/discount amount excluding sales tax
| isCharge | bool | No | __BT-27-1/BT-28-1, From BASIC__ (true for BT-/ and false for /BT-) Switch that indicates whether the following data refer to an allowance or a discount,true means that
| calculationPercent | float | Yes | __BT-, From BASIC__ The percentage that may be used in conjunction with the base invoice line discount amount to calculate the invoice line discount amount
| basisAmount | float | Yes | __BT-, From BASIC__ The base amount that may be used in conjunction with the invoice line discount percentage to calculate the invoice line discount amount
| reasonCode | string | Yes | __BT-140/BT-145, From BASIC__ The reason given as a code for the invoice line discount__Notes__- Use entries from the UNTDID 5189 code list (discounts) or the UNTDID 7161 code list(surcharges). The invoice line discount reason code and the invoice line discount reason mustmatch.- In the case of a discount, the code list UNTDID 5189 must be used.- In the event of a surcharge, the code list UNTDID 7161 must be used.In particular, the following codes can be used:- AA = Advertising- ABL = Additional packaging- ADR = Other services- ADT = Pick-up- FC = Freight service- FI = Financing- LA = LabellingInclude PEPPOL subset:- 41 - Bonus for works ahead of schedule- 42 - Other bonus- 60 - Manufacturer’s consumer discount- 62 - Due to military status- 63 - Due to work accident- 64 - Special agreement- 65 - Production error discount- 66 - New outlet discount- 67 - Sample discount- 68 - End-of-range discount- 70 - Incoterm discount- 71 - Point of sales threshold allowance- 88 - Material surcharge/deduction- 95 - Discount- 100 - Special rebate- 102 - Fixed long term- 103 - Temporary- 104 - Standard- 105 - Yearly turnoverCodelists: UNTDID 7161 (Complete list), UNTDID 5189 (Restricted)
| reason | string | Yes | __BT-139/BT-144, From BASIC__ The reason given in text form for the invoice item discount/surcharge__Notes__- The invoice line discount reason code (BT--140) and the invoice line discount reason(BT--139) must show the same allowance type.- Each line item discount (BG-27) must include a corresponding line discount reason(BT--139) or an appropriate line discount reason code (BT--140), or both.- The code for the reason for the charge at the invoice line level (BT--145) and thereason for the invoice line discount (BT--144) must show the same discount type

## setDocumentPositionLineSummation

Set information on item totals

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| lineTotalAmount | float | No | __BT-131, From BASIC__ The total amount of the invoice item.__Note:__ This is the "net" amount, that is, excluding sales tax, but including all surcharges and discounts applicable to the item level, as well as other taxes.
| totalAllowanceChargeAmount | float | Yes | __BT-, From __ Total amount of item surcharges and discounts

## addDocumentPositionReceivableSpecifiedTradeAccountingAccount

Add an AccountingAccount on item levelDetailinformationen zur Buchungsreferenz

__Returns__ \ZugferdDocumentBuilder

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| id | string | No | __BT-133, From COMFORT__ Posting reference of the byuer. If required, this reference shall be provided by the Buyer to the Seller prior to the issuing of the Invoice.
| typeCode | string | Yes | __BT-X-99, From EXTENDED__ Type of the posting referenceAllowed values:- 1 Financial- 2 Subsidiary- 3 Budget- 4 Cost Accounting- 5 Payable- 6 Job Cose Accounting

## getProfileId

Returns the selected profile id

__Returns__ int


## getProfileDefinition

Returns the profile definition

__Returns__ array


## getProfileDefinitionParameter

Get a parameter from profile definition

__Returns__ mixed

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| parameterName | string | No | 

## deserialize

Deserialize XML content to internal invoice object

__Returns__ \horstoeko\zugferd\entities\basic\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\basicwl\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\en16931\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\extended\rsm\CrossIndustryInvoice|\horstoeko\zugferd\entities\minimum\rsm\CrossIndustryInvoice

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xmlContent | mixed | No | 

## serializeAsXml

Serialize internal invoice object as XML

__Returns__ string


## serializeAsJson

Serialize internal invoice object as JSON

__Returns__ string

