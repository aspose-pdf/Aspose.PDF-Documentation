---
title: Create a Hello World PDF in C++
linktitle: Hello World Example
type: docs
weight: 20
url: /cpp/hello-world-example/
description: Learn how to create a PDF in C++ with Aspose.PDF, add styled Hello, world! text at exact coordinates, and save the document.
lastmod: "2026-11-28"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Step-by-Step C++ PDF Text Example
Abstract: Create a PDF page and add a styled TextFragment at explicit coordinates with Aspose.PDF for C++. The example applies Times New Roman, a 12-point size, yellow text, and a blue background before saving the document.
---

This tutorial shows how to create a PDF document in C++ with Aspose.PDF for C++. The complete example creates a page, adds the text "Hello, world!" at coordinates (100, 600), applies Times New Roman with a 12-point font size, and saves the result as a PDF file.

Use this example as a starting point for generating PDFs in desktop, console, and server applications. It also demonstrates the basic workflow for positioning text and changing font and background properties.

## Prerequisites

- Configure the Aspose.PDF for C++ SDK headers and libraries in your C++ project.
- Make Times New Roman available in the environment where the application runs.
- Prepare a writable file path for the output PDF.

For project setup instructions, see [Aspose.PDF for C++ installation](/pdf/cpp/installation/).

## Create the PDF

The `SimpleExample` function performs the following steps:

1. Create a [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Add a new page with [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Create a [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) with the text "Hello, world!".
1. Set the fragment's location to (100, 600) with [Position](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/position/).
1. Set the font size to 12 and find Times New Roman with [FontRepository::FindFont()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/findfont/) in [TextFragmentState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/).
1. Set a blue background and yellow foreground from [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/).
1. Create a [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) for the page and append the text with [AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/).
1. Save the document to `outputFile` with [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

## C++ code example

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SimpleExample(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto text = MakeObject<TextFragment>(u"Hello, world!");
    text->set_Position(MakeObject<Position>(100, 600));
    text->get_TextState()->set_FontSize(12);
    text->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    text->get_TextState()->set_BackgroundColor(Color::get_Blue());
    text->get_TextState()->set_ForegroundColor(Color::get_Yellow());
    MakeObject<TextBuilder>(page)->AppendText(text);
    document->Save(outputFile);
}
```

## Run and verify

Pass a writable output path to `SimpleExample(outputFile)`, run the application, and open the generated PDF. Confirm that "Hello, world!" appears at the requested location and that the text and background colors match the configured values.

## Next steps

- [Create a PDF with an image, text, and table](/pdf/cpp/complex-pdf-example/) by combining multiple content types in one document.
- [Create PDF documents in C++](/pdf/cpp/working-with-documents/) to explore additional document-creation options.
