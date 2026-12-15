---
title: "Форматирование текста в PDF на C++"
linktitle: "Форматирование текста"
type: docs
weight: 70
url: /ru/cpp/text-formatting-inside-pdf/
description: "Управление пробелами в PDF-тексте, создание списков, добавление сносок и примечаний в конец документа, а также настройка макета страницы и табуляции с помощью C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Форматирование пробелов, списков, сносок и макетов страницы в PDF на C++"
Abstract: "Форматирование текста с использованием TextState, TextParagraph и связанных API макетирования. Примеры демонстрируют межстрочный и межсимвольный интервалы, текстовые и разметочные списки, сноски и примечания в конец документа, встроенное содержимое, столбцы и настраиваемые табуляции."
---

Использование Aspose.PDF for C++ для управления интервалами текста и создания структурированного содержимого на страницах. В этих примерах создаются новые документы со списками, примечаниями и параметрами макета. Для настройки стилей шрифтов, цветов и рамок см. руководство по вставке текста.

## Перед началом

Настройте проект C++ с Aspose.PDF for C++ и примените вашу лицензию, если она доступна. Примеры являются независимыми функциями, адаптированными из предоставленных примеров: заголовок пример-проекта и квалификация пространства имен были удалены, в то время как операции PDF сохранены. Включите заголовки, показанные с каждой функцией, и вызывайте ее из вашего приложения. При необходимости включены вспомогательные функции в том же блоке.

Передайте путь назначения PDF как `outputFile`. Большинство функций создают свой собственный текст и не используют `inputFile`; исключения, которые читают текст, изображения или шрифты, описаны ниже. Убедитесь, что шрифты, указанные в каждом примере, доступны.

Основные API, используемые здесь: [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/), [TextFormattingOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textformattingoptions/), [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/), [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/), [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/), [TabStops](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tabstops/).

## Межстрочный и межсимвольный интервалы

### Установка межстрочного интервала

Считайте lorem.txt из каталога входных данных, используя текст-запасной вариант, если он отсутствует. Установите размер шрифта 12 пунктов и значение межстрочного интервала 16 для фрагмента.

1. Создайте страницу и загрузите `lorem.txt` или используйте текст-запасной вариант.
1. Установите размер шрифта фрагмента в 12 пунктов и его [LineSpacing](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) в 16.
1. Добавьте фрагмент в параграфы страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SpecifyLineSpacingSimpleCase(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto loremPath = System::IO::Path::Combine(inputFile, String(u"lorem.txt"));
    String text = System::IO::File::Exists(loremPath) ? System::IO::File::ReadAllText(loremPath)
                                                      : String(u"Lorem ipsum text not found.");

    auto textFragment = MakeObject<TextFragment>(text);
    textFragment->get_TextState()->set_FontSize(12);
    textFragment->get_TextState()->set_LineSpacing(16);
    page->get_Paragraphs()->Add(textFragment);

    document->Save(outputFile);
}
```

### Сравнение режимов межстрочного интервала, основанные на шрифте

Считайте HPSimplified.ttf и lorem.txt из каталога входных данных. Используйте режимы межстрочного интервала FontSize и FullSize для двух фрагментов; lorem.txt имеет текст-запасной вариант, но файл шрифта обязателен.

1. Создайте страницу, откройте `HPSimplified.ttf` и считайте `lorem.txt` или используйте текст-запасной вариант.
1. Создайте два фрагмента с загруженным шрифтом и настройте один из них в режиме `FontSize`, а другой — в режиме [FullSize](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textformattingoptions/).
1. Добавьте оба фрагмента в абзацы страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontTypes.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextFormattingOptions.h>
#include <system/io/file_stream.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SpecifyLineSpacingSpecificCase(String inputDir, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto fontFile = System::IO::Path::Combine(inputDir, String(u"HPSimplified.ttf"));
    auto loremPath = System::IO::Path::Combine(inputDir, String(u"lorem.txt"));
    String text = System::IO::File::Exists(loremPath) ? System::IO::File::ReadAllText(loremPath)
                                                      : String(u"Lorem ipsum text not found.");

    {
        auto fontStream = System::IO::File::OpenRead(fontFile);
        auto font = FontRepository::OpenFont(fontStream, FontTypes::TTF);

        auto fragment1 = MakeObject<TextFragment>(text);
        fragment1->get_TextState()->set_Font(font);
        fragment1->get_TextState()->set_FormattingOptions(MakeObject<TextFormattingOptions>());
        fragment1->get_TextState()->get_FormattingOptions()->set_LineSpacing(
            TextFormattingOptions::LineSpacingMode::FontSize);
        page->get_Paragraphs()->Add(fragment1);

        auto fragment2 = MakeObject<TextFragment>(text);
        fragment2->get_TextState()->set_Font(font);
        fragment2->get_TextState()->set_FormattingOptions(MakeObject<TextFormattingOptions>());
        fragment2->get_TextState()->get_FormattingOptions()->set_LineSpacing(
            TextFormattingOptions::LineSpacingMode::FullSize);
        page->get_Paragraphs()->Add(fragment2);
    }

    document->Save(outputFile);
}
```

