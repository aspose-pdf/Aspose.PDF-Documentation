---
title: Convert PDF files in a Qt Widgets app
linktitle: Convert PDFs in Qt
type: docs
weight: 10
url: /cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/
description: Use Qt Widgets for the converter interface and Aspose.PDF for C++ to save PDFs as DOCX, XLSX, or PDF/A-2b.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Build a Qt PDF Converter for DOCX, XLSX, and PDF/A-2b
Abstract: Build a Qt Widgets dialog that validates a PDF path and saves the converted file beside the original. Check the output and review the conversion log if PDF/A-2b conversion fails.
---

The `pdf-cpp-qt-converter` sample demonstrates how to use Qt and Aspose.PDF for C++ in one application with minimal coupling. Qt Widgets provides the desktop interface for selecting a PDF, choosing an output format, and reporting the result. Aspose.PDF opens the selected PDF, converts it to DOCX, XLSX, or PDF/A-2b, and saves the result beside the source file.

The button handler connects the two parts. It reads the selected path and format from the Qt controls, then uses the Aspose.PDF APIs to process the document.

## 1. Build the converter

Use Qt 5 or Qt 6 with Widgets and the [shared build prerequisites](/pdf/cpp/work-with-pdf-documents-in-qt/#before-you-begin).

### Configure the Qt target

In `CMakeLists.txt`, require CMake 3.16 and C++17. Enable `CMAKE_AUTOUIC` so CMake generates `ui_dialog.h` from `dialog.ui`, and enable `CMAKE_AUTOMOC` so it generates meta-object code for the `Q_OBJECT` declaration in `dialog.h`. The sample also enables `CMAKE_AUTORCC` for Qt resource files. [CMake Qt integration](https://cmake.org/cmake/help/v3.28/manual/cmake-qt.7.html)

The first `find_package()` call selects Qt 6 or Qt 5 and sets `QT_VERSION_MAJOR`. The second loads Widgets for that version. Build `SimplePdfConverter` from `main.cpp`, `dialog.cpp`, `dialog.h`, and `dialog.ui`, then link it to `Qt${QT_VERSION_MAJOR}::Widgets`. On desktop Linux, the sample uses `qt_add_executable()` for Qt 6 and `add_executable()` for Qt 5. For Qt 6, `MANUAL_FINALIZATION` defers finalization until the `qt_finalize_executable()` call at the end of the file. [Qt target creation and finalization](https://doc.qt.io/qt-6/qt-add-executable.html)

### Add the Aspose.PDF SDK

After creating the target, set the header and library paths relative to the sample project directory. The bundled Linux x86-64 SDK has two shared libraries. Link the Aspose.PDF library and the CodePorting runtime, and add both header directories so includes such as `<Aspose.PDF.Cpp/Document.h>` and `<system/exception.h>` resolve.

```cmake
set(ASPOSE_PDF_INCLUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/include")
set(ASPOSE_PDF_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so")
set(ASPOSE_PDF_TRANSLATOR_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so")
```

The sample checks for `Document.h` and both libraries at configuration time and stops with an error naming the missing file or directory. It then adds the include paths, links the libraries, and sets `BUILD_RPATH` to the sample's `lib/` directory so the executable in the build tree can find the bundled libraries at runtime.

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

Open a shell at the sample project root and run the build.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. Set up the converter dialog

In `main.cpp`, create a `QApplication`, show the `Dialog`, and start the event loop. In Qt Designer, open `dialog.ui` to see the **Simple PDF Converter** window. A read-only status field sits at the top, with the editable **Path** field underneath. **Browse** sits below the path field on the right. The three format choices are stacked on the left, with **Convert** beneath them.

| Control | Qt Designer object name | Purpose |
| --- | --- | --- |
| Read-only status field | `lineEdit_2` | Shows whether the input is ready, the saved path, or an error. |
| **Path** field | `lineEdit` | Accepts a typed path or the path selected through **Browse**. |
| **Browse** button | `pushButton` | Opens the PDF file picker. |
| **to DOCX**, **to XLSX**, **to PDF/A** | `radioButton`, `radioButton_2`, `radioButton_3` | Selects the output format. DOCX is selected when the window opens. |
| **Convert** button | `pushButton_2` | Starts conversion. The button is disabled at startup. |

The constructor calls `ui->setupUi(this)` to create the widgets. Qt automatically connects each button's `clicked` signal to the corresponding private slot in `dialog.h` using `on_<object_name>_<signal_name>()`. Keep the object and slot names in sync if you rename a button in Qt Designer. [Qt automatic slot connections](https://doc.qt.io/qt-6/qmetaobject.html#connectSlotsByName)

### Handle the Browse click

`on_pushButton_clicked()` opens **Select a PDF file** in the user's home directory with a `*.pdf` filter. When the user chooses a file, the handler copies its path into `lineEdit`. Cancelling returns an empty path, so the existing field value is preserved.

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

Whether the user types a path or selects one through **Browse**, changing the field triggers `validateInputFile()` through its `textChanged` signal. Validation trims the path, checks that it identifies an existing file, and compares the suffix with `pdf` without regard to case. The dialog updates the status and enables **Convert** only after these checks pass.

## 3. Convert and save the selected PDF

### Validate the input and choose an output path

1. In `Dialog::on_pushButton_2_clicked()`, read and trim the current path again. Check for an empty path, a missing file, or a suffix other than `.pdf`. This catches changes such as a file being moved after the dialog enabled **Convert**. On failure, write the reason to `lineEdit_2` and return.
2. Read the checked radio button and select the extension `docx`, `xlsx`, or `pdf`. If no option is selected, show an error and return.
3. Use `QFileInfo::completeBaseName()` and the source directory to build `<base>_convert.<extension>`. For example, choosing **to PDF/A** for `report.v2.pdf` produces `report.v2_convert.pdf` beside the input.

```cpp
const QString outputPath = sourceInfo.dir().filePath(
    QStringLiteral("%1_convert.%2").arg(sourceInfo.completeBaseName(), outputExtension));
```

### Run the selected conversion

Once the Qt handler has the input path, output path, and format, load the source into an Aspose.PDF `Document` inside the `try` block. The `toSystemString()` helper converts Qt paths to Aspose strings using UTF-8. For DOCX or XLSX, pass the corresponding save options to `Document::Save()`. For PDF/A-2b, call `Document::Convert()` before saving.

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

For PDF/A, `ConvertErrorAction::Delete` allows the SDK to remove content that cannot be converted. The conversion log is written to `<output>.log.xml`. If `Convert()` returns `false`, the handler displays the log path and returns before saving the PDF.

If loading, conversion, or saving throws an Aspose.PDF or standard C++ exception, the handler displays the exception message in the status field and returns. After a successful save, it displays `Success:` followed by the output path.

## 4. Run and check the results

```bash
./build/SimplePdfConverter
```

1. Click **Browse** and select a PDF in a writable directory, such as `report.pdf`.
2. Select **to DOCX**, then click **Convert**. Check the status field and open `report_convert.docx`.
3. Repeat with **to XLSX** and **to PDF/A**. Check for `report_convert.xlsx`, `report_convert.pdf`, and the PDF/A conversion log `report_convert.pdf.log.xml`.

[Back to Work with PDF documents in Qt](/pdf/cpp/work-with-pdf-documents-in-qt/)
