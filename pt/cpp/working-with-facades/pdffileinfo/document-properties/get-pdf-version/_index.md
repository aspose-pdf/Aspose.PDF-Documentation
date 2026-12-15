---
title: Obter a Versão do PDF no C++
linktitle: Obter a Versão do PDF
type: docs
weight: 20
url: /pt/cpp/get-pdf-version/
description: Obter a Versão do PDF no C++ com a facada PdfFileInfo no Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Obter a Versão do PDF com a Facada PdfFileInfo
Abstract: Imprimir a versão do PDF.
---

Utilize [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) para esta tarefa. Os exemplos a seguir mantêm o código C++ original e as etapas da Referência da API.

## Obter a versão do PDF

Imprimir a versão do PDF.

1. Crie o [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) com o caminho do PDF.
1. Leia a versão do PDF com o [PdfFileInfo::GetPdfVersion()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpdfversion/).
1. Feche a fachada com o [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`.
1. Imprima os resultados ou as mensagens de diagnóstico exibidos no exemplo.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetPdfVersion(String inputFile)
{
    auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
    std::cout << std::endl;
    std::cout << String(u"PDF Version: ") << pdfInfo->GetPdfVersion() << std::endl;
    pdfInfo->Close();
}
} // namespace Facades::Examples::PDF_FileInfo
```
