---
title: Extraer anotación y texto especial en C++
linktitle: Anotaciones y Texto Especial
type: docs
weight: 40
url: /es/cpp/annotation-and-special-text/
description: Leer texto resaltado, texto con apariencia de sello y banderas de superíndice o subíndice en los PDFs con Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Leer resaltados de PDF, texto de sello y banderas de texto en C++
Abstract: Aprenda a leer texto resaltado y texto con apariencia de sello con Aspose.PDF for C++. Ejemplos adicionales extraen texto de la página e inspeccionan fragmentos de texto para obtener indicadores de superíndice y subíndice.
---

Lea el texto resaltado, el texto con apariencia de sello y los indicadores de superíndice o subíndice en los archivos PDF con Aspose.PDF for C++.

## Extraer texto resaltado

Lea el texto marcado con anotaciones de resaltado en la página 1.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Itere a través de las anotaciones de la primera página.
1. Seleccione las anotaciones de resaltado y conviértalas en [HighlightAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/highlightannotation/).
1. Llame a [GetMarkedText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/highlightannotation/) e imprima el resultado.

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/HighlightAnnotation.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractHighlightedText(String inputFile) {
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Highlight) {
            auto highlightAnnotation = System::ExplicitCast<Aspose::Pdf::Annotations::HighlightAnnotation>(annotation);
            System::Console::WriteLine(highlightAnnotation->GetMarkedText());
        }
    }
}
```

## Extraer texto de la apariencia del sello

Leer el texto de la apariencia normal de las anotaciones de sello en la página 1.

Esto requiere una apariencia normal adecuada que contenga texto extraíble; no realiza OCR en sellos que son solo imágenes.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterar sobre las anotaciones de la primera página y seleccionar los sellos.
1. Cree un [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/).
1. Obtenga la entrada de apariencia normal N y conviértala a un XForm.
1. Visitar la apariencia con el absorbente e imprimir su texto.

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AppearanceDictionary.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/StampAnnotation.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/XForm.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void ExtractStampText(String inputFile) {
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Stamp) {
            auto textAbsorber = MakeObject<TextAbsorber>();
            auto ap = annotation->get_Appearance()->idx_get(u"N");
            textAbsorber->Visit(System::ExplicitCast<XForm>(ap));
            System::Console::WriteLine(textAbsorber->get_Text());
        }
    }
}
```

## Extraer texto de la página incluyendo texto especial

Extraer fragmentos de texto de una página seleccionada y guardar el texto combinado.

A pesar del nombre de la función ExtractSuperSubText, este ejemplo extrae todo el texto de la página; no filtra los superíndices ni los subíndices.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/).
1. Seleccione pageNumber y llame a Accept() con el absorbente.
1. Escriba el texto extraído en el archivo de salida.

```cpp
#include <system/console.h>
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>


using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void ExtractSuperSubText(String inputFile, String outputFile, int pageNumber) {
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->idx_get(pageNumber)->Accept(absorber);
    System::IO::File::WriteAllText(outputFile, absorber->get_Text());
}
```

## Inspeccione los indicadores de superíndice y subíndice

Informar el texto y las banderas de formato de cada fragmento en una página seleccionada.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Procesar pageNumber con un [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/).
1. Iterar sobre los fragmentos extraídos.
1. Lea cada fragmento de texto y los indicadores de superíndice y subíndice de su estado de texto.
1. Escriba los detalles en el archivo de salida.

```cpp
#include <system/console.h>
#include <system/io/file.h>
#include <system/text/string_builder.h>
#include <system/environment.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void ExtractSuperSubDetails(String inputFile, String outputFile, int pageNumber) {
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->idx_get(pageNumber)->Accept(absorber);
    auto details = MakeObject<System::Text::StringBuilder>();
    for (auto& fragment : absorber->get_TextFragments()) {
        details->Append(u"Text: '")->Append(fragment->get_Text())
            ->Append(u"' | Superscript: ")->Append(fragment->get_TextState()->get_Superscript())
            ->Append(u" | Subscript: ")->Append(fragment->get_TextState()->get_Subscript())
            ->Append(System::Environment::get_NewLine());
    }
    System::IO::File::WriteAllText(outputFile, details->ToString());
}
```
