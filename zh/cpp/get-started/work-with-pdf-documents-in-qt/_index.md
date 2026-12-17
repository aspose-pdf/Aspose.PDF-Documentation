---
title: "在 Qt 中处理 PDF 文档"
linktitle: "在 Qt 中处理 PDF"
type: docs
weight: 40
url: /zh/cpp/work-with-pdf-documents-in-qt/
description: 将 Qt 与 Aspose.PDF for C++ 结合使用，以在 Qt GUI 中转换 PDF，后处理 Qt 生成的 PDF，并预览 Aspose.PDF 创建的 PDF。
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 Qt 中使用 C++ 转换、处理和查看 PDF"
Abstract: "选择一个 Qt 示例来转换现有的 PDF、处理由 QPdfWriter 创建的文档，或在 QPdfView 中显示 PDF 表格。查看所有三个项目共享的 Linux 构建要求。"
---

Qt 与 Aspose.PDF for C++ 可以在单个项目中协同工作，交接简单。在转换器中，Qt 提供图形界面并将选定的文件路径和输出格式传递给使用 Aspose.PDF 的转换代码。另两个示例将一个库保存的 PDF 传递给另一个库。

## 选择指南

- [在 Qt Widgets 应用中转换 PDF 文件](/pdf/zh/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/)。在 Qt 对话框中选择源 PDF 和输出格式，然后使用 Aspose.PDF 将结果保存为 DOCX、XLSX 或 PDF/A-2b。
- [处理 Qt 生成的 PDF](/pdf/zh/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/)。使用 `QPdfWriter` 创建 PDF，然后使用 Aspose.PDF 保存分别的归档和加密副本。
- [在 Qt 中显示 PDF](/pdf/zh/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/)。使用 Aspose.PDF 从 CSV 数据创建 PDF 表格，然后在 Qt 的 PDF 查看器中打开保存的文件。

## 开始之前 {#before-you-begin}

- 使用兼容的 glibc 和 libstdc++ 运行时的 Linux x86-64、CMake 3.16 或更高版本，以及 C++17 编译器。示例 CMake 项目引用 Linux 共享库。
- 安装指南中列出的 Qt 版本和开发模块。构建和运行命令已在 Ubuntu 24.04 x86-64 上使用 Qt 6.9.3、GCC 13.3 和 CMake 3.28 进行验证。
- 对于独立的 Qt 安装，在运行 CMake 之前将 `CMAKE_PREFIX_PATH` 设置为 Qt 套件目录。例如，使用 `export CMAKE_PREFIX_PATH=/path/to/Qt/6.9.3/gcc_64` 并替换为您的安装路径。
- 为已测试的 Qt 套件安装桌面 OpenGL 开发库（Ubuntu 24.04 上的 `libgl-dev`）。转换器和查看器还需要图形会话以及其 Qt 平台插件的依赖项。对于 X11，这些依赖项包括 Ubuntu 24.04 上的 `libxcb-cursor0` 和 `libxcb-shape0`。[Linux 上的 Qt 要求](https://doc.qt.io/qt-6/linux-requirements.html)
- 从指定的示例项目根目录开始。保留 Aspose.PDF 头文件和位于 `include/` 下的 CodePorting 运行时头文件，以及位于 `lib/` 下的两个 SDK 共享库。示例目标包括两个头文件目录，并设置构建 RPATH，以便可执行文件能够找到共享库。
