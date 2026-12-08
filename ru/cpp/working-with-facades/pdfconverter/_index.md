---
title: "Рендеринг PDF и слияние изображений на C++"
linktitle: "Класс PdfConverter"
type: docs
weight: 70
url: /ru/cpp/pdfconverter-class/
description: "Рендеринг PDF-страниц как JPEG-изображения и объединение входных изображений в JPEG, TIFF или PDF выходной файл с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Рендеринг PDF-страниц и объединение изображений на C++"
Abstract: "Используйте PdfConverter для рендеринга PDF-страниц, настройки разрешения и выбора страниц, а также замены шрифтов во время конвертации. Примеры изображений создают горизонтальные, вертикальные и центрированные композиции, многопage TIFF и PDF с объединенными изображениями."
---

Используйте [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/) для рендеринга PDF-страниц как JPEG-изображения и объединения входных изображений в JPEG, TIFF или PDF выходной файл.

записывают номерные JPEG-файлы в outputFolder. Функции слияния изображений сортируют файлы, соответствующие шаблону MergeImages*.jpg, в inputDirectory, и завершают работу с ошибкой, если таких файлов нет. Вариант TIFF использует Document и TiffDevice вместо MergeImagesAsTiff, соответствующий предоставленному совместимому обходному пути.

Фрагменты являются независимыми примерами функций с их SDK-включениями и пространствами имен примеров. Настройте Aspose.PDF for C++ SDK, предоставьте входные ресурсы, упомянутые в примере, и выберите путь для записи выходных данных. Примеры сохраняют исходные имена полей, индексы страниц, координаты и параметры.

## Работы PdfConverter

