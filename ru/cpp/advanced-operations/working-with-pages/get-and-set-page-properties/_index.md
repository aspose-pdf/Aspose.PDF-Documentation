---
title: "Проверка свойств страницы PDF на C++"
linktitle: "Получение и настройка свойств страниц"
type: docs
weight: 70
url: /ru/cpp/get-and-set-page-properties/
description: "Проверьте свойства страницы: количество страниц, границы страниц, поворот и типы цветов, и рассчитайте количество страниц в генерируемом документе перед сохранением с помощью Aspose.PDF for C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Прочитайте PDF Границы страниц, поворот, количество и цвета на C++"
Abstract: "Изучите, как проверять границы страниц, поворот, количество страниц и типы цветов с помощью Aspose.PDF for C++. Примеры также рассчитывают количество страниц в генерируемом документе перед сохранением."
---

Проверьте свойства страницы: количество страниц, границы страниц, поворот и типы цветов, и рассчитайте количество страниц в генерируемом документе перед сохранением с помощью Aspose.PDF for C++.

## Проверка границ страниц и поворот

Пример использует структурированные привязки C++17. Для изменений свойств страницы см. руководства по размеру страницы, обрезке и повороту в этом разделе.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Выберите первую [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Прочитайте ArtBox, BleedBox, CropBox, MediaBox, TrimBox и Rect.
1. Выведите размер и координаты каждой [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/).
1. Выведите номер страницы и угол поворота.

```cpp
#include <iostream>
#include <utility>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageProperties(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    const std::pair<const char*, SharedPtr<Rectangle>> boxes[] = {
        {"ArtBox", page->get_ArtBox()},
        {"BleedBox", page->get_BleedBox()},
        {"CropBox", page->get_CropBox()},
        {"MediaBox", page->get_MediaBox()},
        {"TrimBox", page->get_TrimBox()},
        {"Rect", page->get_Rect()},
    };
    for (const auto& [name, box] : boxes) {
        std::cout << name << " : Height=" << box->get_Height()
        << ",Width=" << box->get_Width()
        << ",LLX=" << box->get_LLX() << ",LLY=" << box->get_LLY()
        << ",URX=" << box->get_URX() << ",URY=" << box->get_URY() << std::endl;
    }
    std::cout << "Page Number : " << page->get_Number() << std::endl;
    std::cout << "Rotate : " << static_cast<int>(page->get_Rotate()) << std::endl;
}
```

## Чтение количества страниц

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Прочитайте Count из [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Выведите количество страниц.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageCount(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);

    std::cout << "Page Count: " << document->get_Pages()->get_Count() << std::endl;
}
```

## Вычислить количество страниц перед сохранением

Это создает документ в памяти и не требует входного PDF или сохранения выходного файла.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавить страницу.
1. Добавьте 300 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) абзацев.
1. Вызовите [ProcessParagraphs()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/processparagraphs/) для размещения сгенерированного содержимого.
1. Прочитайте и вывести количество [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void GetPageCountWithoutSaving()
{
    auto document = MakeObject<Document>();

    auto page = document->get_Pages()->Add();
    for (int i = 0; i < 300; i++) {
        page->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Pages count test"));
    }
    document->ProcessParagraphs();
    std::cout << "Number of pages in document = " << document->get_Pages()->get_Count() << std::endl;
}
```

## Проверка типов цвета страниц

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Выполните итерацию по каждой [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Прочитайте ColorType и сравните его с перечислением [ColorType](https://reference.aspose.com/pdf/cpp/aspose.pdf/colortype/).
1. Выведите классификацию для каждой страницы.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/ColorType.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageColorType(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int pageNumber = 1; pageNumber <= document->get_Pages()->get_Count(); ++pageNumber) {
        auto colorType = document->get_Pages()->idx_get(pageNumber)->get_ColorType();
        const char* description = "undefined";
        switch (colorType) {
            case ColorType::BlackAndWhite: description = "Black and white"; break;
            case ColorType::Grayscale: description = "Gray Scale"; break;
            case ColorType::Rgb: description = "RGB"; break;
            case ColorType::Undefined: break;
        }
        std::cout << "Page # " << pageNumber << " is " << description << "." << std::endl;
    }
}
```
