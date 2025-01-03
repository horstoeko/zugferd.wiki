<!-- omit in toc -->
## Table of contents

- [Related issues](#related-issues)
- [Read a XML Document](#read-a-xml-document)

## Related issues

- Nothing found

## Read a XML Document

> [!IMPORTANT]
> This part of the documentation still needs to be revised, but it shows the possibilities.

Reading invoice data from a PDF is similar: you just need to use the `ZugferdDocumentPdfReader` class instead of `ZugferdDocumentReader`:

```php
use horstoeko\zugferd\ZugferdDocumentPdfReader;

$document = ZugferdDocumentPdfReader::readAndGuessFromFile(dirname(__FILE__) . "/xml/factur-x.pdf");
```

The further reading of the invoice data is then identical with [Reading XML documents](https://github.com/horstoeko/zugferd/wiki/Reading-XML-Documents)
