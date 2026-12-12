---
title: "Импорт и экспорт аннотаций на C++"
linktitle: "Импорт и экспорт аннотаций"
type: docs
weight: 80
url: /ru/cpp/import-export-annotations/
description: "Копирование аннотаций с первой страницы исходного документа PDF в новый документ PDF с использованием Aspose.PDF for C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Перенос аннотаций PDF между документами на C++"
Abstract: "Узнайте, как скопировать аннотации с первой страницы существующего документа PDF в новый документ PDF с помощью Aspose.PDF for C++. В примере создается целевая страница, после чего каждая аннотация исходного документа добавляется с помощью AnnotationCollection::Add, и результат сохраняется."
---

Aspose.PDF for C++ позволяет переносить аннотации между документами PDF через коллекцию Annotations страницы. В следующем примере показано, как скопировать аннотации с первой страницы существующего документа PDF на страницу нового документа.

## Копирование аннотаций из одного документа PDF в другой

Функция ImportExport принимает путь к исходному документу PDF и путь к выходному документу PDF. Она создает пустую целевую страницу и копирует аннотации из исходного документа, используя Add(annot, true). Аргумент true указывает, что аннотация должна быть скопирована, а не перемещена.

В данном примере копируются только аннотации. Текст, изображения и иной контент исходной страницы не копируются. Входной документ PDF должен содержать как минимум одну страницу.

1. Откройте исходный PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте целевой [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Добавьте [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) в целевой документ с помощью [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Получите первую страницу источника через [PageCollection::idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/idx_get/).
1. Выполните перебор коллекции [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) страницы источника.
1. Скопируйте каждую аннотацию на целевую страницу с помощью [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/), передав true в качестве аргумента isCopy.
1. Сохраните целевой PDF с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
