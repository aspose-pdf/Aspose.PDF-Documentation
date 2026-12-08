---
title: "Размещение содержимого в PDF с помощью FloatingBox на C++"
linktitle: "Использование FloatingBox"
type: docs
weight: 30
url: /ru/cpp/floating-box/
description: "Создавайте контейнеры FloatingBox с границами, колонками, фоновыми цветами, смещениями и выравниванием в PDF-документах с помощью C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Создавайте плавающие текстовые контейнеры и колонные размещения с помощью C++"
Abstract: "Размещайте текст внутри контейнеров FloatingBox с помощью Aspose.PDF for C++. Настройте границы, ширину столбцов и интервалы, цвета фона, абсолютное позиционирование и горизонтальное и вертикальное выравнивание."
---

FloatingBox объединяет абзацы внутри настраиваемого контейнера. Используйте его для текстовых блоков с границами, вертикальных и горизонтальных размещений, фона и позиционированного содержимого страницы. Каждый пример ниже создает новый PDF-документ.

## Перед началом

Настройте проект C++ с Aspose.PDF for C++ и примените вашу лицензию, если она доступна. Примеры являются независимыми функциями, адаптированными из предоставленных примеров: заголовок example-project и квалификация пространства имен были удалены, в то время как операции PDF сохранены. Включите заголовки, показанные с каждой функцией, и вызывайте её из вашего приложения. При необходимости включены вспомогательные функции в том же блоке.

Передайте путь назначения PDF как `outputFile`. Большинство функций создают свой собственный текст и не используют `inputFile`; исключения, которые читают текст, изображения или шрифты, описаны ниже. Убедитесь, что шрифты, указанные в каждом примере, доступны.

Здесь используются основные API: [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/), [ColumnInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/columninfo/), [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/), [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).

## Пример использования FloatingBox

### Создание контейнера текста с рамкой

Создать FloatingBox размером 400 на 30 пунктов с темно-зелёной рамкой, отключить повторение и добавить фрагмент текста перед добавлением коробки в абзацы страницы.

1. Создайте страницу и [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) размером 400 на 30 пунктов с темно-зелёной рамкой.
1. Отключить повторение коробки, добавить фрагмент текста в коробку и добавить коробку в абзацы страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateAndAddFloatingBox(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.5f, Color::get_DarkGreen()));
    box->set_IsNeedRepeating(false);
    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(phrase));

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

## Поддержка многоколонного формата

### Распределите текст по трем колонкам

Вычислите ширину колонок на основе ширины страницы, отступов и 10-точечных промежутков. Настроите три колонки в повторяющемся FloatingBox и добавьте десять копий предоставленного абзаца.

