---
title: "Обработка документов PDF на C++"
linktitle: "Обработка документов PDF"
type: docs
weight: 30
url: /ru/cpp/manipulate-pdf-document/
description: "Проверка документов PDF/A, создание и форматирование оглавления, добавление уведомления об истечении срока действия и упрощение PDF с помощью Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Проверка PDF/A, построение содержания и упрощение PDF-файлов в C++"
Abstract: "Узнайте, как проверять документы PDF/A и создавать или форматировать оглавление с помощью Aspose.PDF for C++. Дополнительные примеры демонстрируют добавление уведомления об истечении срока действия и упрощение содержимого PDF."
---

Проверка документов PDF/A, создание и форматирование оглавления, добавление уведомления об истечении срока действия и упрощение PDF с помощью Aspose.PDF for C++.

## Проверка PDF/A-1a

Путь вывода представляет собой отчёт о проверке, а не преобразованный PDF. Проверка не включает в себя преобразование документа.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите [Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/) с путём вывода отчёта и PdfFormat::PDF_A_1A.
1. Используйте логический результат для вывода статуса проверки.

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>

using namespace System;
using namespace Aspose::Pdf;

void ValidatePdfaStandardA1a(String inputFile, String outputFile) {
    auto document = System::MakeObject<Document>(inputFile);
    if (document->Validate(outputFile, PdfFormat::PDF_A_1A)) {
        Console::WriteLine(u"Document is valid according to PDF/A-1a standard.");
    }
    else {
        Console::WriteLine(u"Document is not valid according to PDF/A-1a standard.");
    }
}
```

## Проверка PDF/A-1b

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите [Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/) с путём вывода отчёта и PdfFormat::PDF_A_1B.
1. Используйте логический результат для вывода статуса проверки.

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>

using namespace System;
using namespace Aspose::Pdf;

void ValidatePdfaStandardA1b(String inputFile, String outputFile) {
    auto document = System::MakeObject<Document>(inputFile);
    if (document->Validate(outputFile, PdfFormat::PDF_A_1B)) {
        Console::WriteLine(u"Document is valid according to PDF/A-1b standard.");
    }
    else {
        Console::WriteLine(u"Document is not valid according to PDF/A-1b standard.");
    }
}
```

## Добавление оглавления

