---
title: Extraer gráficos vectoriales de PDF en C++
linktitle: Extraer datos vectoriales de PDF
type: docs
weight: 80
url: /es/cpp/extract-vector-data-from-pdf/
description: Inspeccionar las propiedades de los gráficos vectoriales y exportar gráficos de página o de elemento a SVG con Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Inspeccionar elementos vectoriales de PDF y exportar SVG en C++
Abstract: Aprenda cómo inspeccionar los límites de los elementos gráficos, sus posiciones y el recuento de operadores usando GraphicsAbsorber en Aspose.PDF for C++. Los ejemplos exportan los gráficos de la página o los elementos seleccionados a SVG y demuestran cómo combinar el contenido de los elementos serializados.
---

Inspeccione las propiedades de los gráficos vectoriales y exporte los gráficos de página o de elemento a SVG con Aspose.PDF for C++.

## Inspeccionar elementos gráficos

Escriba los límites, posiciones y recuentos de operadores para los gráficos detectados en la página 1.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) y visite la página 1.
1. Itere a través de su colección [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/).
1. Lea Rectangle, Position y el recuento de operadores.
1. Escriba el informe en el archivo de salida.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>
#include <system/text/string_builder.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;
using namespace System;

void ExtractGraphicsElements(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<GraphicsAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    auto text = MakeObject<System::Text::StringBuilder>();
    int index = 1;
    for (auto& element : absorber->get_Elements()) {
        text->Append(u"Element ")->Append(index)
            ->Append(u": Rectangle = ")
            ->Append(element->get_Rectangle())
            ->Append(u", Position = ")
            ->Append(element->get_Position())
            ->Append(u", Operators = ")
            ->Append(element->get_Operators()->get_Count())
            ->Append(u"\n");
        index++;
    }
    System::IO::File::WriteAllText(outputFile, text->ToString());
}
```

## Guardar los gráficos vectoriales de la página como SVG

Intentar exportar los gráficos vectoriales de la página 1.

El ejemplo no inspecciona el valor de retorno del método. Verifique si la exportación tuvo éxito antes de usar la salida.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Seleccione el primer [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Llame a [TrySaveVectorGraphics()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) con la ruta de salida.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void SaveVectorGraphicsToSvg(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    page->TrySaveVectorGraphics(outputFile);
}
```

## Guardar los elementos gráficos como archivos SVG separados

Exporta cada elemento gráfico absorbido a un archivo en un directorio subpaths.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Visita la página 1 con [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/).
1. Cree el directorio de salida subpaths.
1. Iterar a través de la colección [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/).
1. Llame a [SaveToSvg()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/) con un nombre de archivo subpath_N.svg único.

```cpp
#include <system/io/directory.h>
#include <system/io/path.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;
using namespace System;

void ExtractSubpathsToSvgs(System::String inputFile, System::String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<GraphicsAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));
    auto subpathsDir = System::IO::Path::Combine(outputDir, u"subpaths");
    System::IO::Directory::CreateDirectory_(subpathsDir);

    int index = 1;
    for (auto& element : absorber->get_Elements()) {
        element->SaveToSvg(System::IO::Path::Combine(subpathsDir, u"subpath_" + System::ObjectExt::ToString(index) + u".svg"));
        index++;
    }
}
```

## Combinar elementos gráficos en un SVG

Construir un documento SVG a partir del contenido serializado de los elementos absorbidos.

El asistente verifica la falta de etiquetas SVG pero es un asistente de extracción basado en cadenas. No fusiona atributos del contenedor ni resuelve conflictos de espacio de nombres e ID.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Visite la página 1 con [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/).
1. Cree un elemento raíz SVG en un StringBuilder.
1. Serializa cada [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/) con [SaveToSvg()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/).
1. Utilice extractSvgContent() para eliminar su contenedor externo SVG.
1. Añade el contenido interno, cierra la raíz SVG y escribe el archivo de salida.

```cpp
#include <system/io/file.h>
#include <system/text/string_builder.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;
using namespace System;

String extractSvgContent(String svgData);

void ExtractListOfElementsToSingleImage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<GraphicsAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    auto svg = MakeObject<System::Text::StringBuilder>();

    svg->Append(u"<svg xmlns=\"http://www.w3.org/2000/svg\">\n");
    for (auto& element : absorber->get_Elements()) {
        auto svgData = element->SaveToSvg();
        auto svgContent = extractSvgContent(svgData);
        svg->Append(svgContent)->Append(u"\n");
    }
    svg->Append(u"</svg>\n");
    System::IO::File::WriteAllText(outputFile, svg->ToString());
}

String extractSvgContent(String svgData) {
    if (svgData == String::Empty) {
        throw std::invalid_argument("SVG content must not be empty");
    }

    auto openingTagStart = svgData->IndexOf(u"<svg");
    if (openingTagStart < 0) {
        throw std::invalid_argument("SVG opening tag was not found");
    }

    auto openingTagEnd = svgData->IndexOf('>', openingTagStart);
    if (openingTagEnd < 0) {
        throw std::invalid_argument("SVG opening tag is not closed");
    }

    if (svgData->Substring(openingTagStart, openingTagEnd - openingTagStart).TrimEnd()->EndsWith(u"/")) {
        return String::Empty;
    }

    auto closingTagStart = svgData->LastIndexOf(u"</svg>");
    if (closingTagStart < openingTagEnd) {
        throw std::invalid_argument("SVG closing tag was not found");
    }

    return svgData->Substring(openingTagEnd + 1, closingTagStart - openingTagEnd - 1);
}
```

## Guardar un elemento vectorial seleccionado

Exportar un elemento seleccionado por índice de colección, opcionalmente desde una ubicación XForm.

La función puede no producir salida cuando los elementos solicitados están ausentes. Estos índices de colección son independientes de los índices de página basados en uno.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Visitar la página 1 con [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/).
1. Verifique que la colección de gráficos contenga más de un elemento.
1. Seleccione el elemento en el índice 1.
1. Si es un [XFormPlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/xformplacement/),, exporte su elemento anidado en el índice 2 cuando esté presente.
1. De lo contrario, exporte el [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/) seleccionado con [SaveToSvg()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/XFormPlacement.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;
using namespace System;

void ExtractSingleVectorElement(System::String inputFile, System::String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);

    graphicsAbsorber->Visit(page);
    if (graphicsAbsorber->get_Elements()->get_Count() > 1) {
        auto xformPlacement = graphicsAbsorber->get_Elements()->idx_get(1);
        if (xformPlacement->Is(XFormPlacement::Type())) {
            auto placement = System::ExplicitCast<XFormPlacement>(xformPlacement);
            if (placement->get_Elements()->get_Count() > 2) {
                placement->get_Elements()->idx_get(2)->SaveToSvg(outputFile);
            }
        }
        else {
            xformPlacement->SaveToSvg(outputFile);
        }
    }
}
```
