---
title: "Поиск и извлечение PDF текста на C++"
linktitle: "Поиск и получение текста"
type: docs
weight: 60
url: /ru/cpp/search-and-get-text-from-pdf/
description: "Поиск и извлечение PDF текста, проверка свойств фрагмента, использование регулярных выражений и добавление ссылок на совпадения с помощью C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Извлечение PDF текста и проверка результатов поиска в C++"
Abstract: "Используйте TextAbsorber для извлеченных строк и TextFragmentAbsorber для текстовых фрагментов и их свойств. Примеры охватывают фильтры страниц и регионов, регулярные выражения, несколько шаблонов, проверку стилей, гиперссылки и вывод изображений страницы."
---

Используйте TextAbsorber при необходимости строки текста и TextFragmentAbsorber при необходимости отдельных совпадений, позиций или свойств шрифта. Примеры читают существующий PDF текст; они не выполняют распознавание текста (OCR) на сканированных изображениях. Индексы страниц в этих примерах на C++ начинаются с 1.

## Перед началом

Настройте проект C++ с Aspose.PDF for C++ и примените вашу лицензию, если она доступна. Примеры являются независимыми функциями, адаптированными из предоставленных примеров: заголовок пример-проекта и квалификация пространства имен были удалены, в то время как операции PDF сохранены. Включите заголовки, показанные с каждой функцией, и вызывайте ее из вашего приложения. При необходимости включены вспомогательные функции в том же блоке.

Передайте существующий PDF путь как `inputFile`. Примеры, обращающиеся к странице 2, требуют как минимум двух страниц. Примеры, используемые только в консоли, не используют `outputFile`; в примере гиперссылки создается PDF, а в примере отображения страницы создаются файлы PNG.

Здесь используются основные API: [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/), [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), [TextExtractionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/), [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/), [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).

## Извлечение текста и проверьте фрагменты

### Извлечение текста из области на всех страницах

Используйте чистое извлечение текста и прямоугольник поиска (0, 0, 842, 250), затем посетите каждую страницу. Выведите полученную извлеченную строку; несмотря на метку консоли, это не количество фрагментов.

1. Откройте PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и создайте [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) в режиме извлечения [Pure](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/).
1. Ограничьте извлечение прямоугольником (0, 0, 842, 250) и посетите каждую страницу.
1. Выведите извлеченный текст.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextAbsorberSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textExtractionOptions =
        MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    auto textSearchOptions =
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true));
    auto absorber = MakeObject<TextAbsorber>(textExtractionOptions, textSearchOptions);

    document->get_Pages()->Accept(absorber);
    std::cout << (String(u"Text fragments found: ") + absorber->get_Text()) << std::endl;
}
```

### Извлечение текста из области на странице 2

Используйте те же настройки извлечения и прямоугольник, но посетите только страницу 2. Входной документ должен содержать не менее двух страниц.

1. Откройте PDF, содержащий не менее двух страниц, как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/), и создайте [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) в режиме [Pure](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/).
1. Ограничьте извлечение прямоугольником (0, 0, 842, 250) и посетите страницу 2.
1. Выведите извлеченный текст.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextAbsorberSearchPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textExtractionOptions =
        MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    auto textSearchOptions =
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true));
    auto absorber = MakeObject<TextAbsorber>(textExtractionOptions, textSearchOptions);

    document->get_Pages()->idx_get(2)->Accept(absorber);
    std::cout << (String(u"Text fragments found: ") + absorber->get_Text()) << std::endl;
}
```

### Просмотреть свойства фрагмента текста

Посетите все страницы и распечатайте текст каждого фрагмента, его позицию, отступы X и Y, имя шрифта, флаги доступности шрифта и встраивания, статус подмножества, размер и цвет переднего плана.

