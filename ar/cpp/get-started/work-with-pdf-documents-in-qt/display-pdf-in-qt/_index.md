---
title: "عرض ملف PDF مُنشأ في تطبيق Qt Widgets"
linktitle: "عرض ملفات PDF في Qt"
type: docs
weight: 30
url: /ar/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/
description: إنشاء جدول PDF من بيانات CSV باستخدام Aspose.PDF for C++، ثم تحميل وعرض ملف PDF المحفوظ باستخدام Qt.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "أنشئ جدول PDF من CSV واعرض معاينته في Qt"
Abstract: "اقرأ صفوف CSV وأنشئ جدول PDF مع رأس متكرر في C++ . حمّل الملف المحفوظ إلى QPdfDocument واعرضه في QPdfView."
---

يعرض مثال `pdf-cpp-qt-viewer` ملف PDF من Aspose.PDF for C++ إلى Qt. Aspose.PDF ينشئ جدولًا من بيانات CSV ويحفظه كملف PDF. يقوم Qt بتحميل الملف المحفوظ باستخدام `QPdfDocument` ويعرضه باستخدام `QPdfView` في نفس النافذة التي اختار فيها المستخدم ملف CSV.

## 1. بناء العارض

استخدم Qt 6 مع Widgets، Pdf، وPdfWidgets ومع [متطلبات البناء المشتركة](/pdf/ar/cpp/work-with-pdf-documents-in-qt/#before-you-begin).

### إعداد هدف Qt

في `CMakeLists.txt`، يتطلب CMake 3.16 و C++17. ابحث عن وحدات Qt 6 المستخدمة من قبل المشاهد. توفر Widgets النافذة الرئيسية، الزر، ومحدد الملفات. توفر Pdf `QPdfDocument`، التي تقوم بتحميل الـ PDF المحفوظ. توفر PdfWidgets `QPdfView`، التي تعرضه.

استدعِ `qt_standard_project_setup()` قبل إنشاء الملف التنفيذي. هذا يَفَعَّل `AUTOMOC` لرمز كائنات الميتا الخاص بـ Qt و `AUTOUIC` لتوليد `ui_mainwindow.h` من نموذج Designer. تضمّن نقطة دخول التطبيق، تنفيذ النافذة، الرأس، والنموذج في الهدف. [إعداد مشروع Qt](https://doc.qt.io/qt-6/qt-standard-project-setup.html)

```cmake
find_package(Qt6 REQUIRED COMPONENTS Widgets Pdf PdfWidgets)

qt_standard_project_setup()

qt_add_executable(SimplePdfViewer
    main.cpp
    mainwindow.cpp
    mainwindow.h
    mainwindow.ui
)
```

### إضافة حزمة Aspose.PDF SDK

أضف `include/` لتضمين رؤوس Aspose.PDF و `include/asposecpplib/` لرؤوس وقت تشغيل CodePorting. اربط الملف التنفيذي بثلاثة وحدات Qt وكلا المكتبتين المشتركين المجمّعين لنظام Linux x86-64. في كتلة خصائص الهدف، يشير `BUILD_RPATH` إلى `${CMAKE_SOURCE_DIR}/lib` حتى يتمكن الملف التنفيذي من العثور على تلك المكتبات عندما تشغّله من شجرة البناء.

```cmake
target_include_directories(SimplePdfViewer PRIVATE
    ${CMAKE_SOURCE_DIR}/include
    ${CMAKE_SOURCE_DIR}/include/asposecpplib
)

target_link_libraries(SimplePdfViewer PRIVATE
    Qt${QT_VERSION_MAJOR}::Widgets
    Qt${QT_VERSION_MAJOR}::Pdf
    Qt${QT_VERSION_MAJOR}::PdfWidgets
    ${CMAKE_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so
    ${CMAKE_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so
)
```

من جذر مشروع العينة، قم بتهيئة وبناء الملف التنفيذي.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. إعداد نافذة العارض

افتح `mainwindow.ui` في Qt Designer لرؤية نافذة **Simple PDF Viewer**. يكدس الودجت المركزي زر **Create PDF from CSV...** (`createPdfFromCsvButton`) فوق مساحة المعاينة (`pdfViewerContainer`). يبدأ المعاينة فارغة. شريط الحالة في الأسفل يُظهر مسار الملف المحفوظ أو خطأ.

في `mainwindow.cpp`، ينشئ المُنشئ كائنًا من نوع `QPdfDocument` و`QPdfView`، ثم يستدعي `ui->setupUi(this)` لإنشاء الودجات من النموذج. يضع العرض في حاوية المعاينة دون هوامش إضافية، يربط المستند، يفعّل التمرير عبر الصفحات، ويضبط كل صفحة لتناسب العرض. الاستدعاء النهائي `connect()` يربط إشارة زر`clicked` ب`onCreatePdfFromCsvClicked()`. [مرجع QPdfView في Qt](https://doc.qt.io/qt-6/qpdfview.html)

```cpp
auto *viewerLayout = new QVBoxLayout(ui->pdfViewerContainer);
viewerLayout->setContentsMargins(0, 0, 0, 0);
viewerLayout->addWidget(m_pdfView);

m_pdfView->setDocument(m_pdfDocument);
m_pdfView->setPageMode(QPdfView::PageMode::MultiPage);
m_pdfView->setZoomMode(QPdfView::ZoomMode::FitInView);

connect(ui->createPdfFromCsvButton, &QPushButton::clicked,
        this, &MainWindow::onCreatePdfFromCsvClicked);
```

## 3. تحميل صفوف CSV وإنشاء جدول PDF

عند نقر المستخدم على **Create PDF from CSV...**، يفتح `onCreatePdfFromCsvClicked()` محدد **Select CSV file** مع عوامل تصفية **CSV files** و**All files**. إذا ألغى المستخدم، يعيد المعالج قبل قراءة أو كتابة ملف.

1. استدعِ `LoadCsvRows()` بالمسار المحدد. يقرأ سطرًا واحدًا في كل مرة، يتعقب أطول صف، ويضيف خلايا فارغة إلى الصفوف الأقصر. استخدم CSV بترميز UTF-8 مع سجل واحد في كل سطر. يتعامل المحلل مع الفواصل المقتبسة وعلامات الاقتباس المزدوجة داخل الحقل.
2. إذا تعذر فتح CSV أو كان فارغًا، أظهر **CSV error** ثم عد. يعرض مساعد `showError()` الخاص بالعينّة التفاصيل في كلٍّ من شريط الحالة ومربع الرسالة.
3. استخدم `QFileInfo` لإنشاء مسار PDF في دليل CSV. يحافظ `completeBaseName()` على النقاط في الاسم، لذلك يتحول `schedule.v2.csv` إلى `schedule.v2.pdf`.
4. مرّر الصفوف المُحلَّلة، عدد الأعمدة، ومسار الإخراج إلى `CreatePdfWithTable()`. إذا فشل التوليد أو الحفظ، أظهر **PDF creation error** ثم عد قبل محاولة تحميل الملف.

```cpp
const QFileInfo csvFileInfo(csvPath);
const QString pdfPath =
    csvFileInfo.absolutePath() + QLatin1Char('/') + csvFileInfo.completeBaseName() + QStringLiteral(".pdf");

if (!CreatePdfWithTable(rows, columnCount, pdfPath, &errorMessage)) {
    showError(tr("PDF creation error"), errorMessage);
    return;
}
```

في `CreatePdfWithTable()`، أنشئ مستندًا، أضف صفحة، واملأ جدولًا من الصفوف التي تم تحليلها. يطبق المثال حدودًا وتعبئة خلايا، ثم يظلل الصف الأول ويعيده على الصفحات اللاحقة. يضيف الجدول إلى فقرات الصفحة ويحفظ المستند عبر Aspose.PDF.

```cpp
auto document = System::MakeObject<Aspose::Pdf::Document>();
auto page = document->get_Pages()->Add();
auto table = System::MakeObject<Aspose::Pdf::Table>();

table->set_ColumnAdjustment(Aspose::Pdf::ColumnAdjustment::AutoFitToWindow);
table->set_Border(System::MakeObject<Aspose::Pdf::BorderInfo>(
    Aspose::Pdf::BorderSide::All, 0.5f, Aspose::Pdf::Color::get_Gray()));
table->set_DefaultCellBorder(System::MakeObject<Aspose::Pdf::BorderInfo>(
    Aspose::Pdf::BorderSide::All, 0.5f, Aspose::Pdf::Color::get_LightGray()));
table->set_DefaultCellPadding(System::MakeObject<Aspose::Pdf::MarginInfo>(4.0, 4.0, 4.0, 4.0));
table->set_RepeatingRowsCount(1);

for (std::size_t rowIndex = 0; rowIndex < rows.size(); ++rowIndex) {
    const QStringList &rowValues = rows[rowIndex];
    auto row = table->get_Rows()->Add();

    if (rowIndex == 0) {
        row->set_BackgroundColor(Aspose::Pdf::Color::get_LightGray());
    }

    for (int columnIndex = 0; columnIndex < columnCount; ++columnIndex) {
        row->get_Cells()->Add(ToSystemString(rowValues.at(columnIndex)));
    }
}

page->get_Paragraphs()->Add(table);
document->Save(ToSystemString(pdfPath));
```

## 4. تحميل ملف PDF المحفوظ

بعد نجاح `CreatePdfWithTable()`، يقوم معالج النقر بتمرير المسار المحفوظ إلى `QPdfDocument::load()`. تعرض الواجهة المرفقة المستند بمجرد تحميله، وتظهر شريط الحالة مسار الإخراج لمدة عشر ثوانٍ. إذا فشل التحميل، يعرض المعالج **PDF viewer error** ويبلغ عن مسار PDF الذي تم حفظه بالفعل. [مرجع QPdfDocument في Qt](https://doc.qt.io/qt-6/qpdfdocument.html)

```cpp
const QPdfDocument::Error loadError = m_pdfDocument->load(pdfPath);
if (loadError != QPdfDocument::Error::None) {
    showError(tr("PDF viewer error"), tr("The PDF was created, but the viewer could not open it."));
    statusBar()->showMessage(tr("Created PDF at %1").arg(pdfPath), 10000);
    return;
}

statusBar()->showMessage(tr("Created and loaded PDF: %1").arg(pdfPath), 10000);
```

## 5. التشغيل والتحقق من النتائج

```bash
./build/SimplePdfViewer
```

1. انقر على **Create PDF from CSV...** واختر `sample_data/schedule.csv`. استخدم نسخة قابلة للكتابة إذا كان مجلد العينة للقراءة فقط.
2. تحقق من ظهور `schedule.pdf` بجانب ملف CSV وأن الجدول مرئي في النافذة.
3. جرب ملف CSV طويل بما يكفي ليمتد عبر صفحات متعددة. قم بالتمرير لأسفل وتأكد من تكرار الصف الأول كرأس للجدول.

[العودة إلى دليل PDF في Qt](/pdf/ar/cpp/work-with-pdf-documents-in-qt/)
