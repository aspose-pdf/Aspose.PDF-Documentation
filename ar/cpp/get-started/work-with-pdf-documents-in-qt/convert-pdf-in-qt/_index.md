---
title: "تحويل ملفات PDF في تطبيق Qt Widgets"
linktitle: "تحويل ملفات PDF باستخدام Qt"
type: docs
weight: 10
url: /ar/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/
description: "استخدام Qt Widgets لواجهة المحول وAspose.PDF for C++ لحفظ ملفات PDF بصيغ DOCX أو XLSX أو PDF/A-2b."
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
---

يُظهر العنصر النماذجي `pdf-cpp-qt-converter` كيفية استخدام Qt و Aspose.PDF for C++ في تطبيق واحد مع أدنى قدر من الارتباط. توفر ويدجات Qt الواجهة المكتبية لتحديد PDF، واختيار تنسيق الإخراج، والإبلاغ عن النتيجة. تقوم Aspose.PDF بفتح PDF المحدد، وتحويله إلى تنسيق DOCX أو XLSX أو PDF/A-2b، ثم حفظ النتيجة إلى جانب الملف الأصلي.

يقوم معالج الزر بتوصيل الجزأين معًا. يقوم بقراءة المسار المحدد والتنسيق من عناصر تحكم Qt، ثم يستخدم واجهات برمجة تطبيقات Aspose.PDF لمعالجة المستند.

## 1. بناء أداة التحويل

