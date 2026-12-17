---
title: معالجة PDF تم إنشاؤه بواسطة Qt في C++
linktitle: معالجة ملفات PDF التي تم إنشاؤها بواسطة Qt
type: docs
weight: 20
url: /ar/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/
description: معالجة ما بعد لإنشاء PDF تم إنشاؤه بواسطة QPdfWriter الخاص بـ Qt باستخدام Aspose.PDF for C++ لحفظ نسخ منفصلة بصيغة PDF/A-3a ومشفَّرة بتقنية AES-256.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
---

يوضح مثال `pdf-cpp-qt-integration` كيفية إضافة معالجة لاحقة إلى سير عمل إنشاء ملفات PDF الذي يستخدم Qt بالفعل. يرسم Qt الصفحة باستخدام `QPainter` ويكتب ملف PDF مؤقت باستخدام `QPdfWriter`. بعد أن ينتهي Qt من الكتابة، يقوم Aspose.PDF for C++ بفتح ملف PDF عبر مسار الملف ويحفظ نسختين، إحداهما محوّلة إلى PDF/A-3a للأرشفة والأخرى مشفرة باستخدام AES-256.

## 1. بناء عينة التكامل

استخدم Qt 6.9 أو إصدار أحدث مع Core و Gui ومكوّن منصة offscreen، بالإضافة إلى [متطلبات البناء المشتركة](/pdf/ar/cpp/work-with-pdf-documents-in-qt/#before-you-begin). المصدر يستدعي `QPdfWriter::setAuthor()`، والتي قدمتها Qt في 6.9. [Qt QPdfWriter reference](https://doc.qt.io/qt-6/qpdfwriter.html)

### تكوين هدف Qt

في `CMakeLists.txt`، يلزم CMake 3.16 و C++17. الاتصال الأول `find_package()` يبحث عن Qt 6 أو Qt 5 ويضبط `QT_VERSION_MAJOR`. الثاني يحمل Core و Gui لتلك النسخة. اختر مجموعة أدوات Qt 6.9 أو أحدث لبناء العينة كما هو مكتوب. يوفر Core فئات الملف المؤقت والمسار والتسجيل. يوفر Gui `QGuiApplication`، `QPdfWriter`، و`QPainter`.

~~~cmake
find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Core Gui)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Core Gui)
~~~

### إضافة حزمة Aspose.PDF SDK

