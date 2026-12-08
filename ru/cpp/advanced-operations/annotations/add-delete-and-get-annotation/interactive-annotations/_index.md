---
title: "Интерактивные аннотации в C++"
linktitle: "Интерактивные аннотации"
type: docs
weight: 60
url: /ru/cpp/interactive-annotations/
description: "Добавлять, проверять и удалять ссылки PDF и создавать линейные аннотации, кнопки навигации и кнопку печати с использованием Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Создать ссылки PDF и кнопки навигации в C++"
Abstract: "Узнайте, как создавать URI‑ссылки, проверять прямоугольники ссылок и удалять аннотации ссылок с помощью Aspose.PDF for C++. Примеры также добавляют линию с всплывающим окном, кнопки предыдущей и следующей страницы и кнопку печати, используя именованные действия."
---

Эти примеры создают URI‑ссылки, линию с всплывающим окном, кнопки навигации по страницам и кнопку печати. Для активации ссылок и действий кнопок требуется просмотрщик PDF, поддерживающий соответствующие действия.

Фрагменты сохраняют пространства имён и включаемые файлы примера. Они предполагают, что SDK Aspose.PDF for C++ настроен. Функции, открывающие существующий PDF, обычно используют его первую страницу; предоставьте PDF, содержащий ожидаемый текст, аннотации или медиа‑ресурсы. Координаты берутся из предоставленных фикстур и должны быть скорректированы для других документов.

## Добавление линейных аннотаций

