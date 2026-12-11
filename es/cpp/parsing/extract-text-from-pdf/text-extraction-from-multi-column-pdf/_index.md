---
title: Extraer texto de PDFs de varias columnas en C++
linktitle: Extracción de texto de PDFs de varias columnas
type: docs
weight: 30
url: /es/cpp/text-extraction-from-multi-column-pdf/
description: Explorar la reducción del tamaño de fuente y la configuración de la escala de extracción para el texto en diseños de varias columnas de PDF con Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ajustar la extracción de texto para diseños de varias columnas de PDF en C++
Abstract: Explorar la reducción del tamaño de fuente y el formato puro con un factor de escala para la extracción de texto de PDF en Aspose.PDF for C++. Los ejemplos muestran ambos enfoques, pero el orden de extracción debe revisarse para cada documento de entrada.
---

## Extraer texto después de reducir el tamaño de fuente

Ajusta los tamaños de fragmentos de texto en memoria antes de extraer texto de un documento recargado.

Esta técnica cambia el documento intermedio. Revisa el orden de extracción para tu entrada; el ejemplo no garantiza el orden correcto de columnas.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) y procesa todas las páginas.
1. Multiplica el tamaño de fuente de cada fragmento por reduceRatio.
1. Guarde el documento modificado en un flujo de memoria con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Recargar el documento desde el flujo y procesarlo con [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/).
1. Escriba el texto extraído al archivo de salida.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextReduceFont(String inputFile, String outputFile, float reduceRatio)
{
    auto document = MakeObject<Document>(inputFile);
    auto fragmentAbsorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->Accept(fragmentAbsorber);
    for (auto& fragment : fragmentAbsorber->get_TextFragments()) {
        fragment->get_TextState()
            ->set_FontSize((fragment->get_TextState()->get_FontSize() * reduceRatio));
    }

    auto stream = MakeObject<System::IO::MemoryStream>();
    document->Save(stream);
    auto document2 = MakeObject<Document>(stream);
    auto textAbsorber = MakeObject<TextAbsorber>();
    document2->get_Pages()->Accept(textAbsorber);
    System::IO::File::WriteAllText(outputFile, textAbsorber->get_Text());
}
```

## Extraer texto con un factor de escala

Configurar el formato de texto puro y un factor de escala sin editar explícitamente fragmentos de texto.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) y [TextExtractionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/) con formato puro.
1. Establezca ScaleFactor a reduceRatio y asigne las opciones de extracción.
1. Procese todas las páginas.
1. Escriba el texto extraído al archivo de salida.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextScaleFactor(String inputFile, String outputFile, float reduceRatio)
{
    auto document = MakeObject<Document>(inputFile);
    auto textAbsorber = MakeObject<TextAbsorber>();
    auto extractionOptions = MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    extractionOptions->set_ScaleFactor(reduceRatio);
    textAbsorber->set_ExtractionOptions(extractionOptions);
    document->get_Pages()->Accept(textAbsorber);
    System::IO::File::WriteAllText(outputFile, textAbsorber->get_Text());
}
```