استخدم Qt 5 أو Qt 6 مع Widgets و[متطلبات البناء المشتركة](/pdf/ar/cpp/work-with-pdf-documents-in-qt/#before-you-begin).

### إعداد الهدف Qt

في `CMakeLists.txt`، اطلب CMake الإصدار 3.16 وC++17. مكّن `CMAKE_AUTOUIC` حتى يقوم CMake بإنشاء `ui_dialog.h` من `dialog.ui`، وفعّل `CMAKE_AUTOMOC` حتى يقوم بإنشاء كود كائنات ميتا لـ `Q_OBJECT` المُعلَن في `dialog.h`. كما يفعّل النموذج أيضًا `CMAKE_AUTORCC` لملفات الموارد الخاصة بـ Qt. [CMake Qt integration](https://cmake.org/cmake/help/v3.28/manual/cmake-qt.7.html)

يُحدد الاستدعاء الأول لـ `find_package()` ما إذا كان سيتم استخدام Qt 6 أو Qt 5، ثم يُعين القيمة `QT_VERSION_MAJOR`. ويقوم الاستدعاء الثاني بتحميل مكتبة Widgets للإصدار المحدد. ويُبنَى `SimplePdfConverter` باستخدام مكونات `main.cpp` و `dialog.cpp` و `dialog.h` و `dialog.ui`، ثم يُربط بـ `Qt${QT_VERSION_MAJOR}::Widgets`. وفي سطح مكتب Linux، يستخدم العنصر النموذجي `qt_add_executable()` لـ Qt 6 و `add_executable()` لـ Qt 5. وفي حالة Qt 6، يؤجل `MANUAL_FINALIZATION` التوقيع النهائي حتى استدعاء `qt_finalize_executable()` في نهاية الملف. [Qt target creation and finalization](https://doc.qt.io/qt-6/qt-add-executable.html)

### إضافة حزمة Aspose.PDF SDK

بعد إنشاء الهدف (target)، قم بتحديد مسارات الترويسات (headers) والمكتبات بالنسبة لمجلد مشروع العنصر النموذجي. ويحتوي SDK المُضمّن لـ Linux x86-64 على مكتبتين مشتركتين (shared libraries). قم بربط مكتبة Aspose.PDF ووقت تشغيل CodePorting، وأضف كلا المجلدين المحتويين على الترويسات (headers) بحيث تُحل الاستدعاءات مثل `<Aspose.PDF.Cpp/Document.h>` و `<system/exception.h>` بشكل صحيح.

~~~cmake
set(ASPOSE_PDF_INCLUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/include")
set(ASPOSE_PDF_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so")
set(ASPOSE_PDF_TRANSLATOR_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so")
~~~

يقوم العينة بالتحقق من `Document.h` وكلا المكتبتين أثناء وقت التكوين، ثم تتوقف مع ظهور خطأ يشير إلى الملف أو المجلد المفقود. بعد ذلك، تضيف العينة مسارات التضمين وتربط المكتبتين، وتحدد `BUILD_RPATH` إلى دليل `lib/` الخاص بالعينة، بحيث يمكن للتنفيذ في شجرة البناء العثور على المكتبات المُضمنة عند التشغيل.

~~~cmake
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
~~~

افتح طرفيّة (shell) في جذر مشروع العينة وشغّل عملية البناء.

~~~bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
~~~

## 2. إعداد مربع حوار المحول

في `main.cpp`، أنشئ `QApplication`، واعرض `Dialog`، ثم ابدأ حلقة الأحداث. في Qt Designer، افتح `dialog.ui` لعرض نافذة **Simple PDF Converter**. يقع حقل الحالة المُعد للقراءة فقط في الأعلى، مع حقل **Path** القابل للتحرير تحته. يقع **Browse** تحت حقل المسار على اليمين. توجد الخيارات الثلاثة للتنسيق مكدسة على اليسار، مع **Convert** تحتها.

| التحكم | اسم كائن Qt Designer | الغرض |
| --- | --- | --- |
| حالة حقل للقراءة فقط | `lineEdit_2` | يُظهر ما إذا كان الإدخال جاهزًا، أو المسار المحفوظ، أو الخطأ. |
| حقل **Path** | `lineEdit` | يقبل مسارًا مُعدَّنًا أو المسار المُحدَّد عبر **Browse**. |
| **Browse** زر | `pushButton` | يفتح منتقي ملفات PDF. |
| **to DOCX**، **to XLSX**، **to PDF/A** | `radioButton`, `radioButton_2`, `radioButton_3` | يحدد تنسيق الإخراج. يتم اختيار DOCX تلقائيًا عند فتح النافذة. |
| زر **Convert** | `pushButton_2` | يبدأ التحويل. يُعطل الزر عند بدء التشغيل. |

يستدعي المُنشئ `ui->setupUi(this)` لإنشاء واجهات المستخدم. يقوم Qt بتوصيل إشارة `clicked` لكل زر تلقائيًا بالفتح الخاص المقابل في `dialog.h` باستخدام `on_<object_name>_<signal_name>()`. حافظ على تزامن أسماء الكائنات والفتحات إذا قمت بإعادة تسمية زر في مُصمم Qt. [Qt automatic slot connections](https://doc.qt.io/qt-6/qmetaobject.html#connectSlotsByName)

### معالجة النقر على زر الاستعراض

يفتح `on_pushButton_clicked()` المسار **Select a PDF file** في دليل المنزل الخاص بالمستخدم مع تطبيق فلتر `*.pdf`. وعندما يختار المستخدم ملفًا، ينسخ المُعالِج مساره إلى `lineEdit`. أما عند إلغاء العملية، فتعيد المسار الفارغ، مما يحافظ على قيمة الحقل الحالية.

~~~cpp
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
~~~

سواءً أكان المستخدم يُدخل المسار يدويًّا أو يختاره عبر **Browse**، فإن تغيير الحقل يُطلِق `validateInputFile()` من خلال إشارة `textChanged` الخاصة به. وتُجَرِّد عملية التحقق المسار من أي مسافات زائدة، وتتحقق من أن المسار يشير إلى ملف موجود بالفعل، ثم تُقارِن لاحقة الملف مع `pdf` دون تمييز بين الحروف الكبيرة والصغيرة. ويُحدِّث الحوار حالة الحالة ويُمكِّن **Convert** فقط بعد اجتياز هذه الفحوصات بنجاح.

## 3. تحويل ملف PDF المحدد وحفظه

### التحقق من الإدخال واختيار مسار الإخراج

1. في `Dialog::on_pushButton_2_clicked()`، اقرأ واقتطع المسار الحالي مرة أخرى. تحقق من وجود مسار فارغ أو ملف مفقود أو لاحقة مختلفة عن `.pdf`. ويُستخدم هذا للإمساك بالتغييرات مثل نقل الملف بعد تفعيل **Convert** من خلال مربع الحوار. وفي حالة الفشل، اكتب السبب في `lineEdit_2` ثم ارجع.
2. اقرأ زر الراديو المُحدّد واختر اللاحقة `docx` أو `xlsx` أو `pdf`. وإذا لم يُحدّد أي خيار، أظهر خطأً ثم ارجع.
3. استخدم `QFileInfo::completeBaseName()` ودليل المصدر لبناء `<base>_convert.<extension>`. على سبيل المثال، يؤدي اختيار **to PDF/A** لـ `report.v2.pdf` إلى إنتاج `report.v2_convert.pdf` بجانب المُدخلات.

~~~cpp
const QString outputPath = sourceInfo.dir().filePath(
    QStringLiteral("%1_convert.%2").arg(sourceInfo.completeBaseName(), outputExtension));
~~~

### تشغيل التحويل المحدّد

بمجرد حصول معالج Qt على مسار الإدخال ومسار الإخراج والصيغة، حمّل الملف المصدر في كائن `Document` من Aspose.PDF داخل كتلة `try`. يستخدم مساعد `toSystemString()` مسارات Qt ويحولها إلى سلاسل Aspose باستخدام UTF-8. ولتحويل DOCX أو XLSX، مرِّر خيارات الحفظ المقابلة إلى `Document::Save()`.أما في حالة PDF/A-2b، استدعِ `Document::Convert()` قبل الحفظ.

~~~cpp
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
~~~

بالنسبة إلى PDF/A، يسمح `ConvertErrorAction::Delete` للـ SDK بإزالة المحتوى الذي لا يمكن تحويله. ويُكتب سجل التحويل إلى `<output>.log.xml`. وإذا أعاد `Convert()` القيمة `false`، يعرض المعالج مسار السجل ثم يعود دون حفظ ملف PDF.

إذا أدى التحميل أو التحويل أو الحفظ إلى رمي استثناء Aspose.PDF أو استثناء معياري من لغة C++، يعرض المعالج رسالة الاستثناء في حقل الحالة ثم يعود. وبعد الحفظ الناجح، يعرض `Success:` متبوعًا بمسار المخرجات.

## 4. الالتشغيل والتحقق من النتائج

~~~bash
./build/SimplePdfConverter
~~~

1. انقر على **Browse** وحدّد ملف PDF في دليل قابل للكتابة، مثل `report.pdf`.
2. حدد **to DOCX**، ثم انقر على **Convert**. تحقق من حقل الحالة وافتح `report_convert.docx`.
3. كرر مع **to XLSX** و **to PDF/A**. تحقق من `report_convert.xlsx` و `report_convert.pdf` وسجل التحويل إلى PDF/A `report_convert.pdf.log.xml`.

[العودة إلى العمل مع ملفات PDF في Qt](/pdf/ar/cpp/work-with-pdf-documents-in-qt/)
