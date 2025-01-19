<!-- omit in toc -->
## Table of contents

- [Related issues](#related-issues)
- [Additional documentation](#additional-documentation)
- [Examples](#examples)
- [Merging](#merging)
- [Customize Metadata](#customize-metadata)

## Related issues

- [#14 Create new XInvoice from existing xml file](https://github.com/horstoeko/zugferd/issues/14)
- [#26 Generated PDFs without attachment](https://github.com/horstoeko/zugferd/issues/26)
- [#208 Customizable PDF Metadata](https://github.com/horstoeko/zugferd/issues/208)

## Additional documentation

- [Class ZugferdDocumentPdfMerger](https://github.com/horstoeko/zugferd/wiki/Class-ZugferdDocumentPdfMerger)

## Examples

No example currently available.

## Merging

Let's assume that you already have a compliant/valid XML and an existing PDF file that contains your print layout. With the class ``ZugferdDocumentPdfMerger`` you can easily merge these two things into a compliant PDF file with XML attachment. The constructure of the class just mentioned has the following parameters:

- A fully-qualified path to a valid XML file or the XML data stream (in the form of a string).
- A fully-qualified path to a PDF file or a PDF data stream (in the form of a string).

The class can therefore be instantiated as follows:

```php
$xmlFilename = '/path/to/existing/xml.xml';
$pdfFilename = '/path/to/existing/pdf.pdf';
$pdfMerger = new ZugferdDocumentPdfMerger($xmlFilename, $pdfFilename)
```

or...

```php
$xmlData = '<xml>....</xml>';
$pdfFilename = '/path/to/existing/pdf.pdf';
$pdfMerger = new ZugferdDocumentPdfMerger($xmlData, $pdfFilename)
```

or...

```php
$xmlFilename = '/path/to/existing/xml.xml';
$pdData = '%PDF-1.5.......';
$pdfMerger = new ZugferdDocumentPdfMerger($xmlFilename, $pdfData)
```

or...

```php
$xmlData = '<xml>....</xml>';
$pdData = '%PDF-1.5.......';
$pdfMerger = new ZugferdDocumentPdfMerger($xmlData, $pdfData)
```

Next, it is necessary to start the process of generating the PDF with the XML attachment:

```php
$pdfMerger->generateDocument();
```

Finally, you have two options to retrieve the finished PDF (with XML attachment):

_Save the generated PDF to a file_

```php
$pdfMerger->saveDocument('/path/to/new/pdf.pdf');
```

_Retrieve the content of the generated PDF_

```php
$pdfContent = $pdfMerger->downloadString('dummyfilename.pdf');
```

And that was it. ``ZugferdDocumentPdfMerger`` takes care of attaching the XML file to the PDF and also generating the correct XMP metadata.

## Customize Metadata

The options are the same as for the ZugferdDocumentPdfBuilder. Please go [there](https://github.com/horstoeko/zugferd/wiki/Creating-PDF-Documents#customize-metadata) to find out what options are available for customizing the metadata
