---
title: Crea un PDF con imágenes, texto y una tabla en C++
linktitle: Creando un PDF complejo
type: docs
weight: 30
url: /es/cpp/complex-pdf-example/
description: Crea un PDF que contenga una imagen, un encabezado con estilo, un párrafo y una tabla de dos columnas usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Combina imágenes, texto con estilo y tablas en un PDF de C++
Abstract: Crea un PDF con una imagen, un encabezado centrado, texto descriptivo y un horario formateado usando Aspose.PDF for C++. El ejemplo configura los bordes de la tabla, el relleno de las celdas, los colores del encabezado y diez filas de horarios de salida de muestra.
---

La función ComplexExample combina una imagen, un encabezado, un texto descriptivo y una tabla de dos columnas en un nuevo PDF. Su encabezado de ferry y los horarios de salida son contenido de muestra.

Configure el SDK de Aspose.PDF for C++ y haga disponibles las fuentes Arial, Times New Roman y Helvetica. Proporcione una ruta de imagen como imageFile y una ruta de PDF escribible como outputFile.

## Construya el contenido del documento

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y agregue una página con [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Agregue imageFile con [Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/) usando el [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) (20, 730, 120, 830).
1. Cree un encabezado [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) con Arial a 24 puntos, alineación centrada y la posición de origen (130, 720).
1. Agregue el encabezado a la colección de párrafos de la página [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/).
1. Cree la descripción [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) con Times New Roman a 14 puntos y alineación a la izquierda, luego añádala a la página.
1. Cree una [Tabla](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) con dos columnas, cada una de 200 unidades de ancho.
1. Configure los bordes de la tabla y de las celdas con [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/),, relleno con [MarginInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/margininfo/), y la fuente predeterminada de la celda a través de [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/).
1. Añada una fila de encabezado mediante [Rows::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/rows/add/), con celdas Departs City y Departs Island, fondo gris y texto WhiteSmoke.
1. Añada diez filas de datos mediante [Rows](https://reference.aspose.com/pdf/cpp/aspose.pdf/rows/) y [Cells](https://reference.aspose.com/pdf/cpp/aspose.pdf/cells/), comenzando a las 06:00 y avanzando 30 minutos después de cada celda.
1. Añada la tabla a la colección de páginas [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/).
1. Guarde el PDF con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/Position.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ComplexExample(String imageFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->AddImage(imageFile, MakeObject<Rectangle>(20, 730, 120, 830));
    auto header = MakeObject<TextFragment>(u"New ferry routes in Fall 2029");
    header->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    header->get_TextState()->set_FontSize(24);
    header->set_HorizontalAlignment(HorizontalAlignment::Center);
    header->set_Position(MakeObject<Position>(130, 720));
    page->get_Paragraphs()->Add(header);
    auto description = MakeObject<TextFragment>(u"Visitors must buy tickets online and tickets are limited to 5,000 per day. "
        u"Ferry service is operating at half capacity and on a reduced schedule. Expect lineups.");
    description->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    description->get_TextState()->set_FontSize(14);
    description->set_HorizontalAlignment(HorizontalAlignment::Left);
    page->get_Paragraphs()->Add(description);
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"200 200");
    table->set_Border(MakeObject<BorderInfo>(BorderSide::Box, 1.0f, Color::get_DarkSlateGray()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::Box, 0.5f, Color::get_Black()));
    table->set_DefaultCellPadding(MakeObject<MarginInfo>(4.5, 4.5, 4.5, 4.5));
    table->get_Margin()->set_Bottom(10);
    table->get_DefaultCellTextState()->set_Font(FontRepository::FindFont(u"Helvetica"));
    auto row = table->get_Rows()->Add();
    for (const auto& title : {u"Departs City", u"Departs Island"}) {
        auto cell = row->get_Cells()->Add(title);
        cell->set_BackgroundColor(Color::get_Gray());
        cell->get_DefaultCellTextState()->set_ForegroundColor(Color::get_WhiteSmoke());
    }
    int minutes = 6 * 60;
    for (int index = 0; index < 10; ++index) {
        row = table->get_Rows()->Add();
        for (int column = 0; column < 2; ++column, minutes += 30) {
            row->get_Cells()->Add(String::Format(u"{0:D2}:{1:D2}", minutes / 60, minutes % 60));
        }
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

Después de ejecutar ComplexExample(imageFile, outputFile), inspecciona el PDF guardado para verificar la posición de la imagen, el formato del texto y la disposición de la tabla.