تشير العينة `AsposePdfSdkDir` إلى جذر المشروع وتحدد المسارات إلى المكتبتين المشتركين لنظام Linux x86-64 الموجودتين تحت `lib/`. يتوقف CMake عند وقت التكوين إذا كانت أي من المكتبتين مفقودة. يمرر هدف الواجهة `AsposePdfSdk` دلائل رؤوس SDK و CodePorting والمكتبات إلى `SimplePdfIntegration` عندما يربط البرنامج التنفيذي به. هذا يسمح لهدف واحد بحمل جميع إعدادات SDK. [مكتبات واجهة CMake](https://cmake.org/cmake/help/latest/command/add_library.html#interface-libraries)

~~~cmake
add_library(AsposePdfSdk INTERFACE)
target_include_directories(AsposePdfSdk INTERFACE
    "$<BUILD_INTERFACE:${AsposePdfSdkDir}/include>"
    "$<BUILD_INTERFACE:${AsposePdfSdkDir}/include/asposecpplib>"
)
target_link_libraries(AsposePdfSdk INTERFACE
    "${AsposePdfLibrary}"
    "${CodePortingLibrary}"
)

add_executable(SimplePdfIntegration
    main.cpp
)
target_link_libraries(SimplePdfIntegration PRIVATE
    Qt${QT_VERSION_MAJOR}::Core
    Qt${QT_VERSION_MAJOR}::Gui
    AsposePdfSdk
)
~~~

تشير `BUILD_RPATH` الخاصة بالتنفيذ إلى دليل `lib/` للمشروع. إذا قمت بتثبيت العينة، فإن قواعد التثبيت تضع الملف التنفيذي والمكتبات المشتركة في الدلائل القياسية للثنائيات والمكتبات في المنصة. `INSTALL_RPATH` يحدد موقع المكتبات المثبتة بالنسبة للملف التنفيذي.

من جذر مشروع العينة، قم بتكوين وبناء الملف التنفيذي.

~~~bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
~~~

## 2. كتابة PDF مؤقت باستخدام Qt

في `main.cpp`، اضبط `QT_QPA_PLATFORM` إلى `offscreen` قبل إنشاء `QGuiApplication`. يَـقوم تطبيق وحدة التحكم بتهيئة فئات الرسم في Qt بدون عرض، ويُشغِّل خطوات المعالجة في `main()`، ثم يخرج.

افتح `QTemporaryFile` في دليل النظام المؤقت. يستبدل Qt `XXXXXX` في القالب بقيمة فريدة. إذا فشل الفتح، سجل خطأ واخرج بالحالة `1`. احفظ اسم الملف الذي تم إنشاؤه وأغلق مقبض الملف حتى يتمكن `QPdfWriter` من فتح نفس المسار. يبقى كائن `QTemporaryFile` في نطاقه لإزالة الملف عندما تُعيد `main()`. [Qt QTemporaryFile reference](https://doc.qt.io/qt-6/qtemporaryfile.html)

~~~cpp
qputenv("QT_QPA_PLATFORM", "offscreen");
QGuiApplication app(argc, argv);

QTemporaryFile temporaryPdf(QDir::temp().filePath("simple-pdf-integration-XXXXXX.pdf"));
temporaryPdf.setAutoRemove(true);
if (!temporaryPdf.open())
{
    qCritical() << "Failed to create temporary PDF file.";
    return 1;
}

const QString temporaryPdfPath = temporaryPdf.fileName();
temporaryPdf.close();
~~~

مرّر المسار المؤقت إلى `QPdfWriter`. اضبط حجم الصفحة إلى A4، والدقة إلى 300 DPI، وعنوان المستند والمؤلف. تحقق من أن الرسام نشط قبل رسم النص التجريبي بخط Arial بحجم 16 نقطة. استدعِ `painter.end()` لإنهاء الكتابة قبل أن يفتح Aspose.PDF الملف.

~~~cpp
QPdfWriter writer(temporaryPdfPath);
writer.setPageSize(QPageSize(QPageSize::A4));
writer.setResolution(300);
writer.setAuthor("Aspose User");
writer.setTitle("Demo PDF");

QPainter painter(&writer);
if (!painter.isActive())
{
    qCritical() << "Failed to initialize PDF writer.";
    return 1;
}

painter.setFont(QFont("Arial", 16));
painter.drawText(200, 200, "Generated from a Qt 6 Console App!");
painter.end();
~~~

## 3. تحويل ملف PDF الذي أنشأه Qt إلى PDF/A-3a

ملف PDF المؤقت هو الإدخال للخطوتين التاليتين للمعالجة. أنشئ مساري الإخراج من دليل العمل الحالي. استخدم `toSystemString()` لتحويل مسارات Qt إلى نوع `System::String` الخاص بـ SDK، ثم استدعِ `convertToPdfA3a()` باستخدام مسار PDF المؤقت والمسار الخاص بـ `converted_pdfa_3a.pdf`.

يفتح المساعد المصدر كـ Aspose.PDF `Document` ويُمرّر `PDF_A_3A` في `PdfFormatConversionOptions`. إذا أبلغ `Convert()` عن الفشل، يسجل المساعد الخطأ ويعيد `false`، و`main()` يخرج بحالة `1`. بعد التحويل الناجح، يحفظ المساعد نسخة الأرشفة ويعيد `true`.

~~~cpp
bool convertToPdfA3a(const System::String &sourcePath,
                     const System::String &outputPath)
{
    auto pdfaDocument = System::MakeObject<Aspose::Pdf::Document>(sourcePath);
    auto pdfaOptions = System::MakeObject<Aspose::Pdf::PdfFormatConversionOptions>(
        Aspose::Pdf::PdfFormat::PDF_A_3A);

    if (!pdfaDocument->Convert(pdfaOptions))
    {
        qCritical() << "PDF/A 3a conversion failed.";
        return false;
    }

    pdfaDocument->Save(outputPath);
    return true;
}
~~~

## 4. حفظ نسخة مشفرة منفصلة

بعد حفظ النسخة الأرشيفية، يستدعي `main()` `createEncryptedPdf()` مع مسار ملف PDF المؤقت الأصلي والمسار الخاص بـ `encrypted.pdf`. يفتح المساعد المصدر كـ `Document` جديد، يطبق إعدادات التشفير، ويحفظ النتيجة. هذا يبقي النسخة الأرشيفية متاحة للتحقق من صحة PDF/A.

~~~cpp
void createEncryptedPdf(const System::String &sourcePath,
                        const System::String &outputPath,
                        const System::String &ownerPassword)
{
    auto encryptedDocument = System::MakeObject<Aspose::Pdf::Document>(sourcePath);
    auto forbidAll = Aspose::Pdf::Facades::DocumentPrivilege::get_ForbidAll();
    encryptedDocument->Encrypt(
        System::String(""),
        ownerPassword,
        forbidAll,
        Aspose::Pdf::CryptoAlgorithm::AESx256,
        false);
    encryptedDocument->Save(outputPath);
}
~~~

استدعاء `Encrypt()` يستخدم `AESx256` وإعداد أذونات `ForbidAll`. تسمح كلمة مرور المستخدم الفارغة بفتح الملف دون طلب، و`Demo!123` هي كلمة مرور مالك العينة. القيمة النهائية لـ `false` هي قيمة الخيار `usePdf20`. يكتب `Save()` اللاحق الملف المشفر.

إذا رَمِى أي خطوة معالجة استثناءً قياسيًا في C++، `main()` يسجل رسالته ويعيد الحالة `1`. عندما ينجح كل من الحفظين، يطبع التطبيق مساراتهما ويعيد الحالة `0`.

## 5. الالتشغيل والتحقق من النتائج

من جذر مشروع العينة، شغّل الملف التنفيذي في دليل عمل قابل للكتابة.

~~~bash
cd build
./SimplePdfIntegration
~~~

1. تحقق من وحدة التحكم للحصول على رسالة تفيد بمساري الإخراج. إذا فشل التحويل إلى PDF/A، يخرج البرنامج قبل إنشاء النسخة المشفرة.
2. افتح `converted_pdfa_3a.pdf` وتأكد من أنه يحتوي على النص المرسوم بواسطة Qt. للتحقق من توافق PDF/A-3a مع veraPDF، شغّل `verapdf --flavour 3a converted_pdfa_3a.pdf`.
3. افتح `encrypted.pdf` وتفقد خصائص الأمان الخاصة به في قارئ PDF يُظهر التشفير والصلاحيات.

على نظام Linux، تقارير `pdfinfo encrypted.pdf` الخاصة بـ Poppler تُظهر `algorithm:AES-256` وتظهر الطباعة والنسخ والتحرير والتعليقات التوضيحية غير مسموح بها. يتم إزالة ملف PDF المصدر المؤقت عندما يخرج البرنامج.

[العودة إلى العمل مع مستندات PDF في Qt](/pdf/ar/cpp/work-with-pdf-documents-in-qt/)
