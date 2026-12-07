---
title: Reemplazar texto en PDF con C++
linktitle: Reemplazar texto
type: docs
weight: 40
url: /es/cpp/replace-text-in-pdf/
description: Reemplazar texto y fuentes PDF, ajustar el diseño de reemplazo y eliminar texto de documentos, páginas o regiones usando C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Buscar, reemplazar, cambiar el tamaño y eliminar texto PDF en C++
Abstract: Modifique el contenido existente de PDF con TextFragmentAbsorber y TextReplaceOptions. Los ejemplos cubren la sustitución a nivel de documento y regional, cambios de fuente, ajuste de sustitución y eliminación de texto visible o invisible.
---

Utilice TextFragmentAbsorber para localizar texto PDF existente y actualizar los fragmentos coincidentes. Configure las opciones de reemplazo cuando el nuevo texto deba ajustarse a un rectángulo diferente. Estos ejemplos operan sobre el contenido de texto en lugar de texto incrustado en imágenes escaneadas.

## Antes de comenzar

Configure un proyecto C++ con Aspose.PDF for C++ y aplique su licencia si está disponible. Los fragmentos son funciones independientes adaptadas de los ejemplos proporcionados: el encabezado del proyecto de ejemplo y la calificación de espacio de nombres se han eliminado, mientras que las operaciones PDF se conservan. Incluya los encabezados mostrados con cada función y llámela desde su aplicación. Las funciones auxiliares, cuando sea necesario, se incluyen en el mismo bloque.

Pasar la ruta existente de PDF como `inputFile`. Los ejemplos que acceden a la página 2 requieren al menos dos páginas. Pasar la ruta de destino de PDF como `outputFile`.

Las principales API utilizadas aquí son [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), [TextReplaceOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/), [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/), [TextEditOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/texteditoptions/), [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/).

## Reemplazar texto

### Reemplazar texto en todas las páginas

