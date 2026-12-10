---
title: "Аннотации в C++"
linktitle: "Текстовые аннотации"
type: docs
weight: 10
url: /ru/cpp/text-based-annotations/
description: "Создание, просмотр и удаление аннотаций свободного текста, выделения, зачёркивания, волнистого подчёркивания и подчёркивания в файлах PDF с использованием Aspose.PDF for C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Создание и извлечение PDF разметки текста в C++"
Abstract: "Создание, просмотр и удаление аннотаций свободного текста, выделения, зачёркивания, волнистого подчёркивания и подчёркивания с помощью Aspose.PDF for C++. Дополнительные примеры демонстрируют установку квадрилатералов подчёркивания, извлечение помеченного текста и фрагментов, фильтрацию подчёркиваний по заголовку, а также упрощение подчёркивания в содержимое страницы."
---

В примерах рассматриваются аннотации свободного текста и разметка текста на первой странице PDF, включая квадрилатералы подчёркивания, извлечение помеченного текста, фильтрацию по заголовку автора и упрощение.

Фрагменты сохраняют пространства имен и подключаемые файлы из примеров. Предполагается, что Aspose.PDF for C++ SDK уже настроен. Функции, открывающие существующий PDF, как правило, используют его первую страницу; передайте PDF, содержащий ожидаемый текст, аннотации или мультимедийные ресурсы. Координаты берутся из предоставленных тестовых данных и должны быть скорректированы для других документов.

## Добавление аннотаций свободного текста

