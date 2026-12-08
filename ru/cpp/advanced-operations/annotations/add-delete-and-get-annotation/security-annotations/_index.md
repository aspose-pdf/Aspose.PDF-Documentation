---
title: "Аннотации безопасности в C++"
linktitle: "Аннотации безопасности"
type: docs
weight: 75
url: /ru/cpp/security-annotations/
description: "Отметьте текстовые и графические области для редактирования и примените существующие аннотации редактирования в файлах PDF, используя Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Отметьте содержимое PDF и примените редактирование в C++"
Abstract: "Узнайте, как отметить совпадающий текст и выбранную область изображения для редактирования с помощью Aspose.PDF for C++. Отдельные примеры различают сохранение маркеров редактирования и вызов Redact() для применения существующих редактирований на первой странице."
---

Редактирование состоит из двух этапов: маркировка содержимого и применение редактирования. MarkTextRedaction и RedactArea сохраняют аннотации редактирования без вызова Redact(). ApplyRedaction применяет существующие редактирования на первой странице.

MarkTextRedaction ищет на всех страницах, тогда как ApplyRedaction обрабатывает только первую страницу. Применение редактирований на других страницах требует расширения этой итерации.

Фрагменты сохраняют пространства имён и включаемые файлы примера. Они предполагают, что SDK Aspose.PDF for C++ настроен. Функции, открывающие существующий PDF, обычно используют его первую страницу; предоставьте PDF, содержащий ожидаемый текст, аннотации или медиа‑ресурсы. Координаты берутся из предоставленных фикстур и должны быть скорректированы для других документов.

## Применение существующих аннотаций цензурирования

Соберите аннотации редактирования на странице 1 и примените каждую из них перед сохранением. Помеченный контент удаляется при вызове Redact().

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Отфильтруйте аннотации первой страницы по [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).
1. Соберите совпадения как объекты [RedactionAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/redactionannotation/).
1. Вызовите [Redact()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/redactionannotation/redact/) для каждой собранной аннотации.
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/RedactionAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Security {

void ApplyRedaction(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<RedactionAnnotation>> redactionAnnotations;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Redaction) {
            redactionAnnotations.push_back(ExplicitCast<RedactionAnnotation>(annotation));
        }
    }
    for (auto redactionAnnotation : redactionAnnotations) {
        redactionAnnotation->Redact();
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Security
```

## Отметить совпадающий текст для цензурирования

Поиск по всем страницам с регулярным выражением, заданным параметром searchTerm. Добавить аннотации цензурирования с повторяющимся наложением REDACTED; эта функция не применяет их.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) с параметром searchTerm и включить регулярные выражения с помощью [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/).
1. Выполнить поиск по страницам документа и получить прямоугольники совпадающего текста.
1. Создайте [RedactionAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/redactionannotation/) для каждого совпадения и настроить его наложение и цвета.
1. Добавьте аннотации с помощью [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/RedactionAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Security {

void MarkTextRedaction(System::String inputFile, System::String outputFile, System::String searchTerm)
{
    auto document = MakeObject<Document>(inputFile);
    auto textFragmentAbsorber = MakeObject<TextFragmentAbsorber>(searchTerm);
    auto textSearchOptions = MakeObject<TextSearchOptions>(true);
    textFragmentAbsorber->set_TextSearchOptions(textSearchOptions);
    document->get_Pages()->Accept(textFragmentAbsorber);

    for (auto textFragment : textFragmentAbsorber->get_TextFragments()) {
        auto page = textFragment->get_Page();
        auto redactionAnnotation = MakeObject<RedactionAnnotation>(page, textFragment->get_Rectangle());
        redactionAnnotation->set_FillColor(Color::get_Gray());
        redactionAnnotation->set_BorderColor(Color::get_Red());
        redactionAnnotation->set_Color(Color::get_White());
        redactionAnnotation->set_OverlayText(u"REDACTED");
        redactionAnnotation->set_TextAlignment(HorizontalAlignment::Center);
        redactionAnnotation->set_Repeat(true);
        page->get_Annotations()->Add(redactionAnnotation, true);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Security
```

## Отметьте область изображения для редактирования

Найдите второе размещение изображения на странице 1 и отметьте его прямоугольник для редактирования. Должно быть как минимум два размещения изображения. Несмотря на название, эта функция не вызывает Redact().

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Перейдите к первой странице с [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Получите второй прямоугольник [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/).
1. Создайте и настройте [RedactionAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/redactionannotation/).
1. Добавьте его через [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/RedactionAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Security {

void RedactArea(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto imagePlacementAbsorber = MakeObject<ImagePlacementAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    page->Accept(imagePlacementAbsorber);

    auto targetRect = imagePlacementAbsorber->get_ImagePlacements()->idx_get(2)->get_Rectangle();
    auto redactionAnnotation = MakeObject<RedactionAnnotation>(page, targetRect);
    redactionAnnotation->set_FillColor(Color::get_Gray());
    redactionAnnotation->set_BorderColor(Color::get_Red());
    redactionAnnotation->set_Color(Color::get_White());
    redactionAnnotation->set_OverlayText(u"REDACTED");
    redactionAnnotation->set_TextAlignment(HorizontalAlignment::Center);
    redactionAnnotation->set_Repeat(true);

    page->get_Annotations()->Add(redactionAnnotation, true);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Security
```