В данном примере используются два заданных заголовка, а не обнаружение заголовков во входных данных PDF.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вставьте новую страницу в позицию 1.
1. Создайте [TocInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/tocinfo/) и установите её заголовок с помощью [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).
1. Создайте [Heading](https://reference.aspose.com/pdf/cpp/aspose.pdf/heading/) записи для максимум двух исходных страниц.
1. Установите каждую целевую страницу и верхнюю координату, а затем добавьте каждую запись на страницу оглавления.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Generator/TocInfo.h>
#include <Aspose.PDF.Cpp/Generator/Heading.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void AddTableOfContents(String inputFile, String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    auto tocPage = document->get_Pages()->Insert(1);
    auto tocInfo = MakeObject<TocInfo>();
    auto title = MakeObject<TextFragment>(u"Table Of Contents");
    title->get_TextState()->set_FontSize(20);
    title->get_TextState()->set_FontStyle(FontStyles::Bold);
    tocInfo->set_Title(title);
    tocPage->set_TocInfo(tocInfo);

    const int length = 2;
    String titles[length] = { u"First page", u"Second page" };
    for (int index = 0; index < length && index + 2 <= document->get_Pages()->get_Count(); index++)
    {
        auto heading = MakeObject<Heading>(1);
        auto segment = MakeObject<TextSegment>(titles[index]);
        heading->set_TocPage(tocPage);
        heading->get_Segments()->Add(segment);
        auto destinationPage = document->get_Pages()->idx_get(index + 2);
        heading->set_DestinationPage(destinationPage);
        heading->set_Top(destinationPage->get_Rect()->get_Height());
        tocPage->get_Paragraphs()->Add(heading);
    }
    document->Save(outputFile);
}
```

## Формат уровней оглавления

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Добавьте страницу оглавления и назначьте [TocInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/tocinfo/).
1. Настройте четыре формата уровней с отступами, заполнителями и стилями текста.
1. Добавьте страницу содержания с объектами [Heading](https://reference.aspose.com/pdf/cpp/aspose.pdf/heading/) для уровней 1–4.
1. Включите автоматическую нумерацию заголовков и добавьте их в оглавление.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>
#include <system/string.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Heading.h>
#include <Aspose.PDF.Cpp/Generator/LevelFormat.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TocInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TabStop.h>
#include <Aspose.PDF.Cpp/Text/TabStops.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SetTocLevels(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto tocPage = document->get_Pages()->Add();
    auto tocInfo = MakeObject<TocInfo>();
    tocInfo->set_LineDash(TabLeaderType::Solid);
    auto title = MakeObject<TextFragment>(u"Table Of Contents");
    title->get_TextState()->set_FontSize(30);
    tocInfo->set_Title(title);
    tocPage->set_TocInfo(tocInfo);

    tocInfo->set_FormatArrayLength(4);
    tocInfo->get_FormatArray()[0]->get_Margin()->set_Left(0);
    tocInfo->get_FormatArray()[0]->get_Margin()->set_Right(30);
    tocInfo->get_FormatArray()[0]->set_LineDash(TabLeaderType::Dot);
    tocInfo->get_FormatArray()[0]->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    tocInfo->get_FormatArray()[1]->get_Margin()->set_Left(10);
    tocInfo->get_FormatArray()[1]->get_Margin()->set_Right(30);
    tocInfo->get_FormatArray()[1]->set_LineDash(TabLeaderType::None);
    tocInfo->get_FormatArray()[1]->get_TextState()->set_FontSize(10);
    tocInfo->get_FormatArray()[2]->get_Margin()->set_Left(20);
    tocInfo->get_FormatArray()[2]->get_Margin()->set_Right(30);
    tocInfo->get_FormatArray()[2]->get_TextState()->set_FontStyle(FontStyles::Bold);
    tocInfo->get_FormatArray()[3]->set_LineDash(TabLeaderType::Solid);
    tocInfo->get_FormatArray()[3]->get_Margin()->set_Left(30);
    tocInfo->get_FormatArray()[3]->get_Margin()->set_Right(30);
    tocInfo->get_FormatArray()[3]->get_TextState()->set_FontStyle(FontStyles::Bold);

    auto page = document->get_Pages()->Add();
    for (int level = 1; level < 5; level++) {
        auto heading = MakeObject<Heading>(level);
        heading->set_IsAutoSequence(true);
        heading->set_TocPage(tocPage);
        heading->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
        heading->get_Segments()->Add(MakeObject<TextSegment>(String::Format(u"Sample Heading {0}", level)));
        heading->set_IsInList(true);
        page->get_Paragraphs()->Add(heading);
    }

    document->Save(outputFile);
}
```

