---
title: "Импорт и экспорт аннотаций в C++"
linktitle: "Импорт и экспорт аннотаций"
type: docs
weight: 80
url: /ru/cpp/import-export-annotations/
description: "Скопировать аннотации с первой страницы исходного PDF в новый документ PDF, используя Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Перенести аннотации PDF между документами в C++"
Abstract: "Узнайте, как скопировать аннотации с первой страницы существующего PDF в новый документ PDF с помощью Aspose.PDF for C++. Пример создаёт страницу назначения, добавляет каждую исходную аннотацию с помощью AnnotationCollection::Add и сохраняет результат."
---

Aspose.PDF for C++ позволяет переносить аннотации между документами PDF через коллекцию аннотаций страницы. Следующий пример копирует аннотации с первой страницы существующего PDF на страницу в новом документе.

## Копирование аннотаций из одного PDF в другой

Функция ImportExport принимает путь к исходному PDF и путь к выходному PDF. Она создаёт пустую страницу назначения и копирует исходные аннотации с помощью Add(annot, true). Аргумент true указывает, что аннотация должна быть скопирована, а не перемещена.

Этот пример переносит только аннотации. Текст исходной страницы, изображения и другое содержимое страницы не копируются. Входной PDF должен содержать как минимум одну страницу.

1. Откройте исходный PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте целевой [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Добавьте [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) в документ назначения с помощью [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Получите первую исходную страницу через [PageCollection::idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/idx_get/).
1. Переберите коллекцию исходных страниц [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Скопируйте каждую аннотацию на страницу назначения с помощью [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/), передавая true в качестве аргумента isCopy.
1. Сохраните пункт назначения PDF с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::ImportExport {

    void ImportExport(System::String inputFile, System::String outputFile)
    {
        auto sourceDocument = MakeObject<Document>(inputFile);
        auto destinationDocument = MakeObject<Document>();
        auto page = destinationDocument->get_Pages()->Add();
        for (auto& annot : sourceDocument->get_Pages()->idx_get(1)->get_Annotations()) {
            page->get_Annotations()->Add(annot, true);
        }
        destinationDocument->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::ImportExport
```