1. Откройте PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и посетите все страницы с помощью [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/).
1. Прочитайте текст каждого фрагмента, его позицию, имя шрифта и флаги, размер шрифта и цвет переднего плана.
1. Выведите собранные свойства.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->Accept(absorber);

	for (auto& fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
        std::cout << (String(u"XIndent: ") + fragment->get_Position()->get_XIndent()) << std::endl;
        std::cout << (String(u"YIndent: ") + fragment->get_Position()->get_YIndent()) << std::endl;
        std::cout << (String(u"Font - Name: ") + fragment->get_TextState()->get_Font()->get_FontName())
                  << std::endl;
        std::cout << (String(u"Font - IsAccessible: ") +
                      fragment->get_TextState()->get_Font()->get_IsAccessible())
                  << std::endl;
        std::cout << (String(u"Font - IsEmbedded: ") +
                      fragment->get_TextState()->get_Font()->get_IsEmbedded())
                  << std::endl;
        std::cout << (String(u"Font - IsSubset: ") +
                      fragment->get_TextState()->get_Font()->get_IsSubset())
                  << std::endl;
        std::cout << (String(u"Font Size: ") + fragment->get_TextState()->get_FontSize()) << std::endl;
        std::cout << (String(u"Foreground Color: ") + fragment->get_TextState()->get_ForegroundColor())
                  << std::endl;
    }
}
```

### Найдите фразу на странице 2

Выполните поиск на странице 2 по слову «кит» и выведите текст и позицию каждого результата.

1. Откройте документ PDF, содержащий не менее двух страниц, как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/), и создайте [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) для `whale`.
1. Перейдите на страницу 2 и выведите текст и позицию каждого совпадения.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"whale"));
    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### Перераспределять абсорбер при повторных посещениях

Выполните поиск по слову «кит» на странице 1 и выведите накопленные результаты. Затем перейдите на страницу 2 и весь документ с тем же абсорбером перед повторным выводом. При повторных посещениях могут накапливаться повторяющиеся совпадения; это не является отчетом, сгруппированным по страницам и удаляющим дубликаты.

1. Откройте PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и установите фразу-поглотитель в `whale`.
1. Перейдите на страницу 1 и распечатайте ее совпадения.
1. Используйте тот же поглотитель, чтобы перейти на страницу 2, а затем на всю документацию.
1. Распечатайте накопленные совпадения, включая возможные дубликаты.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSequentialSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->set_Phrase(String(u"whale"));

    document->get_Pages()->idx_get(1)->Accept(absorber);
    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Page: ") + fragment->get_Page()->get_Number()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }

    std::cout << (String(u"--")) << std::endl;

    document->get_Pages()->idx_get(2)->Accept(absorber);
    absorber->Visit(document);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Page: ") + fragment->get_Page()->get_Number()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

## Поиск фраз и шаблонов

### Найти фразу в регионе страницы

Найти слона в области (0, 0, 842, 250) на странице 2 и распечатать каждое совпадение и его позицию.

1. Откройте PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и настройте [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) для `elephant` в пределах (0, 0, 842, 250).
1. Перейдите на страницу 2 и распечатайте каждый найденный матч и его позицию.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchPhrase(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        String(u"elephant"),
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true)));

    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### Поиск с использованием регулярного выражения

Используйте регулярное выражение \d+\.\d+ для поиска десятичных чисел на странице 2.

1. Откройте PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и настройте [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) с шаблоном десятичного числа `\d+\.\d+` и поиском с использованием регулярного выражения.
1. Перейдите на страницу 2 и распечатайте каждый найденный матч и его позицию.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchRegex(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        MakeObject<System::Text::RegularExpressions::Regex>(String(u"\\d+\\.\\d+")),
        MakeObject<TextSearchOptions>(true));

    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### Поиск нескольких шаблонов

Используйте отдельные регулярные выражения для кита и слона для поиска на каждой странице. Читайте каждую коллекцию результатов шаблона из RegexResults и распечатывайте текст фрагмента и позицию.

1. Откройте PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и создайте абсорбер с отдельными регулярными выражениями для `whale` и `elephant`.
1. Посетите все страницы и извлеките совпадения каждого шаблона из [RegexResults](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/).
1. Выведите текст и позицию каждого совпадения.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/array.h>
#include <system/collections/dictionary.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchListOfPhrases(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto patterns = MakeArray<SharedPtr<System::Text::RegularExpressions::Regex>>(
        {MakeObject<System::Text::RegularExpressions::Regex>(String(u"whale")),
         MakeObject<System::Text::RegularExpressions::Regex>(String(u"elephant"))});
    auto absorber = MakeObject<TextFragmentAbsorber>(patterns, MakeObject<TextSearchOptions>(true));
    document->get_Pages()->Accept(absorber);

    for (auto fragments : absorber->get_RegexResults()->get_Values())
    {
        for (auto fragment : fragments)
        {
            std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
            std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
        }
    }
}
```

## Использование и проверка результатов поиска

### Преобразуйте совпадающие слова в гиперссылки

На странице 1 найдите «кит» или «слон», выделите каждое совпадение синим цветом и подчеркните, а также назначьте веб-гиперссылку Wikipedia на основе совпадающего слова. Сохраните измененный PDF.

