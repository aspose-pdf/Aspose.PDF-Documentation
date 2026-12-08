---
title: "аннотации водяного знака в C++"
linktitle: "аннотации водяного знака"
type: docs
weight: 70
url: /ru/cpp/watermark-annotations/
description: "Добавить текстовую аннотацию водяного знака, проверить её прямоугольник и удалить аннотации водяного знака со страницы PDF, используя Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Создавать и управлять текстовыми аннотациями водяного знака в C++"
Abstract: "Добавить многострочную текстовую аннотацию водяного знака с Aspose.PDF for C++ и настроить её шрифт, размер, цвет и непрозрачность. В примерах также читаются прямоугольники аннотаций водяного знака и удаляются аннотации водяного знака с первой страницы."
---

Создать аннотацию водяного знака, содержащую три строки текста, проверить прямоугольники водяного знака или удалить аннотации водяного знака с первой страницы. В примере создания используется шрифт Arial размером 25 пунктов, с синим текстом и непрозрачностью 0.5.

Фрагменты сохраняют пространства имён и включаемые файлы примера. Они предполагают, что SDK Aspose.PDF for C++ настроен. Функции, открывающие существующий PDF, обычно используют его первую страницу; предоставьте PDF, содержащий ожидаемый текст, аннотации или медиа‑ресурсы. Координаты берутся из предоставленных фикстур и должны быть скорректированы для других документов.

## Добавление аннотации водяного знака

Разместить трехстрочный синий водяной знак на странице 1, используя Arial размером 25 пунктов и непрозрачность 0.5.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [WatermarkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/watermarkannotation/) с целевым прямоугольником.
1. Добавьте его с [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Настройте [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) шрифтом, размером и цветом.
1. Установите непрозрачность и предоставьте строки текста с [SetTextAndState()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/watermarkannotation/settextandstate/).
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WatermarkAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Watermark {

void WatermarkAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);

    auto watermarkAnnotation = MakeObject<WatermarkAnnotation>(
            page,
            MakeObject<Rectangle>(100, 100, 400, 200, true));

    page->get_Annotations()->Add(watermarkAnnotation);

    auto textState = MakeObject<TextState>();
    textState->set_ForegroundColor(Color::get_Blue());
    textState->set_FontSize(25);
    textState->set_Font(FontRepository::FindFont(u"Arial"));

    watermarkAnnotation->set_Opacity(0.5);
    watermarkAnnotation->SetTextAndState(MakeArray<String>({u"HELLO", u"Line 1", u"Line 2"}), textState);

    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Watermark
```

## Получение аннотаций водяного знака

Найти аннотации водяного знака на первой странице и вывести их ограничивающие прямоугольники.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Итерировать коллекцию [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) первой страницы.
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

namespace WorkingWithAnnotationsExamples::Watermark {

void WatermarkGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto a : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (a->get_AnnotationType() == AnnotationType::Watermark) {
            std::cout << a->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Watermark
```

## Удаление аннотаций водяного знака

Собрать аннотации водяного знака на первой странице, затем удалить собранные объекты. Коллекция не изменяется во время перечисления.

1. Откройте ввод PDF с [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Пройдите по первой странице коллекции [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) и отфильтруйте по [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Соберите соответствующие аннотации перед изменением коллекции.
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

namespace WorkingWithAnnotationsExamples::Watermark {

void WatermarkDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto a : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (a->get_AnnotationType() == AnnotationType::Watermark) {
            toDelete.push_back(a);
        }
    }
    for (auto a : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(a);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Watermark
```
