---
title: استخراج بيانات الجدول من PDF باستخدام C++
linktitle: استخراج البيانات من الجدول
type: docs
weight: 40
url: /ar/cpp/extract-data-from-table-in-pdf/
description: قراءة الجداول المكتشفة في PDF، تصفيتها حسب منطقة محددة، أو تحويل المستند إلى Excel باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: قراءة جداول PDF وتصديرها إلى Excel باستخدام C++
Abstract: تعرّف على كيفية التجوال عبر الجداول والصفوف والخلايا التي اكتشفها TableAbsorber في Aspose.PDF for C++. كما تقوم الأمثلة بتصفية الجداول وفق منطقة التعليق التوضيحي المربعة وتصدير مستند PDF إلى Excel.
---

قراءة الجداول المكتشفة في PDF، تصفيتها حسب منطقة محددة، أو تحويل المستند إلى Excel باستخدام Aspose.PDF for C++.

## قراءة الجداول المكتشفة

طباعة النص من الجداول المكتشفة في كل صفحة.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. مرّ على الصفحات.
1. أنشئ [TableAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/) وزيارة كل صفحة.
1. التنقل عبر الجداول المكتشفة، الصفوف، الخلايا، القطع، والقطاعات.
1. اجمع نص الخلية والقطعة باستخدام الفواصل واطبع كل صف.

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedRow.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedCell.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ExtractTablesFromPdf(System::String inputFile) {
    auto document = MakeObject<Document>(inputFile);
    for (auto& page : document->get_Pages()) {
        auto absorber = MakeObject<TableAbsorber>();
        absorber->Visit(page);

        for (auto& table : absorber->get_TableList()) {
            System::Console::WriteLine(u"Table");
            for (auto& row : table->get_RowList()) {
                auto rowText = MakeObject<System::Text::StringBuilder>();
                for (auto& cell : row->get_CellList()) {
                    if (rowText->get_Length() > 0) {
                        rowText->Append(u"|");
                    }
                    auto cellText = MakeObject<System::Text::StringBuilder>();
                    for (auto& fragment : cell->get_TextFragments()) {
                        auto fragmentText = MakeObject<System::Text::StringBuilder>();
                        for (auto& segment : fragment->get_Segments()) {
                            fragmentText->Append(segment->get_Text());
                        }
                        if (cellText->get_Length() > 0) {
                            cellText->Append(u"|");
                        }
                        cellText->Append(fragmentText);
                    }
                    rowText->Append(cellText);
                }
                System::Console::WriteLine(rowText);
            }
        }
    }
}
```

## قراءة الجداول داخل توضيح مربع

استخدم أول تعليقة مربعة في الصفحة 1 كمرشح للمنطقة.

تستخدم فحوصات الحدود عدم المساواة الصارمة؛ تُستبعد الجداول التي تلامس حدود التعليقة.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. ابحث عن أول تعليقة مربعة في الصفحة 1.
1. ارجع إذا لم يتم العثور على أي تعليقة مربعة.
1. انتقل إلى الصفحة باستخدام [TableAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tableabsorber/).
1. قارن كل مستطيل جدول مكتشف مع مستطيل التعليق التوضيحي.
1. اطبع الصفوف فقط للجداول التي تكون محصورة تمامًا داخل التعليق التوضيحي.

```cpp
#include <system/console.h>
#include <system/text/string_builder.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>

#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/TableAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedTable.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedRow.h>
#include <Aspose.PDF.Cpp/Text/TableAbsorber/AbsorbedCell.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Annotations;

void ExtractTableFromSpecificArea(System::String inputFile) {
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);

    SharedPtr<Annotation> squareAnnotation = nullptr;
    for (auto& annotation : page->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Square) {
            squareAnnotation = annotation;
            break;
        }
    }

    if (squareAnnotation == nullptr) {
        System::Console::WriteLine(u"No square annotation found.");
        return;
    }

    auto absorber = MakeObject<TableAbsorber>();
    absorber->Visit(page);

    for (auto& table : absorber->get_TableList()) {
        auto tableRect = table->get_Rectangle();
        auto annotationRect = squareAnnotation->get_Rect();

        bool isInRegion = annotationRect->get_LLX() < tableRect->get_LLX()
            && annotationRect->get_LLY() < tableRect->get_LLY()
            && annotationRect->get_URX() > tableRect->get_URX()
            && annotationRect->get_URY() > tableRect->get_URY();

        if (isInRegion) {
            for (auto& row : table->get_RowList()) {
                auto rowText = MakeObject<System::Text::StringBuilder>();
                for (auto& cell : row->get_CellList()) {
                    if (rowText->get_Length() > 0) {
                        rowText->Append(u"|");
                    }
                    auto cellText = MakeObject<System::Text::StringBuilder>();
                    for (auto& fragment : cell->get_TextFragments()) {
                        auto fragmentText = MakeObject<System::Text::StringBuilder>();
                        for (auto& segment : fragment->get_Segments()) {
                            fragmentText->Append(segment->get_Text());
                        }
                        if (cellText->get_Length() > 0) {
                            cellText->Append(u"|");
                        }
                        cellText->Append(fragmentText);
                    }
                    rowText->Append(cellText);
                }
                System::Console::WriteLine(rowText);
            }
        }
    }
}
```

## تصدير PDF إلى Excel

احفظ محتوى المستند كـ XLSX باستخدام خيارات تحويل Excel.

يقوم هذا بتحويل المستند إلى Excel؛ ولا يصدر نتيجة TableAbsorber المحددة.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [ExcelSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/excelsaveoptions/) وضع Format إلى XLSX.
1. مرّر مسار الإخراج وخيارات الحفظ إلى [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ExcelSaveOptions.h>

using namespace Aspose::Pdf;
using namespace System;

void ExportTablesToExcel(System::String inputFile, System::String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    auto excelSave = MakeObject<ExcelSaveOptions>();
    excelSave->set_Format(ExcelSaveOptions::ExcelFormat::XLSX);
    document->Save(outputFile, excelSave);
}
```
