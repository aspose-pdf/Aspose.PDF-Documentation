---
title: "Добавление текста в PDF на C++"
linktitle: "Добавление текста"
type: docs
weight: 10
url: /ru/cpp/add-text-to-pdf-file/
description: "Добавьте текст, абзацы, гиперссылки, фрагменты LaTeX в PDF-документы, и загружайте пользовательские шрифты с помощью C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Вставьте и оформите PDF текст с примерами на C++"
Abstract: "Создайте PDF текст с помощью TextFragment, TextParagraph и TextBuilder. Примеры охватывают оформление шрифтов, прозрачность, градиенты, LaTeX-содержимое, гиперссылки и пользовательские шрифты."
---

Используйте Aspose.PDF for C++ для создания фрагментов текста и добавления их в абзацы страниц или размещения с помощью TextBuilder. Примеры на этой странице создают новые документы; они не добавляют текст в входные PDF-файлы.

## Перед началом

Настройте проект C++ с Aspose.PDF for C++ и примените вашу лицензию, если она доступна. Примеры являются независимыми функциями, адаптированными из предоставленных примеров: заголовок пример-проекта и квалификация пространства имен были удалены, в то время как операции PDF сохранены. Включите заголовки, показанные с каждой функцией, и вызывайте ее из вашего приложения. При необходимости включены вспомогательные функции в том же блоке.

Передайте путь назначения PDF как `outputFile`. Большинство функций создают свой собственный текст и не используют `inputFile`; исключения, которые читают текст, изображения или шрифты, описаны ниже. Убедитесь, что шрифты, указанные в каждом примере, доступны.

Здесь используются основные API: [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/), [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/), [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/), [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/), [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/), [TeXFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/), [WebHyperlink](https://reference.aspose.com/pdf/cpp/aspose.pdf/webhyperlink/).

## Вставка базового текста

### Добавление фрагмента текста

Создайте страницу, разместите TextFragment в точке (100, 600), добавьте его в разделы страницы и сохраните PDF.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте страницу.
1. Создайте [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) и установите его позицию в (100, 600).
1. Добавьте фрагмент в параграфы страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextSimpleCase(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"Hello, Aspose!"));
    textFragment->set_Position(MakeObject<Position>(100, 600));

    page->get_Paragraphs()->Add(textFragment);
    document->Save(outputFile);
}
```

### Добавление параграфа

Прочитайте lorem.txt из каталога входных данных, или используйте текст-запасной, если он отсутствует. Установите отступ первой строки в 20 пунктов, прямоугольник параграфа и произвольное обрывание перед добавлением параграфа с помощью TextBuilder.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с одной страницей и прочитайте `lorem.txt` или используйте текст-запасной.
1. Установите прямоугольник параграфа, отступ первой строки в 20 пунктов и произвольное обрывание.
1. Добавьте стилизованый текст в виде строки и добавьте параграф с [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextFormattingOptions.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddParagraph(String inputFile, String outputFile)
{
    auto loremPath = System::IO::Path::Combine(inputFile, u"lorem.txt");

    {
        auto document = MakeObject<Document>();
        auto page = document->get_Pages()->Add();

        String text = System::IO::File::Exists(loremPath) ? System::IO::File::ReadAllText(loremPath)
                                                          : String(u"Lorem ipsum sample text not found.");

        auto builder = MakeObject<TextBuilder>(page);
        auto paragraph = MakeObject<TextParagraph>();
        paragraph->set_FirstLineIndent(20);
        paragraph->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(80, 800, 400, 200, true));
        paragraph->get_FormattingOptions()->set_WrapMode(
            TextFormattingOptions::WordWrapMode::DiscretionaryHyphenation);

        auto fragment = MakeObject<TextFragment>(text);
        fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
        fragment->get_TextState()->set_FontSize(12);

        paragraph->AppendLine(fragment);
        builder->AppendParagraph(paragraph);

        document->Save(outputFile);
    }
}
```

