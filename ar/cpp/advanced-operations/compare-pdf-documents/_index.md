---
title: قارن مستندات PDF بلغة C++
linktitle: قارن PDF
type: docs
weight: 130
url: /ar/cpp/compare-pdf-documents/
description: قارن صفحات PDF والمستندات بالكامل بلغة C++ مع مخرجات PDF جنبًا إلى جنب، وتقارير رسومية، وصور فرق بصيغة PNG.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: اكتشف اختلافات صفحات PDF والمستندات في C++
Abstract: تعلم كيفية مقارنة الصفحات المختارة أو مستندات PDF بالكامل باستخدام Aspose.PDF for C++. استخدم المقارنات جنبًا إلى جنب، وتقارير PDF الرسومية، وصور PNG لمراجعة الاختلافات.
---

يوفر Aspose.PDF for C++ واجهات برمجة تطبيقات لمقارنة صفحات PDF المختارة أو المستندات بالكامل. استخدم [SideBySidePdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/) لأزواج الصفحات المحددة و [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) للفروقات المستندة إلى الصور وتقارير PDF الرسومية.

الأمثلة التالية تقبل مسارات ملفات الإدخال والإخراج. قم بتكوين مشروعك لتضمين وربط Aspose.PDF for C++ وأنشئ دلائل الإخراج قبل تشغيل الدوال.

## قارن الصفحات وصدّر صور الفروقات

تصدير الاختلافات الرسومية بين الصفحة الأولى من كل ملف PDF مدخل كصورة PNG. المثال أيضًا يحفظ صورة الوجهة التي تم إعادة بنائها.

1. افتح كلا ملفي PDF المدخلين كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) الكائنات.
1. أنشئ [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) واختر الصفحة 1 من كل مستند.
1. استدعِ [GetDifference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) للحصول على [ImagesDifference](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) كائن.
1. أنشئ صورة فرق باستخدام DifferenceToImage()، باستخدام اللون الأحمر للتغييرات واللون الأبيض للخلفية.
1. احفظ صورة الفرق بصيغة PNG.
1. استرجع صورة الوجهة باستخدام GetDestinationImage() واحفظها بصيغة PNG.
1. أفرغ نتيجة المقارنة باستخدام Dispose().

```cpp

#include <iostream>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Comparison/GraphicalComparison/GraphicalPdfComparer.h>
#include <Aspose.PDF.Cpp/Comparison/GraphicalComparison/ImagesDifference.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparePdfWithGetDifferenceMethod(System::String inputFile1, System::String inputFile2,
    System::String diffOutputFile, System::String destinationOutputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto comparer = MakeObject<GraphicalPdfComparer>();
    auto imagesDifference = comparer->GetDifference(document1->get_Pages()->idx_get(1),
        document2->get_Pages()->idx_get(1));

    auto differenceImage = imagesDifference->DifferenceToImage(Color::get_Red(), Color::get_White());
    differenceImage->Save(diffOutputFile, System::Drawing::Imaging::ImageFormat::get_Png());
    auto destinationImage = imagesDifference->GetDestinationImage();
    destinationImage->Save(destinationOutputFile, System::Drawing::Imaging::ImageFormat::get_Png());
    imagesDifference->Dispose();

    std::cout << "Difference images saved to " << diffOutputFile << " and " << destinationOutputFile << std::endl;
}
```

## قارن صفحات محددة جنبًا إلى جنب

قارن الصفحة الأولى من كل ملف PDF واحفظ الصفحات المحددة في ملف PDF ناتج. يجب أن يحتوي كل من المستندين المدخلين على صفحة واحدة على الأقل.

تبدأ فهارس مجموعة الصفحات من 1. غيّر الفهارس المحددة لمقارنة زوج آخر من الصفحات. افتح الناتج في عرض صفحتين لتفحص الزوج جنبًا إلى جنب.

1. افتح كلا ملفي PDF المدخلين كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) الكائنات.
1. أنشئ [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).
1. مكّن علامات التغيير الإضافية وتعيين [ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) إلى IgnoreSpaces.
1. حدد الصفحة 1 من كل مستند.
1. مرّر الصفحات المحددة، ومسار الإخراج، والخيارات إلى [SideBySidePdfComparer::Compare()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/compare/).

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySideComparisonOptions.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySidePdfComparer.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparingSpecificPages(System::String inputFile1, System::String inputFile2, System::String outputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto options = MakeObject<SideBySideComparisonOptions>();
    options->set_AdditionalChangeMarks(true);
    options->set_ComparisonMode(ComparisonMode::IgnoreSpaces);

    SideBySidePdfComparer::Compare(document1->get_Pages()->idx_get(1),
        document2->get_Pages()->idx_get(1), outputFile, options);

    std::cout << "Specific pages comparison saved to " << outputFile << std::endl;
}
```

## قارن مستندات PDF الكاملة رسوميًا

أنشئ تقرير PDF يبرز الاختلافات الرسومية بين مستندين. قم بتكوين حساسية المقارنة، ولون التظليل، ودقة العرض قبل إنشاء التقرير.

1. افتح كلا ملفي PDF المدخلين كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) الكائنات.
1. أنشئ [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/).
1. اضبط عتبة المقارنة إلى 3.0٪ ولون التظليل إلى الأزرق.
1. اضبط دقة 300 dpi مع [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/).
1. استدعِ [CompareDocumentsToPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) مع كلًا من المستندين ومسار ملف الإخراج.

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Comparison/GraphicalComparison/GraphicalPdfComparer.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparePdfWithCompareDocumentsToPdfMethod(System::String inputFile1, System::String inputFile2,
    System::String outputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto comparer = MakeObject<GraphicalPdfComparer>();
    comparer->set_Threshold(3.0);
    comparer->set_Color(Color::get_Blue());
    comparer->set_Resolution(MakeObject<Devices::Resolution>(300));
    comparer->CompareDocumentsToPdf(document1, document2, outputFile);

    std::cout << "Graphical comparison saved to " << outputFile << std::endl;
}
```

## قارن المستندات بالكامل جنبًا إلى جنب

قارن ملفي PDF صفحة بصفحة واحفظ النتائج المعلمة في ملف PDF واحد. يبدل الناتج الصفحات من المستند الأول والثاني.

1. افتح كلا ملفي PDF المدخلين كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) الكائنات.
1. أنشئ [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).
1. مكّن علامات التغيير الإضافية وتعيين [ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) إلى IgnoreSpaces.
1. مرّر كلا المستندين، ومسار الإخراج، والخيارات إلى [SideBySidePdfComparer::Compare()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/compare/).
1. افتح ملف PDF الناتج في وضع العرض بصفحتين لمراجعة الصفحات المقابلة جنبًا إلى جنب.

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySideComparisonOptions.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySidePdfComparer.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparingEntireDocuments(System::String inputFile1, System::String inputFile2, System::String outputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto options = MakeObject<SideBySideComparisonOptions>();
    options->set_AdditionalChangeMarks(true);
    options->set_ComparisonMode(ComparisonMode::IgnoreSpaces);

    SideBySidePdfComparer::Compare(document1, document2, outputFile, options);

    std::cout << "Entire document comparison saved to " << outputFile << std::endl;
}
```
