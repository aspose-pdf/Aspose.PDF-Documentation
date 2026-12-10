---
title: Display a generated PDF in a Qt Widgets app
linktitle: Display PDFs in Qt
type: docs
weight: 30
url: /cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/
description: Generate a PDF table from a CSV file with Aspose.PDF and display the saved document in QPdfView.
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
---

Use the `pdf-cpp-qt-viewer` sample to turn a CSV file into a PDF table and display the saved file in the same window.

## 1. Build the viewer

Use Qt 6 with Widgets, Pdf, and PdfWidgets and the [shared build prerequisites](/pdf/cpp/work-with-pdf-documents-in-qt/#before-you-begin). From the sample project root, configure and build the executable.

~~~bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
~~~

## 2. Connect the document to the view

In `mainwindow.cpp`, create a `QPdfDocument` and a `QPdfView` as children of the main window. Place the view in the layout for `pdfViewerContainer` from `mainwindow.ui`. Attach the document, enable scrolling across pages, and fit each page to the view. [Qt QPdfView reference](https://doc.qt.io/qt-6/qpdfview.html)

~~~cpp
auto *viewerLayout = new QVBoxLayout(ui->pdfViewerContainer);
viewerLayout->setContentsMargins(0, 0, 0, 0);
viewerLayout->addWidget(m_pdfView);

m_pdfView->setDocument(m_pdfDocument);
m_pdfView->setPageMode(QPdfView::PageMode::MultiPage);
m_pdfView->setZoomMode(QPdfView::ZoomMode::FitInView);

connect(ui->createPdfFromCsvButton, &QPushButton::clicked,
        this, &MainWindow::onCreatePdfFromCsvClicked);
~~~

## 3. Load CSV rows and create the PDF table

When the user clicks **Create PDF from CSV...**, open a file picker. `LoadCsvRows()` reads the selected file one line at a time and pads shorter rows with empty cells. Use a UTF-8 CSV file with one record per line. The parser handles quoted commas and doubled quotes within a field. Keep line breaks between records.

In `CreatePdfWithTable()`, create a document, add a page, and populate a table from the parsed rows. The sample applies borders and cell padding, then shades the first row and repeats it on subsequent pages. It adds the table to the page's paragraphs and saves the document through Aspose.PDF.

~~~cpp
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
~~~

## 4. Load the saved PDF

Back in `onCreatePdfFromCsvClicked()`, derive the output path from the CSV's directory and base name. Call `QPdfDocument::load()` only after `CreatePdfWithTable()` succeeds. The attached view displays the document once it loads. If loading fails after the save, the sample still reports the generated file path in the status bar. [Qt QPdfDocument reference](https://doc.qt.io/qt-6/qpdfdocument.html)

~~~cpp
const QPdfDocument::Error loadError = m_pdfDocument->load(pdfPath);
if (loadError != QPdfDocument::Error::None) {
    showError(tr("PDF viewer error"), tr("The PDF was created, but the viewer could not open it."));
    statusBar()->showMessage(tr("Created PDF at %1").arg(pdfPath), 10000);
    return;
}

statusBar()->showMessage(tr("Created and loaded PDF: %1").arg(pdfPath), 10000);
~~~

## 5. Run and check the result

~~~bash
./build/SimplePdfViewer
~~~

1. Click **Create PDF from CSV...** and select `sample_data/schedule.csv`. Use a writable copy if the sample folder is read-only.
2. Check that `schedule.pdf` appears beside the CSV and that the table is visible in the window.
3. Try a CSV long enough to span multiple pages. Scroll down and confirm that the first row repeats as the table header.

[Back to Work with PDF documents in Qt](/pdf/cpp/work-with-pdf-documents-in-qt/)
