---
title: "Добавление изображений в PDF на C++"
linktitle: "Добавление изображений"
type: docs
weight: 10
url: /ru/cpp/add-image-to-existing-pdf-file/
description: "Создайте PDF-файлы, содержащие изображения, с использованием прямоугольника страницы, операторов рисования, сжатия Flate или альтернативного текста с Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Вставьте изображения в новые PDF-страницы с помощью C++"
Abstract: "Изучите, как создавать PDF-страницы, содержащие изображения с помощью Aspose.PDF for C++. Примеры используют прямоугольники страницы, операторы рисования, сжатие Flate и попытку назначить альтернативный текст."
---

Создайте PDF-файлы, содержащие изображения, с использованием прямоугольника страницы, операторов рисования, сжатия Flate или альтернативного текста с Aspose.PDF for C++.

## Добавление изображения на новую страницу

В этих четырех примерах inputFile — это файл изображения, а результат — это только что созданный PDF.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте страницу.
1. Определите [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) с координатами (20, 730, 120, 830).
1. Вызовите [AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) на [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) с путем входного изображения и прямоугольником.
1. Сохраните PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->AddImage(inputFile, MakeObject<Rectangle>(20, 730, 120, 830));
    document->Save(outputFile);
}
```

## Отрисовка изображения с помощью операторов PDF

Матрица масштабирует изображение до ширины страницы и центрирует его вертикально. Высокое изображение может выходить за пределы границ страницы.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и откройте входной поток изображения.
1. Добавьте страницу и установите её размер на 842 на 595 пунктов.
1. Добавьте поток в [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) и сохраните возвращённое имя ресурса.
1. Вычислите высоту изображения, соответствующую ширине страницы, на основе соотношения аспекта пикселей [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/).
1. Добавьте операторы [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) и [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) в содержимое страницы.
1. Закройте поток изображения.
1. Сохраните PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void AddUsingOperators(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto stream = System::IO::File::OpenRead(inputFile);
    auto page = document->get_Pages()->Add();
    page->SetPageSize(842, 595);
    auto images = page->get_Resources()->get_Images();
    auto name = images->Add(stream);
    auto image = images->idx_get(images->get_Count());
    double width = page->get_MediaBox()->get_Width();
    double height = width * image->get_Height() / image->get_Width();
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(
        width, 0, 0, height, 0, (page->get_MediaBox()->get_Height() - height) / 2));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    stream->Close();
    document->Save(outputFile);
}
```

## Добавление изображения с сжатием Flate

Постоянная квадратная матрица может изменить соотношение сторон отображаемого неквадратного изображения.

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/), откройте поток изображения и добавьте страницу.
1. Добавьте изображение в [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) с [ImageFilterType](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagefiltertype/), установленным на Flate.
1. Добавьте [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) и [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), масштабирующий изображение до 600 на 600 пунктов.
1. Нарисуйте ресурс с именем с помощью [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) и восстановите графическое состояние с помощью [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/).
1. Закройте поток изображения.
1. Сохраните PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageFilterType.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void AddWithFlateCompression(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto stream = System::IO::File::OpenRead(inputFile);
    auto page = document->get_Pages()->Add();
    auto name = page->get_Resources()->get_Images()->Add(stream, ImageFilterType::Flate);
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(600, 0, 0, 600, 0, 0));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    stream->Close();
    document->Save(outputFile);
}
```

## Добавление альтернативного текста к изображению

Пример пытается установить альтернативный текст и сообщает, успешно ли это произошло. Он не проверяет соответствие PDF/UA. Используйте версию SDK, которая предоставляет TrySetAlternativeText().

1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте страницу размером 842 на 595 пунктов.
1. Вызовите [AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) на [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) с прямоугольником, охватывающим страницу.
1. Выберите первый ресурс [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) и вызовите [TrySetAlternativeText()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) с описанием и страницей.
1. Выведите возвращаемый флаг успеха.
1. Сохраните PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddWithAltText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->SetPageSize(842, 595);
    page->AddImage(inputFile, MakeObject<Rectangle>(0, 0, 842, 595));
    bool added = page->get_Resources()->get_Images()->idx_get(1)->TrySetAlternativeText(
        u"Alternative text for image", page);
    std::cout << "Alternative text added: " << added << std::endl;
    document->Save(outputFile);
}
```
