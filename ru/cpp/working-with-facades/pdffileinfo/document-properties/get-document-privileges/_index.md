---
title: "Получение прав доступа к документу на C++"
linktitle: "Получение прав доступа к документу"
type: docs
weight: 10
url: /ru/cpp/get-document-privileges/
description: "Получение привилегий документа на C++ с использованием фасада PdfFileInfo в Aspose.PDF."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Получение привилегий документа с использованием фасада PdfFileInfo"
Abstract: "Вывести на печать документ, его права на печать, копирование, редактирование, аннотирование, заполнение форм, доступность и сборку."
---

Для выполнения этой задачи используйте [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Получение прав документа

Вывести на печать документ, его права на печать, копирование, редактирование, аннотирование, заполнение форм, доступность и сборку.

1. Создайте [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) с путём ввода PDF.
1. Прочитайте разрешения документа с помощью [PdfFileInfo::GetDocumentPrivilege()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getdocumentprivilege/).
1. Закройте фасад с помощью [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`.
1. Выведите результаты или диагностические сообщения, показанные в примере.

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
