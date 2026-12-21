---
title: "معالجة ملف PDF أنشأه Qt باستخدام C++"
linktitle: "معالجة ملفات PDF التي ينشئها Qt"
type: docs
weight: 20
url: /ar/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/
description: معالجة ما بعد لإنشاء PDF تم إنشاؤه بواسطة QPdfWriter الخاص بـ Qt باستخدام Aspose.PDF for C++ لحفظ نسخ منفصلة بصيغة PDF/A-3a ومشفَّرة بتقنية AES-256.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "إنشاء نسخ أرشيفية ومشفرة من PDF في Qt"
Abstract: "اكتب PDF مؤقتًا باستخدام QPdfWriter واستخدمه لإنشاء ملفات منفصلة PDF/A-3a وملفات مشفرة بـ AES-256. تحقق من تنسيق الأرشفة وتفحص الأذونات على النسخة المشفرة."
---

يوضح مثال `pdf-cpp-qt-integration` كيفية إضافة معالجة لاحقة إلى سير عمل إنشاء ملفات PDF الذي يستخدم Qt بالفعل. يرسم Qt الصفحة باستخدام `QPainter` ويكتب ملف PDF مؤقت باستخدام `QPdfWriter`. بعد أن ينتهي Qt من الكتابة، يقوم Aspose.PDF for C++ بفتح ملف PDF عبر مسار الملف ويحفظ نسختين، إحداهما محوّلة إلى PDF/A-3a للأرشفة والأخرى مشفرة باستخدام AES-256.

## 1. بناء مثال التكامل

