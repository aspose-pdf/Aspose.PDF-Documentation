---
title: "Получение версии PDF на C++"
linktitle: "Получение версии PDF"
type: docs
weight: 20
url: /ru/cpp/get-pdf-version/
description: "Получить PDF версию на C++ с помощью фасада PdfFileInfo в Aspose.PDF."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Получить PDF версию с помощью фасада PdfFileInfo"
Abstract: "Вывести версию PDF."
---

Для выполнения этой задачи используйте [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Получение версии PDF

Вывести версию PDF.

1. Создайте [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) с путём ввода PDF.
1. Прочитайте версию PDF с помощью [PdfFileInfo::GetPdfVersion()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpdfversion/).
1. Закройте фасад с помощью [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`.
1. Выведите результаты или диагностические сообщения, показанные в примере.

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
