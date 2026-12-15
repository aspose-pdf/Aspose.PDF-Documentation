---
title: Obtener privilegios del documento en C++
linktitle: Obtener privilegios del documento
type: docs
weight: 10
url: /es/cpp/get-document-privileges/
description: Obtener privilegios del documento en C++ con la fachada PdfFileInfo en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Obtener privilegios del documento con la PdfFileInfo Fachada
Abstract: Imprima los privilegios de impresión, copia, edición, anotación, formularios, accesibilidad y ensamblado del documento.
---

Utilice [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) para esta tarea. Los ejemplos a continuación conservan el código original en C++ y los pasos de la Referencia de API.

## Obtener privilegios del documento

Imprima los privilegios de impresión, copia, edición, anotación, formularios, accesibilidad y ensamblado del documento.

1. Cree [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) con la ruta de entrada PDF.
1. Lea permisos del documento con [PdfFileInfo::GetDocumentPrivilege()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getdocumentprivilege/).
1. Cierre la fachada con [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`.
1. Imprima los resultados o los mensajes de diagnóstico mostrados en el ejemplo.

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
