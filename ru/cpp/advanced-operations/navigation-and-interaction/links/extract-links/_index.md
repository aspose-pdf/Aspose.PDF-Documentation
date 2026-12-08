---
title: "Извлечение ссылок PDF в C++"
linktitle: "Извлечение ссылок"
type: docs
weight: 30
url: /ru/cpp/extract-links/
description: "Прочитать расположения аннотаций ссылок и извлечь URI веб‑назначений с первой страницы PDF, используя Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Прочитать прямоугольники ссылок PDF и веб‑назначения в C++"
Abstract: "Проанализировать объекты LinkAnnotation на первой странице с Aspose.PDF for C++. Один пример выводит расположения ссылок, в то время как другой фильтрует объекты GoToURIAction и выводит их веб‑назначения."
---

Эти примеры только для чтения анализируют первую страницу и выводят результаты. Они не сканируют все страницы и не сохраняют изменённый PDF.

Настройте SDK Aspose.PDF for C++ перед запуском этих примеров. Фрагменты сохраняют исходные включения, параметры функций, координаты и настройки действий, при этом заголовок запускателя проекта опущен.

## Чтение расположений аннотаций ссылок

Проверить страницу 1 и вывести индекс страницы и прямоугольник каждой аннотации ссылки. Этот пример не извлекает видимый текст ссылки.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Пройти по первой странице [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Отфильтровать по [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) и привести совпадающие объекты к типу [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/).
1. Выведите индекс страницы и прямоугольник из каждого [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractLinkAnnotation(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link && System::ExplicitCast<LinkAnnotation>(annotation)) {
            auto linkAnnotation = System::ExplicitCast<LinkAnnotation>(annotation);
            std::cout << "Page: " << linkAnnotation->get_PageIndex()
            << ", location: " << linkAnnotation->get_Rect()->ToString() << std::endl;
        }
    }
}
```

## Извлечение веб‑назначений

Проверьте ссылки на странице 1 и распечатайте только те, чье действие — GoToURIAction, включая каждый URI и индекс страницы.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Фильтруйте первые страницы [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) на [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/) объекты.
1. Проверьте и преобразуйте действие в [GoToURIAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/).
1. Распечатайте URI из [get_URI()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/get_uri/) и индекс страницы ссылки.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToURIAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractHyperlinks(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link && System::ExplicitCast<LinkAnnotation>(annotation)) {
            auto linkAnnotation = System::ExplicitCast<LinkAnnotation>(annotation);
            if (System::ExplicitCast<GoToURIAction>(linkAnnotation->get_Action())) {
                auto action = System::ExplicitCast<GoToURIAction>(linkAnnotation->get_Action());
                std::cout << "Page " << linkAnnotation->get_PageIndex() << ", URI:" << action->get_URI() << std::endl;
            }
        }
    }
}
```
