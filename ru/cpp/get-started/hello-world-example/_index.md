---
title: "Создание приветственного сообщения Hello World PDF на C++"
linktitle: "Пример \"Hello World\""
type: docs
weight: 20
url: /ru/cpp/hello-world-example/
description: "Изучите, как создать PDF на C++ с помощью Aspose.PDF, добавить стилизованную надпись Hello, world! в точных координатах и сохранить документ."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Пошаговый пример текста на C++ PDF"
Abstract: "Создайте страницу PDF и добавьте стилизованную надпись TextFragment в явных координатах с помощью Aspose.PDF for C++. В примере применяется шрифт Times New Roman, размер 12 пунктов, желтый текст и синий фон перед сохранением документа."
---

В этом руководстве показано, как создать документ PDF на C++ с помощью Aspose.PDF for C++. Полный пример создает страницу, добавляет текст "Hello, world!" в координатах (100, 600), применяет шрифт Times New Roman с размером 12 пунктов и сохраняет результат в виде файла PDF.

Используйте этот пример в качестве отправной точки для генерации PDF-файлов в приложениях настольного, консольного и серверного типа. Он также демонстрирует базовый рабочий процесс для позиционирования текста и изменения свойств шрифта и фона.

## Предварительные требования

- Настройте заголовки и библиотеки SDK Aspose.PDF for C++ в вашем проекте C++.
- Доступ к шрифту Times New Roman должен быть предоставлен в среде, в которой запускается приложение.
- Подготовьте путь к файлу, который можно записывать, для вывода PDF.

Инструкции по настройке проекта см. [Aspose.PDF для установки C++](/pdf/ru/cpp/installation/).

## Создание PDF

Функция `SimpleExample` выполняет следующие шаги:

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Добавьте новую страницу с [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Создайте [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) с текстом "Привет, мир!".
1. Установите местоположение фрагмента в (100, 600) с [Position](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/position/).
1. Установите размер шрифта на 12 и найти Times New Roman с [FontRepository::FindFont()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/findfont/) в [TextFragmentState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/).
1. Установите синий фон и желтый передний план с [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/).
1. Создайте [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) для страницы и добавить текст с [AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/).
1. Сохраните документ в `outputFile` с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

## Пример кода на C++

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

Передайте путь на запись `SimpleExample(outputFile)`, запустите приложение и откройте сгенерированный PDF. Убедитесь, что «Hello, world!» отображается в требуемом месте, а цвет текста и фона соответствует настроенным значениям.

## Дальнейшие шаги

- [Создайте PDF с изображением, текстом и таблицей](/pdf/ru/cpp/complex-pdf-example/), объединяя несколько типов контента в один документ.
- [Создавайте PDF-документы на C++](/pdf/ru/cpp/working-with-documents/), чтобы исследовать дополнительные варианты создания документов.
