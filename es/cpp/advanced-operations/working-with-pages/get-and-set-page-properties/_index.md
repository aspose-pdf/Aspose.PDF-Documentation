---
title: Inspeccionar las propiedades de página de PDF en C++
linktitle: Obtener y establecer propiedades de página
type: docs
weight: 70
url: /es/cpp/get-and-set-page-properties/
description: Inspeccionar recuentos de página, cajas de página, rotación y tipos de color, y calcular el recuento de página del documento generado antes de guardarlo con Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Leer cajas de página, rotación, recuentos y colores de PDF en C++
Abstract: Aprende cómo inspeccionar los recuadros de página, la rotación, el recuento de páginas y los tipos de color con Aspose.PDF for C++. Los ejemplos también calculan el número de páginas de un documento generado antes de guardarlo.
---

Inspecciona el recuento de páginas, los recuadros de página, la rotación y los tipos de color, y calcula el recuento de páginas de un documento generado antes de guardarlo con Aspose.PDF for C++.

## Inspecciona los recuadros de página y la rotación

El ejemplo utiliza enlaces estructurados de C++17. Para cambios en las propiedades de la página, consulta las guías de page-size, cropping y rotation en esta sección.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Seleccione el primer [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Lea ArtBox, BleedBox, CropBox, MediaBox, TrimBox y Rect.
1. Imprima cada tamaño y coordenadas del [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/).
1. Imprima el número de página y la rotación.

```cpp
#include <iostream>
#include <utility>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageProperties(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    const std::pair<const char*, SharedPtr<Rectangle>> boxes[] = {
        {"ArtBox", page->get_ArtBox()},
        {"BleedBox", page->get_BleedBox()},
        {"CropBox", page->get_CropBox()},
        {"MediaBox", page->get_MediaBox()},
        {"TrimBox", page->get_TrimBox()},
        {"Rect", page->get_Rect()},
    };
    for (const auto& [name, box] : boxes) {
        std::cout << name << " : Height=" << box->get_Height()
        << ",Width=" << box->get_Width()
        << ",LLX=" << box->get_LLX() << ",LLY=" << box->get_LLY()
        << ",URX=" << box->get_URX() << ",URY=" << box->get_URY() << std::endl;
    }
    std::cout << "Page Number : " << page->get_Number() << std::endl;
    std::cout << "Rotate : " << static_cast<int>(page->get_Rotate()) << std::endl;
}
```

## Leer el recuento de páginas

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Lea el recuento de [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Imprima el número de páginas.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageCount(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);

    std::cout << "Page Count: " << document->get_Pages()->get_Count() << std::endl;
}
```

## Calcula el número de páginas antes de guardar

Esto crea un documento en memoria y no requiere una entrada PDF ni guardar un archivo de salida.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y agrega una página.
1. Agregue 300 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) párrafos.
1. Llame a [ProcessParagraphs()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/processparagraphs/) para diseñar el contenido generado.
1. Lea e imprimir el recuento de [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void GetPageCountWithoutSaving()
{
    auto document = MakeObject<Document>();

    auto page = document->get_Pages()->Add();
    for (int i = 0; i < 300; i++) {
        page->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Pages count test"));
    }
    document->ProcessParagraphs();
    std::cout << "Number of pages in document = " << document->get_Pages()->get_Count() << std::endl;
}
```

## Inspeccionar tipos de color de página

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterar a través de cada [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Lea ColorType y compararlo con la enumeración [ColorType](https://reference.aspose.com/pdf/cpp/aspose.pdf/colortype/).
1. Imprima la clasificación para cada página.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/ColorType.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageColorType(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int pageNumber = 1; pageNumber <= document->get_Pages()->get_Count(); ++pageNumber) {
        auto colorType = document->get_Pages()->idx_get(pageNumber)->get_ColorType();
        const char* description = "undefined";
        switch (colorType) {
            case ColorType::BlackAndWhite: description = "Black and white"; break;
            case ColorType::Grayscale: description = "Gray Scale"; break;
            case ColorType::Rgb: description = "RGB"; break;
            case ColorType::Undefined: break;
        }
        std::cout << "Page # " << pageNumber << " is " << description << "." << std::endl;
    }
}
```
