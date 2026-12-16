---
title: "Добавление всплывающих подсказок к тексту в PDF на C++"
linktitle: "Всплывающие подсказки"
type: docs
weight: 20
url: /ru/cpp/pdf-tooltip/
description: "Добавьте подсказки к найденному PDF тексту и отображайте скрытое текстовое поле при наведении с помощью C++ форм и действий."
lastmod: "2026-12-15"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Создайте PDF текстовые подсказки и поля наведения в C++"
Abstract: "Используйте результаты поиска текста для размещения интерактивных полей формы поверх PDF текста. Примеры устанавливают подсказки для кнопок и привязывают действия показа и скрытия к текстовому полю только для чтения."
---

Создайте PDF текстовые подсказки с полями формы, расположенными над соответствующим текстом. Эти примеры создают однотабличный PDF, сохраняют и снова открывают его, чтобы получить границы текста, а затем добавляют интерактивные поля. Поведение подсказки и наведения зависит от поддержки PDF просмотрщиком полей формы и действий.

## Перед началом

Настройте проект C++ с Aspose.PDF for C++ и примените вашу лицензию, если она доступна. Примеры являются независимыми функциями, адаптированными из предоставленных примеров: заголовок пример-проекта и квалификация пространства имен были удалены, в то время как операции PDF сохранены. Включите заголовки, показанные с каждой функцией, и вызывайте ее из вашего приложения. При необходимости включены вспомогательные функции в том же блоке.

Передайте путь назначения PDF как `outputFile`. Большинство функций создают свой собственный текст и не используют `inputFile`; исключения, которые читают текст, изображения или шрифты, описаны ниже. Убедитесь, что шрифты, указанные в каждом примере, доступны.

Основные API, используемые здесь: [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/), [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/), [HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/).

## Подсказки текста

### Добавление подсказок к найденному тексту

Найти сгенерированный текст на всех страницах и создать объекты ButtonField над соответствующими прямоугольниками. Установите AlternateName на короткий или длинный текст подсказки и добавьте поля на страницу 1, которая является единственной страницей, созданной в этом примере.

1. Создайте и сохраните однотабличный PDF, содержащий фразы для поиска.
1. Откройте заново PDF и используйте [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) для поиска обеих фраз по всему документу.
1. Создайте [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) над каждым совпадением, установите его `AlternateName` на текст подсказки и добавьте поля на страницу 1.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;

void AddToolTipToSearchedText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add()->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display a tooltip")));
    document->get_Pages()->idx_get(1)->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display a very long tooltip")));
    document->Save(outputFile);
    document->Dispose();

    document = MakeObject<Document>(outputFile);
    auto absorber =
        MakeObject<TextFragmentAbsorber>(String(u"Move the mouse cursor here to display a tooltip"));
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        auto field = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
        field->set_AlternateName(String(u"Tooltip for text."));
        document->get_Form()->Add(field, 1);
    }

    absorber = MakeObject<TextFragmentAbsorber>(
        String(u"Move the mouse cursor here to display a very long tooltip"));
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        auto field = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
        field->set_AlternateName(String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit,") +
                                 String(u" sed do eiusmod tempor incididunt ut labore et dolore magna") +
                                 String(u" aliqua. Ut enim ad minim veniam, quis nostrud exercitation") +
                                 String(u" ullamco laboris nisi ut aliquip ex ea commodo consequat.") +
                                 String(u" Duis aute irure dolor in reprehenderit in voluptate velit") +
                                 String(u" esse cillum dolore eu fugiat nulla pariatur. Excepteur sint") +
                                 String(u" occaecat cupidatat non proident, sunt in culpa qui officia") +
                                 String(u" deserunt mollit anim id est laborum."));
        document->get_Form()->Add(field, 1);
    }

    document->Save(outputFile);
    document->Dispose();
}
```

### Отображение скрытого текстового блока при наведении указателя мыши

Найдите сгенерированную фразу и используйте первый ее совпадение в качестве триггерного прямоугольника. Добавьте скрытое, только для чтения поле TextBoxField на странице 1 в координатах (100, 700, 220, 740), затем прикрепите объекты HideAction к событиям OnEnter и OnExit кнопки, чтобы показывать и скрывать поле.

1. Создайте и сохраните однотабличный PDF, содержащий триггерную фразу.
1. Перезапустите PDF, найдите фразу с помощью [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) и используйте первый совпадение в качестве триггерного прямоугольника.
1. Добавьте скрытое, только для чтения [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/) на страницу 1 и разместите [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) поверх совпадения.
1. Прикрепите объекты [HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/) к событиям `OnEnter` и `OnExit` кнопки, чтобы показывать и скрывать текстовое поле.
1. Сохраните PDF в `outputFile` с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TextBoxField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/HideAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <drawing/color.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Annotations;
using Aspose::Pdf::Color;

void CreateHiddenTextBlock(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add()->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display floating text")));
    document->Save(outputFile);

    document->Dispose();

    document = MakeObject<Document>(outputFile);
    auto absorber =
        MakeObject<TextFragmentAbsorber>(String(u"Move the mouse cursor here to display floating text"));
    document->get_Pages()->Accept(absorber);
    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);

    auto floatingField = MakeObject<TextBoxField>(
        fragment->get_Page(), MakeObject<Aspose::Pdf::Rectangle>(100.0, 700.0, 220.0, 740.0, false));
    floatingField->set_Value(String(u"This is the \"floating text field\"."));
    floatingField->set_ReadOnly(true);
    floatingField->set_Flags(floatingField->get_Flags() | AnnotationFlags::Hidden);
    floatingField->set_PartialName(String(u"FloatingField_1"));
    floatingField->set_DefaultAppearance(
        MakeObject<DefaultAppearance>(String(u"Helv"), 10, System::Drawing::Color::get_Blue()));
    floatingField->get_Characteristics()->set_Background(System::Drawing::Color::get_Cyan());
    floatingField->get_Characteristics()->set_Border(System::Drawing::Color::get_Blue());
    floatingField->set_Border(MakeObject<Border>(floatingField));
    floatingField->get_Border()->set_Width(1);
    floatingField->set_Multiline(true);

    document->get_Form()->Add(floatingField, 1);

    auto buttonField = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
    buttonField->get_Actions()->set_OnEnter(MakeObject<HideAction>(floatingField, false));
    buttonField->get_Actions()->set_OnExit(MakeObject<HideAction>(floatingField));

    document->get_Form()->Add(buttonField, 1);
    document->Save(outputFile);
    document->Dispose();
}
```

## Связанные темы текста

- [Работа с текстом](/pdf/ru/cpp/working-with-text/)
- [Добавление текста в PDF на C++](/pdf/ru/cpp/add-text-to-pdf-file/)
- [Использование FloatingBox для PDF макета на C++](/pdf/ru/cpp/floating-box/)
- [Заменить текст в PDF на C++](/pdf/ru/cpp/replace-text-in-pdf/)
- [Повернуть PDF Текст в C++](/pdf/ru/cpp/rotate-text-inside-pdf/)
- [Поиск и извлечение PDF Текста в C++](/pdf/ru/cpp/search-and-get-text-from-pdf/)
- [Форматирование PDF Текста в C++](/pdf/ru/cpp/text-formatting-inside-pdf/)

Для дополнительных типов и членов см. [Aspose.PDF для справочника API C++](https://reference.aspose.com/pdf/cpp/).
