---
title: Trabajar con gráficos vectoriales en C++
linktitle: Trabajando con gráficos vectoriales
type: docs
weight: 110
url: /es/cpp/working-with-vector-graphics/
description: Inspeccione, mueva, elimine y copie gráficos vectoriales entre páginas PDF usando GraphicsAbsorber con Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Inspeccione y Modifique los Elementos Vectoriales PDF con GraphicsAbsorber en C++
Abstract: Utilice GraphicsAbsorber en Aspose.PDF for C++ para inspeccionar los elementos vectoriales y sus operadores en una página PDF. Los ejemplos mueven los elementos, los eliminan usando un filtro de posición y copian los gráficos a una nueva página con métodos individuales o basados en colecciones.
---

Aspose.PDF for C++ proporciona la clase [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) para inspeccionar y modificar gráficos vectoriales en un PDF existente. Visite una página para obtener sus elementos gráficos, luego inspeccione sus propiedades, cambie sus posiciones, elimínelos o cópielos a otra página.

Los ejemplos a continuación operan en la primera página, por lo que el PDF de entrada debe contener al menos una página. Cada función acepta una ruta de PDF de entrada; los ejemplos que modifican el documento también aceptan una ruta de PDF de salida. Configure el SDK de Aspose.PDF for C++ antes de usar los fragmentos.

## Inspeccionar gráficos vectoriales

GraphicsAbsorber lee los elementos gráficos de la página seleccionada. Este ejemplo muestra el número de página de origen del elemento, la posición y el recuento de operadores. No guarda un PDF modificado ni exporta los gráficos a un archivo separado.

1. Abra la entrada PDF con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) y llama a [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) en la primera página.
1. Iterar a través de [GraphicsAbsorber::get_Elements()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/get_elements/).
1. Lea la [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/) página fuente, posición y operadores y muestra los valores.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <system/collections/list.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void UsingGraphicsAbsorber(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    graphicsAbsorber->Visit(page);
    for (auto element : graphicsAbsorber->get_Elements())
    {
        std::cout << "Page Number: " << element->get_SourcePage()->get_Number() << std::endl;
        std::cout << "Position: (" << element->get_Position()->get_X() << ", "
                  << element->get_Position()->get_Y() << ")" << std::endl;
        std::cout << "Number of Operators: " << element->get_Operators()->get_Count() << std::endl;
    }
}
```

## Mover gráficos vectoriales

Mueva cada elemento gráfico extraído en la primera página añadiendo 150 a su posición X y restando 10 a su posición Y. El ejemplo agrupa los cambios a través del absorbente antes de guardar.

1. Abra el PDF de entrada con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) y llama a [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) en la primera página.
1. Llame [GraphicsAbsorber::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/suppressupdate/) antes de cambiar los elementos.
1. Lea cada [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/) posición.
1. Establezca su nueva posición con [set_Position()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/set_position/) y un [Point](https://reference.aspose.com/pdf/cpp/aspose.pdf/point/) que contiene las coordenadas desplazadas.
1. Llame a [GraphicsAbsorber::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/resumeupdate/) para aplicar las actualizaciones pendientes.
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void MoveGraphics(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    graphicsAbsorber->Visit(page);
    graphicsAbsorber->SuppressUpdate();
    for (auto element : graphicsAbsorber->get_Elements())
    {
        auto position = element->get_Position();
        element->set_Position(MakeObject<Point>(position->get_X() + 150, position->get_Y() - 10));
    }
    graphicsAbsorber->ResumeUpdate();
    document->Save(outputFile);
}
```

## Eliminar gráficos vectoriales

### Eliminar elementos individuales

Defina el rectángulo (70, 248, 170, 252) y elimine los elementos cuyo Position pasa Rectangle::Contains(position, false). Este es un filtro basado en la posición; no prueba si el gráfico completo está dentro o intersecta el rectángulo.

