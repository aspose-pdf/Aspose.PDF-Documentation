---
title: Basics of Aspose.PDF DOM API
linktitle: Basics of Aspose.PDF DOM API
type: docs
weight: 10
url: /cpp/basics-of-dom-api/
description: Learn how the Aspose.PDF for C++ document object model exposes pages, text, annotations, form fields, bookmarks, and attachments.
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Work with PDF Document Objects in C++
Abstract: Navigate from a PDF document to its pages and other objects, then use the C++ DOM API to find and replace text on the first page of an existing PDF.
---

The document object model (DOM) in Aspose.PDF for C++ represents a PDF as related objects. A PDF stores pages, drawing instructions, and resources such as fonts and images in internal objects and streams. The DOM exposes these through C++ classes and collections so you can work with individual elements of the PDF.

## Navigate the PDF object model

The [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) class is the entry point. Construct an empty document to create a PDF or pass a file path to open an existing one. From there, use the relevant accessor to reach the object you want to inspect or update.

| Object | How to access it |
| --- | --- |
| Pages | Call `Document::get_Pages()` to get a [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/). The collection uses one-based indexing, so `idx_get(1)` returns the first page. |
| Page resources and annotations | On a [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/), call `get_Resources()` for resources such as fonts and images, or `get_Annotations()` for annotations such as links and comments. |
| Existing page text | Pass a [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) to `Page::Accept()` and inspect the resulting text fragments. |
| Form fields | Call `Document::get_Form()` to access the document's interactive [form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/). |
| Bookmarks and attachments | Call `Document::get_Outlines()` for bookmarks or `Document::get_EmbeddedFiles()` for file attachments stored at the document level. |

## Replace text on the first page

Configure the [Aspose.PDF for C++ SDK](/pdf/cpp/installation/) before running this example. Supply the path to an existing PDF and a separate writable output path. The function checks that the document has a page, replaces each occurrence of `Draft` found in the first page's text with `Final`, and saves the result.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextOnFirstPage(const String& inputFile, const String& outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto pages = document->get_Pages();

    if (pages->get_Count() > 0)
    {
        auto page = pages->idx_get(1);
        auto absorber = MakeObject<TextFragmentAbsorber>(u"Draft");
        page->Accept(absorber);

        for (const auto& fragment : absorber->get_TextFragments())
        {
            fragment->set_Text(u"Final");
        }
    }

    document->Save(outputFile);
}
```

## Find the right C++ namespace

| Namespace | What it provides |
| --- | --- |
| [`Aspose::Pdf`](https://reference.aspose.com/pdf/cpp/aspose.pdf/) | Core classes for documents, pages, resources, bookmarks, and attachments. |
| [`Aspose::Pdf::Text`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/) | Classes for adding, extracting, searching, and editing text, including fonts and text search options. |
| [`Aspose::Pdf::Annotations`](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/) | Annotations, actions, and destinations for interactive elements such as links. |
| [`Aspose::Pdf::Forms`](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/) | Interactive forms and fields such as text boxes and check boxes. |
| [`Aspose::Pdf::Devices`](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/) | Output devices such as `PngDevice` for rendering PDF pages to images. |
| [`Aspose::Pdf::Facades`](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/) | Task-oriented classes for operations such as extracting content or editing pages. |

## Next steps

- [Hello World Example](/pdf/cpp/hello-world-example/) - create a new PDF and add styled text.
- [Working with Documents](/pdf/cpp/working-with-documents/) - validate, merge, optimize, or split PDFs.
- [Convert PDF to images](/pdf/cpp/convert-pdf-to-images/) - render PDF pages to image files.