Buscar en cada página la frase literal PDF y reemplazar cada coincidencia con pdf, luego guardar el documento modificado.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y cree un [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) para la frase literal `PDF`.
1. Visite todas las páginas y establezca el texto de cada coincidencia en `pdf`.
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextOnAllPages(String inputFile, String outputFile)
{
    String searchPhrase = String(u"PDF");
    String replacePhrase = String(u"pdf");

    {
        auto document = MakeObject<Document>(inputFile);
        auto absorber = MakeObject<TextFragmentAbsorber>(searchPhrase);
        document->get_Pages()->Accept(absorber);

        for (auto fragment : absorber->get_TextFragments())
        {
            fragment->set_Text(replacePhrase);
        }

        document->Save(outputFile);
    }
}
```

### Reemplazar texto en una región de la página

Solo en la página 1, limite la búsqueda de doc al rectángulo (300, 442, 500, 742) y reemplace las coincidencias con DOC.

1. Abra el input PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y cree un [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) para `doc`.
1. Utilice [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/) para limitar la búsqueda a (300, 442, 500, 742) en la página 1.
1. Establezca el texto de cada fragmento coincidente en `DOC`.
1. Guarde el PDF a `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextInParticularPageRegion(String inputFile, String outputFile)
{
    String searchPhrase = String(u"doc");
    String replacePhrase = String(u"DOC");

    {
        auto document = MakeObject<Document>(inputFile);
        auto absorber = MakeObject<TextFragmentAbsorber>(searchPhrase);
        absorber->get_TextSearchOptions()->set_LimitToPageBounds(true);
        absorber->get_TextSearchOptions()->set_Rectangle(
            MakeObject<Aspose::Pdf::Rectangle>(300, 442, 500, 742, true));
        document->get_Pages()->idx_get(1)->Accept(absorber);

        for (auto fragment : absorber->get_TextFragments())
        {
            fragment->set_Text(replacePhrase);
        }

        document->Save(outputFile);
    }
}
```

### Ajustar el ancho de reemplazo sin establecer el tamaño de fuente

Tome el primer fragmento en la página 1, mueva el borde izquierdo del rectángulo hacia adentro 50 puntos y el borde derecho hacia adentro 50 puntos, y duplique su texto. El ejemplo utiliza AdjustSpaceWidth y no cambia explícitamente el tamaño de la fuente.

1. Abra el PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y use [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) para obtener el primer fragmento de texto en la página 1.
1. Mueve ambos bordes horizontales de su rectángulo hacia adentro 50 puntos.
1. Establezca el rectángulo y [AdjustSpaceWidth](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/) en las opciones de reemplazo, luego reemplaza el texto del fragmento con dos copias de sí mismo.
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndResizeAndShiftWithoutChangingFontSize(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    auto rectangle = fragment->get_Rectangle();
    rectangle->set_LLX(rectangle->get_LLX() + 50);
    rectangle->set_URX(rectangle->get_URX() - 50);
    fragment->get_ReplaceOptions()->set_Rectangle(rectangle);
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### Utilizar un rectángulo de reemplazo basado en página

Tome el primer fragmento en la página 1 y establezca un rectángulo de reemplazo derivado del MediaBox de la página con inserciones de 20 puntos a la izquierda, derecha y arriba. Duplique el texto del fragmento y use AdjustSpaceWidth.

1. Abra el PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y seleccione el primer fragmento de texto en la página 1.
1. Construye un rectángulo a partir de la página [MediaBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) con márgenes de 20 puntos a la izquierda, derecha y parte superior.
1. Establezca el rectángulo y [AdjustSpaceWidth](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/) en las opciones de reemplazo, luego duplique el texto del fragmento.
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndResizeAndShiftParagraph(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    auto mediaBox = document->get_Pages()->idx_get(1)->get_MediaBox();
    auto rectangle = MakeObject<Aspose::Pdf::Rectangle>(
        mediaBox->get_LLX() + 20, mediaBox->get_LLY(),
        mediaBox->get_URX() - 20, mediaBox->get_URY() - 20);
    fragment->get_ReplaceOptions()->set_Rectangle(rectangle);
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### Escalar el texto de reemplazo para llenar un rectángulo

Toma el primer fragmento en la página 1, establece el rectángulo de reemplazo en (100, 300, 512, 692) y duplica el texto. Usa ScaleToFill junto con AdjustSpaceWidth.

1. Abra el PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y selecciona el primer fragmento de texto en la página 1.
1. Establezca los límites de reemplazo a (100, 300, 512, 692) y seleccione [AdjustSpaceWidth](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/) y `ScaleToFill`.
1. Reemplace el texto del fragmento con dos copias de sí mismo.
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndResizeAndExpandFont(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    fragment->get_ReplaceOptions()->set_Rectangle(
        MakeObject<Aspose::Pdf::Rectangle>(100, 300, 512, 692, true));
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->get_ReplaceOptions()->set_FontSizeAdjustmentAction(
        TextReplaceOptions::FontSizeAdjustment::ScaleToFill);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### Reducir el texto de reemplazo para que quepa

Toma el primer fragmento en la página 1 y conserva su rectángulo original como los límites de reemplazo. Duplica su texto y combina ShrinkToFit con AdjustSpaceWidth. Cada ejemplo de primer fragmento lanza una excepción si la página no tiene fragmentos de texto.

1. Abra el PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y selecciona el primer fragmento de texto en la página 1.
1. Utilice el rectángulo original del fragmento como los límites de reemplazo y seleccione [ShrinkToFit](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/) y `AdjustSpaceWidth`.
1. Reemplace el texto del fragmento con dos copias de sí mismo.
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndFitTextIntoRectangle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    fragment->get_ReplaceOptions()->set_Rectangle(fragment->get_Rectangle());
    fragment->get_ReplaceOptions()->set_FontSizeAdjustmentAction(
        TextReplaceOptions::FontSizeAdjustment::ShrinkToFit);
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### Reemplazar un marcador de posición y establecer su estilo

Buscar en todas las páginas el marcador de posición literal [Long_placeholder_Long_placeholder] y reemplazarlo con John Smith, South Development Studio. Establecer Calibri, tamaño de 12 puntos y texto azul marino. La implementación suministrada no configura explícitamente el reflujo de párrafos ni el ajuste de reemplazo.

1. Abra el PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y busque en todas las páginas el marcador literal `[Long_placeholder_Long_placeholder]`.
1. Reemplace cada coincidencia con John Smith, South Development Studio.
1. Configure el texto de reemplazo a Calibri de 12 puntos en azul marino.
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AutomaticallyRearrangePageContents(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"[Long_placeholder_Long_placeholder]"));
    document->get_Pages()->Accept(absorber);

    for (auto textFragment : absorber->get_TextFragments())
    {
        textFragment->set_Text(String(u"John Smith, South Development Studio"));
        textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Calibri")));
        textFragment->get_TextState()->set_FontSize(12);
        textFragment->get_TextState()->set_ForegroundColor(Color::get_Navy());
    }

    document->Save(outputFile);
}
```

### Reemplazar coincidencias de una expresión regular

En la página 1, busca valores que coincidan con cuatro dígitos, un guion y cuatro dígitos. Reemplázalos con ABC1-2XZY y aplica Verdana, texto azul y un fondo verde claro.