### Установка отступов параграфа

Прочитайте текстовый файл, переданный как inputFile, с альтернативным текстом при его отсутствии. Сравните отступ первой строки на 20 пунктов и отступ последующих строк на 20 пунктов в двух отдельных прямоугольниках параграфов.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с одной страницей и загрузите входной текст или используйте альтернативный текст.
1. Создайте два параграфа в отдельных прямоугольниках и добавьте одинаково стилизованный текст к каждому.
1. Установите отступ первой строки на 20 пунктов для первого параграфа и отступ последующих строк на 20 пунктов для второго перед добавлением их с [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextFormattingOptions.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddParagraphsIndents(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    String text = System::IO::File::Exists(inputFile) ? System::IO::File::ReadAllText(inputFile)
        : String(u"Lorem ipsum sample text not found.");

    auto fragment = MakeObject<TextFragment>(text);
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    fragment->get_TextState()->set_FontSize(12);

    auto builder = MakeObject<TextBuilder>(page);
    auto paragraph1 = MakeObject<TextParagraph>();
    paragraph1->set_FirstLineIndent(20);
    paragraph1->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(80, 800, 300, 50, true));
    paragraph1->get_FormattingOptions()->set_WrapMode(TextFormattingOptions::WordWrapMode::ByWords);
    paragraph1->AppendLine(fragment);
    builder->AppendParagraph(paragraph1);

    auto paragraph2 = MakeObject<TextParagraph>();
    paragraph2->set_SubsequentLinesIndent(20);
    paragraph2->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(320, 800, 500, 50, true));
    paragraph2->get_FormattingOptions()->set_WrapMode(TextFormattingOptions::WordWrapMode::ByWords);
    paragraph2->AppendLine(fragment);
    builder->AppendParagraph(paragraph2);

    document->Save(outputFile);
}
```

### Вставка переноса строки

Добавьте символ новой строки в TextFragment, прикрепите его к TextParagraph в точке (100, 600) и отобразите с помощью TextBuilder.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с одной страницей и добавьте символ новой строки в текст фрагмента.
1. Стилизуйте фрагмент и прикрепите его к [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/), расположенному в точке (100, 600).
1. Добавьте параграф на страницу с помощью [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddNewLine(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment =
        MakeObject<TextFragment>(String(u"Applicant Name: ") + String(u"\n") + String(u" Joe Smoe"));
    textFragment->get_TextState()->set_FontSize(12);
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment->get_TextState()->set_BackgroundColor(Color::get_LightGray());
    textFragment->get_TextState()->set_ForegroundColor(Color::get_Red());

    auto paragraph = MakeObject<TextParagraph>();
    paragraph->AppendLine(textFragment);
    paragraph->set_Position(MakeObject<Position>(100, 600));

    auto textBuilder = MakeObject<TextBuilder>(page);
    textBuilder->AppendParagraph(paragraph);

    document->Save(outputFile);
}
```

### Проверка уведомлений о размещении

Включите логирование уведомлений, добавьте четыре текстовых фрагмента с явными символами переноса строки и выведите уведомления первой страницы перед сохранением PDF.