1. Abra la entrada PDF con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) y llama a [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) en la primera página.
1. Cree el objetivo [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/).
1. Llame a [GraphicsAbsorber::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/suppressupdate/) antes de cambiar los elementos.
1. Verifique la posición de cada elemento con [Rectangle::Contains()](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/contains/).
1. Llame a [GraphicElement::Remove()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/remove/) en los elementos coincidentes.
1. Llame a [GraphicsAbsorber::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/resumeupdate/) para aplicar las actualizaciones pendientes.
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void RemoveGraphicsMethod1(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    auto rectangle = MakeObject<Rectangle>(70, 248, 170, 252, true);
    graphicsAbsorber->Visit(page);
    graphicsAbsorber->SuppressUpdate();
    for (auto element : graphicsAbsorber->get_Elements())
    {
        if (rectangle->Contains(element->get_Position(), false))
        {
            element->Remove();
        }
    }
    graphicsAbsorber->ResumeUpdate();
    document->Save(outputFile);
}
```

### Eliminar una colección de elementos

Utiliza el mismo filtro de posición para recopilar primero los elementos coincidentes, y luego pasa esa colección a Page::DeleteGraphics(). Esta versión agrupa las actualizaciones a través de la colección Contents de la página.

1. Abra la entrada PDF con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) y llama a [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) en la primera página.
1. Cree un [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) y un vacío [GraphicElementCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelementcollection/).
1. Utilice [Rectangle::Contains()](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/contains/) para probar la posición de cada elemento y agregar los elementos coincidentes a la colección.
1. Llame [OperatorCollection::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/suppressupdate/) en la colección de contenidos de la página.
1. Elimine los elementos recopilados con [Page::DeleteGraphics()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/deletegraphics/).
1. Llame a [OperatorCollection::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/resumeupdate/) en la colección de contenidos de la página.
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void RemoveGraphicsMethod2(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    auto rectangle = MakeObject<Rectangle>(70, 248, 170, 252, true);
    graphicsAbsorber->Visit(page);
    auto removedElements = MakeObject<GraphicElementCollection>();
    for (auto element : graphicsAbsorber->get_Elements())
    {
        if (rectangle->Contains(element->get_Position(), false))
        {
            removedElements->Add(element);
        }
    }
    page->get_Contents()->SuppressUpdate();
    page->DeleteGraphics(removedElements);
    page->get_Contents()->ResumeUpdate();
    document->Save(outputFile);
}
```

## Copiar gráficos vectoriales a otra página

### Agregar elementos individualmente

Agregar una nueva página al mismo documento y copiar cada elemento gráfico de la primera página con AddOnPage(). La nueva página no es necesariamente la página 2 cuando la entrada ya contiene varias páginas. El ejemplo copia los gráficos extraídos en lugar de la página fuente completa.

1. Abra el PDF de entrada con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenga la primera página y añada una página de destino con [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Cree un [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) y llama a [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) en la primera página.
1. Ejecute [OperatorCollection::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/suppressupdate/) en la colección Contenidos de la página de destino.
1. Itera a través de los elementos extraídos y llama a [GraphicElement::AddOnPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/addonpage/) para la página de destino.
1. Llame a [OperatorCollection::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/resumeupdate/) en la colección de contenido de la página de destino.
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void AddToAnotherPageMethod1(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page1 = document->get_Pages()->idx_get(1);
    auto page2 = document->get_Pages()->Add();
    graphicsAbsorber->Visit(page1);
    page2->get_Contents()->SuppressUpdate();
    for (auto element : graphicsAbsorber->get_Elements())
    {
        element->AddOnPage(page2);
    }
    page2->get_Contents()->ResumeUpdate();
    document->Save(outputFile);
}
```

### Agregar la colección de elementos

Añade una nueva página y pasa la colección de elementos gráficos extraídos a AddGraphics(). Esto ofrece una alternativa basada en colecciones a llamar a AddOnPage() para cada elemento.

1. Abra la entrada PDF con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Añadir una página de destino con [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Cree un [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) y llama al [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) en la primera página.
1. Llame a [OperatorCollection::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/suppressupdate/) en la colección de contenidos de la página de destino.
1. Copie la colección extraída con [Page::AddGraphics()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addgraphics/).
1. Llame a [OperatorCollection::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/resumeupdate/) en la colección de Contenidos de la página de destino.
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void AddToAnotherPageMethod2(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page1 = document->get_Pages()->idx_get(1);
    auto page2 = document->get_Pages()->Add();
    graphicsAbsorber->Visit(page1);
    page2->get_Contents()->SuppressUpdate();
    page2->AddGraphics(graphicsAbsorber->get_Elements());
    page2->get_Contents()->ResumeUpdate();
    document->Save(outputFile);
}
```
