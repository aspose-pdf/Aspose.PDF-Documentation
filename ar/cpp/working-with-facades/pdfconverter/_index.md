---
title: عرض ملفات PDF ودمج الصور في C++
linktitle: فئة PdfConverter
type: docs
weight: 70
url: /ar/cpp/pdfconverter-class/
description: قم بتحويل صفحات PDF إلى صور JPEG ودمج الصور المدخلة في إخراج JPEG أو TIFF أو PDF باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تحويل صفحات PDF ودمج الصور في C++
Abstract: استخدم PdfConverter لتوليد صفحات PDF، وضبط الدقة واختيار الصفحات، واستبدال الخطوط أثناء التحويل. تُظهر أمثلة الصور تركيبات أفقية وعمودية ومتمركزة، وصورة TIFF متعددة الصفحات، وملف PDF يحتوي على صور مدمجة.
---

استخدام [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/) لتحويل صفحات PDF إلى صور JPEG ودمج الصور المدخلة في إخراج JPEG أو TIFF أو PDF.

تقوم وظائف التحويل بكتابة ملفات JPEG مرقمة إلى outputFolder. تقوم وظائف دمج الصور بترتيب الملفات التي تطابق MergeImages*.jpg في inputDirectory وتفشل إذا لم يكن هناك أي منها. يستخدم نوع TIFF كائن Document و TiffDevice بدلاً من MergeImagesAsTiff، مطابقًا لحل التوافق المقدم.

المقاطع هي وظائف مثال مستقلة مع تضمينات SDK الخاصة بها ومساحات الأسماء النموذجية. قم بتكوين Aspose.PDF for C++ SDK، زوّد بموارد الإدخال المشار إليها في العينة، واختر مسارات إخراج قابلة للكتابة. تحتفظ الأمثلة بأسماء الحقول الأصلية، وفهارس الصفحات، والإحداثيات، والخيارات.

## تدفقات عمل PdfConverter

- [تحويل صفحات PDF إلى صور JPEG](#render-pdf-pages-as-jpeg-images)
- [عرض الصفحات مع إعدادات الدقة وCropBox](#render-pages-with-resolution-and-cropbox-settings)
- [تحويل مع استبدال الخط](#convert-with-font-substitution)
- [دمج الصور عموديًا](#merge-images-vertically)
- [دمج الصور أفقياً](#merge-images-horizontally)
- [دمج الصور بوضع المركز](#merge-images-with-center-mode)
- [إنشاء ملف TIFF متعدد الصفحات من الصور](#create-a-multipage-tiff-from-images)
- [ضع الصور المدمجة في ملف PDF](#place-merged-images-in-a-pdf)

## تحويل صفحات PDF إلى صور JPEG {#render-pdf-pages-as-jpeg-images}

قم بتصيير ملف PDF واكتب صورة كل صفحة إلى ملف JPEG مرقم.

1. أنشئ [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. أعِدّ عرض الصفحة مع [PdfConverter::DoConvert()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/doconvert/).
1. تحقق من صورة أخرى باستخدام [PdfConverter::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/hasnextimage/).
1. اكتب كل صورة باستخدام [PdfConverter::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/getnextimage/).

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

## عرض الصفحات مع إعدادات الدقة وCropBox {#render-pages-with-resolution-and-cropbox-settings}

التصوير من الصفحة 2 بدقة 600 DPI باستخدام إحداثيات CropBox و Production form presentation.

1. أنشئ [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. حدّد نوع الإحداثيات عبر [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/) باستخدام قيم المثال.
1. عيّن الدقة عبر [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/) باستخدام قيم المثال.
1. اضبط وضع عرض النموذج عبر [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/) باستخدام قيم المثال.
1. عيّن صفحة البدء عبر [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/) باستخدام قيم المثال.
1. أعِدّ عرض الصفحة مع [PdfConverter::DoConvert()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/doconvert/).
1. تحقق من صورة أخرى باستخدام [PdfConverter::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/hasnextimage/).
1. اكتب كل صورة باستخدام [PdfConverter::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/getnextimage/).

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

## تحويل مع استبدال الخط {#convert-with-font-substitution}

استبدل Helvetica مؤقتًا بـ Arial أثناء التصيير. أزل الاستبدال بعد التحويل وفي مسار الاستثناء.

1. أنشئ [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. أعِدّ عرض الصفحة مع [PdfConverter::DoConvert()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/doconvert/).
1. تحقق من صورة أخرى باستخدام [PdfConverter::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/hasnextimage/).
1. اكتب كل صورة باستخدام [PdfConverter::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/getnextimage/).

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

## دمج الصور عموديًا {#merge-images-vertically}

فرز مدخلات JPEG المتطابقة ودمجها عمودياً في إخراج JPEG.

1. ادمج تدفقات الصور المُعدة مع [PdfConverter::MergeImages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/mergeimages/).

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

## دمج الصور أفقياً {#merge-images-horizontally}

رتّب مدخلات JPEG المتطابقة ودمجها أفقيًا في مخرجات JPEG.

1. ادمج تدفقات الصور المُعدة مع [PdfConverter::MergeImages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/mergeimages/).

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

## دمج الصور بوضع المركز {#merge-images-with-center-mode}

اجمع ملفات JPEG المتطابقة باستخدام وضع المركز ومعاملات التباعد 2 في 2 المقدمة.

1. ادمج تدفقات الصور المُعدة مع [PdfConverter::MergeImages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/mergeimages/).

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

## إنشاء ملف TIFF متعدد الصفحات من الصور {#create-a-multipage-tiff-from-images}

إنشاء صفحة PDF واحدة لكل صورة إدخال وعرض المستند المؤقت إلى ملف TIFF متعدد الصفحات بعمق 24 بت ودقة 72 DPI.

1. اجمع ورتّب صور الإدخال المطابقة.
1. أنشئ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وأضف صفحة واحدة تحتوي على كل صورة مدخلة.
1. اضبط [TiffSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffsettings/) لإخراج 24‑بت ودقة 72 DPI.
1. اكتب ملف TIFF متعدد الصفحات باستخدام [TiffDevice::Process()](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffdevice/process/) واغلق تدفق الإخراج.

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

## ضع الصور المدمجة في ملف PDF {#place-merged-images-in-a-pdf}

ادمج الصور المدخلة عموديًا، ضع الصورة المدمجة على صفحة PDF جديدة، واحفظ ملف PDF.

1. أنشئ أو فتح [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وجهِّز صفحاته كما هو موضح.
1. ادمج تدفقات الصور المُعدة مع [PdfConverter::MergeImages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/mergeimages/).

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