1. Включите логирование уведомлений для нового документа и добавьте страницу.
1. Добавьте четыре фрагмента, содержащих явные переносы строк, в абзацы страницы.
1. Вызовите [GetNotifications()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/getnotifications/) для страницы 1 и выведите результат.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void DetermineLineBreak(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->set_EnableNotificationLogging(true);

    auto page = document->get_Pages()->Add();
    for (int i = 0; i < 4; i++)
    {
        auto text = MakeObject<TextFragment>(
            String(u"Lorem ipsum \r\ndolor sit amet, consectetur adipiscing elit, ") +
            String(u"sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. ") +
            String(u"Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris ") +
            String(u"nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in ") +
            String(u"reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla ") +
            String(u"pariatur. Excepteur sint occaecat cupidatat non proident, sunt in ") +
            String(u"culpa qui officia deserunt mollit anim id est laborum."));
        text->get_TextState()->set_FontSize(20);
        page->get_Paragraphs()->Add(text);
    }

    std::cout << (document->get_Pages()->idx_get(1)->GetNotifications()) << std::endl;
    document->Save(outputFile);
}
```

### Измерение ширины текста

Сравните Font::MeasureString и TextState::MeasureString для символов от A до z при размере 14 пунктов. Этот диагностический тест записывает сообщения только в случае, если измерения отличаются от проверок; он не создает PDF, и ни один из параметров файла не используется. Ожидаемые фиксированные ширины зависят от шрифта Arial, доступного в системе.

1. Найдите Arial с помощью [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/) и настройте [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) при размере 14 пунктов.
1. Измерьте символы от A до z с помощью [Font::MeasureString()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/measurestring/) и `TextState::MeasureString()`.
1. Сравните измерения с примерами проверок и выведите любые расхождения.

```cpp
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <cmath>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void GetTextWidthDynamically(String inputFile, String outputFile)
{
    auto font = FontRepository::FindFont(String(u"Arial"));
    auto textState = MakeObject<TextState>();
    textState->set_Font(font);
    textState->set_FontSize(14);

    if (std::abs(font->MeasureString(String(u"A"), 14) - 9.337) > 0.001)
    {
        std::cout << (String(u"Unexpected font string measure!")) << std::endl;
    }

    if (std::abs(textState->MeasureString(String(u"z")) - 7.0) > 0.001)
    {
        std::cout << (String(u"Unexpected font string measure!")) << std::endl;
    }

    for (char16_t c = u'A'; c <= u'z'; c++)
    {
        double fontMeasure = font->MeasureString(String(c, 1), 14);
        double textStateMeasure = textState->MeasureString(String(c, 1));
        if (std::abs(fontMeasure - textStateMeasure) > 0.001)
        {
            std::cout << (String(u"Font and state string measuring doesn't match!")) << std::endl;
        }
    }
}
```

### Добавление текстовой гиперссылки

Создать фрагмент из нескольких объектов TextSegment и назначить WebHyperlink только на сегмент, помеченный как Link to Aspose. Стилизовать этот сегмент синим и курсивным текстом.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с одной страницей и создайте [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) из нескольких [TextSegment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsegment/) объектов.
1. Назначьте [WebHyperlink](https://reference.aspose.com/pdf/cpp/aspose.pdf/webhyperlink/) на сегмент Link to Aspose и оформите его синим и курсивным текстом.
1. Добавьте фрагмент в параграфы страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/WebHyperlink.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextWithHyperlink(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto fragment = MakeObject<TextFragment>(String(u"Sample Text Fragment"));
    fragment->get_Segments()->Add(MakeObject<TextSegment>(String(u" ... Text Segment 1...")));

    auto segment = MakeObject<TextSegment>(String(u"Link to Aspose"));
    fragment->get_Segments()->Add(segment);
    segment->set_Hyperlink(MakeObject<WebHyperlink>(String(u"https://products.aspose.com/pdf")));
    segment->get_TextState()->set_ForegroundColor(Color::get_Blue());
    segment->get_TextState()->set_FontStyle(FontStyles::Italic);

    fragment->get_Segments()->Add(MakeObject<TextSegment>(String(u"TextSegment without hyperlink")));

    page->get_Paragraphs()->Add(fragment);
    document->Save(outputFile);
}
```

### Добавление арабского текста, выровненный по правому краю

