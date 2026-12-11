---
title: Buscar y extraer texto PDF en C++
linktitle: Buscar y obtener texto
type: docs
weight: 60
url: /es/cpp/search-and-get-text-from-pdf/
description: Buscar y extraer texto PDF, inspeccionar propiedades del fragmento, usar expresiones regulares y agregar enlaces a las coincidencias usando C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: Extraer texto PDF e inspeccionar los resultados de búsqueda en C++
Abstract: Utilice TextAbsorber para cadenas extraídas y TextFragmentAbsorber para fragmentos de texto y sus propiedades. Los ejemplos incluyen filtros de página y de región, expresiones regulares, varios patrones, inspección de estilo, hipervínculos y salida de imágenes de página.
---

Use TextAbsorber cuando necesites una cadena de texto y TextFragmentAbsorber cuando necesites coincidencias individuales, posiciones o propiedades de fuente. Los ejemplos leen texto existente de PDF; no realizan OCR en imágenes escaneadas. Los índices de página en estos ejemplos de C++ comienzan en 1.

## Antes de comenzar

Configure un proyecto C++ con Aspose.PDF for C++ y aplique su licencia si está disponible. Los fragmentos son funciones independientes adaptadas de los ejemplos suministrados: el encabezado del proyecto de ejemplo y la calificación del espacio de nombres se han eliminado, mientras que las operaciones PDF se conservan. Incluya los encabezados mostrados con cada función y llámela desde su aplicación. Las funciones auxiliares, donde sea necesario, se incluyen en el mismo bloque.

Pase la ruta PDF existente como `inputFile`. Los ejemplos que acceden a la página 2 requieren al menos dos páginas. Los ejemplos solo de consola no usan `outputFile`; el ejemplo de hipervínculo escribe un PDF, y el ejemplo de renderizado de página escribe archivos PNG.

Las APIs principales utilizadas aquí son [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/), [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), [TextExtractionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/), [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/), [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).

## Extraer texto e inspeccionar fragmentos

### Extraer texto de una región en todas las páginas

Utilice la extracción de texto puro y un rectángulo de búsqueda de (0, 0, 842, 250), luego visite cada página. Imprima la cadena extraída resultante; a pesar de la etiqueta de la consola, esto no es un recuento de fragmentos.

1. Abra el PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y crea un [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) en modo de extracción [Pure](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/).
1. Restrinja la extracción al rectángulo (0, 0, 842, 250) y visite cada página.
1. Imprima el texto extraído.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextAbsorberSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textExtractionOptions =
        MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    auto textSearchOptions =
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true));
    auto absorber = MakeObject<TextAbsorber>(textExtractionOptions, textSearchOptions);

    document->get_Pages()->Accept(absorber);
    std::cout << (String(u"Text fragments found: ") + absorber->get_Text()) << std::endl;
}
```

### Extraer texto de una región en la página 2

Utilice la misma configuración de extracción y el rectángulo, pero visite solo la página 2. El documento de entrada debe contener al menos dos páginas.

1. Abra un PDF que contenga al menos dos páginas como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y cree un [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) en modo [Pure](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/).
1. Restringir la extracción al rectángulo (0, 0, 842, 250) y visitar la página 2.
1. Imprima el texto extraído.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextAbsorberSearchPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textExtractionOptions =
        MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    auto textSearchOptions =
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true));
    auto absorber = MakeObject<TextAbsorber>(textExtractionOptions, textSearchOptions);

    document->get_Pages()->idx_get(2)->Accept(absorber);
    std::cout << (String(u"Text fragments found: ") + absorber->get_Text()) << std::endl;
}
```

### Inspeccionar propiedades del fragmento de texto

Visite todas las páginas e imprima el texto de cada fragmento, la posición, sangrías X e Y, el nombre de la fuente, la accesibilidad e indicadores de incrustación de la fuente, el estado de subconjunto, el tamaño y el color de primer plano.

