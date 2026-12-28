---
title: Extract Attachments from a PDF in C++
linktitle: Extract Attachments
type: docs
weight: 50
url: /cpp/extract-attachment/
description: Extract embedded files by name, inspect file metadata, and save a file from a PDF attachment annotation in C++.
lastmod: "2026-12-27"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Save PDF Attachments and Read File Metadata in C++
Abstract: Search the embedded file collection for a specific file or save all files to a directory. A separate example retrieves the first file attachment on page 1.
---

Use the [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) to retrieve document attachments. For a file attached to a page, read that page's annotations.

Pass the PDF path as `inputFile`. Use a writable path for `outputFile` or an existing directory for `outputDir`. Files with the same output name can overwrite one another.

## Extract a specific attachment by name

This example saves the first attachment named `rfc822.txt` to `outputFile`.

1. Open `inputFile` with [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterate over the file specifications returned by [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/).
1. Compare [FileSpecification::get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) with `rfc822.txt` for each entry.
1. For the first match, create `outputFile` with [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/) and copy the stream returned by [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/) to it with [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/).
1. Call [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) on the output stream and return. If no name matches, throw `std::runtime_error`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;

void ExtractSingle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& file : document->get_EmbeddedFiles()) {
        if (file->get_Name() == u"rfc822.txt") {
            auto output = System::IO::File::Create(outputFile);
            file->get_Contents()->CopyTo(output);
            output->Close();
            return;
        }
    }
    throw std::runtime_error("Attachment 'rfc822.txt' not found in PDF");
}
```

## Extract all attachments and display their metadata

The following example saves each embedded file to `outputDir` and prints its metadata to the console.

1. Open `inputFile` with [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Call [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) and process each [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) in the collection.
1. Read the name with [get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/). If it is blank, try [get_UnicodeName()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_unicodename/). If both are blank, generate a name such as `attachment_1.bin`.
1. Print the selected name along with the description from [get_Description()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_description/) and the MIME type from [get_MIMEType()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_mimetype/).
1. If [get_Params()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_params/) returns a [FileParams](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/) object, print the creation date, modification date, and size with [get_CreationDate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_creationdate/), [get_ModDate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_moddate/), and [get_Size()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_size/).
1. Strip directory components with [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/). Replace a blank name, `.`, or `..` with a generated name, then use [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) to build the path in `outputDir`.
1. Create the output file with [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/). Copy the stream returned by [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/) to the file with [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/), then call [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) on the output stream.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/FileParams.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;

void ExtractAll(String inputFile, String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    int index = 1;
    for (auto& file : document->get_EmbeddedFiles()) {
        auto name = file->get_Name();
        if (String::IsNullOrWhiteSpace(name)) name = file->get_UnicodeName();
        if (String::IsNullOrWhiteSpace(name)) name = String::Format(u"attachment_{0}.bin", index);
        std::cout
            << "Name: " << name << std::endl
            << "Description: " << file->get_Description() << std::endl
            << "Mime Type: " << file->get_MIMEType() << std::endl;
        if (auto params = file->get_Params()) {
            std::cout << "Creation Date: " << params->get_CreationDate()
                << "\nModification Date: " << params->get_ModDate()
                << "\nSize: " << params->get_Size() << std::endl;
        }
        // Keep embedded paths within the selected output directory.
        name = System::IO::Path::GetFileName(name);
        if (name == u"." || name == u".." || String::IsNullOrWhiteSpace(name))
            name = String::Format(u"attachment_{0}.bin", index);
        auto output = System::IO::File::Create(System::IO::Path::Combine(outputDir, name));
        file->get_Contents()->CopyTo(output);
        output->Close();
        ++index;
    }
}
```

## Extract a file from an attachment annotation

A [FileAttachmentAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/) associates a file with a location on a PDF page. To retrieve the file, read the annotations on that page.

This example checks only page 1. It skips annotations that do not contain file attachments.

1. Open `inputFile` with [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Access the pages with [get_Pages()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_pages/) and select page 1 with [PageCollection::idx_get(1)](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/idx_get/).
1. Call [Page::get_Annotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) and iterate over the [AnnotationCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/).
1. Cast the annotation to [FileAttachmentAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/) with `System::AsCast`. Skip a null result.
1. Call [get_File()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/get_file/) to retrieve the [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/). Extract the base name from [get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) with [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/).
1. Prefix the name with `extracted-` and use [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) to build the path in `outputDir`.
1. Create the output file with [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/). Copy the stream returned by [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/) to the file with [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/), then call [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) on the output stream.
1. Return after saving the first file. If the loop ends without saving a file, print a message.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/FileAttachmentAnnotation.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractAnnotation(String inputFile, String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        // AsCast returns null for annotations of other types.
        auto attachment = System::AsCast<FileAttachmentAnnotation>(annotation);
        if (!attachment) continue;
        auto file = attachment->get_File();
        auto name = u"extracted-" + System::IO::Path::GetFileName(file->get_Name());
        auto output = System::IO::File::Create(System::IO::Path::Combine(outputDir, name));
        file->get_Contents()->CopyTo(output);
        output->Close();
        return;
    }
    std::cout << "File attachment annotation not found." << std::endl;
}
```

## Related Attachment Topics

- [Work with PDF Attachments in C++](/pdf/cpp/attachments/)
- [Add an Attachment to a PDF](/pdf/cpp/add-attachment-to-pdf-document/)
- [Remove Attachments from a PDF](/pdf/cpp/removing-attachment-from-an-existing-pdf/)
- [Create and Manage PDF Portfolios](/pdf/cpp/portfolio/)
