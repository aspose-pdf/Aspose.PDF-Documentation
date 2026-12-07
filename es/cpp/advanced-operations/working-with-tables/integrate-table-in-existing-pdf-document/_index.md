---
title: Crear tablas PDF desde CSV en C++
linktitle: Integrar tablas con fuentes de datos
type: docs
weight: 30
url: /es/cpp/integrate-table/
description: Leer columnas CSV seleccionadas y escribir una tabla en un PDF en C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Importar datos CSV en una tabla PDF en C++
Abstract: Leer registros separados por comas y asignar sus encabezados a columnas de tabla seleccionadas. Escribir el encabezado y hasta 20 filas de datos en un nuevo PDF.
---

## Crear una tabla PDF a partir de datos CSV

La importación CSV asigna cuatro campos (ciudad, país, población y ISO3) a una tabla PDF con un encabezado sombreado y hasta 20 filas de datos.

1. Lea las líneas CSV en filas y localice los cuatro nombres de encabezado requeridos.
2. Cree un [`Table`](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) con un borde externo y un borde inferior para cada celda.
3. Copie el encabezado y hasta 20 filas de datos en el orden de columnas seleccionado. Utilice cadenas vacías para los valores faltantes y sombree las celdas del encabezado.
4. Agregue la tabla a una página en un nuevo [`Document`](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y guarde el PDF.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <system/io/file.h>
#include <system/array.h>
#include <vector>
#include <algorithm>
#include <stdexcept>
#include <initializer_list>

using namespace System;
using namespace Aspose::Pdf;

void CreatePdfFromCsv(String inputFile, String outputFile)
{
    std::vector<std::vector<String>> rows;
    for (const auto &line : System::IO::File::ReadAllLines(inputFile))
    {
        std::vector<String> row;
        String value;
        bool quoted = false;
        for (int i = 0; i < line.get_Length(); ++i)
        {
            auto ch = line[i];
            if (ch == u'"')
            {
                if (quoted && i + 1 < line.get_Length() && line[i + 1] == u'"')
                {
                    value += u'"';
                    ++i;
                }
                else
                    quoted = !quoted;
            }
            else if (ch == u',' && !quoted)
            {
                row.push_back(value);
                value = String::Empty;
            }
            else
                value += ch;
        }
        row.push_back(value);
        rows.push_back(row);
    }
    if (rows.empty())
        throw std::runtime_error("CSV file is empty");
    std::vector<size_t> columns;
    for (const auto &name : {u"city", u"country", u"population", u"iso3"})
    {
        auto it = std::find(rows[0].begin(), rows[0].end(), String(name));
        if (it == rows[0].end())
            throw std::runtime_error("Required CSV column is missing");
        columns.push_back(it - rows[0].begin());
    }
    auto document = MakeObject<Document>();
    auto table = MakeObject<Table>();
    table->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.0f, Color::get_LightGray()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::Bottom, 1.0f, Color::get_LightGray()));
    for (size_t i = 0; i < std::min<size_t>(21, rows.size()); ++i)
    {
        auto row = table->get_Rows()->Add();
        if (i == 0)
            row->set_IsRowBroken(false);
        for (auto column : columns)
        {
            auto cell = row->get_Cells()->Add(column < rows[i].size() ? rows[i][column] : String::Empty);
            if (i == 0)
                cell->set_BackgroundColor(Color::get_LightGray());
        }
    }
    document->get_Pages()->Add()->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

## Temas relacionados con la tabla

- [Trabajando con tablas](/pdf/es/cpp/working-with-tables/)
- [Añadiendo tablas](/pdf/es/cpp/add-table-in-existing-pdf-document/)
- [Extrayendo tablas](/pdf/es/cpp/extract-table-from-existing-pdf-document/)
- [Manipulando tablas](/pdf/es/cpp/manipulate-tables-in-existing-pdf/)
- [Eliminando tablas](/pdf/es/cpp/remove-tables-from-existing-pdf/)