## Скрытие номеров страниц в оглавлении

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Добавьте страницу с оглавлением и настройте [TocInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/tocinfo/).
1. Установите IsShowPageNumbers в значение false.
1. Настройте форматы уровней и добавьте образец [Heading](https://reference.aspose.com/pdf/cpp/aspose.pdf/heading/) на новую страницу содержания.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>
#include <system/string.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Heading.h>
#include <Aspose.PDF.Cpp/Generator/LevelFormat.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TocInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void HidePageNumbersInToc(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto tocPage = document->get_Pages()->Add();
    auto tocInfo = MakeObject<TocInfo>();
    auto title = MakeObject<TextFragment>(u"Table Of Contents");
    title->get_TextState()->set_FontSize(20);
    title->get_TextState()->set_FontStyle(FontStyles::Bold);
    tocInfo->set_Title(title);
    tocInfo->set_IsShowPageNumbers(false);
    tocPage->set_TocInfo(tocInfo);

    tocInfo->set_FormatArrayLength(4);
    tocInfo->get_FormatArray()[0]->get_Margin()->set_Right(0);
    tocInfo->get_FormatArray()[0]->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    tocInfo->get_FormatArray()[1]->get_Margin()->set_Left(30);
    tocInfo->get_FormatArray()[1]->get_TextState()->set_Underline(true);
    tocInfo->get_FormatArray()[1]->get_TextState()->set_FontSize(10);
    tocInfo->get_FormatArray()[2]->get_TextState()->set_FontStyle(FontStyles::Bold);
    tocInfo->get_FormatArray()[3]->get_TextState()->set_FontStyle(FontStyles::Bold);

    auto page = document->get_Pages()->Add();
    auto heading = MakeObject<Heading>(1);
    heading->set_TocPage(tocPage);

    heading->set_IsAutoSequence(true);
    heading->set_IsInList(true);
    heading->get_Segments()->Add(MakeObject<TextSegment>(u"this is heading of level 1"));
    page->get_Paragraphs()->Add(heading);

    document->Save(outputFile);
}
```

## Добавление префикса к номерам страниц в оглавлении

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вставьте страницу оглавления в позицию 1 и назначьте [TocInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/tocinfo/).
1. Установите PageNumbersPrefix равным P.
1. Создайте записи [Heading](https://reference.aspose.com/pdf/cpp/aspose.pdf/heading/) для всех остальных страниц и назначьте их назначения.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>
#include <system/string.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Heading.h>
#include <Aspose.PDF.Cpp/Generator/LevelFormat.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TocInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CustomizePageNumbersInToc(String inputFile, String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    auto tocPage = document->get_Pages()->Insert(1);
    auto tocInfo = MakeObject<TocInfo>();
    auto title = MakeObject<TextFragment>(u"Table Of Contents");
    title->get_TextState()->set_FontSize(20);
    title->get_TextState()->set_FontStyle(FontStyles::Bold);
    tocInfo->set_Title(title);
    tocInfo->set_PageNumbersPrefix(u"P");
    tocPage->set_TocInfo(tocInfo);

    for (int index = 2; index <= document->get_Pages()->get_Count(); index++) {
        auto page = document->get_Pages()->idx_get(index);
        auto heading = MakeObject<Heading>(1);
        heading->set_TocPage(tocPage);
        heading->set_DestinationPage(page);
        heading->set_Top(page->get_Rect()->get_Height());
        heading->get_Segments()->Add(MakeObject<TextSegment>(String::Format(u"Page {0}", index - 1)));
        tocPage->get_Paragraphs()->Add(heading);
    }

    document->Save(outputFile);
}
```

## Добавление оповещения об истечении срока действия

Отображает предупреждение в просмотрах, поддерживающих и включающих PDF JavaScript. Это не препятствует доступу к файлу и заменяет любое существующее действие открытия.

1. Проверьте предоставленную дату календаря.
1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте JavaScript, используя дату окончания с месяцем, нумеруемым с нуля.
1. Назначьте [JavascriptAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/javascriptaction/) действию OpenAction.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/date_time.h>
#include <system/string.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/JavascriptAction.h>

using namespace System;
using namespace Aspose::Pdf;

void SetPdfExpiryDate(String inputFile, String outputFile, int year, int month, int day)
{
    // DateTime validates the calendar date; JavaScript months are zero-based.
    const DateTime expiry(year, month, day);
    auto document = MakeObject<Document>(inputFile);
    auto code = String::Format(
        u"var expiry = new Date({0}, {1}, {2});\n"
        u"if (new Date().getTime() >= expiry.getTime())\n"
        u"    app.alert('The file is expired. You need a new one.');",
        expiry.get_Year(), expiry.get_Month() - 1, expiry.get_Day());
    // This is a viewer alert, not access control or encryption.
    document->set_OpenAction(MakeObject<Annotations::JavascriptAction>(code));
    document->Save(outputFile);
}
```

## Сведение PDF

Сглаживание превращает интерактивное содержимое в содержимое страницы. Сохраните исходный PDF, если необходимо сохранить редактируемые поля или аннотации.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите [Flatten()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/flatten/) для документа.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>
#include <system/string.h>

#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;

void FlattenFillablePdf(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->Flatten();
    document->Save(outputFile);
}
```