### Установка интервала между символами для фрагментов

Используйте вспомогательную функцию makeCharacterSpacingFragment, включённую в комплект, чтобы добавить три фрагмента с значениями интервала между символами 2,0, 1,0 и 0,75 пункта.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с одной страницей.
1. Используйте `makeCharacterSpacingFragment()` для создания трёх фрагментов с значениями интервала между символами 2,0, 1,0 и 0,75 пункта.
1. Добавьте все три фрагмента в абзацы страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

static SharedPtr<TextFragment> makeCharacterSpacingFragment(float spacing)
{
    auto fragment = MakeObject<TextFragment>(String(u"Sample Text with character spacing"));
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment->get_TextState()->set_FontSize(14);
    fragment->get_TextState()->set_CharacterSpacing(spacing);
    return fragment;
}

void CharacterSpacingUsingTextFragment(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    page->get_Paragraphs()->Add(makeCharacterSpacingFragment(2.0f));
    page->get_Paragraphs()->Add(makeCharacterSpacingFragment(1.0f));
    page->get_Paragraphs()->Add(makeCharacterSpacingFragment(0.75f));

    document->Save(outputFile);
}
```

### Установка интервала между символами внутри абзаца

Примените значение интервала между символами 2 пункта к фрагменту, добавьте его к прямоугольнику абзаца с переносом слов и отобразите с помощью TextBuilder.

1. Создайте страницу и настройте прямоугольник с обтекаемым абзацем с [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/).
1. Установите [CharacterSpacing](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/set_characterspacing/) в 2 пункта для фрагмента текста и добавьте его в абзац как строку.
1. Добавьте абзац с [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).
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

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CharacterSpacingUsingTextParagraph(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto builder = MakeObject<TextBuilder>(page);
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(100, 700, 500, 750, true));
    paragraph->get_FormattingOptions()->set_WrapMode(TextFormattingOptions::WordWrapMode::ByWords);

    auto fragment = MakeObject<TextFragment>(String(u"Sample Text with character spacing"));
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment->get_TextState()->set_FontSize(14);
    fragment->get_TextState()->set_CharacterSpacing(2.0f);

    paragraph->AppendLine(fragment);
    builder->AppendParagraph(paragraph);
    document->Save(outputFile);
}
```

## Создание списков

### Создание нумерованного текстового списка

Предварите четыре текстовых элемента их однозначными номерами и добавьте их как строки в обтекаемый TextParagraph. Значки списка — текст, а не семантические элементы списка.

