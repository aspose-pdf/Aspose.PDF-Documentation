---
title: "Аннотации с разметкой на C++"
linktitle: "Разметочные аннотации"
type: docs
weight: 30
url: /ru/cpp/markup-annotations/
description: "Добавление, просмотр и удаление заметок-ленточек, меток-стрелок и группированных аннотаций замены в файлах PDF с помощью Aspose.PDF for C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Добавление заметок для рецензирования и разметки замены в PDF-документах на C++"
Abstract: "Использование Aspose.PDF for C++ для добавления, просмотра и удаления заметок-ленточек, меток-стрелок и группированной разметки замены. В примерах демонстрируется, как связать зачеркивание с меткой-стрелкой с помощью свойств ответа без изменения исходного текста страницы."
---

Использование заметок-ленточек и меток-стрелок для рецензирования PDF. Аннотация замены объединяет метку-стрелку с группированным зачеркиванием; она фиксирует разметку для рецензирования без замены исходного текста страницы.

Фрагменты сохраняют пространства имен и подключаемые файлы из примеров. Предполагается, что Aspose.PDF for C++ SDK уже настроен. Функции, открывающие существующий PDF, как правило, используют его первую страницу; передайте PDF, содержащий ожидаемый текст, аннотации или мультимедийные ресурсы. Координаты берутся из предоставленных тестовых данных и должны быть скорректированы для других документов.

## Добавление аннотаций-стрелок

