---
title: "Настройка PDF водяные знаки изображений и текста на C++"
linktitle: "Класс водяных знаков"
type: docs
weight: 150
url: /ru/cpp/stamp-class/
description: "Создать изображения, PDF-страницы и текстовые штампы с размещением, поворотом, прозрачностью и выбором страниц с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Настройте и примените PDF объекты штампов на C++"
Abstract: "Используйте фасад штампов с PdfFileStamp для применения изображений, PDF-страниц и форматированного текста. Примеры настраивают исходную точку, размер, поворот, размещение фона, прозрачность и целевые страницы."
---

Используйте [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) для создания изображений, PDF-страниц и текстовых штампов с размещением, поворотом, прозрачностью и выбором страниц.

В этих примерах используется Aspose::Pdf::Facades::Stamp. Предоставьте необходимый файл изображения или штампа PDF; пример PDF-страницы использует страницу 1 источника штампа.

Фрагменты являются независимыми примерами функций с их SDK-включениями и пространствами имен примеров. Настройте Aspose.PDF for C++ SDK, предоставьте входные ресурсы, упомянутые в примере, и выберите путь для записи выходных данных. Примеры сохраняют исходные имена полей, индексы страниц, координаты и параметры.

## Работы с штампами

- [Добавить штамп с фоновым изображением](#add-background-image-stamp)
- [Добавить штамп с изображением](#add-image-stamp)
- [Добавить страницу PDF как печать](#add-pdf-page-as-stamp)
- [Добавить вращающийся штамп в PDF](#add-rotating-stamp-to-pdf)
- [Добавить штамп на конкретные страницы](#add-stamp-to-specific-pages)
- [Добавить текстовый штамп с состоянием текста](#add-text-stamp-with-text-state)

## Добавление штампа с фоновым изображением {#add-background-image-stamp}

Примените водяной знак изображения за содержимым страницы с прозрачностью 0,35, поворотом на 45 градусов, размером 160 на 80 и началом координат (200, 300).

1. Создайте [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) и [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Связать изображение печати с [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. Установите фон через [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) с помощью примерных значений.
1. Установите прозрачность через [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) с помощью примерных значений.
1. Установите качество через [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) с помощью примерных значений.
1. Установите поворот через [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/), используя примерные значения.
1. Установите размеры водяного знака изображения с [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/).
1. Установите расположение печати через [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Примените настроенную печать через [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Сохраните полученный PDF с помощью [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
	using namespace System;
	using namespace Aspose::Pdf::Facades;

	void AddBackgroundImageStamp(String inputFile, String imageFile, String outputFile)
	{
		auto pdfStamper = MakeObject<PdfFileStamp>();
		pdfStamper->BindPdf(inputFile);
		auto stamp = MakeObject<Stamp>();
		stamp->BindImage(imageFile);
		stamp->set_IsBackground(true);
		stamp->set_Opacity(0.35f);
		stamp->set_Quality(90);
		stamp->set_Rotation(45.0f);
		stamp->SetImageSize(160, 80);
		stamp->SetOrigin(200, 300);
		pdfStamper->AddStamp(stamp);
		pdfStamper->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_Stamp
```

## Добавление штампа с изображением {#add-image-stamp}

Примените водяной знак изображения с ID 1 в точке (36, 520).

1. Создайте [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) и [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Связать изображение печати с [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. Установите идентификатор печати через [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) с использованием примерных значений.
1. Установите расположение печати через [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Примените настроенную печать через [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Сохраните полученный PDF с помощью [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddImageStamp(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindImage(imageFile);
    stamp->set_StampId(1);
    stamp->SetOrigin(36, 520);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## Добавление PDF-страницы как водяной знак {#add-pdf-page-as-stamp}

Используйте страницу 1 из stampPdf в качестве водяного знака на странице 1 целевого PDF в точке (36, 250).

1. Создайте [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) и [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Привяжите исходную PDF-страницу с [Stamp::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindpdf/).
1. Установите номер страницы через [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) с использованием примерных значений.
1. Установите расположение печати через [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Примените настроенную печать через [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Сохраните полученный PDF с помощью [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddPdfPageAsStamp(String inputFile, String stampPdf, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindPdf(stampPdf, 1);
    stamp->set_PageNumber(1);
    stamp->SetOrigin(36, 250);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## Добавление вращающегося водяного знак к PDF {#add-rotating-stamp-to-pdf}

Разместите водяной знак изображения размером 100 на 100 на странице 1 на половине ширины и высоты страницы и поверните его на 90 градусов.

1. Создайте [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) и [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) и [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/).
1. Связать изображение печати с [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. Установите фон через [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) с помощью примерных значений.
1. Установите страницы через [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) с помощью примерных значений.
1. Установите поворот через [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/), используя примерные значения.
1. Установите расположение печати через [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Прочитайте ширину страницы с помощью [PdfFileInfo::GetPageWidth()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpagewidth/).
1. Прочитайте высоту страницы с помощью [PdfFileInfo::GetPageHeight()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpageheight/).
1. Установите размеры водяного знака изображения с [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Примените настроенную печать через [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Сохраните полученный PDF с помощью [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddRotatingStampToPdf(String inputFile, String imageFile, String outputFile)
{
    auto fileInfo = MakeObject<PdfFileInfo>(inputFile);

    auto stamp = MakeObject<Stamp>();

    stamp->BindImage(imageFile);

    stamp->set_IsBackground(false);

    stamp->set_Pages(MakeArray<int32_t>({1}));

    stamp->set_Rotation(90);

    stamp->SetOrigin(fileInfo->GetPageWidth(1) / 2, fileInfo->GetPageHeight(1) / 2);

    stamp->SetImageSize(100, 100);

    auto stamper = MakeObject<PdfFileStamp>();

    stamper->BindPdf(inputFile);

    stamper->AddStamp(stamp);
    stamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## Добавление штампа на конкретные страницы {#add-stamp-to-specific-pages}

Ограничьте водяной знак изображения только для страницы 1 с размером 120 на 60 и началом (400, 40).

1. Создайте [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) и [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Связать изображение печати с [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. Установите страницы через [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) с помощью примерных значений.
1. Установите расположение печати через [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Установите размеры водяного знака изображения с [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/).
1. Примените настроенную печать через [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Сохраните полученный PDF с помощью [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddStampToSpecificPages(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindImage(imageFile);
    stamp->set_Pages(MakeArray<int32_t>({1}));
    stamp->SetOrigin(400, 40);
    stamp->SetImageSize(120, 60);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## Добавление текстового штампа с состоянием текста {#add-text-stamp-with-text-state}

Привяжите отформатированный текст одобрения и TextState к водяному знаку и примените его в точке (36, 700) с поворотом на 15 градусов.

1. Создайте содержимое и форматирование текста с помощью [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/).
1. Настройте внешний вид текста через [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/).
1. Создайте [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) и [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Привяжите отформатированный текст водяного знака к [Stamp::BindLogo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindlogo/).
1. Установите стиль текста штампа с [Stamp::BindTextState()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindtextstate/).
1. Установите расположение печати через [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Установите поворот через [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/), используя примерные значения.
1. Примените настроенную печать через [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Сохраните полученный PDF с помощью [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Facades/EncodingType.h>
#include <Aspose.PDF.Cpp/Facades/FontStyle.h>
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <drawing/color.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using namespace Aspose::Pdf::Text;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddTextStampWithTextState(String inputFile, String outputFile)
{
    auto text = MakeObject<FormattedText>(u"Approved by signing workflow", System::Drawing::Color::get_Blue(),
                                          System::Drawing::Color::get_LightGray(), FontStyle::HelveticaBold,
                                          EncodingType::Winansi, true, 14);
    auto textState = MakeObject<TextState>();
    textState->set_ForegroundColor(Aspose::Pdf::Color::get_DarkBlue());
    textState->set_FontSize(16);
    textState->set_FontStyle(FontStyles::Bold);

    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindLogo(text);
    stamp->BindTextState(textState);
    stamp->SetOrigin(36, 700);
    stamp->set_Rotation(15.0f);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```