Добавить предоставленную Unicode-строку на арабском языке шрифтом Tahoma размером 14 пунктов и выровнять фрагмент по правому краю. Использовать шрифт, содержащий необходимые арабские символы.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с одной страницей и фрагмент, содержащий арабский текст.
1. Установите шрифт Tahoma размером 14 пунктов и выровняйте по горизонтали `Right`.
1. Добавьте фрагмент в параграфы страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextWithRtlText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(
        String(u"\u064a\u0639\u062a\u0628\u0631 \u062e\u0648\u062c\u0627 \u0646\u0635\u0631 "
               u"\u0627\u0644\u062f\u064a\u0646 \u0634\u062e\u0635\u064a\u0629 "
               u"\u0641\u0648\u0644\u0643\u0644\u0648\u0631\u064a\u0629 \u0645\u0646 "
               u"\u0627\u0644\u0634\u0631\u0642 \u0627\u0644\u0625\u0633\u0644\u0627\u0645\u064a "
               u"\u0648\u0628\u0639\u0636 \u0634\u0639\u0648\u0628 \u0627\u0644\u0628\u062d\u0631 "
               u"\u0627\u0644\u0623\u0628\u064a\u0636 \u0627\u0644\u0645\u062a\u0648\u0633\u0637 "
               u"\u200b\u200b\u0648\u0627\u0644\u0628\u0644\u0642\u0627\u0646\u060c \u0648\u0647\u0648 "
               u"\u0628\u0637\u0644 \u0627\u0644\u0642\u0635\u0635 "
               u"\u0648\u0627\u0644\u062d\u0643\u0627\u064a\u0627\u062a "
               u"\u0627\u0644\u0642\u0635\u064a\u0631\u0629 \u0627\u0644\u0641\u0643\u0627\u0647\u064a\u0629 "
               u"\u0648\u0627\u0644\u0633\u0627\u062e\u0631\u0629\u060c "
               u"\u0648\u0623\u062d\u064a\u0627\u0646\u064b\u0627 "
               u"\u0627\u0644\u062d\u0643\u0627\u064a\u0627\u062a \u0627\u0644\u064a\u0648\u0645\u064a\u0629."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Tahoma")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
    textFragment->set_HorizontalAlignment(HorizontalAlignment::Right);

    page->get_Paragraphs()->Add(textFragment);
    document->Save(outputFile);
}
```

## Стилизация текста

### Сегменты и фрагменты стиля

Примените на приветствие настройки жирного, курсива, подчеркивания, размера и цвета. Используйте вспомогательную функцию addSegment, включённую в комплект, чтобы создать второй фрагмент с отдельно стилизованными сегментами индекса.

1. Создайте [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) и установите шрифт, размер, цвет и стиль фрагмента приветствия.
1. Используйте `addSegment()` для сборки второго фрагмента с отдельно стилизованными сегментами индекса.
1. Добавьте оба фрагмента в абзацы страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

static void addSegment(SharedPtr<TextFragment> formula, String text, SharedPtr<TextState> state,
                       SharedPtr<Position> position)
{
    auto segment = MakeObject<TextSegment>(text);
    segment->set_TextState(state);
    segment->set_Position(position);
    formula->get_Segments()->Add(segment);
}

void AddTextWithFontStyling(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto formula = MakeObject<TextFragment>();
    auto textFragment = MakeObject<TextFragment>(String(u"Hello, Aspose!"));
    textFragment->set_Position(MakeObject<Position>(100, 600));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
    textFragment->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    textFragment->get_TextState()->set_Underline(true);
    textFragment->set_HorizontalAlignment(HorizontalAlignment::Left);

    auto textStateLetters = MakeObject<TextState>();
    textStateLetters->set_Font(FontRepository::FindFont(String(u"Arial")));
    textStateLetters->set_FontSize(14);
    textStateLetters->set_ForegroundColor(Color::get_Blue());
    textStateLetters->set_FontStyle(FontStyles::Bold);

    auto textStateIndex = MakeObject<TextState>();
    textStateIndex->set_Font(FontRepository::FindFont(String(u"Arial")));
    textStateIndex->set_FontSize(14);
    textStateIndex->set_ForegroundColor(Color::get_DarkRed());
    textStateIndex->set_Subscript(true);

    auto position = MakeObject<Position>(100, 500);
    addSegment(formula, String(u"S = a"), textStateLetters, position);
    addSegment(formula, String(u"2n"), textStateIndex, position);
    addSegment(formula, String(u" + a"), textStateLetters, position);
    addSegment(formula, String(u"2n+1"), textStateIndex, position);
    addSegment(formula, String(u" + a"), textStateLetters, position);
    addSegment(formula, String(u"2n+2"), textStateIndex, position);
    formula->set_HorizontalAlignment(HorizontalAlignment::Left);

    page->get_Paragraphs()->Add(textFragment);
    page->get_Paragraphs()->Add(formula);
    document->Save(outputFile);
}
```

### Подчеркнутый текст

Включите подчеркивание для фрагмента текста Arial, расположите его в позиции (10, 800) и добавьте с помощью TextBuilder.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с одной страницей и фрагментом текста Arial.
1. Включите [Underline](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/set_underline/) для состояния текста фрагмента и расположите фрагмент в позиции (10, 800).
1. Добавьте его с помощью [TextBuilder::AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/).
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddUnderlineText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto textBuilder = MakeObject<TextBuilder>(page);

    auto fragment = MakeObject<TextFragment>(String(u"Hello, ASPOSE.PDF!"));
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment->get_TextState()->set_FontSize(10);
    fragment->get_TextState()->set_Underline(true);
    fragment->set_Position(MakeObject<Position>(10, 800));
    textBuilder->AppendText(fragment);

    document->Save(outputFile);
}
```

### Добавление прозрачного текста

Нарисуйте заливку частично прозрачного прямоугольника и добавьте зеленый текст с значением альфа 30 с помощью Color::FromArgb.

1. Создайте страницу и добавьте график, содержащий частично прозрачный заливной прямоугольник.
1. Создайте фрагмент текста и установите его передний план в зеленый с значением альфа 30 с помощью [Color::FromArgb()](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/fromargb/).
1. Добавьте фрагмент в параграфы страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Rectangle.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextTransparent(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto canvas = MakeObject<Aspose::Pdf::Drawing::Graph>(100.0, 400.0);
    auto rectangle = MakeObject<Aspose::Pdf::Drawing::Rectangle>(100, 100, 400, 400);
    rectangle->get_GraphInfo()->set_FillColor(Color::FromArgb(128, 0xC5, 0xB5, 0xFF));
    canvas->get_Shapes()->Add(rectangle);
    canvas->set_IsChangePosition(false);
    page->get_Paragraphs()->Add(canvas);

    auto text = MakeObject<TextFragment>(String(
        u"This is the transparent text. This is the transparent text. This is the transparent text."));
    text->get_TextState()->set_ForegroundColor(Color::FromArgb(30, 0, 255, 0));
    page->get_Paragraphs()->Add(text);

    document->Save(outputFile);
}
```