1. Создайте страницу и настройте обтекаемый [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/).
1. К каждому из четырех пунктов добавьте его порядковый номер (начиная с 1) и прикрепите его как отдельную строку.
1. Добавьте абзац с [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).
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
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateNumberedList(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto items =
        MakeArray<String>({String(u"First item in the list"),
                           String(u"Second item with more text to demonstrate wrapping behavior."),
                           String(u"Third item"), String(u"Fourth item")});

    auto builder = MakeObject<TextBuilder>(page);
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(80, 200, 400, 800, true));
    paragraph->get_FormattingOptions()->set_WrapMode(TextFormattingOptions::WordWrapMode::ByWords);

    for (int i = 0; i < items->get_Length(); i++)
    {
        auto fragment =
            MakeObject<TextFragment>(String::Format(u"{0}", i + 1) + String(u". ") + items[i]);
        fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
        fragment->get_TextState()->set_FontSize(12);
        paragraph->AppendLine(fragment);
    }

    builder->AppendParagraph(paragraph);
    document->Save(outputFile);
}
```

### Создание списка в виде маркированного текста

К четырем пунктам добавьте тире и прикрепите их к текстовому абзацу с переносом строк. Маркеры — это буквальные тексты.

1. Создайте страницу и настройте обтекаемый [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/).
1. К каждому из четырех пунктов добавьте тире и прикрепите их как отдельную строку.
1. Добавьте абзац с [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/).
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
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateBulletList(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto items =
        MakeArray<String>({String(u"First item in the list"),
                           String(u"Second item with more text to demonstrate wrapping behavior."),
                           String(u"Third item"), String(u"Fourth item")});

    auto builder = MakeObject<TextBuilder>(page);
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(80, 200, 400, 800, true));
    paragraph->get_FormattingOptions()->set_WrapMode(TextFormattingOptions::WordWrapMode::ByWords);

    for (auto item : items)
    {
        auto fragment = MakeObject<TextFragment>(String(u"- ") + item);
        fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
        fragment->get_TextState()->set_FontSize(12);
        paragraph->AppendLine(fragment);
    }

    builder->AppendParagraph(paragraph);
    document->Save(outputFile);
}
```

### Создание нумерованного HTML-списка

Создайте упорядоченный список, содержащий четыре пункта, используя HtmlFragment.

1. Создайте страницу и постройте [HtmlFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlfragment/), содержащий упорядоченный список с четырьмя пунктами.
1. Добавьте фрагмент в параграфы страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/string.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/HtmlFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
void CreateNumberedListHtmlVersion(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    String htmlList = String(u"<ol><li>First item in the list</li>") +
                      String(u"<li>Second item with more text to demonstrate wrapping behavior.</li>") +
                      String(u"<li>Third item</li><li>Fourth item</li></ol>");
    page->get_Paragraphs()->Add(MakeObject<HtmlFragment>(htmlList));
    document->Save(outputFile);
}
```

### Создание маркированного списка LaTeX

Отобразить четыре элемента в LaTeX окружении itemize с помощью TeXFragment.

1. Создайте страницу и создайте [TeXFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/) с четырьмя элементами в окружении `itemize`.
1. Добавьте фрагмент в параграфы страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TeXFragment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateBulletListLatexVersion(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    String texList =
        String(u"Lists are easy to create: \\begin{itemize}") + String(u"\\item First item") +
        String(u"\\item Second item with more text to demonstrate wrapping behavior.") +
        String(u"\\item Third item") + String(u"\\item Fourth item") + String(u"\\end{itemize}");
    page->get_Paragraphs()->Add(MakeObject<TeXFragment>(texList));
    document->Save(outputFile);
}
```

### Создание нумерованного списка LaTeX

Отобразить четыре элемента в LaTeX окружении enumerate с помощью TeXFragment.

