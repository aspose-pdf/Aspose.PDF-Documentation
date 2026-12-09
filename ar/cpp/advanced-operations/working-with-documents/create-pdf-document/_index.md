---
title: إنشاء مستندات PDF بلغة C++
linktitle: إنشاء مستندات PDF
type: docs
weight: 10
url: /ar/cpp/create-pdf-document/
description: إنشاء مستندات PDF من النص وجعل ملفات PDF الممسوحة ضوئيًا قابلة للبحث باستخدام Tesseract OCR عبر Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إنشاء ملفات PDF نصية ومستندات ممسوحة ضوئياً قابلة للبحث بلغة C++
Abstract: تعلم كيفية إنشاء صفحة PDF تحتوي على نص باستخدام Aspose.PDF for C++. استخدم رد اتصال hOCR خارجي من Tesseract لإضافة نص قابل للبحث إلى PDF ممسوح ضوئياً، أو قم بتحويل الصفحات إلى صور ودمج مخرجات PDF من Tesseract.
---

إنشاء مستندات PDF من النص وجعل ملفات PDF الممسوحة ضوئيًا قابلة للبحث باستخدام Tesseract OCR عبر Aspose.PDF for C++.

تغطي الأمثلة أدناه ثلاث تدفقات عمل: إنشاء مستند جديد، وإضافة نص OCR عبر استدعاء hOCR، وإعادة بناء مستند من الصفحات المرسومة. كل دالة تقبل مسار PDF الإخراج عبر `outputFile`. تقبل أمثلة OCR أيضًا ملف PDF موجود عبر `inputFile`.

## إنشاء PDF بنص

المثال التالي ينشئ ملف PDF من صفحة واحدة يحتوي على **Hello World!**. الـ `outputFile` المعامل يحدد مسار ملف PDF الوجهة. جديد `Document` ليس لديه صفحات، لذا أضف صفحة قبل إضافة النص.

