## Table of contents

- [Table of contents](#table-of-contents)
- [Related issues](#related-issues)
- [Create new PDF Document](#create-new-pdf-document)
- [Add addtional attachments to PDF](#add-addtional-attachments-to-pdf)

## Related issues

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

## Add addtional attachments to PDF

You can add further attachments to the PDF to be created. The following methods are available for this:

- ``attachAdditionalFileByRealFile(string $fullFilename, string $displayName = "", string $relationshipType = "")``

  Adds a real existing file to the PDF as an attachment. You can specify a different display name and the type of relationship. If the display name is omitted, it is derived from the file name of the file to be attached. If you omit the relationship, “Supplement” is assumed by default.

- ``attachAdditionalFileByContent(string $content, string $filename, string $displayName = "", string $relationshipType = "")``

  Adds a content string to the PDF as an attachment. You must specify a file name. However, this file does not have to exist but is only used for proper embedding in the PDF. You can specify a different display name and the type of relationship. If the display name is omitted, this is derived from the file name. If you omit the relationship, “Supplement” is assumed by default.

An example

```php
$documentPdfBuilder = new ZugferdDocumentPdfBuilder($document, $existingPdf);
$documentPdfBuilder
    ->attachAdditionalFileByRealFile(dirname(__FILE__) . '/addattchment.txt', '', 'Dummy')
    ->attachAdditionalFileByContent("Test Content", "test.txt", "Test")
    ->generateDocument()
    ->saveDocument($mergeToPdf);
```