1. Abra el PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y visite todas las páginas con un [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/).
1. Lea el texto, la posición, el nombre de la fuente y los indicadores, el tamaño de la fuente y el color de primer plano de cada fragmento.
1. Imprima las propiedades recopiladas.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->Accept(absorber);

	for (auto& fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
        std::cout << (String(u"XIndent: ") + fragment->get_Position()->get_XIndent()) << std::endl;
        std::cout << (String(u"YIndent: ") + fragment->get_Position()->get_YIndent()) << std::endl;
        std::cout << (String(u"Font - Name: ") + fragment->get_TextState()->get_Font()->get_FontName())
                  << std::endl;
        std::cout << (String(u"Font - IsAccessible: ") +
                      fragment->get_TextState()->get_Font()->get_IsAccessible())
                  << std::endl;
        std::cout << (String(u"Font - IsEmbedded: ") +
                      fragment->get_TextState()->get_Font()->get_IsEmbedded())
                  << std::endl;
        std::cout << (String(u"Font - IsSubset: ") +
                      fragment->get_TextState()->get_Font()->get_IsSubset())
                  << std::endl;
        std::cout << (String(u"Font Size: ") + fragment->get_TextState()->get_FontSize()) << std::endl;
        std::cout << (String(u"Foreground Color: ") + fragment->get_TextState()->get_ForegroundColor())
                  << std::endl;
    }
}
```

### Encuentra una frase en la página 2

Buscar en la página 2 la palabra ballena e imprimir el texto y la posición de cada resultado.

1. Abra un PDF que contenga al menos dos páginas como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y cree un [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) para `whale`.
1. Visite la página 2 e imprima el texto y la posición de cada coincidencia.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"whale"));
    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### Reutilizar un absorbente entre visitas

Buscar la página 1 por "whale" e imprimir los resultados acumulados. Luego visite la página 2 y todo el documento con el mismo absorbente antes de imprimir nuevamente. Las visitas repetidas pueden acumular coincidencias repetidas; esto no es un informe por página deduplicado.

1. Abra el PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y establezca la frase absorbente a `whale`.
1. Visita la página 1 e imprime sus coincidencias.
1. Reutiliza el mismo absorbente para visitar la página 2 y luego todo el documento.
1. Imprima las coincidencias acumuladas, incluyendo cualquier duplicado.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSequentialSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->set_Phrase(String(u"whale"));

    document->get_Pages()->idx_get(1)->Accept(absorber);
    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Page: ") + fragment->get_Page()->get_Number()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }

    std::cout << (String(u"--")) << std::endl;

    document->get_Pages()->idx_get(2)->Accept(absorber);
    absorber->Visit(document);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Page: ") + fragment->get_Page()->get_Number()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

## Buscar frases y patrones

### Buscar una frase en una región de la página

Buscar elefante dentro de (0, 0, 842, 250) en la página 2 e imprimir cada coincidencia y su posición.

1. Abra el PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y configure un [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) para `elephant` dentro de (0, 0, 842, 250).
1. Visita la página 2 e imprime cada coincidencia y su posición.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchPhrase(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        String(u"elephant"),
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true)));

    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### Buscar con una expresión regular

Buscar en la página 2 los números decimales utilizando el patrón \d\u002B\.\d\u002B con la búsqueda de expresiones regulares habilitada.

1. Abra el PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y configure un [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) con el patrón de número decimal `\d+\.\d+` y búsqueda de expresiones regulares.
1. Visita la página 2 e imprime cada coincidencia y su posición.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchRegex(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        MakeObject<System::Text::RegularExpressions::Regex>(String(u"\\d+\\.\\d+")),
        MakeObject<TextSearchOptions>(true));

    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### Buscar varios patrones

Buscar en cada página usando expresiones regulares separadas de ballena y elefante. Leer cada colección de resultados de patrón desde RegexResults e imprimir el texto del fragmento y la posición.

1. Abra el PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y crea un absorbente con expresiones regulares separadas para `whale` y `elephant`.
1. Visite todas las páginas y recupere las coincidencias de cada patrón de [RegexResults](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/).
1. Imprima el texto y la posición de cada coincidencia.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/array.h>
#include <system/collections/dictionary.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchListOfPhrases(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto patterns = MakeArray<SharedPtr<System::Text::RegularExpressions::Regex>>(
        {MakeObject<System::Text::RegularExpressions::Regex>(String(u"whale")),
         MakeObject<System::Text::RegularExpressions::Regex>(String(u"elephant"))});
    auto absorber = MakeObject<TextFragmentAbsorber>(patterns, MakeObject<TextSearchOptions>(true));
    document->get_Pages()->Accept(absorber);

    for (auto fragments : absorber->get_RegexResults()->get_Values())
    {
        for (auto fragment : fragments)
        {
            std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
            std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
        }
    }
}
```

## Usar e inspeccionar los resultados de búsqueda

### Convertir palabras coincidentes en hipervínculos

En la página 1, busca "whale" o "elephant", aplica a cada coincidencia un estilo azul con subrayado y asigna un hipervínculo web de Wikipedia basado en la palabra coincidente. Guarda el PDF modificado.