1. أنشئ كائنًا من الفئة [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أضف صفحة من خلال [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. أضف [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) يحتوي على Hello World! إلى فقرات الصفحة.
1. احفظ النتيجة باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateNewDocument(String outputFile) {
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Hello World!"));
    document->Save(outputFile);
}
```

## إنشاء PDF قابل للبحث باستخدام رد نداء hOCR

قم بتثبيت Tesseract وبيانات اللغة المطلوبة بشكل منفصل. يقوم رد النداء باستدعاء برنامج OCR خارجي؛ تقوم Aspose.PDF باستهلاك ناتج hOCR الخاص به لإضافة نص قابل للبحث إلى ملف PDF الممسوح ضوئيًا. يحتوي hOCR على النص المعترف به وموقعه داخل الصورة.

مجموعة `tesseractExecutable` إلى الملف التنفيذي المثبت و `language` إلى رمز لغة مثبت، مثل `eng`. مجموعة `tessdata` إلى دليل language-data الخاص بك. يمرّر المثال هذا المسار إلى Tesseract عبر `TESSDATA_PREFIX`.

تفتح الدالة `CreateSearchablePdf` ملف PDF الممسوح وتمرّر `Document::CallBackGetHocr` استدعاء إلى `Convert(callback, true)`. يكتب الاستدعاء الراجع كل صورةٍ مُزودة إلى bitmap مؤقت وينتظر انتهاء Tesseract. يزيل كائن التنظيف bitmap وملف hOCR عندما يعيد الاستدعاء الراجع أو يحدث استثناء.

1. قدّم مسار الملف التنفيذي لـ Tesseract ورمز لغة OCR مثبت.
1. أنشئ `Document::CallBackGetHocr` دالة رد نداء تقوم بحفظ كل صورة كملف bitmap مؤقت.
1. شغّل Tesseract لإنشاء hOCR وتحقق من رمز الخروج الخاص به.
1. اقرأ مخرجات hOCR ونظّف الملفات المؤقتة.
1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. استدعِ [Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) مع الاستدعاء العكسي وتحقق من النتيجة المعادة.
1. احفظ النتيجة باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <filesystem>
#include <functional>
#include <system/diagnostics/process.h>
#include <system/diagnostics/process_start_info.h>
#include <system/diagnostics/process_window_style.h>
#include <system/console.h>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/path.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateSearchablePdf(String inputFile, String outputFile)
{
	String tesseractExecutable ( u"C:\\Program Files\\Tesseract-OCR\\tesseract.exe");
	String language ( u"eng");

    Document::CallBackGetHocr callback(
        std::function<String(const SharedPtr<System::Drawing::Image>&)>(
        [tesseractExecutable, language](const SharedPtr<System::Drawing::Image>& image) {
            const auto tempFile = System::IO::Path::GetTempFileNameSafe();
            struct TemporaryFiles {
                String path;
                ~TemporaryFiles() {
                    std::error_code error;
                    std::filesystem::remove(std::filesystem::path(path.ToWCS()), error);
                    std::filesystem::remove(std::filesystem::path((path + u".hocr").ToWCS()), error);
                }
            } cleanup{tempFile};
            auto bitmap = MakeObject<System::Drawing::Bitmap>(image);
            bitmap->Save(tempFile, System::Drawing::Imaging::ImageFormat::get_Bmp());
            const auto arguments = String::Format(u"\"{0}\" \"{0}\" -l \"{1}\" hocr", tempFile, language);
            auto info = MakeObject<Diagnostics::ProcessStartInfo>(tesseractExecutable, arguments);
			const String tessdata(u"C:\\Program Files\\Tesseract-OCR\\tessdata");
			info->get_EnvironmentVariables()->Add(u"TESSDATA_PREFIX", tessdata);
            info->set_UseShellExecute(false);
            info->set_CreateNoWindow(false);
            info->set_WindowStyle(Diagnostics::ProcessWindowStyle::Normal);
            auto process = Diagnostics::Process::Start(info);
            if (process == nullptr) {
                throw InvalidOperationException(u"Could not start Tesseract.");
            }
            process->WaitForExit();
            if (process->get_ExitCode() != 0) {
                throw InvalidOperationException(u"Tesseract failed to generate hOCR.");
            }
            return System::IO::File::ReadAllText(tempFile + u".hocr");
        }));
    auto document = MakeObject<Document>(inputFile);
    if (!document->Convert(callback, true)) {
        throw InvalidOperationException(u"Searchable PDF conversion failed.");
    }
    document->Save(outputFile);
}
```

## إنشاء PDF قابل للبحث من الصفحات المعروضة

يستخدم المثال `CreateSearchablePdf2` إخراج PDF الخاص بـ Tesseract بدلاً من رد الاتصال hOCR. يقوم بتحويل كل صفحة مصدر إلى صورة PNG بدقة 600 DPI، ويشغل Tesseract لإنشاء PDF قابل للبحث لتلك الصورة، ويدمج ملفات PDF المُنشأة بترتيب الصفحات. يتم إعادة بناء النتيجة من الصور التي تم عرضها، لذا لا يتم الحفاظ على العناصر التفاعلية الموجودة وبنية المستند في هذا سير العمل.

قم بتثبيت Tesseract وبيانات اللغة المطلوبة قبل تشغيل المثال. تحديث `tesseractExecutable`, `language`, و `tessdata` لتثبيتك. يجب أن يكون دليل الإخراج موجودًا مسبقًا وقابلًا للكتابة. يعيد هذا المثال الاستخدام `page.png` و `page.pdf` في ذلك الدليل؛ استخدم دليلًا مخصصًا خاليًا من الملفات ذات تلك الأسماء وتجنب تشغيلات متداخلة. تُحذف الملفات المؤقتة بعد كل دمج ناجح، لكنها قد تبقى إذا فشل المعالجة.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ `PngDevice` بدقة 600 DPI.
1. حدد مسارات الملفات المؤقتة في دليل الإخراج.
1. أنشئ مستندًا فارغًا للنتيجة المدمجة.
1. عالج كل صفحة إلى ملف PNG المؤقت وأغلق تدفق الإخراج.
1. شغّل Tesseract مع الـ `pdf` خيار الإخراج وتحقق من رمز الخروج الخاص به.
1. ادمج ملف PDF الخاص بالصفحة المُولّد في المستند الناتج.
1. احذف الصورة المؤقتة وملف PDF الخاص بالصفحة.
1. احفظ ملف PDF القابل للبحث المدمج إلى `outputFile`.

```cpp
#include <filesystem>
#include <functional>
#include <system/diagnostics/process.h>
#include <system/diagnostics/process_start_info.h>
#include <system/diagnostics/process_window_style.h>
#include <system/console.h>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/path.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateSearchablePdf2(String inputFile, String outputFile)
{
	String tesseractExecutable ( u"C:\\Program Files\\Tesseract-OCR\\tesseract.exe");
	String language (u"eng");
	String tessdata(u"C:\\Program Files\\Tesseract-OCR\\tessdata");

	auto document = MakeObject<Document>(inputFile);
	auto pngDevice = MakeObject<Aspose::Pdf::Devices::PngDevice>(MakeObject<Aspose::Pdf::Devices::Resolution>(600));
	String outputDirectory = System::IO::Path::GetDirectoryName(outputFile);
    String tempImage = System::IO::Path::Combine(outputDirectory, u"page.png");
    String tempDoc = System::IO::Path::Combine(outputDirectory, u"page");
    String tempPdf = System::IO::Path::Combine(outputDirectory, u"page.pdf");
    String tempLog = System::IO::Path::Combine(outputDirectory, u"page.log");

	auto resultDocument = MakeObject<Document>();
	const auto arguments = String::Format(u"\"{0}\" \"{1}\" -l {2} --tessdata-dir \"{3}\" pdf", tempImage, tempDoc, language, tessdata);
	System::Console::WriteLine(u"Running Tesseract with arguments: " + arguments);
	for (const auto& page : document->get_Pages())
	{
		auto stream = System::IO::File::OpenWrite(tempImage);
		pngDevice->Process(page, stream);
		stream->Close();

		auto info = MakeObject<Diagnostics::ProcessStartInfo>(tesseractExecutable, arguments);
		info->set_UseShellExecute(false);
		info->set_CreateNoWindow(true);
		info->set_WindowStyle(Diagnostics::ProcessWindowStyle::Normal);
		auto process = Diagnostics::Process::Start(info);
		if (process == nullptr) {
		    throw InvalidOperationException(u"Could not start Tesseract.");
		}
		process->WaitForExit();
		if (process->get_ExitCode() != 0) {
		    throw InvalidOperationException(u"Tesseract failed to generate hOCR.");
		}

		resultDocument->Merge(MakeArray<String>({ tempPdf }));

		System::IO::File::Delete(tempImage);
		System::IO::File::Delete(tempPdf);
	}

	resultDocument->Save(outputFile);
}
```
