---
title: Obter Deslocamento da Página em C++
linktitle: Obter Deslocamento da Página
type: docs
weight: 20
url: /pt/cpp/get-page-offset/
description: Obter Deslocamento da Página em C++ com a fachada PdfFileInfo no Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Obter Deslocamento da Página com a Fachada PdfFileInfo
Abstract: Imprimir deslocamentos X e Y da página 1 em polegadas.
---

Use [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) para esta tarefa. Os exemplos abaixo mantêm o código C++ original e as etapas da Referência da API.

## Obter deslocamentos de página

Imprimir deslocamentos X e Y da página 1 em polegadas.

1. Crie [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) com o caminho de entrada PDF.
1. Leia o deslocamento X com [PdfFileInfo::GetPageXOffset()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpagexoffset/).
1. Leia o deslocamento Y com [PdfFileInfo::GetPageYOffset()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpageyoffset/).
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

	void GetPageOffsets(String inputFile)
	{
		auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
		std::cout << "Page X Offset: " << (pdfInfo->GetPageXOffset(1) / 72.0) << " inches" << std::endl;
		std::cout << "Page Y Offset: " << (pdfInfo->GetPageYOffset(1) / 72.0) << " inches" << std::endl;
		pdfInfo->Close();
	}
} // namespace Facades::Examples::PDF_FileInfo
```
