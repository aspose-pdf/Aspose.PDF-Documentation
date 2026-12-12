---
title: Obter Informações da Página em C++
linktitle: Obter Informações da Página
type: docs
weight: 10
url: /pt/cpp/get-page-info/
description: Obter Informações da Página em C++ com a fachada PdfFileInfo no Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Obter Informações da Página com a Fachada PdfFileInfo
Abstract: Imprimir a largura, altura e rotação da página 1.
---

Use [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) para esta tarefa. Os exemplos abaixo mantêm o código C++ original e as etapas da Referência da API.

## Obter informações da página

Imprimir a largura, altura e rotação da página 1.

1. Crie [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) com o caminho de entrada PDF.
1. Leia a largura da página com [PdfFileInfo::GetPageWidth()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpagewidth/).
1. Leia a altura da página com [PdfFileInfo::GetPageHeight()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpageheight/).
1. Leia a rotação da página com [PdfFileInfo::GetPageRotation()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpagerotation/).
1. Feche a fachada com [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`.
1. Imprima os resultados ou mensagens de diagnóstico mostrados no exemplo.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetPageInformation(String inputFile)
{
    auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
    std::cout << "Page Width: " << pdfInfo->GetPageWidth(1) << std::endl;
    std::cout << "Page Height: " << pdfInfo->GetPageHeight(1) << std::endl;
    std::cout << "Page Rotation: " << pdfInfo->GetPageRotation(1) << std::endl;
    pdfInfo->Close();
}
} // namespace  Facades::Examples::PDF_FileInfo
```