1. Создайте страницу и создайте [TeXFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/) с четырьмя элементами в окружении `enumerate`.
1. Добавьте фрагмент в параграфы страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TeXFragment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateNumberedListLatexVersion(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    String texList =
        String(u"Lists are easy to create: \\begin{enumerate}") + String(u"\\item First item") +
        String(u"\\item Second item with more text to demonstrate wrapping behavior.") +
        String(u"\\item Third item") + String(u"\\item Fourth item") + String(u"\\end{enumerate}");
    page->get_Paragraphs()->Add(MakeObject<TeXFragment>(texList));
    document->Save(outputFile);
}
```

## Примечания внизу страницы и примечания в конце

### Добавление примечания внизу страницы

Привяжите примечание к TextFragment через FootNote, затем добавьте еще один фрагмент с включенным IsInLineParagraph.

1. Создайте страницу и привяжите к фрагменту текста [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/) через [FootNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).
1. Добавьте фрагмент на страницу, затем добавьте продолжение фрагмента с включенным [IsInLineParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/).
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddFootnote(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->set_FootNote(MakeObject<Note>(String(u"This is the footnote content.")));
    page->get_Paragraphs()->Add(textFragment);

    auto inlineText =
        MakeObject<TextFragment>(String(u" This is another text after footnote in the same paragraph."));
    inlineText->set_IsInLineParagraph(true);
    inlineText->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    inlineText->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(inlineText);

    document->Save(outputFile);
}
```

### Стилизация примечания

Назначьте примечанию свой собственный TextState с шрифтом Times New Roman, размером 10 пунктов, красным передним планом и курсивом перед его привязкой к основному фрагменту.

1. Создайте страницу и фрагмент текста для основного текста.
1. Установите [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) примечания на Times New Roman 10 пунктов с красным курсивом.
1. Присвойте примечание [FootNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) и добавьте фрагмент на страницу.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddFootnoteCustomTextStyle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);

    auto note = MakeObject<Note>(String(u"This is the footnote content with custom text style."));
    auto noteTextState = MakeObject<TextState>();
    noteTextState->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    noteTextState->set_FontSize(10);
    noteTextState->set_ForegroundColor(Color::get_Red());
    noteTextState->set_FontStyle(FontStyles::Italic);
    note->set_TextState(noteTextState);
    textFragment->set_FootNote(note);

    page->get_Paragraphs()->Add(textFragment);
    document->Save(outputFile);
}
```

### Настройка пользовательского маркера сноски

Создайте примечание и установите его маркер текста на три звездочки.

1. Создайте страницу и прикрепите [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/) к основному фрагменту через [FootNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).
1. Установите маркер примечания `Text` на три звездочки и добавьте фрагменты текста на страницу.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddFootnoteCustomText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->set_FootNote(MakeObject<Note>(String(u"This is the footnote content.")));
    textFragment->get_FootNote()->set_Text(String(u"***"));
    page->get_Paragraphs()->Add(textFragment);

    auto anotherText = MakeObject<TextFragment>(String(u" This is another text without footnote."));
    anotherText->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    anotherText->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(anotherText);

    document->Save(outputFile);
}
```

### Оформление разделителя примечания

Установите стиль страницы NoteLineStyle с красной пунктирной линией толщиной 2 пункта GraphInfo, затем добавьте два фрагмента с примечаниями.

