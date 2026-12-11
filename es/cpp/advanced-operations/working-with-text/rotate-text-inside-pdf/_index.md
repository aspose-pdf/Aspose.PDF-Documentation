---
title: Rotar PDF Texto en C++
linktitle: Rotar Texto
type: docs
weight: 50
url: /es/cpp/rotate-text-inside-pdf/
description: Rotar fragmentos de texto PDF individuales y párrafos completos usando TextBuilder y párrafos de página en C++
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Controlar la rotación de fragmentos de texto PDF y de párrafos en C++
Abstract: Crear texto PDF rotado usando TextFragmentState y TextParagraph. Comparar fragmentos posicionados, líneas de párrafo rotadas individualmente, flujo de párrafo en la página y rotación de párrafos multilínea completos.
---

Aplicar rotación a un fragmento a través de su TextState o rotar un TextParagraph completo. Estos ejemplos generan documentos nuevos con texto rotado; no rotan el texto existente en un PDF de entrada.

## Antes de comenzar

Configure un proyecto C++ con Aspose.PDF for C++ y aplique su licencia si está disponible. Los fragmentos son funciones independientes adaptadas de los ejemplos provistos: el encabezado del proyecto de ejemplo y la calificación de espacio de nombres se han eliminado, mientras que las operaciones PDF se conservan. Incluya los encabezados mostrados con cada función y llámela desde su aplicación. Las funciones auxiliares, cuando sea necesario, se incluyen en el mismo bloque.

Pase la ruta de destino PDF como `outputFile`. La mayoría de las funciones crean su propio texto y no utilizan `inputFile`; las excepciones que leen texto, imágenes o fuentes se describen a continuación. Asegúrese de que las fuentes nombradas en cada ejemplo estén disponibles.

Las API principales utilizadas aquí son [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/), [TextFragmentState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/), [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/), [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).

## Rotar fragmentos de texto

### Rotar fragmentos posicionados con TextBuilder

Crear tres fragmentos en diferentes posiciones horizontales. Dejar el primero sin rotar y rotar los siguientes dos en 45 y 90 grados, luego agregar cada uno con TextBuilder.

1. Cree una página y establecer las posiciones y fuentes de tres fragmentos de texto.
1. Mantenga el primer fragmento sin rotar y establezca las rotaciones de los demás fragmentos a 45 y 90 grados.
1. Agregue a cada fragmento [TextBuilder::AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/).
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf1(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment1 = MakeObject<TextFragment>(String(u"main text"));
    textFragment1->set_Position(MakeObject<Position>(100, 600));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment2 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment2->set_Position(MakeObject<Position>(200, 600));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment2->get_TextState()->set_Rotation(45);

    auto textFragment3 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment3->set_Position(MakeObject<Position>(300, 600));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(90);

    auto builder = MakeObject<TextBuilder>(page);
    builder->AppendText(textFragment1);
    builder->AppendText(textFragment2);
    builder->AppendText(textFragment3);

    document->Save(outputFile);
}
```

### Gire líneas de párrafo individuales

Agregar tres fragmentos a un párrafo en (200, 600). Rotar el primer fragmento 45 grados y el tercero -45 grados mientras se mantiene el fragmento del medio sin rotar.

1. Cree una página y posicionar un [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/) en (200, 600).
1. Rotar el primer y tercer fragmento 45 y -45 grados y dejar el fragmento del medio sin rotar.
1. Agregar los tres fragmentos como líneas y añadir el párrafo con [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Position(MakeObject<Position>(200, 600));

    auto textFragment1 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment1->get_TextState()->set_Rotation(45);

    auto textFragment2 = MakeObject<TextFragment>(String(u"main text"));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment3 = MakeObject<TextFragment>(String(u"another rotated text"));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(-45);

    paragraph->AppendLine(textFragment1);
    paragraph->AppendLine(textFragment2);
    paragraph->AppendLine(textFragment3);

    auto textBuilder = MakeObject<TextBuilder>(page);
    textBuilder->AppendParagraph(paragraph);

    document->Save(outputFile);
}
```

### Rotar fragmentos en el flujo de párrafos de la página

Agregar tres fragmentos directamente a los párrafos de la página. Dejar el primero sin rotar y establecer rotaciones de 315 y 270 grados en los otros dos.

1. Cree un [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) y aplicar estilo a tres fragmentos de texto.
1. Mantenga el primer fragmento sin rotar y establezca las otras rotaciones a 315 y 270 grados.
1. Agregue los fragmentos directamente a los párrafos de la página.
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf3(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment1 = MakeObject<TextFragment>(String(u"main text"));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment2 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment2->get_TextState()->set_Rotation(315);

    auto textFragment3 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(270);

    page->get_Paragraphs()->Add(textFragment1);
    page->get_Paragraphs()->Add(textFragment2);
    page->get_Paragraphs()->Add(textFragment3);

    document->Save(outputFile);
}
```

## Rotar párrafos completos

### Rotar párrafos multilínea

Utilice el asistente rotatedLine incluido para crear tres líneas con estilo por párrafo. Dibuje cuatro párrafos en (200, 600), rotados 45, 135, 225 y 315 grados.

1. Cree una página y use `rotatedLine()` para crear fragmentos de texto con estilo.
1. Cree cuatro párrafos en (200, 600) con rotaciones de 45, 135, 225 y 315 grados.
1. Añade tres líneas a cada párrafo y agrega los párrafos con [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

static SharedPtr<TextFragment> rotatedLine(String text, bool underline)
{
    auto fragment = MakeObject<TextFragment>(text);
    fragment->get_TextState()->set_FontSize(12);
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    fragment->get_TextState()->set_BackgroundColor(Color::get_LightGray());
    fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
    fragment->get_TextState()->set_Underline(underline);
    return fragment;
}

void RotateTextInsidePdf4(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    for (int i = 0; i < 4; i++)
    {
        auto paragraph = MakeObject<TextParagraph>();
        paragraph->set_Position(MakeObject<Position>(200, 600));
        paragraph->set_Rotation(i * 90 + 45);

        auto textFragment1 = rotatedLine(String(u"Paragraph Text"), false);
        auto textFragment2 = rotatedLine(String(u"Second line of text"), false);
        auto textFragment3 = rotatedLine(String(u"And some more text..."), true);

        paragraph->AppendLine(textFragment1);
        paragraph->AppendLine(textFragment2);
        paragraph->AppendLine(textFragment3);

        auto builder = MakeObject<TextBuilder>(page);
        builder->AppendParagraph(paragraph);
    }

    document->Save(outputFile);
}
```

## Temas de texto relacionados

- [Trabajando con texto](/pdf/es/cpp/working-with-text/)
- [Agregar texto a PDF en C++](/pdf/es/cpp/add-text-to-pdf-file/)
- [Agregar información emergente al texto PDF en C++](/pdf/es/cpp/pdf-tooltip/)
- [Utilizar FloatingBox para el diseño de PDF en C++](/pdf/es/cpp/floating-box/)
- [Reemplazar texto en PDF con C++](/pdf/es/cpp/replace-text-in-pdf/)
- [Buscar y extraer PDF texto en C++](/pdf/es/cpp/search-and-get-text-from-pdf/)
- [Formatear PDF texto en C++](/pdf/es/cpp/text-formatting-inside-pdf/)

Para tipos y miembros adicionales, consulte el [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
