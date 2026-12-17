---
title: "在 Qt Widgets 应用中转换 PDF 文件"
linktitle: "在 Qt 中转换 PDF"
type: docs
weight: 10
url: /zh/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/
description: 使用 Qt Widgets 作为转换器界面，并使用 Aspose.PDF for C++ 将 PDF 保存为 DOCX、XLSX 或 PDF/A-2b。
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "构建一个 Qt PDF 转换器，支持 DOCX、XLSX 和 PDF/A-2b"
Abstract: "构建一个 Qt Widgets 对话框，验证 PDF 路径并将转换后的文件保存到原文件旁边。如果 PDF/A-2b 转换失败，请检查输出并查看转换日志。"
---

`pdf-cpp-qt-converter` 示例演示了如何在一个应用程序中以松耦合的方式使用 Qt 和 Aspose.PDF for C++。Qt Widgets 提供了用于选择 PDF、选择输出格式以及报告结果的桌面界面。Aspose.PDF 打开选定的 PDF，将其转换为 DOCX、XLSX 或 PDF/A-2b，并将结果保存到源文件旁边。

按钮处理程序连接这两部分。它从 Qt 控件读取选定的路径和格式，然后使用 Aspose.PDF API 来处理文档。

## 1. 构建转换器

使用 Qt 5 或 Qt 6 与 Widgets，并且[通用构建要求](/pdf/zh/cpp/work-with-pdf-documents-in-qt/#before-you-begin)。

### 配置 Qt 目标

在 `CMakeLists.txt` 中，要求 CMake 3.16 和 C++17。启用 `CMAKE_AUTOUIC` 使 CMake 从 `dialog.ui` 生成 `ui_dialog.h`，并启用 `CMAKE_AUTOMOC` 以生成 `dialog.h` 中的 `Q_OBJECT` 声明的元对象代码。示例还为 Qt 资源文件启用了 `CMAKE_AUTORCC`。[CMake 与 Qt 集成](https://cmake.org/cmake/help/v3.28/manual/cmake-qt.7.html)

第一次 `find_package()` 调用选择 Qt 6 或 Qt 5 并设置 `QT_VERSION_MAJOR`。第二次为该版本加载 Widgets。从 `main.cpp`、`dialog.cpp`、`dialog.h` 和 `dialog.ui` 构建 `SimplePdfConverter`，然后将其链接到 `Qt${QT_VERSION_MAJOR}::Widgets`。在桌面 Linux 上，示例使用 `qt_add_executable()`（针对 Qt 6）和 `add_executable()`（针对 Qt 5）。对于 Qt 6，`MANUAL_FINALIZATION` 将最终化推迟到文件末尾的 `qt_finalize_executable()` 调用。[创建 Qt 目标并完成配置](https://doc.qt.io/qt-6/qt-add-executable.html)

### 添加 Aspose.PDF SDK

创建目标后，将头文件和库路径设置为相对于示例项目目录。捆绑的 Linux x86-64 SDK 有两个共享库。链接 Aspose.PDF 库和 CodePorting 运行时，并添加两个头文件目录，以便像 `<Aspose.PDF.Cpp/Document.h>` 和 `<system/exception.h>` 这样的包含能够解析。

```cmake
set(ASPOSE_PDF_INCLUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/include")
set(ASPOSE_PDF_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so")
set(ASPOSE_PDF_TRANSLATOR_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so")
```

示例在配置时检查 `Document.h` 以及两个库，如果缺少文件或目录则以错误停止并指明缺失的文件或目录。随后添加包含路径，链接库，并将 `BUILD_RPATH` 设置为 sample's `lib/` 目录，以便构建树中的可执行文件在运行时能够找到捆绑的库。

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

在示例项目根目录打开终端并运行构建。

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. 设置转换器对话框

在 `main.cpp` 中，创建一个 `QApplication`，显示 `Dialog`，并启动事件循环。在 Qt Designer 中，打开 `dialog.ui` 以查看 **Simple PDF Converter** 窗口。只读状态字段位于顶部，可编辑的 **Path** 字段位于其下方。**Browse** 位于右侧路径字段下方。三个格式选项堆叠在左侧，**Convert** 位于它们下面。

| 控件 | Qt Designer 对象名称 | 用途 |
| --- | --- | --- |
| 只读状态字段 | `lineEdit_2` | 显示输入是就绪、已保存的路径或错误。 |
| **Path** 字段 | `lineEdit` | 接受手动输入的路径或通过 **Browse** 选择的路径。 |
| **Browse** 按钮 | `pushButton` | 打开 PDF 文件选择器。 |
| **to DOCX**, **to XLSX**, **to PDF/A** | `radioButton`, `radioButton_2`, `radioButton_3` | 选择输出格式。窗口打开时默认选中 DOCX。 |
| **Convert** 按钮 | `pushButton_2` | 开始转换。启动时按钮被禁用。 |

构造函数调用 `ui->setupUi(this)` 来创建部件。Qt 会自动将每个按钮的 `clicked` 信号连接到 `dialog.h` 中相应的私有槽，使用 `on_<object_name>_<signal_name>()`。如果在 Qt Designer 中重命名按钮，请保持对象和槽名称同步。[Qt 自动槽连接](https://doc.qt.io/qt-6/qmetaobject.html#connectSlotsByName)

### 处理 Browse 按钮的点击事件

`on_pushButton_clicked()` 在用户的主目录中打开 **Select a PDF file**，并使用 `*.pdf` 过滤器。当用户选择文件时，处理程序会将其路径复制到 `lineEdit`。取消操作会返回空路径，因此保留现有字段值。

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

无论用户是手动输入路径还是通过 **Browse** 选择路径，字段的更改都会通过其 `textChanged` 信号触发 `validateInputFile()`。验证会修剪路径、检查其指向的文件是否存在，并在不区分大小写的情况下将后缀与 `pdf` 进行比较。对话框会更新状态，并仅在这些检查通过后启用 **Convert**。

## 3. 转换并保存所选 PDF

### 验证输入并选择输出路径

1. 在 `Dialog::on_pushButton_2_clicked()` 中，再次读取并修剪当前路径。检查路径是否为空、文件是否缺失，或后缀不是 `.pdf`。这能捕获诸如在对话框启用 **Convert** 后文件被移动等变化。若失败，将原因写入 `lineEdit_2` 并返回。
2. 读取已选中的单选按钮并选择扩展名 `docx`、`xlsx` 或 `pdf`。如果未选择任何选项，则显示错误并返回。
3. 使用 `QFileInfo::completeBaseName()` 和源目录来构建 `<base>_convert.<extension>`。例如，为 `report.v2.pdf` 选择 **to PDF/A** 会在输入旁生成 `report.v2_convert.pdf`。

```cpp
const QString outputPath = sourceInfo.dir().filePath(
    QStringLiteral("%1_convert.%2").arg(sourceInfo.completeBaseName(), outputExtension));
```

### 执行所选转换

一旦 Qt 处理程序拥有输入路径、输出路径和格式，就在 `try` 块中将源加载到 Aspose.PDF `Document` 中。`toSystemString()` 辅助函数使用 UTF-8 将 Qt 路径转换为 Aspose 字符串。对于 DOCX 或 XLSX，向 `Document::Save()` 传递相应的保存选项。对于 PDF/A-2b，在保存之前调用 `Document::Convert()`。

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

对于 PDF/A，`ConvertErrorAction::Delete` 允许 SDK 删除无法转换的内容。转换日志写入 `<output>.log.xml`。如果 `Convert()` 返回 `false`，处理程序会显示日志路径并在保存 PDF 之前返回。

如果加载、转换或保存过程中抛出 Aspose.PDF 或标准 C++ 异常，处理程序会在状态字段中显示异常消息并返回。成功保存后，它会显示 `Success:`，随后是输出路径。

## 4. 运行并检查结果

```bash
./build/SimplePdfConverter
```

1. 单击 **Browse** 并在可写目录中选择一个 PDF，例如 `report.pdf`。
2. 选择 **to DOCX**，然后点击 **Convert**。检查状态字段并打开 `report_convert.docx`。
3. 使用 **to XLSX** 和 **to PDF/A** 重复。检查 `report_convert.xlsx`、`report_convert.pdf`，以及 PDF/A 转换日志 `report_convert.pdf.log.xml`。

[返回 Qt 中的 PDF 操作指南](/pdf/zh/cpp/work-with-pdf-documents-in-qt/)
