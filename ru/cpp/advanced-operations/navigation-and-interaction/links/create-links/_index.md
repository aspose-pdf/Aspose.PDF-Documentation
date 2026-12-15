---
title: "Создание ссылок в PDF на C++"
linktitle: "Создание ссылок"
type: docs
weight: 10
url: /ru/cpp/create-links/
description: "Создание внутренних ссылок страниц, удалённых PDF-ссылок, веб-ссылок и ссылок на запуск файлов с использованием Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Добавление PDF-ссылок с действиями страницы, URI и запуска в C++"
Abstract: "Создание объектов LinkAnnotation и присвоение GoToAction, GoToRemoteAction, GoToURIAction или LaunchAction с помощью Aspose.PDF for C++. В примерах ссылки размещаются на первой странице, а также настраиваются цвета и стили выделенной границы."
---

Каждый пример создаёт аннотацию ссылки на странице 1. Входной PDF должен содержать как минимум одну страницу. Внутренние ссылки целенаправленно переходят на страницу 4, если она доступна, иначе — на последнюю страницу; внешние цели и URL сохраняются из предоставленного источника.

Настройте Aspose.PDF for C++ SDK и создайте выходную директорию перед запуском примеров, сохраняющих файл. Фрагменты сохраняют подключенные исходные файлы, параметры функций, координаты и настройки действий, при этом заголовок редактора проекта опущен.

## Создание внутренней ссылки страницы

Добавьте на страницу 1 зелёную ссылку с пунктирной рамкой шириной 5. Назначение ссылки — страница 4, если она доступна, иначе — последняя страница.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/) на странице 1 с образцом прямоугольника.
1. Настройте его [Border](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/border/), [Dash](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/dash/) и цвет.
1. Назначьте [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/), ориентированный на страницу 4 или последнюю доступную страницу.
1. Добавьте её с помощью [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Создание удалённой PDF-ссылки

Создайте зелёную ссылку, действие GoToRemoteAction которой направляет на страницу 1 файла, имя которого указано в inputFile. Исходный код намеренно повторно использует путь ввода в качестве внешней цели.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/) на странице 1.
1. Установите его цвет и назначьте [GoToRemoteAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoremoteaction/), используя inputFile и страницу 1.
1. Добавьте её с помощью [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

Добавить зеленую ссылку на странице 1, указывающую на https://docs.aspose.com/pdf/cpp/.. Исходный URL сохраняется.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/) с примерным прямоугольником.
1. Назначьте [GoToURIAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/) с исходным URL.
1. Добавьте её через [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Создание ссылки запуска файла

Добавить зеленую пунктирную ссылку на странице 1, используя LaunchAction с inputFile в качестве цели запуска. Активация зависит от PDF просматривателя.

1. Откройте входной файл PDF с помощью [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/) и настройте его [Border](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/border/) и цвет.
1. Назначьте [LaunchAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/launchaction/) с путём к документу и входному файлу.
1. Добавьте ссылку с [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
