---
title: Inspeccionar fuentes en PDF en C++
linktitle: Extraer fuentes de PDF
type: docs
weight: 30
url: /es/cpp/extract-fonts-from-pdf/
description: Enumerar los nombres de las fuentes utilizadas en un documento PDF con Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Enumerar los nombres de fuentes usadas en documentos PDF en C++
Abstract: Aprenda a recuperar la colección de fuentes de un documento PDF con Aspose.PDF for C++. Use GetAllFonts() y FontName para enumerar los nombres de las fuentes sin exportar los archivos de fuentes incrustados.
---

Enumerar los nombres de las fuentes utilizadas en un documento PDF con Aspose.PDF for C++.

## Listar nombres de fuentes del documento

Inspeccionar la colección de fuentes del documento e imprimir cada nombre.

El ejemplo enumera nombres de fuentes; no guarda archivos de fuentes incrustados.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Llame a GetAllFonts() mediante las utilidades de fuentes del documento.
1. Iterar sobre los objetos [Font](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/) y leer la propiedad FontName.
1. Imprima cada nombre de fuente.

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>

using namespace System;
using namespace Aspose::Pdf;
void ExtractFonts(System::String inputFile)
{

    // Open PDF document
    auto document = MakeObject<Document>(inputFile);
    auto fonts = document->get_FontUtilities()->GetAllFonts();
    for (auto& font : fonts)
    {
        Console::WriteLine(System::String(u"Font Name: {0}"), font->get_FontName());
    }
}
```
