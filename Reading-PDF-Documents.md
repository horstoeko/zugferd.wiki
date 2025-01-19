<!-- omit in toc -->
## Table of contents

- [Related issues](#related-issues)
- [Additional documentation](#additional-documentation)
- [Examples](#examples)
- [Read a pdf file with attached xml file](#read-a-pdf-file-with-attached-xml-file)
- [Read additional PDF attachments](#read-additional-pdf-attachments)

## Related issues

- Nothing found

## Additional documentation

- [Class ZugferdDocumentPdfReader](https://github.com/horstoeko/zugferd/wiki/Class-ZugferdDocumentPdfReader)
- [Class ZugferdDocumentPdfReaderExt](https://github.com/horstoeko/zugferd/wiki/Class-ZugferdDocumentPdfReaderExt)
- [Class ZugferdDocumentReader](https://github.com/horstoeko/zugferd/wiki/Class-ZugferdDocumentReader)

## Examples

- [Read XML in EN16931 profile](https://github.com/horstoeko/zugferd/blob/master/examples/03_ZugferdDocumentReader_EN16931.php)
- [Read XML in XRECHNUNG3.x profile](https://github.com/horstoeko/zugferd/blob/master/examples/03_ZugferdDocumentReader_XRECHNUNG3.php)

## Read a pdf file with attached xml file

Reading invoice data from a PDF is similar: you just need to use the `ZugferdDocumentPdfReader` class instead of `ZugferdDocumentReader`:

```php
use horstoeko\zugferd\ZugferdDocumentPdfReader;

$document = ZugferdDocumentPdfReader::readAndGuessFromFile('/path/to/some.pdf');
```

If the content of a PDF is already in a variable, the following procedure can also be selected:

```php
use horstoeko\zugferd\ZugferdDocumentPdfReader;

$pdfContent = file_get_contents('/path/to/some.pdf');
$document = ZugferdDocumentPdfReader::readAndGuessFromContent($pdfContent);
```

All variants return an instance of ``ZugferdDocumentReader``. See also [Reading XML documents](https://github.com/horstoeko/zugferd/wiki/Reading-XML-Documents)

Internally, the class ``ZugferdDocumentPdfReader`` uses the class ``ZugferdDocumentPdfReaderExt`` described below. This was done for reasons of downward compatibility.

## Read additional PDF attachments

Additional attachments may be attached to the PDF to be read. These can be read in quite easily with the class ``ZugferdDocumentPdfReaderExt``:

```php
$additionalDocuments = ZugferdDocumentPdfReaderExt::getAdditionalDocumentContentsFromFile(
    '/path/to/some.pdf'
);
```

``$additionalDocuments`` is an array which you can use in the following way

```php
$firstAttachment = $additionalDocuments[0];
$secondAttachment = $additionalDocuments[1];

// Resolve information from first attachment

$firstAttachmentContent = $firstAttachment[ZugferdDocumentPdfReaderExt::ATTACHMENT_KEY_CONTENT];
$firstAttachmentFilename = $firstAttachment[ZugferdDocumentPdfReaderExt::ATTACHMENT_KEY_FILENAME];
$firstAttachmentMimeType = $firstAttachment[ZugferdDocumentPdfReaderExt::ATTACHMENT_KEY_MIMETYPE];
```

The variables can contain the following values for example:

| Variable | Example value |
| -------- | ------------- |
| $firstAttachmentContent | %PDF-1.4 ......
| $firstAttachmentFilename | timetable.pdf
| $firstAttachmentMimeType | application/pdf
