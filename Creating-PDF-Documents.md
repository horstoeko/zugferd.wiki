## Table of contents

- [Table of contents](#table-of-contents)
- [Related issued](#related-issued)
- [Create new PDF Document](#create-new-pdf-document)

## Related issued

[#21 Unable to find PDF file header](https://github.com/horstoeko/zugferd/issues/21)

## Create new PDF Document

If you already have a created PDF file - for example from an external ERP system or from your own PDF generation process - you can use the class ``ZugferdDocumentPdfBuilder`` to connect an XML to this already existing PDF.  The constructor of this class takes two parameters: First, an instance of ``ZugferdDocumentBuilder`` and second, a fully qualified path to an existing PDF file:

```php
$pdfDocument = new ZugferdDocumentPdfBuilder($document, '/path/to/existing/pdf.pdf');
```

Alternatively, you can also pass a string variable as the second parameter, which already contains the binary content of a PDF:

```php
$pdfContent = file_get_contents('/path/to/existing/pdf.pdf');
$pdfDocument = new ZugferdDocumentPdfBuilder($document, $pdfContent);
```

Next, it is necessary to start the process of generating the PDF with the XML attachment:

```php
$pdfDocument = new ZugferdDocumentPdfBuilder($document, '/path/to/existing/pdf.pdf');
$pdfDocument->generateDocument();
```

Finally, you have two options to retrieve the finished PDF (with XML attachment):

_Save the generated PDF to a file_

```php
$pdfDocument = new ZugferdDocumentPdfBuilder($document, '/path/to/existing/pdf.pdf');
$pdfDocument->generateDocument();
$pdfDocument->saveDocument('/path/to/new/pdf.pdf');
```

_Retrieve the content of the generated PDF_

```php
$pdfDocument = new ZugferdDocumentPdfBuilder($document, '/path/to/existing/pdf.pdf');
$pdfDocument->generateDocument();
$pdfContent = $pdfDocument->downloadString('dummyfilename.pdf');
```

And that was it. ``ZugferdDocumentPdfBuilder`` takes care of attaching the XML file to the PDF and also generating the correct XMP metadata.