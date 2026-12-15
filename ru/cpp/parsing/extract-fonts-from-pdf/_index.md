---
title: "Получение списка шрифтов PDF на C++"
linktitle: "Список шрифтов PDF"
type: docs
weight: 30
url: /ru/cpp/extract-fonts-from-pdf/
description: "Выведите имена шрифтов, используемых в документе PDF с помощью Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Выведите имена шрифтов, используемых в документах PDF, на C++"
Abstract: "Узнайте, как получить коллекцию шрифтов документа PDF с помощью Aspose.PDF for C++. Используйте GetAllFonts() и FontName для перечисления имён шрифтов без экспорта встроенных файлов шрифтов."
---

Выведите имена шрифтов, используемых в документе PDF с помощью Aspose.PDF for C++.

## Получение списка имён шрифтов документа

Проверьте коллекцию шрифтов документа и выведите каждое имя.

В данном примере перечисляются имена шрифтов; встроенные файлы шрифтов не сохраняются.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите GetAllFonts() через утилиты шрифтов документа.
1. Переберите объекты [Font](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/) и считайте значение FontName.
1. Выведите каждое имя шрифта.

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