### Добавление невидимого текста

Добавьте видимые и невидимые фрагменты на одну и ту же страницу. Второй фрагмент имеет включенный параметр Invisible; его текст остается PDF содержимым и может быть найден при извлечении текста.

1. Создайте страницу и добавьте видимый фрагмент в ее абзацы.
1. Установите [Invisible](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) на текстовом состоянии второго фрагмента и добавьте фрагмент на ту же страницу.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextInvisible(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto text1 = MakeObject<TextFragment>(
        String(u"This is the visible text. This is the visible text. This is the visible text."));
    page->get_Paragraphs()->Add(text1);

    auto text2 = MakeObject<TextFragment>(
        String(u"This is the invisible text. This is the invisible text. This is the invisible text."));
    text2->get_TextState()->set_Invisible(true);
    page->get_Paragraphs()->Add(text2);

    document->Save(outputFile);
}
```

### Рисование текстовой рамки

Установите фон, передний план и цвет обводки фрагмента, затем включите DrawTextRectangleBorder, чтобы обвести его текстовый прямоугольник.

1. Создайте и разместите текстовый фрагмент на новой странице.
1. Установите его фон, передний план и цвет обводки, затем включите [DrawTextRectangleBorder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/).
1. Добавьте фрагмент с помощью [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextBorder(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is sample text with border."));
    textFragment->set_Position(MakeObject<Position>(10, 700));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment->get_TextState()->set_FontSize(12);
    textFragment->get_TextState()->set_BackgroundColor(Color::get_LightGray());
    textFragment->get_TextState()->set_ForegroundColor(Color::get_Red());
    textFragment->get_TextState()->set_StrokingColor(Color::get_DarkRed());
    textFragment->get_TextState()->set_DrawTextRectangleBorder(true);

    auto textBuilder = MakeObject<TextBuilder>(page);
    textBuilder->AppendText(textFragment);

    document->Save(outputFile);
}
```

