---
title: Remove Attachments from a PDF in C++
linktitle: Remove Attachments
type: docs
weight: 30
url: /cpp/removing-attachment-from-an-existing-pdf/
description: Remove one embedded file by its collection key or delete all embedded files from a PDF with Aspose.PDF for C++.
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Delete One or All Embedded Files from a PDF in C++
Abstract: Use DeleteByKey to remove a selected entry from the embedded file collection. Use Delete without arguments to clear the collection and save the resulting PDF.
---

Pass the original PDF path as `inputFile` and a different path as `outputFile` to keep the original PDF.

## Remove one attachment by key

Use the key supplied when the file was added. It can differ from the file name returned by [FileSpecification::get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/).

1. Open `inputFile` with [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Call [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) to access the document's [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/).
1. Pass `rfc822.txt` to [DeleteByKey()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/deletebykey/) to remove the entry with that key.
1. Save the updated PDF to `outputFile` with [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>

void RemoveSingle(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_EmbeddedFiles()->DeleteByKey(u"rfc822.txt");
    document->Save(outputFile);
}
```

## Remove all embedded files

1. Open `inputFile` with [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Call [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) to access the document's [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/).
1. Call [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/delete/) without arguments to remove every entry in the collection.
1. Save the updated PDF to `outputFile` with [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>

void RemoveAll(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_EmbeddedFiles()->Delete();
    document->Save(outputFile);
}
```

## Related Attachment Topics

- [Work with PDF Attachments in C++](/pdf/cpp/attachments/)
- [Add an Attachment to a PDF](/pdf/cpp/add-attachment-to-pdf-document/)
- [Extract Attachments from a PDF](/pdf/cpp/extract-attachment/)
- [Create and Manage PDF Portfolios](/pdf/cpp/portfolio/)
