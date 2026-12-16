---
title: Create and Manage PDF Portfolios in C++
linktitle: PDF Portfolios
type: docs
weight: 20
url: /cpp/portfolio/
description: Create a PDF portfolio from Excel, Word, and PNG files or remove all files from an existing portfolio in C++.
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Group Files in a PDF Portfolio with C++
Abstract: Create a collection and add a file specification with a description for each source file. Learn how to remove all files from an existing portfolio and save the result.
---

A PDF portfolio groups related files in a single PDF while preserving their original formats. Use [Aspose.PDF for C++](https://reference.aspose.com/pdf/cpp/) to create a portfolio or remove its contents.

## Create a PDF portfolio

Place `sample_excel.xlsx`, `sample_word.docx`, and `sample_image.png` in `inputDir` before running this example.

1. Create an empty [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Create a [Collection](https://reference.aspose.com/pdf/cpp/aspose.pdf/collection/) and assign it to the document with [set_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_collection/).
1. For each file name, use [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) to build the path in `inputDir` and create a [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) from that path.
1. Set the corresponding description with [set_Description()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/set_description/).
1. Retrieve the portfolio with [get_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_collection/) and call [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) to add the file specification.
1. After adding all three files, save the portfolio to `outputFile` with [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Collection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void CreatePortfolio(String inputDir, String outputFile)
{
    auto document = MakeObject<Document>();
    document->set_Collection(MakeObject<Collection>());
    const char16_t* names[] = {u"sample_excel.xlsx", u"sample_word.docx", u"sample_image.png"};
    const char16_t* descriptions[] = {u"Excel File", u"Word File", u"Image File"};
    for (int index = 0; index < 3; ++index) {
        auto file = MakeObject<FileSpecification>(System::IO::Path::Combine(inputDir, names[index]));
        file->set_Description(descriptions[index]);
        document->get_Collection()->Add(file);
    }
    document->Save(outputFile);
}
```

## Remove all files from a PDF portfolio

Use the portfolio created in the previous example or pass another PDF portfolio as `inputFile`.

1. Open the portfolio with [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Call [get_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_collection/) to retrieve the portfolio's [Collection](https://reference.aspose.com/pdf/cpp/aspose.pdf/collection/).
1. Call [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/delete/) without arguments to remove all files from the portfolio.
1. Save the updated PDF to `outputFile` with [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Collection.h>

void RemovePortfolioFiles(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_Collection()->Delete();
    document->Save(outputFile);
}
```

## Related Attachment Topics

- [Work with PDF Attachments in C++](/pdf/cpp/attachments/)
- [Add an Attachment to a PDF](/pdf/cpp/add-attachment-to-pdf-document/)
- [Extract Attachments from a PDF](/pdf/cpp/extract-attachment/)
- [Remove Attachments from a PDF](/pdf/cpp/removing-attachment-from-an-existing-pdf/)
