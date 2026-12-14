---
title: Extracción básica de texto en C++
linktitle: Extracción básica de texto
type: docs
weight: 10
url: /es/cpp/basic-text-extraction/
description: Extraiga texto de todas las páginas, la primera página o los párrafos detectados usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Extraiga texto del Documento, Página y Párrafo de PDF en C++
Abstract: Aprenda cómo extraer texto de todas las páginas de PDF o de una página seleccionada usando TextAbsorber en Aspose.PDF for C++. Use ParagraphAbsorber para inspeccionar los párrafos detectados y recopilar su texto.
---

Extraiga texto de todas las páginas, la primera página o los párrafos detectados usando Aspose.PDF for C++.

## Extraer texto de todas las páginas

Recopilar el texto del documento en un archivo de salida.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/).
1. Pase el absorbente al método Accept() de la colección de páginas.
1. Lea la propiedad Text del absorbente.
1. Escriba el texto extraído en el archivo de salida.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ExtractTextFromAllThePages(System::String path_infile, System::String path_outfile) {


    // Open document
    auto document = MakeObject<Document>(path_infile);

    // Create TextAbsorber object to extract text
    auto textAbsorber = MakeObject<TextAbsorber>();
    // Accept the absorber for all the pages
    document->get_Pages()->Accept(textAbsorber);
    // Get the extracted text
    auto extractedText = textAbsorber->get_Text();

    System::IO::File::WriteAllText(path_outfile, extractedText);
}
```

