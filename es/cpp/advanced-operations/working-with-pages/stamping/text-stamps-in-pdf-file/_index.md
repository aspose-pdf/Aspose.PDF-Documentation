---
title: Agregar sellos de texto a PDF en C++
linktitle: Sellos de texto
type: docs
weight: 110
url: /es/cpp/text-stamps-in-the-pdf-file/
description: Agregar un sello de texto a una página PDF y configurar su fuente, color, posición y rotación usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Posicionar, rotar y dar estilo a los sellos de texto PDF en C++
Abstract: Aprenda a agregar un TextStamp a una página PDF con Aspose.PDF for C++. Configure la fuente, el color, la posición, el modo de fondo y la rotación del sello antes de guardarlo.
---

Agregar un sello de texto a una página PDF y configurar su fuente, color, posición y rotación usando Aspose.PDF for C++.

## Agregar un sello de texto con estilo

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [TextStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/textstamp/) que contenga Sample Stamp.
1. Establezca el modo de fondo, la posición y la rotación de 90 grados.
1. Use [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/) para seleccionar Arial y configurar el estado del texto del sello.
1. Llame a [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) en la página 1.
1. Guarde el resultado con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <Aspose.PDF.Cpp/TextStamp.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextStamp(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto textStamp = MakeObject<TextStamp>(u"Sample Stamp");
    textStamp->set_Background(true);
    textStamp->set_XIndent(100);
    textStamp->set_YIndent(100);
    textStamp->set_Rotate(Rotation::on90);
    textStamp->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    textStamp->get_TextState()->set_FontSize(14.0f);
    textStamp->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    textStamp->get_TextState()->set_ForegroundColor(Color::get_DarkGreen());
    document->get_Pages()->idx_get(1)->AddStamp(textStamp);
    document->Save(outputFile);
}
```