1. Создайте страницу и вычислите ширину колонок на основе ширины страницы, отступов и 10-точечных промежутков.
1. Настройте повторяющийся [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) с тремя колонками и вычисленными ширинами и间距.
1. Добавьте десять копий параграфа в коробку и добавьте коробку на страницу.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void MultiColumnLayout(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_PageInfo()->set_Margin(MakeObject<MarginInfo>(36, 18, 36, 18));

    int columnCount = 3;
    int spacing = 10;
    double width = page->get_PageInfo()->get_Width() - page->get_PageInfo()->get_Margin()->get_Left() -
                   page->get_PageInfo()->get_Margin()->get_Right() - (columnCount - 1) * spacing;
    double columnWidth = width / 3;

    auto box = MakeObject<FloatingBox>();
    box->set_IsNeedRepeating(true);
    box->get_ColumnInfo()->set_ColumnWidths(String::Format(u"{0}", columnWidth) + String(u" ") +
                                            String::Format(u"{0}", columnWidth) + String(u" ") +
                                            columnWidth);
    box->get_ColumnInfo()->set_ColumnSpacing(String::Format(u"{0}", spacing));
    box->get_ColumnInfo()->set_ColumnCount(3);

    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    for (int i = 0; i < 10; i++)
    {
        box->get_Paragraphs()->Add(MakeObject<TextFragment>(phrase));
    }

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### Начинайте каждый параграф в столбце

Используйте тот же трехстолбцевый формат и установите IsFirstParagraphInColumn для каждого добавленного фрагмента, чтобы принудительно начать столбец.

1. Создайте страницу и настройте повторяющийся [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) с тремя столбцами, разделенными 10-точечными промежутками.
1. Включите [IsFirstParagraphInColumn](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/) для каждого фрагмента перед добавлением его в коробку.
1. Добавьте коробку в параграфы страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void MultiColumnLayout2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_PageInfo()->set_Margin(MakeObject<MarginInfo>(36, 18, 36, 18));

    int columnCount = 3;
    int spacing = 10;
    double width = page->get_PageInfo()->get_Width() - page->get_PageInfo()->get_Margin()->get_Left() -
                   page->get_PageInfo()->get_Margin()->get_Right() - (columnCount - 1) * spacing;
    double columnWidth = width / 3;

    auto box = MakeObject<FloatingBox>();
    box->set_IsNeedRepeating(true);
    box->get_ColumnInfo()->set_ColumnWidths(String::Format(u"{0}", columnWidth) + String(u" ") +
                                            String::Format(u"{0}", columnWidth) + String(u" ") +
                                            columnWidth);
    box->get_ColumnInfo()->set_ColumnSpacing(String::Format(u"{0}", spacing));
    box->get_ColumnInfo()->set_ColumnCount(3);

    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    for (int i = 0; i < 10; i++)
    {
        auto text = MakeObject<TextFragment>(phrase);
        text->set_IsFirstParagraphInColumn(true);
        box->get_Paragraphs()->Add(text);
    }

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

## Фон и позиционирование

### Установка цвета фона

Создайте прямоугольник размером 400 на 30 пунктов с светло-зеленым фоном и отключенным повторением.

1. Создайте страницу и прямоугольник 400 на 30 пунктов [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) с светло-зеленым фоном.
1. Отключите повторение, добавьте текст в прямоугольник и добавьте прямоугольник в абзацы страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void BackgroundSupport(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_BackgroundColor(Color::get_LightGreen());
    box->set_IsNeedRepeating(false);
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example")));

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### Разместите прямоугольник с смещениями

Установите Top в 45 и Left в 15, выберите абсолютное позиционирование, и добавьте рамочный блок между двумя обычными текстовыми фрагментами.

1. Создайте рамочный [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) и добавьте в него текстовый фрагмент.
1. Установите `Top` в 45, `Left` в 15, и режим позиционирования на `Absolute`.
1. Вставьте блок между двумя текстовыми фрагментами в абзацах страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/ParagraphPositioningMode.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void OffsetSupport(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_Top(45);
    box->set_Left(15);
    box->set_PositioningMode(ParagraphPositioningMode::Absolute);
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.5f, Color::get_DarkGreen()));
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 1")));

    page->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 2")));
    page->get_Paragraphs()->Add(box);
    page->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 3")));

    document->Save(outputFile);
}
```

### Выравнивание плавающих контейнеров

Создайте три рамочных 100 на 100 пунктов блока, выровненных по правому краю. Сравните вертикальное выравнивание по нижнему, центру и верху.

1. Создайте [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) и три рамочных 100-на-100-пунктовых блока с текстом.
1. Выровнять по правому краю коробки и установить вертикальные выравнивания соответственно вниз, по центру и вверх.
1. Добавьте все три коробки в абзацы страницы.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AlignTextToFloat(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto floatBox = MakeObject<FloatingBox>(100, 100);
    floatBox->set_VerticalAlignment(VerticalAlignment::Bottom);
    floatBox->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_bottom")));
    floatBox->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox);

    auto floatBox2 = MakeObject<FloatingBox>(100, 100);
    floatBox2->set_VerticalAlignment(VerticalAlignment::Center);
    floatBox2->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox2->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_center")));
    floatBox2->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox2);

    auto floatBox3 = MakeObject<FloatingBox>(100, 100);
    floatBox3->set_VerticalAlignment(VerticalAlignment::Top);
    floatBox3->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox3->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_top")));
    floatBox3->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox3);

    document->Save(outputFile);
}
```

## Связанные темы текста

- [Работа с текстом](/pdf/ru/cpp/working-with-text/)
- [Добавление текста в PDF на C++](/pdf/ru/cpp/add-text-to-pdf-file/)
- [Добавление подсказок к PDF тексту на C++](/pdf/ru/cpp/pdf-tooltip/)
- [Замените текст в PDF с помощью C++](/pdf/ru/cpp/replace-text-in-pdf/)
- [Поверните PDF текст в C++](/pdf/ru/cpp/rotate-text-inside-pdf/)
- [Поиск и извлечение PDF текста на C++](/pdf/ru/cpp/search-and-get-text-from-pdf/)
- [Форматирование PDF текста на C++](/pdf/ru/cpp/text-formatting-inside-pdf/)

Для дополнительных типов и членов см. [Aspose.PDF для справочника API C++](https://reference.aspose.com/pdf/cpp/).
