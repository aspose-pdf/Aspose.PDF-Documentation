---
title: "تحويل ملفات PDF في تطبيق Qt Widgets"
linktitle: "تحويل ملفات PDF في Qt"
type: docs
weight: 10
url: /ar/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/
description: "استخدام Qt Widgets لواجهة المحول وAspose.PDF for C++ لحفظ ملفات PDF بصيغ DOCX أو XLSX أو PDF/A-2b."
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "إنشاء محول Qt PDF لملفات DOCX و XLSX و PDF/A-2b"
Abstract: "إنشاء نافذة حوار Qt Widgets تتحقق من مسار PDF وتحفظ الملف المحول بجوار الأصلي. تحقق من المخرجات وراجع سجل التحويل إذا فشل تحويل PDF/A-2b."
---

يُظهر العنصر النماذجي `pdf-cpp-qt-converter` كيفية استخدام Qt و Aspose.PDF for C++ في تطبيق واحد مع أدنى قدر من الارتباط. توفر ويدجات Qt الواجهة المكتبية لتحديد PDF، واختيار تنسيق الإخراج، والإبلاغ عن النتيجة. تقوم Aspose.PDF بفتح PDF المحدد، وتحويله إلى تنسيق DOCX أو XLSX أو PDF/A-2b، ثم حفظ النتيجة إلى جانب الملف الأصلي.

يقوم معالج الزر بتوصيل الجزأين معًا. يقوم بقراءة المسار المحدد والتنسيق من عناصر تحكم Qt، ثم يستخدم واجهات برمجة تطبيقات Aspose.PDF لمعالجة المستند.

## 1. بناء المحوّل

