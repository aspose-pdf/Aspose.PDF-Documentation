---
title: "Просмотрите шрифты в PDF на C++"
linktitle: "Извлечение шрифтов из PDF"
type: docs
weight: 30
url: /ru/cpp/extract-fonts-from-pdf/
description: "Перечислите имена шрифтов, используемых в документе PDF с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Перечислите имена шрифтов, используемых в документах PDF на C++"
Abstract: "Узнайте, как извлечь коллекцию шрифтов документа PDF с помощью Aspose.PDF for C++. Используйте GetAllFonts() и FontName для перечисления названий шрифтов без экспорта встроенных файлов шрифтов."
---

Перечислите имена шрифтов, используемых в документе PDF с помощью Aspose.PDF for C++.

## Перечислите названия шрифтов документа

Проанализируйте коллекцию шрифтов документа и выведите каждое название.

Пример перечисляет названия шрифтов; он не сохраняет встроенные файлы шрифтов.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите GetAllFonts() через средства шрифтов документа.
1. Пройдитесь по объектам [Font](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/) и прочитайте FontName.
1. Выведите каждое название шрифта.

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
