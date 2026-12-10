---
title: معالجة ملفات PDF باستخدام LowCode في C++
linktitle: معالجة PDF باستخدام LowCode
type: docs
weight: 220
url: /ar/cpp/lowcode-pdf-processing/
description: حول، دمج، تسطيح، تشفير، وتوقيع ملفات PDF، استخراج النص، تسوية حقول النماذج، وإضافة الجداول باستخدام C++ LowCode API.
lastmod: "2026-12-07"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: استخدم C++ LowCode API لتحويل ومعالجة ملفات PDF
Abstract: تعلم كيفية تكوين مدخلات ومخرجات الملفات وتشغيل عمليات PDF باستخدام معالجات Aspose.PDF for C++ LowCode. تغطي الأمثلة تحويل DOCX، واستخراج النص، وتسوية النماذج، وlinearization، والتشفير، والتوقيع، وإنشاء الجداول، والدمج.
---

ال [Aspose::Pdf::LowCode](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/) الفضاء الاسمي يوفر معالجات للمهام الشائعة للـ PDF. أنشئ معالجًا وخياراته، وسجّل مسارات الإدخال والإخراج باستخدام [FileDataSource](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/filedatasource/), واتصل `Process()`. استخراج النص يعيد محتواه عبر a [ResultContainer](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/resultcontainer/).

أضف الشيفرة المصدرية ذات الصلة إلى مشروع مُكوّن باستخدام Aspose.PDF for C++، طبّق رخصتك، واستدعِ الدالة المثالّة مع مسارات ملفاتك. استخدم مسارات إدخال وإخراج مختلفة، وأنشئ دليل الإخراج قبل تشغيل مثال يكتب ملفًا.

## تحويل PDF إلى DOCX

تحويل ملف PDF إلى مستند Word باستخدام تنسيق الإخراج DOCX.

1. أنشئ [DocConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/docconverter/) و [PdfToDocOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/pdftodocoptions/).
2. اضبط تنسيق الحفظ إلى `SaveFormat::DocX`.
3. أضف مسار PDF الإدخال والمسار الإخراج `.docx` المسار، ثم الاستدعاء `Process()`.

```cpp
#include <Aspose.PDF.Cpp/LowCode/DocConverter/DocConverter.h>
#include <Aspose.PDF.Cpp/LowCode/DocConverter/PdfToDocOptions.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void ConvertPdfToDocx(String inputFile, String outputFile)
    {
        auto processor = MakeObject<DocConverter>();
        auto options = MakeObject<PdfToDocOptions>();
        options->set_SaveFormat(SaveFormat::DocX);
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## استخراج النص من ملف PDF

قراءة النص من ملف PDF وطباعة كل نتيجة إلى وحدة التحكم.

1. أنشئ [TextExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/textextractor/) و [TextExtractorOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/textextractoroptions/).
2. أضف مسار PDF الإدخال واستدع `Process()`.
3. مرّ على مجموعة النتائج وطباعة كل نتيجة باستخدام `ToString()`.

```cpp
#include <Aspose.PDF.Cpp/LowCode/TextExtractor/TextExtractor.h>
#include <Aspose.PDF.Cpp/LowCode/TextExtractor/TextExtractorOptions.h>
#include <Aspose.PDF.Cpp/LowCode/ResultContainer.h>
#include <Aspose.PDF.Cpp/LowCode/IOperationResult.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>
#include <system/console.h>
#include <system/collections/list.h>
namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void ExtractPdfText(String inputFile)
    {
        auto processor = MakeObject<TextExtractor>();
        auto options = MakeObject<TextExtractorOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));

        // Text extraction returns text through the result collection.
        auto results = processor->Process(options);
        for (const auto& result : results->get_ResultCollection())
        {
            Console::WriteLine(result->ToString());
        }
    }
}
```

## تسطيح جميع حقول نموذج PDF

قم بتسوية كل حقل في نموذج PDF مملوء بحيث يصبح المظهر الظاهر له جزءًا من محتوى الصفحة.

1. أنشئ [FormFlattener](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/formflattener/) و [FormFlattenAllFieldsOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/formflattenallfieldsoptions/).
2. أضف نموذج PDF المملوء ومسار PDF الناتج.
3. استدعِ `Process()` لحفظ النموذج المسطح.

```cpp
#include <Aspose.PDF.Cpp/LowCode/FormFlattener/FormFlattener.h>
#include <Aspose.PDF.Cpp/LowCode/FormFlattener/FormFlattenAllFieldsOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void FlattenFormFields(String inputFile, String outputFile)
    {
        auto processor = MakeObject<FormFlattener>();
        // Use a PDF containing filled form fields as input.
        auto options = MakeObject<FormFlattenAllFieldsOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## تحويل PDF إلى تنسيق خطي

قم بتحضير ملف PDF للتحميل المتسلسل عن طريق حفظ نسخة مخططة خطيًا.

1. أنشئ [Optimizer](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/optimizer/) و [OptimizeOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/optimizeoptions/).
2. أضف مسارات PDF للإدخال والإخراج.
3. استدعِ `Process()` لإنشاء ملف PDF خطي.

```cpp
#include <Aspose.PDF.Cpp/LowCode/Optimizer/Optimizer.h>
#include <Aspose.PDF.Cpp/LowCode/Optimizer/OptimizeOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void OptimizePdf(String inputFile, String outputFile)
    {
        auto processor = MakeObject<Optimizer>();
        // OptimizeOptions requests document linearization.
        auto options = MakeObject<OptimizeOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## تشفير ملف PDF باستخدام AES-256

احمِ ملف PDF باستخدام كلمة مرور المالك وكلمة مرور المستخدم وقم بتقييد أذونات المستخدم باستخدام إعداد ForbidAll.

1. أنشئ [Security](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/security/) معالج.
2. أنشئ [EncryptionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/encryptionoptions/) مع كلمات مرور المالك والمستخدم، وإعداد امتياز ForbidAll المسبق، وخوارزمية AES-256.
3. أضف مسارات PDF للمدخلات والمخرجات، ثم استدعِ `Process()`.
4. اقرأ نتيجة العملية الأولى واطبع مسار الإخراج الذي تم إرجاعه بواسطة `ToFile()`.

```cpp
#include <Aspose.PDF.Cpp/LowCode/Security/Security.h>
#include <Aspose.PDF.Cpp/LowCode/Security/EncryptionOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <Aspose.PDF.Cpp/LowCode/ResultContainer.h>
#include <Aspose.PDF.Cpp/LowCode/IOperationResult.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileResult.h>
#include <system/string.h>
#include <system/console.h>
#include <system/collections/list.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void EncryptPdf(String inputFile, String outputFile, String ownerPassword, String userPassword)
    {
        auto processor = MakeObject<Aspose::Pdf::LowCode::Security>();
        auto options = MakeObject<EncryptionOptions>(ownerPassword, userPassword,
            Aspose::Pdf::Facades::DocumentPrivilege::get_ForbidAll(),
            Aspose::Pdf::CryptoAlgorithm::AESx256);
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        auto result = processor->Process(options)->get_ResultCollection()->idx_get(0);
        Console::WriteLine(u"Encrypted PDF saved to: " + result->ToFile());
    }
}
```

## إضافة توقيع رقمي مرئي إلى PDF

قم بتوقيع الصفحة الأولى من ملف PDF وضع توقيعًا مرئيًا في مستطيل محدد. استخدم ملف PDF يحتوي على صفحة واحدة على الأقل وشهادة PFX أو P12 التي تحتوي على المفتاح الخاص.

1. أنشئ [Signature](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/signature/) المعالج والتهيئة [SignOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/signoptions/) مع مسار الشهادة وكلمة المرور.
2. عيّن رقم الصفحة إلى 1، فعّل رؤية التوقيع، وحدد المستطيل وسبب التوقيع.
3. أضف مسارات PDF للمدخلات والمخرجات، ثم استدعِ `Process()` لحفظ ملف PDF الموقع.

```cpp
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <Aspose.PDF.Cpp/LowCode/Signature/Signature.h>
#include <Aspose.PDF.Cpp/LowCode/Signature/SignOptions.h>
#include <Aspose.PDF.Cpp/LowCode/IDataSource.h>
#include <system/string.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void SignPdf(String inputFile, String outputFile, String certificateFile, String certificatePassword)
    {
        auto processor = MakeObject<Signature>();
        // Supply a PFX/P12 certificate containing the private key.
        auto options = MakeObject<SignOptions>(certificateFile, certificatePassword);
        options->set_PageNumber(1);
        options->set_Visible(true);
        options->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(50, 50, 250, 120));
        options->set_Reason(u"Document approval");
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## إضافة جدول إلى ملف PDF