- [Рендеринг PDF-страниц в виде JPEG-изображений](#render-pdf-pages-as-jpeg-images)
- [Рендеринг страниц с настройками разрешения и CropBox](#render-pages-with-resolution-and-cropbox-settings)
- [Преобразование с заменой шрифтов](#convert-with-font-substitution)
- [Слияние изображений вертикально](#merge-images-vertically)
- [Слияние изображений горизонтально](#merge-images-horizontally)
- [Объединить изображения с центрированим режимом](#merge-images-with-center-mode)
- [Создать многостраничный TIFF из изображений](#create-a-multipage-tiff-from-images)
- [Разместить объединенные изображения в PDF](#place-merged-images-in-a-pdf)

## Отрендерить PDF-страницы как JPEG-изображения {#render-pdf-pages-as-jpeg-images}

Отрендерить PDF и записать каждое изображение страницы в отдельный JPEG-файл с номером.

1. Создайте [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Подготовьте отображение страницы с помощью [PdfConverter::DoConvert()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/doconvert/).
1. Проверьте наличие другого изображения с помощью [PdfConverter::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/hasnextimage/).
1. Запишите каждое изображение с помощью [PdfConverter::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
	using namespace System;
	using namespace Aspose::Pdf;
	using Aspose::Pdf::Facades::PdfConverter;

	void ConvertPdfPagesToImages01(String inputFile, String outputFolder)
	{
		auto converter = MakeObject<PdfConverter>();
		converter->BindPdf(inputFile);

		converter->DoConvert();
		System::IO::Directory::CreateDirectory_(outputFolder);
		int imageNumber = 1;
		while (converter->HasNextImage())
		{
			String outputFile = outputFolder + u"/" + String::Format(u"{0}_out.jpg", imageNumber);
			converter->GetNextImage(outputFile, System::Drawing::Imaging::ImageFormat::get_Jpeg());
			++imageNumber;
		}
	}
} // namespace Facades::Examples::PDF_Converter
```

## Рендеринг страниц с настройками разрешения и CropBox {#render-pages-with-resolution-and-cropbox-settings}

Отобразите с страницы 2 при разрешении 600 DPI, используя координаты CropBox и режим представления Production.

1. Создайте [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Установите тип координат с помощью [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/), используя примерные значения.
1. Установите разрешение с помощью [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/), используя примерные значения.
1. Установите режим представления формы с помощью [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/), используя примерные значения.
1. Установите начальную страницу через [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/) с использованием примерных значений.
1. Подготовьте отображение страницы с помощью [PdfConverter::DoConvert()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/doconvert/).
1. Проверьте наличие другого изображения с помощью [PdfConverter::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/hasnextimage/).
1. Запишите каждое изображение с помощью [PdfConverter::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/Devices/FormPresentationMode.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/PageCoordinateType.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfConverter;

void ConvertPdfPagesToImages02(String inputFile, String outputFolder)
{
    auto converter = MakeObject<PdfConverter>();
    converter->BindPdf(inputFile);
    converter->set_CoordinateType(PageCoordinateType::CropBox);
    converter->set_Resolution(MakeObject<Devices::Resolution>(600));
    converter->set_FormPresentationMode(Devices::FormPresentationMode::Production);
    converter->set_StartPage(2);
    converter->DoConvert();
    System::IO::Directory::CreateDirectory_(outputFolder);
    int imageNumber = 1;
    while (converter->HasNextImage())
    {
        String outputFile = outputFolder + u"/" + String::Format(u"{0}_out.jpg", imageNumber);
        converter->GetNextImage(outputFile, System::Drawing::Imaging::ImageFormat::get_Jpeg());
        ++imageNumber;
    }
}
} // namespace Facades::Examples::PDF_Converter
```

## Преобразование с заменой шрифтов {#convert-with-font-substitution}

Временно замените Helvetica на Arial во время рендеринга. Удалите замену после конвертации и в исключительных случаях.

1. Создайте [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Подготовьте отображение страницы с помощью [PdfConverter::DoConvert()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/doconvert/).
1. Проверьте наличие другого изображения с помощью [PdfConverter::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/hasnextimage/).
1. Запишите каждое изображение с помощью [PdfConverter::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/FontSubstitutionCollection.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/SimpleFontSubstitution.h>
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <drawing/imaging/image_format.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfConverter;

void ConvertWithFontSubstitution(String inputFile, String outputFolder)
{
    auto substitutions = Aspose::Pdf::Text::FontRepository::get_Substitutions();
    auto substitution = MakeObject<Aspose::Pdf::Text::SimpleFontSubstitution>(u"Helvetica", u"Arial");
    substitutions->Add(substitution);
    try
    {
        auto converter = MakeObject<PdfConverter>();
        converter->BindPdf(inputFile);

        converter->DoConvert();
        System::IO::Directory::CreateDirectory_(outputFolder);
        int imageNumber = 1;
        while (converter->HasNextImage())
        {
            String outputFile = outputFolder + u"/" + String::Format(u"{0}_out.jpg", imageNumber);
            converter->GetNextImage(outputFile, System::Drawing::Imaging::ImageFormat::get_Jpeg());
            ++imageNumber;
        }
    }
    catch (...)
    {
        substitutions->Remove(substitution);
        throw;
    }
    substitutions->Remove(substitution);
}
} // namespace Facades::Examples::PDF_Converter
```

## Слияние изображений вертикально {#merge-images-vertically}

Отсортируйте совпадающие входные JPEG-файлы и объедините их вертикально в выходной JPEG-файл.

1. Объедините подготовленные потоки изображений с [PdfConverter::MergeImages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/mergeimages/).

```cpp
#include <Aspose.PDF.Cpp/Facades/ImageMergeMode.h>
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <algorithm>
#include <stdexcept>
#include <system/collections/list.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/memory_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfConverter;

void MergeImages01(String inputDirectory, String outputFile)
{
    auto imageFiles = System::IO::Directory::GetFiles(inputDirectory, u"MergeImages*.jpg");
    std::sort(imageFiles->begin(), imageFiles->end());
    if (imageFiles->get_Length() == 0)
    {
        throw std::runtime_error("No images matching MergeImages*.jpg");
    }
    auto streams = MakeObject<System::Collections::Generic::List<SharedPtr<System::IO::Stream>>>();
    for (const auto &imageFile : imageFiles)
    {
        auto bytes = System::IO::File::ReadAllBytes(imageFile);
        streams->Add(MakeObject<System::IO::MemoryStream>(bytes));
    }
    auto mergedImage = PdfConverter::MergeImages(streams, Aspose::Pdf::Drawing::ImageFormat::Jpeg,
                                                 Aspose::Pdf::Facades::ImageMergeMode::Vertical, 1, 1);
    auto output = System::IO::File::Create(outputFile);
    mergedImage->CopyTo(output);
    output->Close();
}
} // namespace Facades::Examples::PDF_Converter
```

## Слияние изображений горизонтально {#merge-images-horizontally}

Отсортируйте совпадающие входные JPEG-файлы и объедините их горизонтально в выходной JPEG-файл.

1. Объедините подготовленные потоки изображений с [PdfConverter::MergeImages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/mergeimages/).

```cpp
#include <Aspose.PDF.Cpp/Facades/ImageMergeMode.h>
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <algorithm>
#include <stdexcept>
#include <system/collections/list.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/memory_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfConverter;

void MergeImages02(String inputDirectory, String outputFile)
{
    auto imageFiles = System::IO::Directory::GetFiles(inputDirectory, u"MergeImages*.jpg");
    std::sort(imageFiles->begin(), imageFiles->end());
    if (imageFiles->get_Length() == 0)
    {
        throw std::runtime_error("No images matching MergeImages*.jpg");
    }
    auto streams = MakeObject<System::Collections::Generic::List<SharedPtr<System::IO::Stream>>>();
    for (const auto &imageFile : imageFiles)
    {
        auto bytes = System::IO::File::ReadAllBytes(imageFile);
        streams->Add(MakeObject<System::IO::MemoryStream>(bytes));
    }
    auto mergedImage = PdfConverter::MergeImages(streams, Aspose::Pdf::Drawing::ImageFormat::Jpeg,
                                                 Aspose::Pdf::Facades::ImageMergeMode::Horizontal, 1, 1);
    auto output = System::IO::File::Create(outputFile);
    mergedImage->CopyTo(output);
    output->Close();
}
} // namespace Facades::Examples::PDF_Converter
```

## Объединение изображений с центрированим режимом {#merge-images-with-center-mode}

Объедините совпадающие входные файлы JPEG с использованием режима Center и предоставленных аргументов расстояния 2 на 2.

1. Объедините подготовленные потоки изображений с [PdfConverter::MergeImages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/mergeimages/).

```cpp
#include <Aspose.PDF.Cpp/Facades/ImageMergeMode.h>
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <algorithm>
#include <stdexcept>
#include <system/collections/list.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/memory_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfConverter;

void MergeImages03(String inputDirectory, String outputFile)
{
    auto imageFiles = System::IO::Directory::GetFiles(inputDirectory, u"MergeImages*.jpg");
    std::sort(imageFiles->begin(), imageFiles->end());
    if (imageFiles->get_Length() == 0)
    {
        throw std::runtime_error("No images matching MergeImages*.jpg");
    }
    auto streams = MakeObject<System::Collections::Generic::List<SharedPtr<System::IO::Stream>>>();
    for (const auto &imageFile : imageFiles)
    {
        auto bytes = System::IO::File::ReadAllBytes(imageFile);
        streams->Add(MakeObject<System::IO::MemoryStream>(bytes));
    }
    auto mergedImage = PdfConverter::MergeImages(streams, Aspose::Pdf::Drawing::ImageFormat::Jpeg,
                                                 Aspose::Pdf::Facades::ImageMergeMode::Center, 2, 2);
    auto output = System::IO::File::Create(outputFile);
    mergedImage->CopyTo(output);
    output->Close();
}
} // namespace Facades::Examples::PDF_Converter
```

## Создание многостраничного TIFF из изображений {#create-a-multipage-tiff-from-images}

Создайте одну PDF-страницу для каждого входного изображения и отрендерьте временный документ в 24-битный многополосный TIFF при разрешении 72 DPI.

1. Соберите и отсортируйте совпадающие входные изображения.
1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте одну страницу, содержащую каждое входное изображение.
1. Настройте [TiffSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffsettings/) для 24-битного вывода и разрешения 72 DPI.
1. Запишите многополосный TIFF с [TiffDevice::Process()](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffdevice/process/) и закройте выходной поток.

```cpp
#include <Aspose.PDF.Cpp/Devices/ColorDepth.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Devices/TiffDevice.h>
#include <Aspose.PDF.Cpp/Devices/TiffSettings.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <algorithm>
#include <drawing/bitmap.h>
#include <stdexcept>
#include <system/collections/list.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/memory_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfConverter;

void MergeImages04(String inputDirectory, String outputFile)
{
    auto imageFiles = System::IO::Directory::GetFiles(inputDirectory, u"MergeImages*.jpg");
    std::sort(imageFiles->begin(), imageFiles->end());
    if (imageFiles->get_Length() == 0)
    {
        throw std::runtime_error("No images matching MergeImages*.jpg");
    }
    auto streams = MakeObject<System::Collections::Generic::List<SharedPtr<System::IO::Stream>>>();
    for (const auto &imageFile : imageFiles)
    {
        auto bytes = System::IO::File::ReadAllBytes(imageFile);
        streams->Add(MakeObject<System::IO::MemoryStream>(bytes));
    }
    // C++ 26.9 cannot use MergeImagesAsTiff because its drawing runtime
    // lacks frame enumeration. Render one image per TIFF frame instead.
    auto document = MakeObject<Document>();
    for (auto stream : streams)
    {
        auto bitmap = MakeObject<System::Drawing::Bitmap>(stream);
        int width = bitmap->get_Width();
        int height = bitmap->get_Height();
        stream->set_Position(0);
        auto page = document->get_Pages()->Add();
        page->SetPageSize(width, height);
        page->AddImage(stream, MakeObject<Rectangle>(0, 0, width, height));
    }
    auto settings = MakeObject<Devices::TiffSettings>();
    settings->set_Depth(Devices::ColorDepth::Format24bpp);
    auto device = MakeObject<Devices::TiffDevice>(MakeObject<Devices::Resolution>(72), settings);
    auto output = System::IO::File::Create(outputFile);
    device->Process(document, 1, document->get_Pages()->get_Count(), output);
    output->Close();
}
} // namespace Facades::Examples::PDF_Converter
```

## Разместите объединенные изображения в PDF {#place-merged-images-in-a-pdf}

Соберите входные изображения вертикально, поместите объединенное изображение на новую PDF-страницу и сохраните PDF.

1. Создайте или открыть [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и подготовить его страницы, как показано.
1. Объедините подготовленные потоки изображений с [PdfConverter::MergeImages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/mergeimages/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/ImageMergeMode.h>
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <algorithm>
#include <stdexcept>
#include <system/collections/list.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/memory_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfConverter;

void MergeImages05(String inputDirectory, String outputFile)
{
    auto imageFiles = System::IO::Directory::GetFiles(inputDirectory, u"MergeImages*.jpg");
    std::sort(imageFiles->begin(), imageFiles->end());
    if (imageFiles->get_Length() == 0)
    {
        throw std::runtime_error("No images matching MergeImages*.jpg");
    }
    auto streams = MakeObject<System::Collections::Generic::List<SharedPtr<System::IO::Stream>>>();
    for (const auto &imageFile : imageFiles)
    {
        auto bytes = System::IO::File::ReadAllBytes(imageFile);
        streams->Add(MakeObject<System::IO::MemoryStream>(bytes));
    }
    auto mergedImage = PdfConverter::MergeImages(streams, Aspose::Pdf::Drawing::ImageFormat::Jpeg,
                                                 Aspose::Pdf::Facades::ImageMergeMode::Vertical, 1, 1);
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->AddImage(mergedImage, MakeObject<Rectangle>(10, 120, 400, 720));
    document->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Converter
```