1. Создайте страницу и настройте красную пунктирную линию толщиной 2 пункта [GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/).
1. Присвойте настройки линии к [NoteLineStyle](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) страницы.
1. Добавьте два текстовых фрагмента с примечаниями к странице.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddFootnoteWithCustomLineStyle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto graphInfo = MakeObject<GraphInfo>();
    graphInfo->set_LineWidth(2);
    graphInfo->set_Color(Color::get_Red());
    graphInfo->set_DashArray(MakeArray<int>({3}));
    graphInfo->set_DashPhase(1);
    page->set_NoteLineStyle(graphInfo);

    auto text1 = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    text1->set_FootNote(MakeObject<Note>(String(u"foot note for text 1")));
    page->get_Paragraphs()->Add(text1);

    auto text2 = MakeObject<TextFragment>(String(u"This is yet another sample text with a footnote."));
    text2->set_FootNote(MakeObject<Note>(String(u"foot note for text 2")));
    page->get_Paragraphs()->Add(text2);

    document->Save(outputFile);
}
```

### Добавление изображения и таблицу к примечанию

Прочитайте logo.jpg из папки входных данных. Создайте коллекцию заметок Paragraphs с изображением размером 20x20 пунктов, встроенным текстом и двухстрочной таблицей, а затем прикрепите заметку к фрагменту.

1. Создайте страницу с текстовым фрагментом в теле и подготовьте [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/).
1. Добавьте изображение размером 20x20 пунктов из `logo.jpg`, встроенный текст и двухстрочную таблицу к абзацам заметки.
1. Привяжите примечание к фрагменту тела через [FootNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddFootnoteWithImageAndTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto text = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    page->get_Paragraphs()->Add(text);

    auto note = MakeObject<Note>();

    auto imageNote = MakeObject<Image>();
    imageNote->set_File(System::IO::Path::Combine(inputFile, String(u"logo.jpg")));
    imageNote->set_FixHeight(20);
    imageNote->set_FixWidth(20);
    note->get_Paragraphs()->Add(imageNote);

    auto textNote = MakeObject<TextFragment>(String(u"This is the footnote content."));
    textNote->get_TextState()->set_FontSize(20);
    textNote->set_IsInLineParagraph(true);
    note->get_Paragraphs()->Add(textNote);

    auto table = MakeObject<Table>();
    table->get_Rows()->Add()->get_Cells()->Add(String(u"Cell 1,1"));
    table->get_Rows()->Add()->get_Cells()->Add(String(u"Cell 1,2"));
    note->get_Paragraphs()->Add(table);

    text->set_FootNote(note);
    document->Save(outputFile);
}
```

### Добавление концевого примечания

Привяжите примечание через EndNote и добавьте пять копий lorem.txt из каталога входных данных в качестве содержимого тела. Этот пример требует lorem.txt.

1. Создайте страницу и прикрепите [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/) к основному фрагменту через [EndNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).
1. Прочитайте `lorem.txt` из каталога входных данных и добавьте пять его копий в качестве текста тела.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddEndnote(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with an endnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->set_EndNote(MakeObject<Note>(String(u"This is the EndNote content.")));
    page->get_Paragraphs()->Add(textFragment);

    String textContent =
        System::IO::File::ReadAllText(System::IO::Path::Combine(inputFile, u"lorem.txt"));
    for (int i = 0; i < 5; i++)
    {
        auto text = MakeObject<TextFragment>(textContent);
        text->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
        text->get_TextState()->set_FontSize(14);
        page->get_Paragraphs()->Add(text);
    }

    document->Save(outputFile);
}
```

### Настройка пользовательского маркера концевой сноски

Привяжите концевое примечание, установите его маркер текста в три звездочки, и добавьте пять копий lorem.txt из каталога входных данных.

1. Создайте страницу и прикрепите [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/) к основному фрагменту через [EndNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).
1. Установите маркер `Text` примечания в три звездочки.
1. Прочитайте `lorem.txt` и добавьте пять копий его в текстовое поле.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddEndnoteCustomText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with an endnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->set_EndNote(MakeObject<Note>(String(u"This is the EndNote content.")));
    textFragment->get_EndNote()->set_Text(String(u"***"));
    page->get_Paragraphs()->Add(textFragment);

    String textContent =
        System::IO::File::ReadAllText(System::IO::Path::Combine(inputFile, u"lorem.txt"));
    for (int i = 0; i < 5; i++)
    {
        auto text = MakeObject<TextFragment>(textContent);
        text->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
        text->get_TextState()->set_FontSize(14);
        page->get_Paragraphs()->Add(text);
    }

    document->Save(outputFile);
}
```

## Управление макетом и страницами

### Начало таблицы на новой странице

