---
title: Crear un Hello World PDF en C++
linktitle: Ejemplo Hello World
type: docs
weight: 20
url: /es/cpp/hello-world-example/
description: Aprenda cómo crear un PDF en C++ con Aspose.PDF, añada texto Hello, world! con estilo en coordenadas exactas y guarde el documento.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ejemplo de texto PDF paso a paso C++
Abstract: Crear una página PDF y añadir un TextFragment con estilo en coordenadas explícitas con Aspose.PDF for C++. El ejemplo aplica Times New Roman, tamaño de 12 puntos, texto amarillo y fondo azul antes de guardar el documento.
---

Este tutorial muestra cómo crear un documento PDF en C++ con Aspose.PDF for C++. El ejemplo completo crea una página, añade el texto "Hello, world!" en las coordenadas (100, 600), aplica Times New Roman con un tamaño de fuente de 12 puntos y guarda el resultado como un archivo PDF.

Utilice este ejemplo como punto de partida para generar PDFs en aplicaciones de escritorio, consola y servidor. También demuestra el flujo de trabajo básico para posicionar texto y cambiar las propiedades de fuente y fondo.

## Requisitos previos

- Configure el Aspose.PDF para los encabezados y bibliotecas del SDK de C++ en su proyecto C++.
- Haga que Times New Roman esté disponible en el entorno donde se ejecuta la aplicación.
- Prepare una ruta de archivo con permisos de escritura para el PDF de salida.

Para obtener instrucciones de configuración del proyecto, consulte [Aspose.PDF para la instalación de C++](/pdf/es/cpp/installation/).

## Crear el PDF

La función `SimpleExample` realiza los siguientes pasos:

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Agregue una página nueva con [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Cree un [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) con el texto "Hello, world!".
1. Establezca la ubicación del fragmento a (100, 600) con [Position](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/position/).
1. Establezca el tamaño de fuente a 12 y busca Times New Roman con [FontRepository::FindFont()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/findfont/) en [TextFragmentState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/).
1. Establezca un fondo azul y un primer plano amarillo de [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/).
1. Cree un [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) para la página y añade el texto con [AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/).
1. Guarde el documento en `outputFile` con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

## Ejemplo de código C++

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SimpleExample(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto text = MakeObject<TextFragment>(u"Hello, world!");
    text->set_Position(MakeObject<Position>(100, 600));
    text->get_TextState()->set_FontSize(12);
    text->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    text->get_TextState()->set_BackgroundColor(Color::get_Blue());
    text->get_TextState()->set_ForegroundColor(Color::get_Yellow());
    MakeObject<TextBuilder>(page)->AppendText(text);
    document->Save(outputFile);
}
```

## Ejecutar y verifica

Pase una ruta de salida escribible a `SimpleExample(outputFile)`, ejecute la aplicación y abra el PDF generado. Confirme que "Hello, world!" aparece en la ubicación solicitada y que los colores del texto y del fondo coinciden con los valores configurados.

## Próximos pasos

- [Cree un PDF con una imagen, texto y tabla](/pdf/es/cpp/complex-pdf-example/) combinando varios tipos de contenido en un solo documento.
- [Cree documentos PDF en C++](/pdf/es/cpp/working-with-documents/) para explorar opciones adicionales de creación de documentos.