1. Откройте PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и выполните поиск на странице 1 по шаблону `whale` или `elephant` с помощью регулярного выражения.
1. Выделите каждый совпадающий фрагмент синим цветом и подчеркните.
1. Назначьте [WebHyperlink](https://reference.aspose.com/pdf/cpp/aspose.pdf/webhyperlink/) на статью Википедии для совпадающего слова.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/WebHyperlink.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchAndAddHyperlink(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"whale|elephant"));
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    absorber->Visit(document->get_Pages()->idx_get(1));

    for (auto fragment : absorber->get_TextFragments())
    {
        fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
        fragment->get_TextState()->set_Underline(true);
        fragment->set_Hyperlink(
            MakeObject<WebHyperlink>(String(u"https://en.wikipedia.org/wiki/") + fragment->get_Text()));
    }

    document->Save(outputFile);
}
```

### Проверка полужирных и невидимых фрагментов

Перейдите на страницу 1 и распечатайте фрагменты, чей FontStyle равен Bold, и фрагменты с включенным Invisible. Проверка равенства направлена на точное значение Bold, а не на все комбинации, содержащие флаг жирного шрифта.

1. Откройте PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и соберите текстовые фрагменты с страницы 1.
1. Выведите текст фрагментов, чей стиль шрифта равен `Bold`.
1. Проверьте флаг [Invisible](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) независимо и выведите текст фрагментов, отмеченных как невидимые.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchStyledText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    absorber->Visit(document->get_Pages()->idx_get(1));

    for (auto fragment : absorber->get_TextFragments())
    {
        if (fragment->get_TextState()->get_FontStyle() == FontStyles::Bold)
        {
            std::cout << (String(u"Bold: ") + fragment->get_Text()) << std::endl;
        }
        if (fragment->get_TextState()->get_Invisible())
        {
            std::cout << (String(u"Invisible: ") + fragment->get_Text()) << std::endl;
        }
    }
}
```

### Отрисовка страниц и получение координат текста

Выполнить поиск непробельных фрагментов на каждой странице, выполнить рендеринг каждой страницы в PNG с разрешением 150 DPI и вывести координаты верхней границы фрагмента и верхней границы страницы. Передайте outputFile с расширением .png, чтобы номер страницы мог быть встроен в каждое выходное имя файла. Предоставленная реализация не отрисовывает аннотации выделения и не сохраняет выделенную PDF.

1. Откройте PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и настроить абсорбер регулярных выражений для сопоставления непробельных фрагментов.
1. Посетить каждую страницу и выполнить её рендеринг в пронумерованный PNG с разрешением 150 DPI с использованием [PngDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/pngdevice/).
1. Выведите верхнюю координату Y каждого найденного фрагмента рядом с верхней координатой Y страницы.

```cpp
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/io/file.h>
#include <system/io/memory_stream.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Devices;

void TextFragmentAbsorberSearchAndHighlight(String inputFile, String outputFile)
{
    int resolution = 150;
    auto pngDevice = MakeObject<PngDevice>(MakeObject<Resolution>(resolution, resolution));

    {
        auto document = MakeObject<Document>(inputFile);
        auto absorber = MakeObject<TextFragmentAbsorber>(
            MakeObject<System::Text::RegularExpressions::Regex>(String(u"[\\S]+")));
        absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));

        for (int pageNumber = 1; pageNumber <= document->get_Pages()->get_Count(); pageNumber++)
        {
            auto page = document->get_Pages()->idx_get(pageNumber);
            page->Accept(absorber);

            {
                auto stream = MakeObject<System::IO::MemoryStream>();
                pngDevice->Process(page, stream);
                auto output = outputFile.Replace(u".png", String::Format(u"_{0}.png", page->get_Number()));
                System::IO::File::WriteAllBytes(output, stream->ToArray());
            }

            for (auto textFragment : absorber->get_TextFragments())
            {
                auto pageRect = page->GetPageRect(true);
                std::cout << (String(u"TextFragment = ") + textFragment->get_Text() +
                              String(u" Page URY = ") + pageRect->get_URY() +
                              String(u" TextFragment URY = ") + textFragment->get_Rectangle()->get_URY())
                          << std::endl;
            }
        }
    }
}
```

## Связанные темы текста

- [Работа с текстом](/pdf/ru/cpp/working-with-text/)
- [Добавление текста в PDF на C++](/pdf/ru/cpp/add-text-to-pdf-file/)
- [Добавление подсказок к тексту PDF на C++](/pdf/ru/cpp/pdf-tooltip/)
- [Использование FloatingBox для PDF макета на C++](/pdf/ru/cpp/floating-box/)
- [Заменить текст в PDF на C++](/pdf/ru/cpp/replace-text-in-pdf/)
- [Повернуть PDF Текст в C++](/pdf/ru/cpp/rotate-text-inside-pdf/)
- [Форматирование PDF Текста в C++](/pdf/ru/cpp/text-formatting-inside-pdf/)

Для дополнительных типов и членов см. [Aspose.PDF для справочника API C++](https://reference.aspose.com/pdf/cpp/).