Создать таблицу с пятью строками и тремя столбцами и установить IsInNewPage перед добавлением ее в абзацы страницы.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) со страницей и настройте таблицу с тремя столбцами и границами ячеек.
1. Заполните пять строк и включите [IsInNewPage](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/) для таблицы.
1. Добавьте таблицу в абзацы страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ForceNewPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto table = MakeObject<Table>();
    table->set_ColumnWidths(String(u"150 150 150"));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All));

    for (int i = 0; i < 5; i++)
    {
        auto row = table->get_Rows()->Add();
        row->get_Cells()->Add(String(u"Row ") + String::Format(u"{0}", i + 1) + String(u" - Col 1"));
        row->get_Cells()->Add(String(u"Row ") + String::Format(u"{0}", i + 1) + String(u" - Col 2"));
        row->get_Cells()->Add(String(u"Row ") + String::Format(u"{0}", i + 1) + String(u" - Col 3"));
    }

    table->set_IsInNewPage(true);
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

### Объединение встроенного текста и изображения

Прочитайте logo.jpg из каталога входных данных. Добавьте начальный фрагмент текста, встроенный изображение размером 30 на 30 пунктов, встроенный фрагмент продолжения и финальный фрагмент, который начинает новый абзац.

1. Создайте страницу и добавьте начальный фрагмент текста.
1. Загрузите `logo.jpg` как изображение размером 30 на 30 пунктов и включите [IsInLineParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/) на изображении и фрагменте продолжения.
1. Добавьте изображение и фрагмент продолжения, затем добавьте финальный фрагмент как новый абзац.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void UsingInlineParagraphProperty(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto fragment1 = MakeObject<TextFragment>(String(u"This is the first part of the paragraph. "));
    fragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment1->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(fragment1);

    auto image = MakeObject<Image>();
    image->set_IsInLineParagraph(true);
    image->set_File(System::IO::Path::Combine(inputFile, String(u"logo.jpg")));
    image->set_FixHeight(30);
    image->set_FixWidth(30);
    page->get_Paragraphs()->Add(image);

    auto fragment2 = MakeObject<TextFragment>(String(u"This is the second part of the same paragraph."));
    fragment2->set_IsInLineParagraph(true);
    fragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment2->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(fragment2);

    auto fragment3 = MakeObject<TextFragment>(String(u"This is a new paragraph."));
    fragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment3->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(fragment3);

    document->Save(outputFile);
}
```

### Создание PDF с двумя колонками

Добавьте горизонтальную линию и заголовок, затем разместите подписи и пять копий lorem.txt внутри двухколоночного FloatingBox. Используйте ширину колонок 230 пунктов и промежуток 5 пунктов.

1. Установите поля страницы, добавьте страницу и вставьте горизонтальную линию и заголовок.
1. Настройте [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) с двумя колонками по 230 пунктов и промежутком в 5 пунктов.
1. Добавьте заголовок и пять копий `lorem.txt` в ящик, затем добавьте ящик на страницу.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Line.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/array.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateMultiColumnPdf(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_PageInfo()->get_Margin()->set_Left(40);
    document->get_PageInfo()->get_Margin()->set_Right(40);
    auto page = document->get_Pages()->Add();
    auto rule = MakeObject<Aspose::Pdf::Drawing::Graph>(500.0, 2.0);
    rule->get_Shapes()->Add(MakeObject<Aspose::Pdf::Drawing::Line>(MakeArray<float>({1, 2, 500, 2})));
    page->get_Paragraphs()->Add(rule);
    auto heading = MakeObject<TextFragment>(u"How to Steer Clear of Money Scams");
    heading->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    heading->get_TextState()->set_FontSize(18);
    page->get_Paragraphs()->Add(heading);
    auto box = MakeObject<FloatingBox>();
    box->get_ColumnInfo()->set_ColumnCount(2);
    box->get_ColumnInfo()->set_ColumnSpacing(u"5");
    box->get_ColumnInfo()->set_ColumnWidths(u"230 230");
    auto caption = MakeObject<TextFragment>(u"By A Googler (The Official Google Blog)");
    caption->get_TextState()->set_FontSize(8);
    caption->get_TextState()->set_LineSpacing(2);
    box->get_Paragraphs()->Add(caption);
    auto text = System::IO::File::ReadAllText(System::IO::Path::Combine(inputFile, u"lorem.txt"));
    for (int i = 0; i < 5; ++i) box->get_Paragraphs()->Add(MakeObject<TextFragment>(text));
    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### Выравнивание текста с помощью пользовательских маркеров отступа

Определите остановки в 100, 200 и 300 пунктах с правым, центрированным и левым выравниванием и сплошными, пунктирными и точечными линиями-проводниками. Используйте плейсхолдер #$TAB для выравнивания заголовочного и данных текста.

1. Создайте страницу и используйте [TabStops](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tabstops/) для определения остановок в 100, 200 и 300 пунктах.
1. Настройте остановки с правым, центрированным и левым выравниванием и сплошными, пунктирными и точечными линиями-проводниками соответственно.
1. Создайте заголовочные и данные фрагменты с установками отступов и используйте `#$TAB` для выравнивания текста.
1. Добавьте фрагменты к абзацам страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TabStop.h>
#include <Aspose.PDF.Cpp/Text/TabStops.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CustomTabStops(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto tabStops = MakeObject<TabStops>();
    auto tabStop1 = tabStops->Add(100);
    tabStop1->set_AlignmentType(TabAlignmentType::Right);
    tabStop1->set_LeaderType(TabLeaderType::Solid);

    auto tabStop2 = tabStops->Add(200);
    tabStop2->set_AlignmentType(TabAlignmentType::Center);
    tabStop2->set_LeaderType(TabLeaderType::Dash);

    auto tabStop3 = tabStops->Add(300);
    tabStop3->set_AlignmentType(TabAlignmentType::Left);
    tabStop3->set_LeaderType(TabLeaderType::Dot);

    auto header =
        MakeObject<TextFragment>(String(u"This is an example of forming table with TAB stops"), tabStops);
    auto text0 = MakeObject<TextFragment>(String(u"#$TABHead1 #$TABHead2 #$TABHead3"), tabStops);
    auto text1 = MakeObject<TextFragment>(String(u"#$TABdata11 #$TABdata12 #$TABdata13"), tabStops);

    auto text2 = MakeObject<TextFragment>(String(u"#$TABdata21 "), tabStops);
    text2->get_Segments()->Add(MakeObject<TextSegment>(String(u"#$TAB")));
    text2->get_Segments()->Add(MakeObject<TextSegment>(String(u"data22 ")));
    text2->get_Segments()->Add(MakeObject<TextSegment>(String(u"#$TAB")));
    text2->get_Segments()->Add(MakeObject<TextSegment>(String(u"data23")));

    page->get_Paragraphs()->Add(header);
    page->get_Paragraphs()->Add(text0);
    page->get_Paragraphs()->Add(text1);
    page->get_Paragraphs()->Add(text2);

    document->Save(outputFile);
}
```

## Связанные темы текста

- [Работа с текстом](/pdf/ru/cpp/working-with-text/)
- [Добавление текста в PDF на C++](/pdf/ru/cpp/add-text-to-pdf-file/)
- [Добавление подсказок к тексту PDF на C++](/pdf/ru/cpp/pdf-tooltip/)
- [Использование FloatingBox для PDF макета на C++](/pdf/ru/cpp/floating-box/)
- [Заменить текст в PDF на C++](/pdf/ru/cpp/replace-text-in-pdf/)
- [Повернуть PDF Текст в C++](/pdf/ru/cpp/rotate-text-inside-pdf/)
- [Поиск и извлечение PDF Текста в C++](/pdf/ru/cpp/search-and-get-text-from-pdf/)

Для дополнительных типов и членов см. [Aspose.PDF для справочника API C++](https://reference.aspose.com/pdf/cpp/).
