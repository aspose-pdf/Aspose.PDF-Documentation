---
title: Obter Privilégios do Documento em C++
linktitle: Obter Privilégios do Documento
type: docs
weight: 10
url: /pt/cpp/get-document-privileges/
description: Obter Privilégios do Documento em C++ com a facade PdfFileInfo em Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Obter Privilégios do Documento com a Facade PdfFileInfo
Abstract: Imprimir os privilégios de impressão, cópia, edição, anotação, formulário, acessibilidade e montagem do documento.
---

Utilizar [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) para esta tarefa. Os exemplos abaixo conservam o código C++ e os passos da Referência da API originais.

## Obter privilégios de documento

Imprimir os privilégios de impressão, cópia, edição, anotação, formulário, acessibilidade e montagem do documento.

1. Crie [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) com o caminho de entrada PDF.
1. Leia permissões do documento com [PdfFileInfo::GetDocumentPrivilege()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getdocumentprivilege/).
1. Feche a fachada com [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`.
1. Imprima os resultados ou mensagens de diagnóstico exibidos no exemplo.

```cpp
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void GetDocumentPrivileges(String inputFile)
	{
		auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
		auto privileges = pdfInfo->GetDocumentPrivilege();

		std::cout << "Document Privileges:" << std::endl;
		std::cout << "  Can Print: " << privileges->get_AllowPrint() << std::endl;
		std::cout << "  Can Degraded Print: " << privileges->get_AllowDegradedPrinting() << std::endl;
		std::cout << "  Can Copy: " << privileges->get_AllowCopy() << std::endl;
		std::cout << "  Can Modify Contents: " << privileges->get_AllowModifyContents() << std::endl;
		std::cout << "  Can Modify Annotations: " << privileges->get_AllowModifyAnnotations() << std::endl;
		std::cout << "  Can Fill In: " << privileges->get_AllowFillIn() << std::endl;
		std::cout << "  Can Screen Readers: " << privileges->get_AllowScreenReaders() << std::endl;
		std::cout << "  Can Assembly: " << privileges->get_AllowAssembly() << std::endl;
		pdfInfo->Close();
	}
} // namespace Facades::Examples::PDF_FileInfo
```