Создайте линейную аннотацию на странице 1, настройте её заголовок, цвет, начальный стиль, конечный стиль, ширину, границу, всплывающее окно и сохраните обновлённый PDF.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите первый [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) и создать [LineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/lineannotation/) с указанными координатами.
1. Настройте свойства аннотации, показанные в примере.
1. Добавьте его через [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LineAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LineEnding.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PopupAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Interactive {

    void LineAnnotationAdd(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto lineAnnotation = MakeObject<LineAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(550, 93, 562, 439, true),
            MakeObject<Point>(556, 99),
            MakeObject<Point>(556, 443));

        lineAnnotation->set_Title(u"John Smith");
        lineAnnotation->set_Color(Color::get_Red());
        lineAnnotation->set_StartingStyle(LineEnding::OpenArrow);
        lineAnnotation->set_EndingStyle(LineEnding::OpenArrow);

        auto border = MakeObject<Border>(lineAnnotation);
        border->set_Width(3);
        lineAnnotation->set_Border(border);

        auto popup = MakeObject<PopupAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(842, 124, 1021, 266, true));
        lineAnnotation->set_Popup(popup);

        document->get_Pages()->idx_get(1)->get_Annotations()->Add(lineAnnotation);
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Interactive
```

## Добавление URI‑ссылки

Найдите первое вхождение "file" на странице 1 и разместите ссылку на https://www.aspose.com над её прямоугольником. Исходная страница должна содержать этот текст.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Найдите текст с помощью [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/).
1. Создайте [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/) над первым совпадающим фрагментом.
1. Назначьте [GoToURIAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/) ссылке.
1. Добавьте объекты аннотации с [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToURIAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Interactive {

    void LinkAdd(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto textFragmentAbsorber = MakeObject<TextFragmentAbsorber>(u"file");
        document->get_Pages()->idx_get(1)->Accept(textFragmentAbsorber);

        auto phoneNumberFragment = textFragmentAbsorber->get_TextFragments()->idx_get(1);
        auto linkAnnotation = MakeObject<LinkAnnotation>(
            document->get_Pages()->idx_get(1),
            phoneNumberFragment->get_Rectangle());
        linkAnnotation->set_Action(MakeObject<GoToURIAction>(u"https://www.aspose.com"));

        document->get_Pages()->idx_get(1)->get_Annotations()->Add(linkAnnotation);
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Interactive
```

## Получение аннотаций ссылок

Найдите аннотации ссылок на первой странице и выведите их ограничивающие прямоугольники.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Пройтись по коллекции первой страницы [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Отфильтровать аннотации с использованием [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Прочитайте подходящие прямоугольники [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) и вывести их.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Interactive {

void LinkGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Interactive
```

## Удаление аннотаций ссылок

Соберите аннотации ссылок на первой странице, затем удалите собранные объекты. Коллекция не модифицируется во время перебора.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Пройдите по первой странице коллекции [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) и отфильтруйте по [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Соберите соответствующие аннотации перед изменением коллекции.
1. Удалите каждую собранную аннотацию с помощью [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Interactive {

    void LinkDelete(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        std::vector<SharedPtr<Annotation>> toDelete;
        for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
            if (annotation->get_AnnotationType() == AnnotationType::Link) {
                toDelete.push_back(annotation);
            }
        }
        for (auto& annotation : toDelete) {
            document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
        }
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Interactive
```

## Добавление кнопок навигации по страницам

Добавьте страницу, затем добавьте кнопки «Предыдущая страница» и «Следующая страница» на каждую страницу. Каждая кнопка запускает предопределённое именованное действие.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Добавьте страницу через [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Создайте каждый [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) с его прямоугольником, подписью и внешним видом.
1. Назначьте [NamedAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/namedaction/) для навигации на предыдущую или следующую страницу.
1. Зарегистрируйте кнопки с [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/).
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/NamedAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/PredefinedAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;

namespace WorkingWithAnnotationsExamples::Interactive {

void NavigationButtonsAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Pages()->Add();

    struct ButtonConfig { String name; double xPos; PredefinedAction action; };
    const ButtonConfig buttonConfigs[] = {
        {u"Previous Page", 120.0, PredefinedAction::PrevPage},
        {u"Next Page", 230.0, PredefinedAction::NextPage}
    };
    for (auto& page : document->get_Pages()) {
        for (const auto& config : buttonConfigs) {
            auto rect = MakeObject<Rectangle>(config.xPos, 10.0, config.xPos + 100, 40.0, true);
            auto button = MakeObject<ButtonField>(page, rect);
            button->set_PartialName(config.name);
            button->set_Value(config.name);
            button->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
            button->get_Characteristics()->set_Background(Color::get_Orange()->ToRgb());
            button->get_Actions()->set_OnReleaseMouseBtn(MakeObject<NamedAction>(config.action));
            document->get_Form()->Add(StaticCast<Field>(button));
        }
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Interactive
```

## Добавление кнопки печати

Создайте новую однотабличную PDF с кнопкой, которая запрашивает действие печати у просмотра при отпускании.

1. Создайте PDF с [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Добавьте страницу через [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Создайте [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) и установите её метку и границу.
1. Назначить [NamedAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/namedaction/) используя File_Print.
1. Добавьте поле с [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/).
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/BorderStyle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/NamedAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/PredefinedAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;

namespace WorkingWithAnnotationsExamples::Interactive {

    void PrintButtonAdd(System::String outputFile)
    {
        auto document = MakeObject<Document>();
        auto page = document->get_Pages()->Add();

        auto rect = MakeObject<Rectangle>(72, 748, 164, 768, true);
        auto printButton = MakeObject<ButtonField>(page, rect);
        printButton->set_AlternateName(u"Print current document");
        printButton->set_Color(Color::get_Black());
        printButton->set_PartialName(u"printBtn1");
        printButton->set_Value(u"Print Document");
        printButton->get_Actions()->set_OnReleaseMouseBtn(
            MakeObject<NamedAction>(PredefinedAction::File_Print));

        auto border = MakeObject<Border>(printButton);
        border->set_Style(BorderStyle::Solid);
        border->set_Width(2);
        printButton->set_Border(border);

        printButton->get_Characteristics()->set_Border(Color::get_Blue()->ToRgb());
        printButton->get_Characteristics()->set_Background(Color::get_LightBlue()->ToRgb());

        document->get_Form()->Add(StaticCast<Field>(printButton));
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Interactive
```
