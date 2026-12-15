---
title: "Форматирование PDF-документов на C++"
linktitle: "Форматирование PDF-документов"
type: docs
weight: 20
url: /ru/cpp/formatting-pdf-document/
description: "Проверка и настройка настроек просмотра PDF, встраивания шрифтов, подмножеств шрифтов и масштаба при открытии с помощью Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Настройка параметров просмотра PDF, шрифтов и масштаба при открытии в C++"
Abstract: "Узнайте, как считывать и настраивать параметры просмотра PDF с помощью Aspose.PDF for C++. Примеры также охватывают встраивание шрифтов, подмножества шрифтов, шрифты по умолчанию и масштаб при открытии документа."
---

Проверка и настройка настроек просмотра PDF, встраивания шрифтов, подмножеств шрифтов и масштаба при открытии с помощью Aspose.PDF for C++.

## Чтение параметров просмотра

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Считайте свойства окна, направление, макет страницы и режим страницы из [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Выведите значения свойств.

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DOM/PageMode.h>
#include <Aspose.PDF.Cpp/PageLayout.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace System::Diagnostics;

void GetDocumentWindow(String inputFile) {
    auto document = MakeObject<Document>(inputFile);
    System::Console::WriteLine(u"CenterWindow: {0}", document->get_CenterWindow());
    System::Console::WriteLine(u"Direction: {0}", document->get_Direction());
    System::Console::WriteLine(u"DisplayDocTitle: {0}", document->get_DisplayDocTitle());
    System::Console::WriteLine(u"FitWindow: {0}", document->get_FitWindow());
    System::Console::WriteLine(u"HideMenuBar: {0}", document->get_HideMenubar());
    System::Console::WriteLine(u"HideToolBar: {0}", document->get_HideToolBar());
    System::Console::WriteLine(u"HideWindowUI: {0}", document->get_HideWindowUI());
    System::Console::WriteLine(u"NonFullScreenPageMode: {0}", document->get_NonFullScreenPageMode());
    System::Console::WriteLine(u"PageLayout: {0}", document->get_PageLayout());
    System::Console::WriteLine(u"PageMode: {0}", document->get_PageMode());
}
```

## Установка параметров просмотра

PDF пользователи решают, как применять эти параметры отображения.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Установите параметры окна и интерфейса в [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Выберите направление справа налево, макет TwoColumnLeft и режим страницы UseThumbs.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DOM/PageMode.h>
#include <Aspose.PDF.Cpp/PageLayout.h>
#include <Aspose.PDF.Cpp/Direction.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace System::Diagnostics;

void SetDocumentWindow(String inputFile, String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    document->set_CenterWindow(true);
    document->set_Direction(Direction::R2L);
    document->set_DisplayDocTitle(true);
    document->set_FitWindow(true);
    document->set_HideMenubar(true);
    document->set_HideToolBar(true);
    document->set_HideWindowUI(true);
    document->set_NonFullScreenPageMode(PageMode::UseOC);
    document->set_PageLayout(PageLayout::TwoColumnLeft);
    document->set_PageMode(PageMode::UseThumbs);
    document->Save(outputFile);
}
```

## Встраивание шрифтов в существующий PDF

Сделать необходимые шрифты доступными в среде выполнения.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Включите EmbedStandardFonts для [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Пройдитесь по ресурсам шрифтов страницы и установите IsEmbedded для каждого не встроенного [Font](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/).
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace System::Diagnostics;

void EmbeddedFonts(String inputFile, String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    document->set_EmbedStandardFonts(true);
    for (auto& page : document->get_Pages()) {
        for (auto& pageFont : page->get_Resources()->get_Fonts()) {
            if (!pageFont->get_IsEmbedded()) {
                pageFont->set_IsEmbedded(true);
            }
        }
    }
    document->Save(outputFile);
}
```

## Встраивание шрифта в новый PDF

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте страницу.
1. Найдите Arial с помощью [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/) и установите IsEmbedded для [Font](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/).
1. Назначьте шрифт состоянию текста и примените его к текстовому сегменту.
1. Добавьте сегмент в [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) и добавьте фрагмент на страницу.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace System::Diagnostics;

void EmbeddedFontsInNewDocument(String outputFile) {
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto fragment = MakeObject<TextFragment>(u"");
    auto segment = MakeObject<TextSegment>(u" This is a sample text using Custom font.");
    auto textState = MakeObject<TextState>();
    auto font = FontRepository::FindFont(u"Arial");
    font->set_IsEmbedded(true);
    textState->set_Font(font);
    segment->set_TextState(textState);
    fragment->get_Segments()->Add(segment);
    page->get_Paragraphs()->Add(fragment);
    document->Save(outputFile);
}
```

## Установка шрифта по умолчанию для сохранения

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [PdfSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfsaveoptions/) и установите DefaultFontName в значение Arial.
1. Вызовите [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передав путь вывода и параметры сохранения.

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PdfSaveOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace System::Diagnostics;

void SetDefaultFont(String inputFile, String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    auto saveOptions = MakeObject<PdfSaveOptions>();
    saveOptions->set_DefaultFontName(u"Arial");
    document->Save(outputFile, saveOptions);
}
```

## Список шрифтов документа

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите все шрифты с помощью утилит шрифтов документа.
1. Прочитайте FontName из каждого [Font](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/) и выведите его.

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace System::Diagnostics;

void GetAllFonts(String inputFile) {
    auto document = MakeObject<Document>(inputFile);
    for (auto& font : document->get_FontUtilities()->GetAllFonts()) {
        System::Console::WriteLine(font->get_FontName());
    }
}
```

## Подмножество встроенных шрифтов

Альтернативный вызов SubsetAllFonts остаётся закомментированным в исходном коде.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите SubsetFonts() через утилиты шрифтов документа с параметром SubsetEmbeddedFontsOnly.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontCollection.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/Utilities/FontSubsetStrategy.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace System::Diagnostics;

void ImproveFontsEmbedding(String inputFile, String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    //document->get_FontUtilities()->SubsetFonts(FontSubsetStrategy::SubsetAllFonts);
    document->get_FontUtilities()->SubsetFonts(FontSubsetStrategy::SubsetEmbeddedFontsOnly);
    document->Save(outputFile);

}
```

## Задание масштаба при открытии

В примере устанавливается масштаб при открытии 50% и заменяется существующее действие при открытии.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Убедитесь, что документ содержит хотя бы одну страницу.
1. Создайте [XYZExplicitDestination](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/xyzexplicitdestination/) для страницы 1 с масштабом 0,5.
1. Оберните назначение в [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/) и присвойте его как OpenAction документа.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/string.h>
#include <system/exceptions.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontCollection.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/Utilities/FontSubsetStrategy.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/XYZExplicitDestination.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Annotations;

void SetZoomFactor(String inputFile, String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    if (document->get_Pages()->get_Count() == 0) {
        throw System::InvalidOperationException(u"Cannot set an opening page on an empty document.");
    }
    auto action = MakeObject<GoToAction>(MakeObject<XYZExplicitDestination>(1, 0.0, 0.0, 0.5));
    document->set_OpenAction(action);
    document->Save(outputFile);
}
```

## Открытие масштабирования при запуске

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Приведите OpenAction к [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/).
1. Приведите его назначение к [XYZExplicitDestination](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/xyzexplicitdestination/).
1. Выведите значение масштабирования, если оно задано, либо вывести сообщение о том, что масштабирование не установлено.

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontCollection.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/Utilities/FontSubsetStrategy.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/XYZExplicitDestination.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Annotations;

void GetZoomFactor(String inputFile) {
    auto document = MakeObject<Document>(inputFile);
    auto action = System::ExplicitCast<GoToAction>(document->get_OpenAction());
    if (action == nullptr) {
        System::Console::WriteLine(u"Zoom: not set");
        return;
    }
    if (action != nullptr) {
        auto destination = System::ExplicitCast<XYZExplicitDestination>(action->get_Destination());
        if (destination != nullptr) {
            System::Console::WriteLine(u"Zoom: {0}", destination->get_Zoom());
        }
        else {
            System::Console::WriteLine(u"Zoom: not set");
        }
    }
}
```