Создание аннотации-стрелки на странице 1, настройка заголовка, темы, флагов, цвета, всплывающего окна и сохранение обновлённого PDF.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите первый [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) и создайте [CaretAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/caretannotation/) с указанными координатами.
1. Настройте свойства аннотации, показанные в примере.
1. Добавьте её через [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/CaretAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PopupAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

    void CaretAnnotationsAdd(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto page = document->get_Pages()->idx_get(1);

        auto caretAnnotation = MakeObject<CaretAnnotation>(
            page,
            MakeObject<Rectangle>(299.988, 713.664, 308.708, 720.769, true));
        caretAnnotation->set_Title(u"Aspose User");
        caretAnnotation->set_Subject(u"Inserted text 1");
        caretAnnotation->set_Flags(AnnotationFlags::Print);
        caretAnnotation->set_Color(Color::get_Blue());
        caretAnnotation->set_Popup(MakeObject<PopupAnnotation>(
            page,
            MakeObject<Rectangle>(310, 713, 410, 730, true)));
        page->get_Annotations()->Add(caretAnnotation);

        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Markup
```

## Получение аннотаций со знаком вставки

Найти аннотации-указатели на первой странице и вывести их ограничительные прямоугольники.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Последовательно пройтись по коллекции первой страницы [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Отфильтровать аннотации с помощью [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Прочитайте соответствующие [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) прямоугольники и вывести их на печать.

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

namespace WorkingWithAnnotationsExamples::Markup {

void CaretAnnotationsGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    for (auto& annot : page->get_Annotations()) {
        if (annot->get_AnnotationType() == AnnotationType::Caret) {
            std::cout << annot->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Markup
```

## Удаление аннотаций со знаком вставки

Собрать аннотации-указатели на первой странице, затем удалить собранные объекты. Коллекция не изменяется в процессе перечисления.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Последовательно пройтись по коллекции [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) первой страницы и отфильтровать по [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Собрать соответствующие аннотации перед внесением изменений в коллекцию.
1. Удалите каждую собранную аннотацию с помощью [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

namespace WorkingWithAnnotationsExamples::Markup {

    void CaretAnnotationsDelete(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto page = document->get_Pages()->idx_get(1);

        std::vector<SharedPtr<Annotation>> caretAnnotations;
        for (auto& annot : page->get_Annotations()) {
            if (annot->get_AnnotationType() == AnnotationType::Caret) {
                caretAnnotations.push_back(annot);
            }
        }
        for (auto& annot : caretAnnotations) {
            page->get_Annotations()->Delete(annot);
        }
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Markup
```

## Добавление группированных пометок для замены

Создать синий аннотацию-указатель и зачеркивание, затем связать зачеркивание с аннотацией-указателем в виде группированного ответа. Это фиксирует предложенный вариант замены без изменения текста страницы.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [CaretAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/caretannotation/) с всплывающим окном.
1. Создайте [StrikeOutAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/strikeoutannotation/) и задайте его квадратные точки.
1. Установите [InReplyTo](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/markupannotation/set_inreplyto/) для символа каретки и используйте тип ответа «Группа».
1. Добавьте объекты аннотаций с помощью [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/CaretAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PopupAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/ReplyType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/StrikeOutAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

    void ReplaceAnnotationsAdd(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto page = document->get_Pages()->idx_get(1);

        auto caretAnnotation = MakeObject<CaretAnnotation>(
            page,
            MakeObject<Rectangle>(361.246, 727.908, 370.081, 735.107, true));
        caretAnnotation->set_Flags(AnnotationFlags::Print);
        caretAnnotation->set_Subject(u"Inserted text 2");
        caretAnnotation->set_Title(u"Aspose User");
        caretAnnotation->set_Color(Color::get_Blue());
        caretAnnotation->set_Popup(MakeObject<PopupAnnotation>(
            page,
            MakeObject<Rectangle>(310, 713, 410, 730, true)));

        auto strikeoutAnnotation = MakeObject<StrikeOutAnnotation>(
            page,
            MakeObject<Rectangle>(318.407, 727.826, 368.916, 740.098, true));
        strikeoutAnnotation->set_Color(Color::get_Blue());
        strikeoutAnnotation->set_QuadPoints(MakeArray<SharedPtr<Point>>({
                MakeObject<Point>(321.66, 739.416),
                MakeObject<Point>(365.664, 739.416),
                MakeObject<Point>(321.66, 728.508),
                MakeObject<Point>(365.664, 728.508)
            }));
        strikeoutAnnotation->set_Subject(u"Cross-out");
        strikeoutAnnotation->set_InReplyTo(caretAnnotation);
        strikeoutAnnotation->set_ReplyType(ReplyType::Group);

        page->get_Annotations()->Add(caretAnnotation);
        page->get_Annotations()->Add(strikeoutAnnotation);

        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Markup
```

## Получение сгруппированных разметок замены

Проверьте аннотации зачеркивания на первой странице и выводите прямоугольник только в том случае, если аннотация имеет цель InReplyTo и тип ответа «Группа».

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Отфильтруйте аннотации по [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) и приведите зачеркивания к [StrikeOutAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/strikeoutannotation/).
1. Проверьте свойства ответов [MarkupAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/markupannotation/) и выведите соответствующие прямоугольники.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/ReplyType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/StrikeOutAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

void ReplaceAnnotationsGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    for (auto& annot : page->get_Annotations()) {
        if (annot->get_AnnotationType() == AnnotationType::StrikeOut) {
            auto sa = ExplicitCast<StrikeOutAnnotation>(annot);
            if (sa->get_InReplyTo() != nullptr && sa->get_ReplyType() == ReplyType::Group) {
                std::cout << "Replace annotation rect: " << sa->get_Rect()->ToString() << std::endl;
            }
        }
    }
}

} // namespace WorkingWithAnnotations::Markup
```

## Удаление аннотаций зачеркивания

Сбор и удаление всех зачёркнутых аннотаций на первой странице. Данная функция не ограничивает удаление сгруппированными замещающими разметками и явно не удаляет символы «стрелки».

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Последовательно пройтись по коллекции [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) первой страницы и отфильтровать по [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Собрать соответствующие аннотации перед внесением изменений в коллекцию.
1. Удалите каждую собранную аннотацию с помощью [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/StrikeOutAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

    void ReplaceAnnotationsDelete(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto page = document->get_Pages()->idx_get(1);

        std::vector<SharedPtr<StrikeOutAnnotation>> replaceAnnotations;
        for (auto& annot : page->get_Annotations()) {
            if (annot->get_AnnotationType() == AnnotationType::StrikeOut) {
                replaceAnnotations.push_back(ExplicitCast<StrikeOutAnnotation>(annot));
            }
        }
        for (auto& annot : replaceAnnotations) {
            page->get_Annotations()->Delete(annot);
        }
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Markup
```

## Добавление текстовых аннотаций

Создание текстовой аннотации на странице 1 с настройкой её заголовка, темы, содержания, флагов, цвета, значка, состояния «открыто», всплывающего окна и сохранением обновлённого документа PDF. Текст примечания сохраняется дословно в соответствии с предоставленным примером.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите первый [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) и создайте [TextAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/textannotation/) с указанными координатами.
1. Настройте свойства аннотации, показанные в примере.
1. Добавьте её через [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PopupAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/TextAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/TextIcon.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

void TextAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textAnnotation = MakeObject<TextAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(299.988, 613.664, 428.708, 680.769, true));
    textAnnotation->set_Title(u"Aspose User");
    textAnnotation->set_Subject(u"Sticky Note");
    textAnnotation->set_Contents(u"This is a text annotation added by Aspose.PDF for Java");
    textAnnotation->set_Flags(AnnotationFlags::Print);
    textAnnotation->set_Color(Color::get_Blue());
    textAnnotation->set_Icon(TextIcon::Help);

    auto popup = MakeObject<PopupAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(428.708, 613.664, 528.708, 713.664, true));
    popup->set_Open(true);
    textAnnotation->set_Popup(popup);

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(textAnnotation, false);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Markup
```

## Получение текстовых аннотаций

Поиск текстовых аннотаций на первой странице и печать их ограничивающих прямоугольников.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Последовательно пройтись по коллекции первой страницы [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Отфильтровать аннотации с помощью [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Прочитайте соответствующие [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) прямоугольники и вывести их на печать.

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

namespace WorkingWithAnnotationsExamples::Markup {

    void TextAnnotationGet(System::String inputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
            if (annotation->get_AnnotationType() == AnnotationType::Text) {
                std::cout << annotation->get_Rect()->ToString() << std::endl;
            }
        }
    }

} // namespace WorkingWithAnnotations::Markup
```

## Удаление текстовых аннотаций

Соберите текстовые аннотации на первой странице, затем удалите собранные объекты. Коллекция не изменяется во время перебора.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Последовательно пройтись по коллекции [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) первой страницы и отфильтровать по [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Собрать соответствующие аннотации перед внесением изменений в коллекцию.
1. Удалите каждую собранную аннотацию с помощью [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

namespace WorkingWithAnnotationsExamples::Markup {

void TextAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Text) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Markup
```
