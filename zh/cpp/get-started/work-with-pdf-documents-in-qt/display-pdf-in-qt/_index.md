---
title: "在 Qt Widgets 应用中显示生成的 PDF"
linktitle: "在 Qt 中显示 PDF"
type: docs
weight: 30
url: /zh/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/
description: 使用 Aspose.PDF for C++ 从 CSV 数据创建 PDF 表格，然后使用 Qt 加载并显示已保存的 PDF。
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "从 CSV 创建一个 PDF 表并在 Qt 中预览它"
Abstract: "读取 CSV 行并在 C++ 中生成一个带有重复标题的 PDF 表。将已保存的文件加载到 QPdfDocument 中，并在 QPdfView 中显示。"
---

`pdf-cpp-qt-viewer` 示例将 Aspose.PDF for C++ 生成的 PDF 交给 Qt 显示。Aspose.PDF 从 CSV 数据创建表格并将其保存为 PDF。Qt 使用 `QPdfDocument` 加载保存的文件，并在用户选择 CSV 的同一窗口中使用 `QPdfView` 显示它。

## 1. 构建查看器

使用 Qt 6 与 Widgets、Pdf 和 PdfWidgets，以及[通用构建要求](/pdf/zh/cpp/work-with-pdf-documents-in-qt/#before-you-begin)。

### 配置 Qt 目标

在 `CMakeLists.txt` 中，要求 CMake 3.16 和 C++17。查找查看器使用的 Qt 6 模块。Widgets 提供主窗口、按钮和文件选择器。Pdf 提供 `QPdfDocument`，用于加载已保存的 PDF。PdfWidgets 提供 `QPdfView`，用于显示它。

在创建可执行文件之前调用 `qt_standard_project_setup()`。这会为 Qt 的元对象代码启用 `AUTOMOC`，并使 `AUTOUIC` 能够从 Designer 表单生成 `ui_mainwindow.h`。在目标中包含应用程序入口点、窗口实现、头文件和表单。[Qt 项目设置](https://doc.qt.io/qt-6/qt-standard-project-setup.html)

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

### 添加 Aspose.PDF SDK

为 Aspose.PDF 头文件添加 `include/`，为 CodePorting 运行时头文件添加 `include/asposecpplib/`。将可执行文件链接到这三个 Qt 模块以及两个捆绑的 Linux x86-64 共享库。在目标属性块中，`BUILD_RPATH` 指向 `${CMAKE_SOURCE_DIR}/lib`，以便在从构建树运行时可执行文件能够找到这些库。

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

在示例项目根目录下，配置并构建可执行文件。

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. 设置查看器窗口

在 Qt Designer 中打开 `mainwindow.ui` 以查看 **Simple PDF Viewer** 窗口。中心部件将 **Create PDF from CSV...** 按钮（`createPdfFromCsvButton`）堆叠在预览区域（`pdfViewerContainer`）之上。预览开始时为空。底部的状态栏报告已保存的文件路径或错误。

在 `mainwindow.cpp` 中，构造函数创建一个 `QPdfDocument` 和一个 `QPdfView`，然后调用 `ui->setupUi(this)` 从表单创建小部件。它将视图放置在预览容器中，不留额外边距，附加文档，启用跨页滚动，并将每页适配到视图。最后的 `connect()` 调用将按钮's `clicked` 信号连接到 `onCreatePdfFromCsvClicked()`。[Qt QPdfView 参考文档](https://doc.qt.io/qt-6/qpdfview.html)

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

## 3. 加载 CSV 行并创建 PDF 表格

当用户点击 **Create PDF from CSV...** 时，`onCreatePdfFromCsvClicked()` 打开带有 **CSV files** 和 **All files** 过滤器的 **Select CSV file** 选择器。如果用户取消，处理程序将在读取或写入文件之前返回。

1. 使用选定的路径调用 `LoadCsvRows()`。它一次读取一行，跟踪最长的行，并用空单元格填充较短的行。使用每行一个记录的 UTF-8 CSV。解析器能够处理字段内的带引号的逗号和双引号。
2. 如果无法打开 CSV 或 CSV 为空，显示 **CSV error** 并返回。示例的 `showError()` 帮助程序在状态栏和消息框中显示详细信息。
3. 使用 `QFileInfo` 在 CSV 的目录中构建 PDF 路径。`completeBaseName()` 保留名称中的点，因此 `schedule.v2.csv` 变为 `schedule.v2.pdf`。
4. 将解析后的行、列计数和输出路径传递给 `CreatePdfWithTable()`。如果生成或保存失败，显示 **PDF creation error** 并在尝试加载文件之前返回。

```cpp
const QFileInfo csvFileInfo(csvPath);
const QString pdfPath =
    csvFileInfo.absolutePath() + QLatin1Char('/') + csvFileInfo.completeBaseName() + QStringLiteral(".pdf");

if (!CreatePdfWithTable(rows, columnCount, pdfPath, &errorMessage)) {
    showError(tr("PDF creation error"), errorMessage);
    return;
}
```

在 `CreatePdfWithTable()` 中，创建文档，添加页面，并从解析的行填充表格。示例为表格应用边框和单元格内边距，然后为首行着色，并在后续页面上重复该行。它将表格添加到页面的段落中，并通过 Aspose.PDF 保存文档。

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

## 4. 加载已保存的 PDF

在 `CreatePdfWithTable()` 成功后，点击处理程序将已保存的路径传递给 `QPdfDocument::load()`。附加的视图在文档加载后显示该文档，状态栏会显示输出路径十秒钟。如果加载失败，处理程序会显示 **PDF viewer error** 并报告已保存的 PDF 的路径。[Qt QPdfDocument 参考文档](https://doc.qt.io/qt-6/qpdfdocument.html)

```cpp
const QPdfDocument::Error loadError = m_pdfDocument->load(pdfPath);
if (loadError != QPdfDocument::Error::None) {
    showError(tr("PDF viewer error"), tr("The PDF was created, but the viewer could not open it."));
    statusBar()->showMessage(tr("Created PDF at %1").arg(pdfPath), 10000);
    return;
}

statusBar()->showMessage(tr("Created and loaded PDF: %1").arg(pdfPath), 10000);
```

## 5. 运行并检查结果

```bash
./build/SimplePdfViewer
```

1. 点击 **Create PDF from CSV...** 并选择 `sample_data/schedule.csv`。如果示例文件夹为只读，请使用可写的副本。
2. 检查 `schedule.pdf` 是否出现在 CSV 旁边，以及表格是否在窗口中可见。
3. 尝试一个足够长以跨越多页的 CSV。向下滚动并确认首行会重复显示为表头。

[返回 Qt 中的 PDF 操作指南](/pdf/zh/cpp/work-with-pdf-documents-in-qt/)
