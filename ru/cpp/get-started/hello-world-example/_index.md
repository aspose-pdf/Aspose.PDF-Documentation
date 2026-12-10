---
title: "Создание приветственного сообщения Hello World PDF на C++"
linktitle: "Пример «Hello World»"
type: docs
weight: 20
url: /ru/cpp/hello-world-example/
description: "Изучите, как создать PDF на C++ с помощью Aspose.PDF, добавить стилизованное приветственное сообщение Hello, world! в точных координатах и сохранить документ."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Пошаговое руководство по C++ PDF Пример текста"
Abstract: "Создайте PDF-страницу и добавьте стилизованную TextFragment в явные координаты с Aspose.PDF for C++. Пример применяет шрифт Times New Roman, размер 12 пунктов, желтый текст и синий фон перед сохранением документа."
---

Это руководство показывает, как создать PDF-документ на C++ с Aspose.PDF for C++. Полный пример создает страницу, добавляет текст "Привет, мир!" в координатах (100, 600), применяет шрифт Times New Roman с размером 12 пунктов и сохраняет результат в виде файла PDF.

Используйте этот пример в качестве отправной точки для генерации PDF-файлов в приложениях для рабочего стола, консоли и сервера. Он также демонстрирует базовый рабочий процесс для позиционирования текста и изменения свойств шрифта и фона.

## Предварительные требования

- Настройте заголовки и библиотеки SDK Aspose.PDF for C++ в вашем проекте C++.
- Убедитесь, что шрифт Times New Roman доступен в среде, где запускается приложение.
- Подготовьте путь к файлу для вывода PDF.

Инструкции по настройке проекта см. [Aspose.PDF для установки C++](/pdf/ru/cpp/installation/).

## Создание PDF

Функция `SimpleExample` выполняет следующие действия:

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Добавьте новую страницу с [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Создайте [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) со строкой "Hello, world!".
1. Установите местоположение фрагмента в (100, 600) с помощью [Position](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/position/).
1. Установите размер шрифта на 12 и найдите Times New Roman с помощью [FontRepository::FindFont()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/findfont/) в [TextFragmentState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/).
1. Установите синий фон и желтый передний план с помощью [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/).
1. Создайте [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) для страницы и добавьте текст с помощью [AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/).
1. Сохраните документ в `outputFile` с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

## Пример кода C++

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SimpleExample(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto text = MakeObject<TextFragment>(u"Hello, world!");
    text->set_Position(MakeObject<Position>(100, 600));
    text->get_TextState()->set_FontSize(12);
    text->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    text->get_TextState()->set_BackgroundColor(Color::get_Blue());
    text->get_TextState()->set_ForegroundColor(Color::get_Yellow());
    MakeObject<TextBuilder>(page)->AppendText(text);
    document->Save(outputFile);
}
```

## Запуск и проверка

Передайте письменному выходному пути `SimpleExample(outputFile)`, запустите приложение и откройте сгенерированный PDF. Убедитесь, что "Hello, world!" отображается в требуемом месте и что цвет текста и фона соответствуют настроенным значениям.

## Дальнейшие действия

- [Создайте PDF с изображением, текстом и таблицей](/pdf/ru/cpp/complex-pdf-example/), объединяя несколько типов контента в один документ.
- [Создавайте PDF-документы на C++](/pdf/ru/cpp/working-with-documents/), чтобы изучить дополнительные варианты создания документов.