استخدم Qt 6.9 أو أحدث مع Core و Gui وإضافة المنصة offscreen، بالإضافة إلى [متطلبات البناء المشتركة](/pdf/ar/cpp/work-with-pdf-documents-in-qt/#before-you-begin). المصدر يستدعي `QPdfWriter::setAuthor()`، التي قدمتها Qt في 6.9. [مرجع QPdfWriter في Qt](https://doc.qt.io/qt-6/qpdfwriter.html)

### إعداد هدف Qt

في `CMakeLists.txt` ، يتطلب CMake 3.16 و C++17. تبحث الندوة الأولى لـ `find_package()` عن Qt 6 أو Qt 5 وتحدد `QT_VERSION_MAJOR`. الثانية تقوم بتحميل Core و Gui لتلك النسخة. اختر مجموعة أدوات Qt 6.9 أو أحدث لبناء العينة كما هو مكتوب. توفر Core ملفًا مؤقتًا، والمسار، وفئات التسجيل. توفر Gui `QGuiApplication`، `QPdfWriter`، و`QPainter`.

```cmake
find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Core Gui)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Core Gui)
```

### إضافة حزمة Aspose.PDF SDK

تشير العينة `AsposePdfSdkDir` إلى جذر المشروع وتحدد المسارات إلى مكتبتين مشتركَتين من نوع Linux x86-64 ضمن `lib/`. يتوقف CMake عند وقت التكوين إذا كانت إحدى المكتبتين مفقودة. يمرر هدف الواجهة `AsposePdfSdk` مجلدات رؤوس SDK و CodePorting والمكتبات إلى `SimplePdfIntegration` عندما يربط الملف التنفيذي به. هذا يسمح لهدف واحد بحمل جميع إعدادات SDK. [مكتبات الواجهة في CMake](https://cmake.org/cmake/help/latest/command/add_library.html#interface-libraries)

```cmake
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
```

تشير الخاصية `BUILD_RPATH` للملف التنفيذي إلى دليل `lib/` الخاص بالمشروع. إذا قمت بتثبيت العينة، فإن قواعد التثبيت تضع القابلة للتنفيذ والمكتبات المشتركة في أدلة الثنائيات والمكتبات القياسية للمنصة. `INSTALL_RPATH` يحدد مواقع المكتبات المثبتة نسبةً إلى القابلة للتنفيذ.

من جذر مشروع العينة، قم بتهيئة وبناء الملف التنفيذي.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. إنشاء ملف PDF مؤقت باستخدام Qt

في `main.cpp`، قم بتعيين `QT_QPA_PLATFORM` إلى `offscreen` قبل إنشاء `QGuiApplication`. يقوم تطبيق الطرفية بتهيئة فئات الرسم في Qt دون عرض، ويُنفّذ خطوات المعالجة في `main()`، ثم يخرج.

افتح `QTemporaryFile` في دليل النظام المؤقت. يقوم Qt باستبدال `XXXXXX` في القالب بقيمة فريدة. إذا فشل الفتح، سجل خطأ واخرج بالحالة `1`. احفظ اسم الملف المُولد وأغلق مقبض الملف حتى يتمكن `QPdfWriter` من فتح نفس المسار. يبقى كائن `QTemporaryFile` ضمن النطاق لإزالة الملف عندما يُعيد `main()`. [مرجع QTemporaryFile في Qt](https://doc.qt.io/qt-6/qtemporaryfile.html)

```cpp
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
```

قم بتمرير المسار المؤقت إلى `QPdfWriter`. اضبط حجم الصفحة إلى A4، والدقة إلى 300 DPI، وعنوان المستند والمؤلف. تحقق من أن الرسام نشط قبل رسم النص التجريبي بخط Arial بحجم 16 نقطة. استدعِ `painter.end()` لإنهاء الكتابة قبل أن يفتح Aspose.PDF الملف.

```cpp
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
```

## 3. تحويل ملف PDF الذي أنشأه Qt إلى PDF/A-3a

قم بإنشاء مساري الإخراج من الدليل العامل الحالي. استخدم `toSystemString()` لتحويل مسارات Qt إلى نوع `System::String` الخاص بـ SDK. استدعِ `convertToPdfA3a()` مع مسار PDF المؤقت والمسار لـ `converted_pdfa_3a.pdf`.

يفتح المساعد المصدر كـ Aspose.PDF `Document` ويُمرّر `PDF_A_3A` في `PdfFormatConversionOptions`. إذا أبلغ `Convert()` عن فشل، يسجل المساعد الخطأ ويعيد `false`، ويخرج `main()` بالحالة `1`. بعد التحويل الناجح، يحفظ المساعد نسخة الأرشيف ويعيد `true`.

```cpp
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
```

## 4. حفظ نسخة مشفرة منفصلة

بعد حفظ النسخة الأرشيفية، `main()` يستدعي `createEncryptedPdf()` مع مسار المؤقت الأصلي PDF والمسار الخاص بـ `encrypted.pdf`. يفتح المساعد المصدر كـ `Document` جديد، يطبق إعدادات التشفير، ويحفظ النتيجة. هذا يبقي النسخة الأرشيفية متاحة لـ PDF/A التحقق.

```cpp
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
```

يستخدم استدعاء `Encrypt()` `AESx256` وإعداد أذونات `ForbidAll` المسبق. كلمة مرور المستخدم الفارغة تسمح بفتح الملف دون طلب، و`Demo!123` هي كلمة مرور مالك العينة. القيمة النهائية لـ`false` هي قيمة الخيار `usePdf20`. الـ`Save()` اللاحق يكتب الملف المشفر.

إذا ألقى أي من خطوة المعالجة استثناءً قياسيًا بلغة C++، يقوم `main()` بتسجيل رسالته ويعيد الحالة `1`. عندما تنجح كلتا العمليتين حفظًا، يطبع التطبيق مساراتهما ويعيد الحالة `0`.

## 5. التشغيل والتحقق من النتائج

من جذر مشروع العينة، شغّل الملف التنفيذي في دليل عمل قابل للكتابة.

```bash
cd build
./SimplePdfIntegration
```

1. تحقق من وحدة التحكم لرسالة تُبلغ عن مساري الإخراج. إذا فشل تحويل PDF/A، ينهي البرنامج التنفيذ قبل إنشاء النسخة المشفرة.
2. افتح `converted_pdfa_3a.pdf` وتأكد من أنه يحتوي على النص المرسوم بواسطة Qt. للتحقق من مطابقة الملف لمعيار PDF/A-3a باستخدام veraPDF، شغّل `verapdf --flavour 3a converted_pdfa_3a.pdf`.
3. افتح `encrypted.pdf` وتفحص خصائص الأمان فيه باستخدام قارئ PDF يُظهر التشفير والأذونات.

على نظام Linux، تقارير `pdfinfo encrypted.pdf` من Poppler تفيد بـ `algorithm:AES-256` وتظهر أن الطباعة والنسخ والتحرير والتعليقات غير مسموح بها. يتم حذف المصدر المؤقت PDF عند خروج البرنامج.

[العودة إلى دليل PDF في Qt](/pdf/ar/cpp/work-with-pdf-documents-in-qt/)