استخدم Qt 5 أو Qt 6 مع وحدة Widgets و[متطلبات البناء المشتركة](/pdf/ar/cpp/work-with-pdf-documents-in-qt/#before-you-begin).

### إعداد هدف Qt

في `CMakeLists.txt`، مطلوب CMake 3.16 و C++17. فعّل `CMAKE_AUTOUIC` حتى يقوم CMake بإنشاء `ui_dialog.h` من `dialog.ui`، وفَعّل `CMAKE_AUTOMOC` حتى يولد كود الكائن الوصفي لإعلان `Q_OBJECT` في `dialog.h`. العينة تُفعّل أيضًا `CMAKE_AUTORCC` لملفات موارد Qt. [تكامل Qt مع CMake](https://cmake.org/cmake/help/v3.28/manual/cmake-qt.7.html)

النداء الأول `find_package()` يختار Qt 6 أو Qt 5 ويضبط `QT_VERSION_MAJOR`. الثاني يحمل Widgets لذلك الإصدار. ابنِ `SimplePdfConverter` من `main.cpp`، `dialog.cpp`، `dialog.h`، و`dialog.ui`، ثم اربطها بـ `Qt${QT_VERSION_MAJOR}::Widgets`. على سطح المكتب Linux، العينة تستخدم `qt_add_executable()` لـ Qt 6 و`add_executable()` لـ Qt 5. بالنسبة لـ Qt 6، `MANUAL_FINALIZATION` يؤجل الانتهاء حتى استدعاء `qt_finalize_executable()` في نهاية الملف. [إنشاء هدف Qt وإنهاء إعداده](https://doc.qt.io/qt-6/qt-add-executable.html)

### إضافة حزمة Aspose.PDF SDK

بعد إنشاء الهدف، اضبط مسارات الرأس والمكتبة بالنسبة إلى دليل مشروع العينة. يحتوي SDK المضمن لنظام Linux x86-64 على مكتبتين مشاركتين. اربط مكتبة Aspose.PDF ووقت تشغيل CodePorting، وأضف كلا دليلَي الرأس حتى يتم حل التضمينات مثل `<Aspose.PDF.Cpp/Document.h>` و`<system/exception.h>`.

```cmake
set(ASPOSE_PDF_INCLUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/include")
set(ASPOSE_PDF_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so")
set(ASPOSE_PDF_TRANSLATOR_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so")
```

يتحقق العينة من `Document.h` وكلا المكتبتين أثناء وقت الإعداد ويتوقف بخطأ يحدد الملف أو الدليل المفقود. ثم يضيف مسارات التضمين، يربط المكتبات، ويضبط `BUILD_RPATH` إلى دليل `lib/` الخاص بالعينة حتى يتمكن البرنامج القابل للتنفيذ في شجرة البناء من العثور على المكتبات المضمنة أثناء التشغيل.

```cmake
target_include_directories(SimplePdfConverter PRIVATE
    "${ASPOSE_PDF_INCLUDE_DIR}"
    "${ASPOSE_PDF_INCLUDE_DIR}/asposecpplib"
)

target_link_libraries(SimplePdfConverter PRIVATE
    "${ASPOSE_PDF_LIBRARY}"
    "${ASPOSE_PDF_TRANSLATOR_LIBRARY}"
)

set_target_properties(SimplePdfConverter PROPERTIES
    BUILD_RPATH "${CMAKE_CURRENT_SOURCE_DIR}/lib"
)
```

افتح shell في جذر مشروع العينة وشغِّل عملية البناء.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. إعداد مربع حوار المحوّل

في `main.cpp`، أنشئ `QApplication`، اعرض `Dialog`، وابدأ حلقة الأحداث. في Qt Designer، افتح `dialog.ui` لتشاهد نافذة **Simple PDF Converter**. حقل حالة القراءة فقط يقع في الأعلى، مع الحقل القابل للتعديل **Path** أسفل ذلك. **Browse** يقع أسفل حقل المسار على اليمين. خيارات الصيغة الثلاثة مكدسة على اليسار، مع **Convert** تحتها.

| التحكم | اسم كائن Qt Designer | الغرض |
| --- | --- | --- |
| حقل الحالة للقراءة فقط | `lineEdit_2` | يعرض ما إذا كان الإدخال جاهزًا أو المسار المحفوظ أو خطأ. |
| حقل **Path** | `lineEdit` | يقبل مسارًا مكتوبًا يدويًا أو المسار المحدد عبر **Browse**. |
| زر **Browse** | `pushButton` | يفتح أداة اختيار الملفات PDF. |
| **to DOCX**, **to XLSX**, **to PDF/A** | `radioButton`, `radioButton_2`, `radioButton_3` | يختار تنسيق الإخراج. يتم اختيار DOCX عند فتح النافذة. |
| زر **Convert** | `pushButton_2` | يبدأ التحويل. الزر معطل عند بدء التشغيل. |

المُنشئ يستدعي `ui->setupUi(this)` لإنشاء الأدوات. يقوم Qt تلقائيًا بربط إشارة `clicked` لكل زر بالفتحة الخاصة المقابلة في `dialog.h` باستخدام `on_<object_name>_<signal_name>()`. حافظ على تزامن أسماء الكائن والفتحة إذا قمت بإعادة تسمية زر في Qt Designer. [اتصالات الفتحات التلقائية في Qt](https://doc.qt.io/qt-6/qmetaobject.html#connectSlotsByName)

### معالجة النقر على Browse

`on_pushButton_clicked()` يفتح **Select a PDF file** في دليل المنزل الخاص بالمستخدم مع مرشح `*.pdf`. عندما يختار المستخدم ملفًا، ينقل المعالج مساره إلى `lineEdit`. إلغاء العملية يرجع مسارًا فارغًا، لذا يتم الحفاظ على قيمة الحقل الحالية.

```cpp
void Dialog::on_pushButton_clicked()
{
    QString filePath = QFileDialog::getOpenFileName(
        this,
        tr("Select a PDF file"),
        QDir::homePath(),
        tr("PDF files (*.pdf)")
        );
    if (!filePath.isEmpty()) {
        ui->lineEdit->setText(filePath);
    }
}
```

سواءً كتب المستخدم مسارًا أو اختاره عبر **Browse**، فإن تغيير الحقل يطلق `validateInputFile()` عبر إشارة `textChanged` الخاصة به. تقوم عملية التحقق بقطع المسار، والتحقق من أنه يشير إلى ملف موجود، ومقارنة اللاحقة مع `pdf` دون اعتبار لحالة الأحرف. يقوم الحواري بتحديث الحالة ويفعل **Convert** فقط بعد نجاح هذه الفحوصات.

## 3. تحويل ملف PDF المحدد وحفظه

### التحقق من المدخلات واختيار مسار الإخراج

1. في `Dialog::on_pushButton_2_clicked()`، اقرأ وقم بتهيئة (trim) المسار الحالي مرة أخرى. تحقق من وجود مسار فارغ، أو ملف مفقود، أو لاحقة غير `.pdf`. يلتقط هذا التغييرات مثل نقل ملف بعد تمكين الحوار **Convert**. عند الفشل، اكتب السبب إلى `lineEdit_2` وارجع.
2. اقرأ زر الراديو المحدد واختر الامتداد `docx` أو `xlsx` أو `pdf`. إذا لم يتم اختيار أي خيار، اعرض خطأ وارجع.
3. استخدم `QFileInfo::completeBaseName()` ودليل المصدر لإنشاء `<base>_convert.<extension>`. على سبيل المثال، اختيار **to PDF/A** لـ `report.v2.pdf` ينتج `report.v2_convert.pdf` بجانب الإدخال.

```cpp
const QString outputPath = sourceInfo.dir().filePath(
    QStringLiteral("%1_convert.%2").arg(sourceInfo.completeBaseName(), outputExtension));
```

### تنفيذ التحويل المحدد

بمجرد حصول معالج Qt على مسار الإدخال ومسار الإخراج والصيغة، حمّل الملف المصدر في كائن `Document` من Aspose.PDF داخل كتلة `try`. يستخدم مساعد `toSystemString()` مسارات Qt ويحولها إلى سلاسل Aspose باستخدام UTF-8. ولتحويل DOCX أو XLSX، مرِّر خيارات الحفظ المقابلة إلى `Document::Save()`.أما في حالة PDF/A-2b، استدعِ `Document::Convert()` قبل الحفظ.

```cpp
auto document = System::MakeObject<Aspose::Pdf::Document>(toSystemString(sourcePath));

if (ui->radioButton->isChecked()) {
    auto options = System::MakeObject<Aspose::Pdf::DocSaveOptions>();
    options->set_Format(Aspose::Pdf::DocSaveOptions::DocFormat::DocX);
    document->Save(toSystemString(outputPath), options);
} else if (ui->radioButton_2->isChecked()) {
    auto options = System::MakeObject<Aspose::Pdf::ExcelSaveOptions>();
    options->set_Format(Aspose::Pdf::ExcelSaveOptions::ExcelFormat::XLSX);
    document->Save(toSystemString(outputPath), options);
} else {
    const QString logPath = outputPath + QStringLiteral(".log.xml");
    const bool converted = document->Convert(
        toSystemString(logPath),
        Aspose::Pdf::PdfFormat::PDF_A_2B,
        Aspose::Pdf::ConvertErrorAction::Delete);
    if (!converted) {
        ui->lineEdit_2->setText(tr("Error: PDF/A conversion failed. See %1").arg(logPath));
        return;
    }

    document->Save(toSystemString(outputPath));
}
```

بالنسبة لـ PDF/A، يسمح `ConvertErrorAction::Delete` لمجموعة تطوير البرامج بإزالة المحتوى الذي لا يمكن تحويله. يتم كتابة سجل التحويل إلى `<output>.log.xml`. إذا أعاد `Convert()` قيمة `false`، يعرض المعالج مسار السجل ويعود قبل حفظ PDF.

إذا ألقت عملية التحميل أو التحويل أو الحفظ استثناءً من نوع Aspose.PDF أو استثناءً قياسيًا في C++، يعرض المعالج رسالة الاستثناء في حقل الحالة ويعود. بعد عملية حفظ ناجحة، يعرض `Success:` متبوعًا بمسار الإخراج.

## 4. التشغيل والتحقق من النتائج

```bash
./build/SimplePdfConverter
```

1. انقر على **Browse** واختر PDF في دليل قابل للكتابة، مثل `report.pdf`.
2. اختر **to DOCX**، ثم انقر على **Convert**. تحقق من حقل الحالة وافتح `report_convert.docx`.
3. كرر باستخدام **to XLSX** و**to PDF/A**. تحقق من `report_convert.xlsx`، `report_convert.pdf`، وسجل التحويل PDF/A `report_convert.pdf.log.xml`.

[العودة إلى دليل PDF في Qt](/pdf/ar/cpp/work-with-pdf-documents-in-qt/)
