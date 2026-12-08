---
title: "Создание ссылок PDF в C++"
linktitle: "Создание ссылок"
type: docs
weight: 10
url: /ru/cpp/create-links/
description: "Создать внутренние ссылки на страницы, удалённые ссылки PDF, веб‑ссылки и ссылки запуска файлов с использованием Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Добавить ссылки PDF с действиями Page, URI и Launch в C++"
Abstract: "Создать объекты LinkAnnotation и назначить GoToAction, GoToRemoteAction, GoToURIAction или LaunchAction с Aspose.PDF for C++. Примеры размещают ссылки на первой странице и настраивают цвета и выбранные стили границы."
---

Каждый пример создаёт аннотацию ссылки на странице 1. Входной PDF должен содержать хотя бы одну страницу. Внутренняя ссылка указывает на страницу 4, если она доступна, иначе на последнюю страницу; внешние цели и URL сохраняются из предоставленного источника.

Настройте SDK Aspose.PDF for C++ и создайте выходной каталог перед запуском примеров, сохраняющих файл. Фрагменты кода сохраняют исходные include‑ы, параметры функций, координаты и настройки действий, при этом заголовок запускателя проекта опущен.

## Создание внутренней ссылки на страницу

Добавить зеленую ссылку на странице 1 с пунктирной рамкой толщиной 5. Ее назначение — страница 4, если доступна, иначе последняя страница.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/) на странице 1 с образцом прямоугольника.
1. Настройте его [Border](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/border/), [Dash](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/dash/) и цвет.
1. Назначить [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/), ориентированный на страницу 4 или последнюю доступную страницу.
1. Добавьте его с помощью [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Dash.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void CreateLinkAnnotationGoToAction(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);

    auto link = MakeObject<LinkAnnotation>(page, MakeObject<Rectangle>(10, 580, 120, 600, true));
    auto border = MakeObject<Border>(link);
    border->set_Width(5);
    border->set_Dash(MakeObject<Dash>(1, 1));
    link->set_Border(border);
    link->set_Color(Color::get_Green());
    if (document->get_Pages()->get_Count() >= 4) {
        link->set_Action(MakeObject<GoToAction>(document->get_Pages()->idx_get(4)));
    } else {
        link->set_Action(MakeObject<GoToAction>(document->get_Pages()->idx_get(document->get_Pages()->get_Count())));
    }
    page->get_Annotations()->Add(link);
    document->Save(outputFile);
}
```

## Создание удалённой ссылки PDF

Создать зеленую ссылку, чей GoToRemoteAction указывает на страницу 1 файла с именем inputFile. Источник намеренно повторно использует путь ввода как внешнюю цель.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/) на странице 1.
1. Установите его цвет и назначить [GoToRemoteAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoremoteaction/), используя inputFile и страницу 1.
1. Добавьте его с помощью [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToRemoteAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void CreateLinkAnnotationGoToRemoteAction(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);

    auto link = MakeObject<LinkAnnotation>(page, MakeObject<Rectangle>(10, 580, 120, 600, true));
    link->set_Color(Color::get_Green());
    link->set_Action(MakeObject<GoToRemoteAction>(inputFile, 1));
    page->get_Annotations()->Add(link);
    document->Save(outputFile);
}
```

## Создание веб-ссылки

Добавьте зеленую ссылку на странице 1, указывающую на https://docs.aspose.com/pdf/cpp/.. Исходный URL сохраняется.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/) с образцом прямоугольника.
1. Назначьте [GoToURIAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/) с исходным URL.
1. Добавьте его через [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToURIAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void CreateLinkAnnotationGoToUriAction(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);

    auto link = MakeObject<LinkAnnotation>(page, MakeObject<Rectangle>(10, 580, 120, 600, true));
    link->set_Color(Color::get_Green());
    link->set_Action(MakeObject<GoToURIAction>(u"https://docs.aspose.com/pdf/python"));
    page->get_Annotations()->Add(link);
    document->Save(outputFile);
}
```

## Создание ссылки для запуска файла

Добавьте зеленую пунктирную ссылку на страницу 1 с помощью LaunchAction, где inputFile является целевым объектом запуска. Активация зависит от PDF просмотра.

1. Откройте входной PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/) и настройте его [Border](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/border/) и цвет.
1. Привяжите к документу [LaunchAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/launchaction/) с путем к файлу.
1. Добавьте ссылку с [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Dash.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/LaunchAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void CreateLinkAnnotationLaunchAction(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);

    auto link = MakeObject<LinkAnnotation>(page, MakeObject<Rectangle>(10, 580, 120, 600, true));
    auto border = MakeObject<Border>(link);
    border->set_Width(5);
    border->set_Dash(MakeObject<Dash>(1, 1));
    link->set_Border(border);
    link->set_Color(Color::get_Green());
    link->set_Action(MakeObject<LaunchAction>(document, inputFile));
    page->get_Annotations()->Add(link);
    document->Save(outputFile);
}
```