أضف جدولًا من عمودين يحتوي على صف عنوان واحد وصف بيانات واحد إلى ملف PDF موجود.

1. أنشئ [TableGenerator](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablegenerator/) و [TableOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tableoptions/). أضف مسارات PDF للإدخال والإخراج.
2. استدعِ طريقة AddTable على الخيارات، ثم استخدم [TableBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablebuilder/) و [TableRowBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablerowbuilder/) لإنشاء صفين، كل صف يحتوي على خليتين.
3. استخدم [TableCellBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablecellbuilder/) لإضافة مقطع نص إلى كل خلية، ثم استدعاء طريقة Process لحفظ ملف PDF.

```cpp
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/TableGenerator.h>
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/TableOptions.h>
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/Builder/TableRowBuilder.h>
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/Builder/TableCellBuilder.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>
#include <Aspose.PDF.Cpp/Generator/BaseParagraph.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <system/array.h>
namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void AddTableToPdf(String inputFile, String outputFile)
    {
        auto processor = MakeObject<TableGenerator>();
        auto options = MakeObject<TableOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));

        auto table = options->AddTable();
        auto header = table->AddRow();
        header->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Document") }));
        header->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Status") }));

        auto row = table->AddRow();
        row->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Annual report") }));
        row->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Approved") }));
        processor->Process(options);
    }
}
```

## دمج مستندين PDF

دمج ملفي PDF في ملف واحد. تظهر الصفحات من الإدخال الأول قبل الصفحات من الإدخال الثاني.

1. أنشئ [Merger](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/merger/) و [MergeOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/mergeoptions/).
2. أضف مساري PDF المدخلين بالترتيب الذي يجب أن تظهر فيه صفحاتهما.
3. أضف مسار PDF الناتج واستدعِ `Process()` لكتابة الملف المدمج.

```cpp
#include <Aspose.PDF.Cpp/LowCode/Merger/Merger.h>
#include <Aspose.PDF.Cpp/LowCode/Merger/MergeOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void MergePdfDocuments(String firstInputFile, String secondInputFile, String outputFile)
    {
        auto processor = MakeObject<Merger>();
        auto options = MakeObject<MergeOptions>();
        // Input order determines the page order in the merged document.
        options->AddInput(MakeObject<FileDataSource>(firstInputFile));
        options->AddInput(MakeObject<FileDataSource>(secondInputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

انظر إلى [Aspose.PDF for C++ مرجع API](https://reference.aspose.com/pdf/cpp/) لـ API الكامل.
