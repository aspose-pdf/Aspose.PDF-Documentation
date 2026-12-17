---
title: Display a generated PDF in a Qt Widgets app
linktitle: Display PDFs in Qt
type: docs
weight: 30
url: /cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/
description: Create a PDF table from CSV data with Aspose.PDF for C++, then load and display the saved PDF with Qt.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Create a PDF Table from CSV and Preview It in Qt
Abstract: Read CSV rows and generate a PDF table with a repeating header in C++. Load the saved file into QPdfDocument and display it in QPdfView.
---

The `pdf-cpp-qt-viewer` sample passes a PDF from Aspose.PDF for C++ to Qt. Aspose.PDF creates a table from CSV data and saves it as a PDF. Qt loads the saved file with `QPdfDocument` and displays it with `QPdfView` in the same window where the user selected the CSV.

## 1. Build the viewer

Use Qt 6 with Widgets, Pdf, and PdfWidgets and the [shared build prerequisites](/pdf/cpp/work-with-pdf-documents-in-qt/#before-you-begin).

### Configure the Qt target

In `CMakeLists.txt`, require CMake 3.16 and C++17. Find the Qt 6 modules used by the viewer. Widgets provides the main window, button, and file picker. Pdf provides `QPdfDocument`, which loads the saved PDF. PdfWidgets provides `QPdfView`, which displays it.

Call `qt_standard_project_setup()` before creating the executable. This enables `AUTOMOC` for Qt's meta-object code and `AUTOUIC` to generate `ui_mainwindow.h` from the Designer form. Include the application entry point, window implementation, header, and form in the target. [Qt project setup reference](https://doc.qt.io/qt-6/qt-standard-project-setup.html)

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

### Add the Aspose.PDF SDK

Add `include/` for the Aspose.PDF headers and `include/asposecpplib/` for the CodePorting runtime headers. Link the executable to the three Qt modules and both bundled Linux x86-64 shared libraries. In the target property block, `BUILD_RPATH` points to `${CMAKE_SOURCE_DIR}/lib` so the executable can find those libraries when you run it from the build tree.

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

From the sample project root, configure and build the executable.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. Set up the viewer window

Open `mainwindow.ui` in Qt Designer to see the **Simple PDF Viewer** window. The central widget stacks the **Create PDF from CSV...** button (`createPdfFromCsvButton`) above the preview area (`pdfViewerContainer`). The preview starts blank. A status bar at the bottom reports the saved file path or an error.

In `mainwindow.cpp`, the constructor creates a `QPdfDocument` and a `QPdfView`, then calls `ui->setupUi(this)` to create the widgets from the form. It places the view in the preview container with no extra margins, attaches the document, enables scrolling across pages, and fits each page to the view. The final `connect()` call wires the button's `clicked` signal to `onCreatePdfFromCsvClicked()`. [Qt QPdfView reference](https://doc.qt.io/qt-6/qpdfview.html)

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

## 3. Load CSV rows and create the PDF table

When the user clicks **Create PDF from CSV...**, `onCreatePdfFromCsvClicked()` opens the **Select CSV file** picker with **CSV files** and **All files** filters. If the user cancels, the handler returns before reading or writing a file.

1. Call `LoadCsvRows()` with the selected path. It reads one line at a time, tracks the longest row, and pads shorter rows with empty cells. Use UTF-8 CSV with one record per line. The parser handles quoted commas and doubled quotes within a field.
2. If the CSV cannot be opened or is empty, show **CSV error** and return. The sample's `showError()` helper displays the details in both the status bar and a message box.
3. Use `QFileInfo` to build the PDF path in the CSV's directory. `completeBaseName()` preserves dots in the name, so `schedule.v2.csv` becomes `schedule.v2.pdf`.
4. Pass the parsed rows, column count, and output path to `CreatePdfWithTable()`. If generation or saving fails, show **PDF creation error** and return before attempting to load the file.

```cpp
const QFileInfo csvFileInfo(csvPath);
const QString pdfPath =
    csvFileInfo.absolutePath() + QLatin1Char('/') + csvFileInfo.completeBaseName() + QStringLiteral(".pdf");

if (!CreatePdfWithTable(rows, columnCount, pdfPath, &errorMessage)) {
    showError(tr("PDF creation error"), errorMessage);
    return;
}
```

In `CreatePdfWithTable()`, create a document, add a page, and populate a table from the parsed rows. The sample applies borders and cell padding, then shades the first row and repeats it on subsequent pages. It adds the table to the page's paragraphs and saves the document through Aspose.PDF.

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

## 4. Load the saved PDF

After `CreatePdfWithTable()` succeeds, the click handler passes the saved path to `QPdfDocument::load()`. The attached view displays the document once it loads, and the status bar shows the output path for ten seconds. If loading fails, the handler shows **PDF viewer error** and reports the path of the PDF that was already saved. [Qt QPdfDocument reference](https://doc.qt.io/qt-6/qpdfdocument.html)

```cpp
const QPdfDocument::Error loadError = m_pdfDocument->load(pdfPath);
if (loadError != QPdfDocument::Error::None) {
    showError(tr("PDF viewer error"), tr("The PDF was created, but the viewer could not open it."));
    statusBar()->showMessage(tr("Created PDF at %1").arg(pdfPath), 10000);
    return;
}

statusBar()->showMessage(tr("Created and loaded PDF: %1").arg(pdfPath), 10000);
```

## 5. Run and check the result

```bash
./build/SimplePdfViewer
```

1. Click **Create PDF from CSV...** and select `sample_data/schedule.csv`. Use a writable copy if the sample folder is read-only.
2. Check that `schedule.pdf` appears beside the CSV and that the table is visible in the window.
3. Try a CSV long enough to span multiple pages. Scroll down and confirm that the first row repeats as the table header.

[Back to Work with PDF documents in Qt](/pdf/cpp/work-with-pdf-documents-in-qt/)
