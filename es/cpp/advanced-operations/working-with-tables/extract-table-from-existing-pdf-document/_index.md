---
title: Extraer tablas de PDF en C++
linktitle: Extrayendo tablas
type: docs
weight: 20
url: /es/cpp/extract-table-from-existing-pdf-document/
description: Leer filas de tabla, celdas y segmentos de texto de un PDF existente en C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Leer el contenido de la tabla PDF con TableAbsorber en C++
Abstract: Escanear cada página de PDF en busca de tablas con TableAbsorber. Leer los segmentos de texto de cada celda detectada y imprimir las filas en la consola.
---

## Extraer tablas de cada página

Escanear cada página de un PDF existente produce el texto de las tablas detectadas, que el código imprime en la consola una fila por línea.

1. Abra el PDF de entrada como un [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y recorra sus páginas.
2. Cree un nuevo [`TableAbsorber`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/) para cada página y llame a [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/).
3. Recorra las filas [`AbsorbedTable`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedtable/) y los objetos [`AbsorbedCell`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedcell/). Imprima los segmentos de texto de cada celda y termine cada fila con una nueva línea.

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
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void Extract(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto page : document->get_Pages())
    {
        auto absorber = MakeObject<TableAbsorber>();
        absorber->Visit(page);
        for (auto table : absorber->get_TableList())
        {
            std::cout << "Table ----" << std::endl;
            for (auto row : table->get_RowList())
            {
                for (auto cell : row->get_CellList())
                {
                    std::cout << " | ";
                    for (auto fragment : cell->get_TextFragments())
                        for (auto segment : fragment->get_Segments())
                            std::cout << segment->get_Text();
                }
                std::cout << std::endl;
            }
        }
    }
}
```

## Temas relacionados con tablas

- [Trabajando con tablas](/pdf/es/cpp/working-with-tables/)
- [Añadiendo tablas](/pdf/es/cpp/add-table-in-existing-pdf-document/)
- [Integrando tablas con fuentes de datos](/pdf/es/cpp/integrate-table/)
- [Manipulando tablas](/pdf/es/cpp/manipulate-tables-in-existing-pdf/)
- [Eliminando tablas](/pdf/es/cpp/remove-tables-from-existing-pdf/)
