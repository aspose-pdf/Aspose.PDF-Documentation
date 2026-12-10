---
title: Convert PDF files in a Qt Widgets app
linktitle: Convert PDFs in Qt
type: docs
weight: 10
url: /cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/
description: Build a Qt Widgets converter that saves PDFs as DOCX, XLSX, or PDF/A-2b.
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
---

Use the `pdf-cpp-qt-converter` sample to build a desktop dialog that accepts an existing PDF and saves a converted file beside it.

## 1. Build the converter

Use Qt 5 or Qt 6 with Widgets and the [shared build prerequisites](/pdf/cpp/work-with-pdf-documents-in-qt/#before-you-begin). Open a shell at the sample project root.

~~~bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
~~~

## 2. Set up the file picker and format controls

In `main.cpp`, create a `QApplication`, show the `Dialog`, and start the event loop. The controls in `dialog.ui` include a source path field, **Browse** and **Convert** buttons, three format choices, and a status field. The button slot names in `dialog.cpp` match the widget object names for Qt's automatic connections.

The **Browse** handler opens a PDF file picker and copies the chosen path to the source field. The path change handler calls `validateInputFile()`, which enables **Convert** when the path points to an existing file with a `.pdf` extension.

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

## 3. Convert and save the selected PDF

In `Dialog::on_pushButton_2_clicked()`, check the source again before constructing the Aspose.PDF document. Use the selected format to form `<base>_convert.<extension>` in the source directory.

This excerpt shows the conversion branches. The sample's `toSystemString()` helper converts Qt strings to Aspose strings using UTF-8. The surrounding handler catches Aspose and standard C++ exceptions and displays the error in the status field.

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

For PDF/A, the handler passes `ConvertErrorAction::Delete` to remove content that cannot be converted. It saves the output only when `Convert()` succeeds and writes the conversion log to `<output>.log.xml`.

## 4. Run and check the results

~~~bash
./build/SimplePdfConverter
~~~

1. Click **Browse** and select a PDF in a writable directory, such as `report.pdf`.
2. Select **to DOCX**, then click **Convert**. Check the status field and open `report_convert.docx`.
3. Repeat with **to XLSX** and **to PDF/A**. Check for `report_convert.xlsx`, `report_convert.pdf`, and the PDF/A conversion log `report_convert.pdf.log.xml`.

[Back to Work with PDF documents in Qt](/pdf/cpp/work-with-pdf-documents-in-qt/)