1. Abra el PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y habilite la búsqueda de expresiones regulares para cuatro dígitos, un guión y cuatro dígitos más.
1. Visite la página 1 y reemplace cada coincidencia con `ABC1-2XZY`.
1. Aplique Verdana, un primer plano azul y un fondo verde claro a cada reemplazo.
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextBasedOnRegex(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        MakeObject<System::Text::RegularExpressions::Regex>(String(u"\\d{4}-\\d{4}")));
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    document->get_Pages()->idx_get(1)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        fragment->set_Text(String(u"ABC1-2XZY"));
        fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Verdana")));
        fragment->get_TextState()->set_FontSize(12);
        fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
        fragment->get_TextState()->set_BackgroundColor(Color::get_LightGreen());
    }

    document->Save(outputFile);
}
```

## Reemplazar fuentes y eliminar fuentes no utilizadas

### Reemplazar una fuente específica

Buscar en todas las páginas y cambiar solo los fragmentos cuyo nombre de fuente sea Arial-BoldMT a Verdana.

1. Abra el PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y recopile fragmentos de texto de todas las páginas.
1. Verifique el nombre de fuente de cada fragmento y asigne Verdana a los fragmentos usando `Arial-BoldMT`.
1. Guarde el PDF a `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceFonts(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        if (String(u"Arial-BoldMT") == fragment->get_TextState()->get_Font()->get_FontName())
        {
            fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Verdana")));
        }
    }

    document->Save(outputFile);
}
```

### Reemplazar fuentes y eliminar recursos no utilizados

Crear TextEditOptions con RemoveUnusedFonts, visitar todas las páginas y cambiar la fuente de cada fragmento encontrado a Times New Roman. Este ejemplo también reemplaza fuentes; no es solo una operación de limpieza de recursos.

1. Abra el PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y cree un [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) con [TextEditOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/texteditoptions/) configurado para eliminar fuentes no utilizadas.
1. Visita cada página y establece la fuente de cada fragmento recopilado en Times New Roman.
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextEditOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveUnusedFonts(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto options = MakeObject<TextEditOptions>(TextEditOptions::FontReplace::RemoveUnusedFonts);
    auto absorber = MakeObject<TextFragmentAbsorber>(options);
    document->get_Pages()->Accept(absorber);

    for (auto textFragment : absorber->get_TextFragments())
    {
        textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    }

    document->Save(outputFile);
}
```

## Eliminar texto

### Eliminar texto del documento

Llame a RemoveAllText con el documento para eliminar el contenido de texto en todas las páginas, luego guarde el resultado.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Pase el documento a [RemoveAllText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/removealltext/) para eliminar el texto de todas las páginas.
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTextUsingAbsorber1(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->RemoveAllText(document);
    document->Save(outputFile);
}
```

### Eliminar texto de una página

Llame a RemoveAllText solo para la página 1. Otras páginas no se pasan al método de eliminación.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y recupere la página 1.
1. Pase esa página a [RemoveAllText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/removealltext/).
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTextUsingAbsorber2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->RemoveAllText(document->get_Pages()->idx_get(1));
    document->Save(outputFile);
}
```

### Eliminar texto de una región de la página

Eliminar texto del rectángulo (10, 200, 120, 600) en la página 1. El ejemplo no elimina todo el contenido de la página ni procesa otras páginas.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y recupere la página 1.
1. Pase la página 1 y el rectángulo (10, 200, 120, 600) a [RemoveAllText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/removealltext/).
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTextUsingAbsorber3(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->RemoveAllText(document->get_Pages()->idx_get(1),
                            MakeObject<Aspose::Pdf::Rectangle>(10, 200, 120, 600, true));
    document->Save(outputFile);
}
```

### Eliminar fragmentos de texto invisibles

Visite todas las páginas con el ajuste de reemplazo establecido en None. Establezca un texto de fragmento a String::Empty solo cuando su bandera TextState::Invisible sea verdadera. Esto no abarca todas las posibles formas de contenido oculto.

1. Abra el PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y configure un [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) con el ajuste de reemplazo configurado a `None`.
1. Visite cada página e inspeccione la bandera [Invisible](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) de cada fragmento.
1. Establezca el texto de los fragmentos marcados como invisibles a `String::Empty`.
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveHiddenText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textAbsorber = MakeObject<TextFragmentAbsorber>();
    textAbsorber->set_TextReplaceOptions(
        MakeObject<TextReplaceOptions>(TextReplaceOptions::ReplaceAdjustment::None));
    document->get_Pages()->Accept(textAbsorber);

    for (auto &fragment : textAbsorber->get_TextFragments())
    {
        if (fragment->get_TextState()->get_Invisible())
        {
            fragment->set_Text(String::Empty);
        }
    }

    document->Save(outputFile);
}
```

## Temas de texto relacionados

- [Trabajando con texto](/pdf/es/cpp/working-with-text/)
- [Agregar texto a PDF en C++](/pdf/es/cpp/add-text-to-pdf-file/)
- [Añadir información sobre herramientas al texto PDF en C++](/pdf/es/cpp/pdf-tooltip/)
- [Utilice FloatingBox para el diseño PDF en C++](/pdf/es/cpp/floating-box/)
- [Rotar texto PDF en C++](/pdf/es/cpp/rotate-text-inside-pdf/)
- [Buscar y extraer PDF texto en C++](/pdf/es/cpp/search-and-get-text-from-pdf/)
- [Formato PDF Texto en C++](/pdf/es/cpp/text-formatting-inside-pdf/)

Para tipos y miembros adicionales, consulte el [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