### Зачёркивание текста

Включите StrikeOut для жирного текстового фрагмента с светло-серым фоном и красным передним планом, затем разместите его с помощью TextBuilder.

1. Создайте жирный текстовый фрагмент с светло-серым фоном и красным передним планом.
1. Включите [StrikeOut](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) и установите позицию фрагмента.
1. Добавьте фрагмент на новую страницу с помощью [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddStrikeoutText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is sample strikeout text."));
    textFragment->get_TextState()->set_FontSize(12);
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment->get_TextState()->set_BackgroundColor(Color::get_LightGray());
    textFragment->get_TextState()->set_ForegroundColor(Color::get_Red());
    textFragment->get_TextState()->set_StrikeOut(true);
    textFragment->get_TextState()->set_FontStyle(FontStyles::Bold);
    textFragment->set_Position(MakeObject<Position>(100, 600));

    auto textBuilder = MakeObject<TextBuilder>(page);
    textBuilder->AppendText(textFragment);

    document->Save(outputFile);
}
```

## Расширенные цветовые эффекты

### Применение аксиального градиента

Назначьте градиентный аксиальный шаблон GradientAxialShading от красного к синему цвету в качестве цвета переднего плана заголовка размером 36 пунктов.

1. Создайте и разместите заголовок размером 36 пунктов на новой странице.
1. Установите цветовое пространство шаблона цвета переднего плана в красный-синий [GradientAxialShading](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/gradientaxialshading/) и включите подчеркивание.
1. Добавьте заголовок в абзацы страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/GradientAxialShading.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Drawing;

void ApplyGradientAxialShadingToText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"PDF TITLE"));
    textFragment->set_Position(MakeObject<Position>(100, 600));
    textFragment->get_TextState()->set_FontSize(36);
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial Bold")));
    textFragment->get_TextState()->set_ForegroundColor(MakeObject<Color>());
    textFragment->get_TextState()->get_ForegroundColor()->set_PatternColorSpace(
        MakeObject<GradientAxialShading>(Color::get_Red(), Color::get_Blue()));
    textFragment->get_TextState()->set_Underline(true);

    page->get_Paragraphs()->Add(textFragment);
    document->Save(outputFile);
}
```

### Применение радиального градиента

Назначьте шаблон GradientRadialShading с градиентом от красного к синему цвету в качестве переднего плана для заголовка размером 36 пунктов.

1. Создайте и разместите заголовок размером 36 пунктов на новой странице.
1. Установите цветовое пространство шаблона цвета переднего плана в красный-синий [GradientRadialShading](https://reference.aspose.com/pdf/cpp/aspose.pdf.drawing/gradientradialshading/) и включите подчеркивание.
1. Добавьте заголовок в абзацы страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/GradientRadialShading.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Drawing;

void ApplyGradientRadialShadingToText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"PDF TITLE"));
    textFragment->set_Position(MakeObject<Position>(100, 600));
    textFragment->get_TextState()->set_FontSize(36);
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial Bold")));
    textFragment->get_TextState()->set_ForegroundColor(MakeObject<Color>());
    textFragment->get_TextState()->get_ForegroundColor()->set_PatternColorSpace(
        MakeObject<GradientRadialShading>(Color::get_Red(), Color::get_Blue()));
    textFragment->get_TextState()->set_Underline(true);

    page->get_Paragraphs()->Add(textFragment);
    document->Save(outputFile);
}
```

## Фрагменты LaTeX

### Добавление формулы LaTeX

Добавьте TeXFragment, содержащий фигурные скобки, аннотации и формулу, в абзацы страницы.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте страницу.
1. Создайте [TeXFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/), содержащий формулу LaTeX, и добавьте его в абзацы страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TeXFragment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextLatexFragment(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TeXFragment>(String(
        u"\\underbrace{\\overbrace{a+b}^6 \\cdot \\overbrace{c+d}^7}_\\text{example of text} = 42"));
    page->get_Paragraphs()->Add(textFragment);
    document->Save(outputFile);
}
```

