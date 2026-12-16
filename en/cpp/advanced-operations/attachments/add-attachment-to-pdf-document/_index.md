---
title: Add an Attachment to a PDF in C++
linktitle: Add Attachments
type: docs
weight: 10
url: /cpp/add-attachment-to-pdf-document/
description: Embed a Word document in an existing PDF with Aspose.PDF for C++ and use its file name as the collection key.
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Attach a Word Document to a PDF in C++
Abstract: Create a file specification with a path and description. Add it to the embedded file collection and save the updated PDF.
---

To include a supporting file with a PDF, add it to the document's embedded file collection. Pass the path to the original PDF as `inputFile` and a new PDF path as `outputFile`.

The following example attaches `sample_word.docx` to an existing PDF. Place the Word document in the same directory as the input PDF.

1. Open `inputFile` with [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Use [Path::GetDirectoryName()](https://reference.aspose.com/pdf/cpp/system.io/path/getdirectoryname/) to find the input PDF's directory. Append `sample_word.docx` with [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/).
1. Create a [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) with the Word document's path and a description.
1. Retrieve the [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) with [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/). Call [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) with the name returned by [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/) as the key and the file specification as the value.
1. Save the updated PDF to `outputFile` with [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void Add(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto attachment = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_word.docx");
    auto file = MakeObject<FileSpecification>(attachment, u"Sample text file");
    document->get_EmbeddedFiles()->Add(System::IO::Path::GetFileName(attachment), file);
    document->Save(outputFile);
}
```

## Related Attachment Topics

- [Work with PDF Attachments in C++](/pdf/cpp/attachments/)
- [Extract Attachments from a PDF](/pdf/cpp/extract-attachment/)
- [Remove Attachments from a PDF](/pdf/cpp/removing-attachment-from-an-existing-pdf/)
- [Create and Manage PDF Portfolios](/pdf/cpp/portfolio/)
