---
title: Eliminar tablas de documentos PDF existentes en C++
linktitle: Eliminando tablas
type: docs
weight: 50
url: /es/cpp/remove-tables-from-existing-pdf/
description: Eliminar la primera tabla detectada o todas las tablas detectadas de una página PDF seleccionada en C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Eliminar tablas detectadas PDF con TableAbsorber en C++
Abstract: Buscar tablas en una página PDF seleccionada y eliminar una o todas las tablas detectadas. Ambos ejemplos procesan la primera página.
---

## Eliminar la primera tabla de una página

Después de detectar tablas en la página 1, el código elimina la primera y guarda el PDF modificado.

1. Abra el PDF de entrada como un [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y seleccione la página 1.
2. Llame a [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) para encontrar las tablas en esa página.
3. Llame a [`TableAbsorber::Remove()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/remove/) con la primera tabla detectada y guarde el PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveOneTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    if (absorber->get_TableList()->get_Count() == 0)
        throw std::runtime_error("No tables found");
    absorber->Remove(absorber->get_TableList()->idx_get(0));
    document->Save(outputFile);
}
```

## Eliminar todas las tablas detectadas de una página

Para limpiar la página 1 de tablas detectadas, el código elimina cada una y guarda el PDF actualizado.

1. Abra el PDF de entrada como un [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y seleccione la página 1.
2. Llame a [`TableAbsorber::Visit()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/visit/) para encontrar las tablas en esa página.
3. Copie los objetos [`AbsorbedTable`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/absorbedtable/) detectados en un vector antes de eliminarlos.
4. Llame a [`TableAbsorber::Remove()`](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/remove/) para cada tabla copiada y guarde el PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <system/collections/list.h>
#include <vector>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTables(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);
    std::vector<SharedPtr<AbsorbedTable>> tables;
    for (auto table : absorber->get_TableList())
        tables.push_back(table);
    for (auto table : tables)
        absorber->Remove(table);
    document->Save(outputFile);
}
```

## Temas relacionados de tabla

- [Trabajando con tablas](/pdf/es/cpp/working-with-tables/)
- [Añadiendo tablas](/pdf/es/cpp/add-table-in-existing-pdf-document/)
- [Extrayendo tablas](/pdf/es/cpp/extract-table-from-existing-pdf-document/)
- [Integrando tablas con fuentes de datos](/pdf/es/cpp/integrate-table/)
- [Manipulando tablas](/pdf/es/cpp/manipulate-tables-in-existing-pdf/)