## Настраиваемые шрифты

### Загрузка шрифта из файла

Передайте путь к файлу шрифта в качестве inputFile. Откройте его с помощью FontRepository::OpenFont и используйте для приветствия синего цвета, размером 24 пункта, курсивом.

1. Откройте входной файл шрифта с помощью [FontRepository::OpenFont()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/openfont/).
1. Создайте страницу и установите загруженный шрифт на фрагмент, расположенный, синего цвета, размером 24 пункта, курсивом.
1. Добавьте фрагмент в параграфы страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void UseCustomFontFromFile(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();

	auto fragment = MakeObject<TextFragment>(String(u"Hello, Aspose!"));
	fragment->set_Position(MakeObject<Position>(100, 600));
	fragment->get_TextState()->set_Font(FontRepository::OpenFont(inputFile));
	fragment->get_TextState()->set_FontSize(24);
	fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
	fragment->get_TextState()->set_FontStyle(FontStyles::Italic);

	page->get_Paragraphs()->Add(fragment);
	document->Save(outputFile);
}
```

### Загрузка шрифта из потока

Передайте путь к шрифту OpenType в качестве inputFile. Откройте его поток с помощью FontRepository::OpenFont с использованием FontTypes::OTF, включите встраивание и используйте шрифт в новом PDF.

1. Откройте входной шрифт как поток и передайте его в [FontRepository::OpenFont()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/openfont/) с [FontTypes::OTF](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fonttypes/).
1. Включите встраивание шрифта и примените шрифт к фрагменту текста с позицией.
1. Добавьте фрагмент на новую страницу.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/FontTypes.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/file_stream.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void UseCustomFontFromStream(String inputFile, String outputFile)
{

	auto fontStream = System::IO::File::OpenRead(inputFile);
	auto font = FontRepository::OpenFont(fontStream, FontTypes::OTF);
	font->set_IsEmbedded(true);

	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();

	auto fragment = MakeObject<TextFragment>(String(u"Hello, Aspose!"));
	fragment->set_Position(MakeObject<Position>(100, 600));
	fragment->get_TextState()->set_Font(font);
	fragment->get_TextState()->set_FontSize(14);
	fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
	fragment->get_TextState()->set_FontStyle(FontStyles::Italic);

	page->get_Paragraphs()->Add(fragment);
	document->Save(outputFile);

}
```

## Связанные темы текста

- [Работа с текстом](/pdf/ru/cpp/working-with-text/)
- [Добавление подсказок к тексту PDF на C++](/pdf/ru/cpp/pdf-tooltip/)
- [Использование FloatingBox для PDF макета на C++](/pdf/ru/cpp/floating-box/)
- [Заменить текст в PDF на C++](/pdf/ru/cpp/replace-text-in-pdf/)
- [Повернуть PDF Текст в C++](/pdf/ru/cpp/rotate-text-inside-pdf/)
- [Поиск и извлечение PDF Текста в C++](/pdf/ru/cpp/search-and-get-text-from-pdf/)
- [Форматирование PDF Текста в C++](/pdf/ru/cpp/text-formatting-inside-pdf/)

Для дополнительных типов и членов см. [Aspose.PDF для справочника API C++](https://reference.aspose.com/pdf/cpp/).