Создание аннотации свободного текста на странице 1, настройка её заголовка и цвета, а также сохранение обновлённого PDF. В данном примере настраивается внешний вид аннотации и её заголовок, но не задаётся содержимое (Contents).

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите первый [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) и создайте [FreeTextAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/freetextannotation/) с указанными координатами.
1. Настройте свойства аннотации, показанные в примере.
1. Добавьте её через [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/FreeTextAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

    void FreeTextAnnotationAdd(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto freeTextAnnotation = MakeObject<FreeTextAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(299, 713, 308, 720, true),
            MakeObject<DefaultAppearance>());
        freeTextAnnotation->set_Title(u"Aspose User");
        freeTextAnnotation->set_Color(Color::get_LightGreen());

        document->get_Pages()->idx_get(1)->get_Annotations()->Add(freeTextAnnotation);
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Text
```

## Получение аннотаций с произвольным текстом

Найти аннотации с произвольным текстом на первой странице и вывести их ограничивающие прямоугольники.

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

namespace WorkingWithAnnotationsExamples::Text {

void FreeTextAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::FreeText) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Text
```

## Удаление аннотаций с произвольным текстом

Собрать аннотации с произвольным текстом на первой странице, затем удалить собранные объекты. Коллекция не изменяется в процессе перебора.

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

namespace WorkingWithAnnotationsExamples::Text {

void FreeTextAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::FreeText) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Добавление аннотаций-выделений

Создать аннотацию-выделение на странице 1 и сохранить обновлённый PDF.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите первый [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) и создайте [HighlightAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/highlightannotation/) с указанными координатами.
1. Настройте свойства аннотации, показанные в примере.
1. Добавьте её через [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/HighlightAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextHighlightAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto highlightAnnotation = MakeObject<HighlightAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(300, 750, 320, 770, true));

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(highlightAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Получение аннотаций-выделений

Найти выделенные аннотации на первой странице и напечатать их ограничивающие прямоугольники.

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

namespace WorkingWithAnnotationsExamples::Text {

void TextHighlightAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Highlight) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Text
```

## Удаление выделенных аннотаций

Собрать выделенные аннотации на первой странице, затем удалить собранные объекты. Коллекция не изменяется во время перебора.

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

namespace WorkingWithAnnotationsExamples::Text {

void TextHighlightAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Highlight) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Добавление волнистых аннотаций

Создать волнистую аннотацию на странице 1, настроить её заголовок, цвет и сохранить обновлённый PDF.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите первый [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) и создайте [SquigglyAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/squigglyannotation/) с указанными координатами.
1. Настройте свойства аннотации, показанные в примере.
1. Добавьте её через [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/SquigglyAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextSquigglyAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto squigglyAnnotation = MakeObject<SquigglyAnnotation>(
            page,
            MakeObject<Rectangle>(67, 317, 261, 459, true));
    squigglyAnnotation->set_Title(u"John Smith");
    squigglyAnnotation->set_Color(Color::get_Blue());

    page->get_Annotations()->Add(squigglyAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Получение волнистых аннотаций

Найти волнистые аннотации на первой странице и напечатать их ограничивающие прямоугольники.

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

namespace WorkingWithAnnotationsExamples::Text {

void TextSquigglyAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Squiggly) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Text
```

## Удаление волнистых аннотаций

Собрать волнистые аннотации на первой странице, затем удалить собранные объекты. Коллекция не изменяется в процессе перечисления.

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

namespace WorkingWithAnnotationsExamples::Text {

void TextSquigglyAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Squiggly) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Добавление аннотаций с перечеркиванием

Создать аннотацию с перечеркиванием на странице 1, настроить ее заголовок, тему, флаги, цвет и сохранить обновленный PDF.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите первый [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) и создайте [StrikeOutAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/strikeoutannotation/) с указанными координатами.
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
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/StrikeOutAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextStrikeoutAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto strikeoutAnnotation = MakeObject<StrikeOutAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(299.988, 713.664, 308.708, 720.769, true));
    strikeoutAnnotation->set_Title(u"Aspose User");
    strikeoutAnnotation->set_Subject(u"Inserted text 1");
    strikeoutAnnotation->set_Flags(AnnotationFlags::Print);
    strikeoutAnnotation->set_Color(Color::get_Blue());

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(strikeoutAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Получение аннотаций с перечеркиванием

Найти аннотации с перечеркиванием на первой странице и вывести их ограничивающие прямоугольники.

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

namespace WorkingWithAnnotationsExamples::Text {

void TextStrikeoutAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::StrikeOut) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Text
```

## Удаление аннотаций зачеркивания

Собрать аннотации с перечеркиванием на первой странице, затем удалить собранные объекты. Коллекция не изменяется в процессе перечисления.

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

namespace WorkingWithAnnotationsExamples::Text {

void TextStrikeoutAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::StrikeOut) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Добавление аннотаций подчеркивания

Создать аннотацию подчеркивания на странице 1, настроить её заголовок, тему, метки и цвет, затем сохранить обновленный PDF.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите первый [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) и создайте [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/) с указанными координатами.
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
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto underlineAnnotation = MakeObject<UnderlineAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(299.988, 713.664, 308.708, 720.769, true));
    underlineAnnotation->set_Title(u"Aspose User");
    underlineAnnotation->set_Subject(u"Inserted Underline 1");
    underlineAnnotation->set_Flags(AnnotationFlags::Print);
    underlineAnnotation->set_Color(Color::get_Blue());

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(underlineAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Получение аннотаций подчеркивания

Найти аннотации подчеркивания на первой странице и вывести их ограничительные прямоугольники.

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

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Underline) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Text
```

## Удаление аннотаций подчеркивания

Собрать аннотации подчеркивания на первой странице, а затем удалить собранные объекты. Коллекция не изменяется во время перечисления.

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

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Underline) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Удаление подчёркиваний по заголовку

Собирать и удалять только подчёркнутые аннотации, заголовок которых равен «Aspose User».

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Фильтровать по [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) и приводить совпадения к типу [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/).
1. Проверьте заголовок [MarkupAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/markupannotation/) и собрать соответствующие подчёркнутые аннотации.
1. Удалите собранные аннотации с помощью [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineByTitleDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<UnderlineAnnotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Underline) {
            auto ua = ExplicitCast<UnderlineAnnotation>(annotation);
            if (ua->get_Title() == u"Aspose User") {
                toDelete.push_back(ua);
            }
        }
    }
    for (auto ua : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(ua);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Добавление и объединение подчёркиваний

Создать синее подчёркивание и объединить его с содержимым страницы. После объединения оно больше не будет редактируемой подчёркнутой аннотацией.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте и настроить [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/).
1. Добавьте её с помощью [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Вызов [Annotation::Flatten()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/flatten/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineFlattenAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto underlineAnnotation = MakeObject<UnderlineAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(299.988, 713.664, 308.708, 720.769, true));
    underlineAnnotation->set_Title(u"Aspose User");
    underlineAnnotation->set_Subject(u"Inserted Underline to Flatten");
    underlineAnnotation->set_Flags(AnnotationFlags::Print);
    underlineAnnotation->set_Color(Color::get_Blue());

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(underlineAnnotation);
    underlineAnnotation->Flatten();

    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```

## Получение подчёркнутых фрагментов текста

Получить фрагменты текста, покрытые аннотациями-подчеркиваниями на странице 1, и распечатать каждый фрагмент текста.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Приведите соответствующие аннотации к типу [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/).
1. Вызов [GetMarkedTextFragments()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/textmarkupannotation/getmarkedtextfragments/) и чтение каждого [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

    void TextUnderlineMarkedFragmentsGet(System::String inputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
            if (annotation->get_AnnotationType() == AnnotationType::Underline) {
                auto ua = ExplicitCast<UnderlineAnnotation>(annotation);
                for (auto fragment : ua->GetMarkedTextFragments()) {
                    std::cout << "Fragment text: " << fragment->get_Text() << std::endl;
                }
            }
        }
    }

} // namespace WorkingWithAnnotations::Text
```

## Получение подчёркнутого текста

Отфильтровать аннотации-подчеркивания на странице 1 и распечатать текст, покрытый каждой аннотацией.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Фильтрация по [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) и приведение к [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/) каждого найденного совпадения.
1. Вызов [GetMarkedText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/textmarkupannotation/getmarkedtext/) и печать возвращаемого текста.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineMarkedTextGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Underline) {
            auto ua = ExplicitCast<UnderlineAnnotation>(annotation);
            std::cout << "Marked text: " << ua->GetMarkedText() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Text
```

## Добавление подчеркивания квадратными точками

Создание синего подчеркивания, пригодного для печати, с явным заданием четырех квадратных точек на основе прямоугольника аннотации.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создание [UnderlineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/underlineannotation/) и настройка его заголовка, темы, флага печати и цвета.
1. Установка четырехугольника через [TextMarkupAnnotation::set_QuadPoints()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/textmarkupannotation/set_quadpoints/).
1. Добавьте объекты аннотаций с помощью [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/UnderlineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Text {

void TextUnderlineWithQuadPointsAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto rect = MakeObject<Rectangle>(299.988, 713.664, 308.708, 720.769, true);
    auto underlineAnnotation = MakeObject<UnderlineAnnotation>(
            document->get_Pages()->idx_get(1), rect);
    underlineAnnotation->set_Title(u"Aspose User");
    underlineAnnotation->set_Subject(u"Inserted Underline with Quad Points");
    underlineAnnotation->set_Flags(AnnotationFlags::Print);
    underlineAnnotation->set_Color(Color::get_Blue());
    underlineAnnotation->set_QuadPoints(MakeArray<SharedPtr<Point>>({
            MakeObject<Point>(rect->get_LLX(), rect->get_LLY()),
            MakeObject<Point>(rect->get_URX(), rect->get_LLY()),
            MakeObject<Point>(rect->get_URX(), rect->get_URY()),
            MakeObject<Point>(rect->get_LLX(), rect->get_URY())
    }));

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(underlineAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Text
```
