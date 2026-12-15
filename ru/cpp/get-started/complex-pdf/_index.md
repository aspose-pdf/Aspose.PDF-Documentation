---
title: "Создание PDF с изображениями, текстом и таблицей на C++"
linktitle: "PDF с изображениями, текстом и таблицей"
type: docs
weight: 30
url: /ru/cpp/complex-pdf-example/
description: "Создайте PDF, содержащий изображение, стилизованное заголовок и абзац, и двухстолбцовую таблицу с помощью Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Объедините изображения, стилизованный текст и таблицы в C++ PDF"
Abstract: "Создайте PDF с изображением, центрированным заголовком, описательным текстом и оформленным расписанием отправления с помощью Aspose.PDF for C++. В примере настраиваются границы таблицы, отступы ячеек, цвета заголовков и десять строк примерных времени отправления."
---

Функция ComplexExample объединяет изображение, заголовок, описательный текст и двухстолбцовую таблицу в новый PDF. Ее заголовок парома и время отправления — это примерный контент.

Настройте SDK Aspose.PDF for C++ и сделайте доступными шрифты Arial, Times New Roman и Helvetica. Укажите путь к изображению как imageFile и путь к записываемому PDF как outputFile.

## Создание содержимого документа

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте страницу с [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Добавьте файл изображения с [Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/) с помощью [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) (20, 730, 120, 830).
1. Создайте заголовок [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) шрифтом Arial размером 24 пункта, выравненным по центру, с позицией источника (130, 720).
1. Добавьте заголовок в коллекцию [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) страниц.
1. Создайте описание [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) шрифтом Times New Roman размером 14 пунктов с выравниванием по левому краю, затем добавьте его на страницу.
1. Создайте [Table](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) с двумя колонками, каждая шириной 200 единиц.
1. Настройте границы таблицы и ячеек с помощью [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/), отступы с помощью [MarginInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/margininfo/) и шрифт по умолчанию для ячеек через [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/).
1. Добавьте заголовочную строку с помощью [Rows::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/rows/add/), включая ячейки Departs City и Departs Island, с серыми фонами и текстом WhiteSmoke.
1. Добавьте десять строк данных с помощью [Rows](https://reference.aspose.com/pdf/cpp/aspose.pdf/rows/) и [Cells](https://reference.aspose.com/pdf/cpp/aspose.pdf/cells/), начиная с 06:00 и увеличивая каждую следующую ячейку на 30 минут.
1. Добавьте таблицу в коллекцию [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) страницы.
1. Сохраните PDF с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/Position.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ComplexExample(String imageFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->AddImage(imageFile, MakeObject<Rectangle>(20, 730, 120, 830));
    auto header = MakeObject<TextFragment>(u"New ferry routes in Fall 2029");
    header->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    header->get_TextState()->set_FontSize(24);
    header->set_HorizontalAlignment(HorizontalAlignment::Center);
    header->set_Position(MakeObject<Position>(130, 720));
    page->get_Paragraphs()->Add(header);
    auto description = MakeObject<TextFragment>(u"Visitors must buy tickets online and tickets are limited to 5,000 per day. "
        u"Ferry service is operating at half capacity and on a reduced schedule. Expect lineups.");
    description->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    description->get_TextState()->set_FontSize(14);
    description->set_HorizontalAlignment(HorizontalAlignment::Left);
    page->get_Paragraphs()->Add(description);
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"200 200");
    table->set_Border(MakeObject<BorderInfo>(BorderSide::Box, 1.0f, Color::get_DarkSlateGray()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::Box, 0.5f, Color::get_Black()));
    table->set_DefaultCellPadding(MakeObject<MarginInfo>(4.5, 4.5, 4.5, 4.5));
    table->get_Margin()->set_Bottom(10);
    table->get_DefaultCellTextState()->set_Font(FontRepository::FindFont(u"Helvetica"));
    auto row = table->get_Rows()->Add();
    for (const auto& title : {u"Departs City", u"Departs Island"}) {
        auto cell = row->get_Cells()->Add(title);
        cell->set_BackgroundColor(Color::get_Gray());
        cell->get_DefaultCellTextState()->set_ForegroundColor(Color::get_WhiteSmoke());
    }
    int minutes = 6 * 60;
    for (int index = 0; index < 10; ++index) {
        row = table->get_Rows()->Add();
        for (int column = 0; column < 2; ++column, minutes += 30) {
            row->get_Cells()->Add(String::Format(u"{0:D2}:{1:D2}", minutes / 60, minutes % 60));
        }
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

После выполнения ComplexExample(imageFile, outputFile) проверьте сохраненный PDF, чтобы убедиться в правильном размещении изображения, форматировании текста и раскладке таблицы.