1. Abra el PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y busque en la página 1 `whale` o `elephant` usando una expresión regular.
1. Estiliza cada fragmento coincidente en azul con subrayado.
1. Asigne un [WebHyperlink](https://reference.aspose.com/pdf/cpp/aspose.pdf/webhyperlink/) al artículo de Wikipedia para la palabra coincidente.
1. Guarde el PDF en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/WebHyperlink.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchAndAddHyperlink(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"whale|elephant"));
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    absorber->Visit(document->get_Pages()->idx_get(1));

    for (auto fragment : absorber->get_TextFragments())
    {
        fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
        fragment->get_TextState()->set_Underline(true);
        fragment->set_Hyperlink(
            MakeObject<WebHyperlink>(String(u"https://en.wikipedia.org/wiki/") + fragment->get_Text()));
    }

    document->Save(outputFile);
}
```

### Inspeccionar fragmentos en negrita e invisibles

Visite la página 1 e imprima los fragmentos cuyo FontStyle sea igual a Bold, y los fragmentos con Invisible habilitado. La verificación de igualdad se dirige al valor exacto Bold en lugar de a cualquier combinación que contenga la bandera de negrita.

1. Abra el PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y recopila fragmentos de texto de la página 1.
1. Imprima el texto de los fragmentos cuyo estilo de fuente es igual a `Bold`.
1. Verifique la bandera [Invisible](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) de forma independiente e imprima el texto de los fragmentos marcados como invisibles.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchStyledText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    absorber->Visit(document->get_Pages()->idx_get(1));

    for (auto fragment : absorber->get_TextFragments())
    {
        if (fragment->get_TextState()->get_FontStyle() == FontStyles::Bold)
        {
            std::cout << (String(u"Bold: ") + fragment->get_Text()) << std::endl;
        }
        if (fragment->get_TextState()->get_Invisible())
        {
            std::cout << (String(u"Invisible: ") + fragment->get_Text()) << std::endl;
        }
    }
}
```

### Renderizar páginas y reportar coordenadas de texto

Buscar secuencias sin espacios en blanco en cada página, renderizar cada página a PNG a 150 DPI y imprimir las coordenadas Y superiores del fragmento y de la página. Pasar un outputFile que termine en .png para que el número de página pueda insertarse en cada nombre de salida. La implementación suministrada no dibuja anotaciones de resaltado ni guarda un PDF resaltado.

1. Abra el PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y configure un absorbente de expresiones regulares para coincidir con secuencias sin espacios en blanco.
1. Visite cada página y renderícela a un PNG numerado a 150 DPI con [PngDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/pngdevice/).
1. Imprima la coordenada Y superior de cada fragmento coincidente junto a la coordenada Y superior de la página.

```cpp
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/io/file.h>
#include <system/io/memory_stream.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Devices;

void TextFragmentAbsorberSearchAndHighlight(String inputFile, String outputFile)
{
    int resolution = 150;
    auto pngDevice = MakeObject<PngDevice>(MakeObject<Resolution>(resolution, resolution));

    {
        auto document = MakeObject<Document>(inputFile);
        auto absorber = MakeObject<TextFragmentAbsorber>(
            MakeObject<System::Text::RegularExpressions::Regex>(String(u"[\\S]+")));
        absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));

        for (int pageNumber = 1; pageNumber <= document->get_Pages()->get_Count(); pageNumber++)
        {
            auto page = document->get_Pages()->idx_get(pageNumber);
            page->Accept(absorber);

            {
                auto stream = MakeObject<System::IO::MemoryStream>();
                pngDevice->Process(page, stream);
                auto output = outputFile.Replace(u".png", String::Format(u"_{0}.png", page->get_Number()));
                System::IO::File::WriteAllBytes(output, stream->ToArray());
            }

            for (auto textFragment : absorber->get_TextFragments())
            {
                auto pageRect = page->GetPageRect(true);
                std::cout << (String(u"TextFragment = ") + textFragment->get_Text() +
                              String(u" Page URY = ") + pageRect->get_URY() +
                              String(u" TextFragment URY = ") + textFragment->get_Rectangle()->get_URY())
                          << std::endl;
            }
        }
    }
}
```

## Temas de texto relacionados

- [Trabajando con texto](/pdf/es/cpp/working-with-text/)
- [Agregar texto a PDF en C++](/pdf/es/cpp/add-text-to-pdf-file/)
- [Agregar descripciones emergentes a PDF texto en C++](/pdf/es/cpp/pdf-tooltip/)
- [Utilice FloatingBox para el diseño de PDF en C++](/pdf/es/cpp/floating-box/)
- [Reemplazar texto en PDF con C++](/pdf/es/cpp/replace-text-in-pdf/)
- [Rotar PDF texto en C++](/pdf/es/cpp/rotate-text-inside-pdf/)
- [Format PDF Text in C++](/pdf/es/cpp/text-formatting-inside-pdf/)

Para tipos y miembros adicionales, consulte el [Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).
