---
title: Extract Tables from PDF in C++
linktitle: Extracting Tables
type: docs
weight: 20
url: /cpp/extracting-table/
description: Read table rows, cells, and text segments from an existing PDF in C++.
lastmod: "2026-12-27"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Read PDF Table Content with TableAbsorber in C++
Abstract: Scan each PDF page for tables with TableAbsorber. Print the extracted rows to the console and save them to a text file.
---

## Extract tables from every page

Extract table text from every page of a PDF, with one line per row and a vertical bar before each cell.

1. Open the input PDF as a [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) and iterate over its pages.
2. Create a fresh [`TableAbsorber`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/) for each page and call [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/).
3. Traverse the [`AbsorbedTable`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedtable/) rows and [`AbsorbedCell`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedcell/) objects. Append each cell's text segments to a `StringBuilder` and add a newline after each row.
4. Print the collected text to the console and save it to `outputFile` with `System::IO::File::WriteAllText()`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedCell.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedRow.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>
#include <system/collections/list.h>
#include <system/io/file.h>
#include <system/text/string_builder.h>
#include <system/console.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void Extract(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto sb = MakeObject<System::Text::StringBuilder>();
    for (auto& page : document->get_Pages())
    {
        auto absorber = MakeObject<TableAbsorber>();
        absorber->Visit(page);
        for (auto& table : absorber->get_TableList())
        {
            sb->AppendLine(String(u"Table ----"));
            for (auto& row : table->get_RowList())
            {
                for (auto& cell : row->get_CellList())
                {
                    sb->Append(String(u" | "));
                    for (auto& fragment : cell->get_TextFragments())
                        for (auto& segment : fragment->get_Segments())
                            sb->Append(segment->get_Text());
                }
                sb->AppendLine();
            }
        }
    }
    System::Console::WriteLine(sb->ToString());
    System::IO::File::WriteAllText(outputFile, sb->ToString());
}
```

## Related table topics

- [Working with Tables](/pdf/cpp/working-with-tables/)
- [Adding Tables](/pdf/cpp/adding-tables/)
- [Integrating Tables with Data Sources](/pdf/cpp/integrate-table/)
- [Manipulating Tables](/pdf/cpp/manipulating-tables/)
- [Removing Tables](/pdf/cpp/removing-tables/)
