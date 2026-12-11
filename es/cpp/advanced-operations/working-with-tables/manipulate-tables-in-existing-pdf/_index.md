---
title: Actualizar tablas en documentos PDF existentes en C++
linktitle: Manipular tablas
type: docs
weight: 40
url: /es/cpp/manipulate-tables-in-existing-pdf/
description: Cambiar el texto de la celda o reemplazar una tabla detectada en la primera página de un PDF en C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Editar texto de tabla PDF y reemplazar tablas en C++
Abstract: Usar TableAbsorber para identificar tablas en una página PDF. Actualizar un fragmento de celda o reemplazar la tabla detectada con una tabla recién creada.
---

## Reemplazar texto en una celda de tabla

Para actualizar una sola celda, el código cambia el segundo fragmento de texto en la celda superior izquierda de la primera tabla detectada en la página 1 y guarda el PDF.

1. Abra el PDF de entrada como un [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y seleccione la página 1.
2. Llame a [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) para encontrar las tablas en esa página.
3. Seleccione la primera tabla, su primera fila y su primer [`AbsorbedCell`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedcell/).
4. Establezca el texto del segundo [`TextFragment`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) a `New Value`. El ejemplo requiere al menos dos fragmentos de texto en esa celda.
5. Guarde el [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) en el PDF de salida.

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
#include <system/collections/list.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceCells(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    auto rows = absorber->get_TableList()->idx_get(0)->get_RowList();
    if (rows->get_Count() == 0)
        throw std::runtime_error("The target table has no rows");
    auto cells = rows->idx_get(0)->get_CellList();
    if (cells->get_Count() == 0)
        throw std::runtime_error("The target row has no cells");
    auto fragments = cells->idx_get(0)->get_TextFragments();
    if (fragments->get_Count() == 0)
        throw std::runtime_error("The target cell has no text fragments");
    fragments->idx_get(1)->set_Text(u"New Value");
    document->Save(outputFile);
}
```

## Reemplazar una tabla existente

Una nueva tabla de dos filas y tres columnas reemplaza a la primera tabla detectada en la página 1.

1. Abra el PDF de entrada como [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y seleccione la página 1.
2. Llame a [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) para encontrar las tablas en esa página.
3. Cree un nuevo [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) con dos filas, tres columnas y bordes de celda predeterminados.
4. Llame a [`TableAbsorber::Replace()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/replace/) para reemplazar la primera tabla detectada, luego guarde el PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <stdexcept>
#include <initializer_list>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"100 100 100");
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All, 1.0f));
    auto row = table->get_Rows()->Add();
    for (const auto &text : {u"Col 1", u"Col 2", u"Col 3"})
        row->get_Cells()->Add(text);
    row = table->get_Rows()->Add();
    for (const auto &text : {u"Col 12", u"Col 22", u"Col 32"})
        row->get_Cells()->Add(text);
    absorber->Replace(page, absorber->get_TableList()->idx_get(0), table);
    document->Save(outputFile);
}
```

## Temas relacionados de tablas

- [Trabajando con tablas](/pdf/es/cpp/working-with-tables/)
- [Añadiendo tablas](/pdf/es/cpp/add-table-in-existing-pdf-document/)
- [Extrayendo tablas](/pdf/es/cpp/extract-table-from-existing-pdf-document/)
- [Integrando tablas con fuentes de datos](/pdf/es/cpp/integrate-table/)
- [Eliminando tablas](/pdf/es/cpp/remove-tables-from-existing-pdf/)
