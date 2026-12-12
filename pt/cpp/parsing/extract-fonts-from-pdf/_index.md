---
title: Inspecionar fontes em PDF em C++
linktitle: Extrair fontes de PDF
type: docs
weight: 30
url: /pt/cpp/extract-fonts-from-pdf/
description: Listar os nomes das fontes utilizadas em um documento PDF com Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Listar os nomes das fontes utilizadas em documentos PDF em C++
Abstract: Saiba como recuperar a coleção de fontes de um documento PDF com Aspose.PDF for C++. Utilize GetAllFonts() e FontName para listar os nomes das fontes sem exportar os arquivos de fonte embutidos.
---

Listar os nomes das fontes utilizadas em um documento PDF com Aspose.PDF for C++.

## Listar nomes de fontes de documento

Inspecionar a coleção de fontes do documento e imprimir cada nome.

O exemplo lista os nomes das fontes; ele não salva arquivos de fontes embutidos.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Chame GetAllFonts() por meio das utilitárias de fontes do documento.
1. Iterar pelos objetos [Font](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/) e ler FontName.
1. Imprima cada nome de fonte.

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
