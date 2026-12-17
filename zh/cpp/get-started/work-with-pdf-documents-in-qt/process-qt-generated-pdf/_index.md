---
title: "使用 C++ 处理 Qt 生成的 PDF"
linktitle: "处理 Qt 生成的 PDF"
type: docs
weight: 20
url: /zh/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/
description: 使用 Aspose.PDF for C++ 对 Qt 的 QPdfWriter 创建的 PDF 进行后处理，以保存单独的 PDF/A-3a 和 AES-256 加密副本。
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "为 Qt PDF 创建归档副本和加密副本"
Abstract: "使用 QPdfWriter 写入临时 PDF，并使用它创建独立的 PDF/A-3a 和 AES-256 加密文件。验证归档格式并检查加密副本的权限。"
---

`pdf-cpp-qt-integration` 示例展示了如何在已经使用 Qt 的 PDF 生成工作流中添加后处理。Qt 使用 `QPainter` 绘制页面，并使用 `QPdfWriter` 写入临时 PDF。Qt 完成写入后，Aspose.PDF for C++ 通过文件路径打开 PDF，并保存两个副本，一个转换为用于归档的 PDF/A-3a，另一个使用 AES-256 加密。

## 1. 构建集成示例

使用 Qt 6.9 或更高版本，配合 Core、Gui 和 offscreen 平台插件，以及 [通用构建要求](/pdf/zh/cpp/work-with-pdf-documents-in-qt/#before-you-begin)。源代码调用 `QPdfWriter::setAuthor()`，该功能是 Qt 在 6.9 中引入的。[Qt QPdfWriter 参考文档](https://doc.qt.io/qt-6/qpdfwriter.html)

### 配置 Qt 目标

在 `CMakeLists.txt` 中，要求 CMake 3.16 和 C++17。第一次 `find_package()` 调用搜索 Qt 6 或 Qt 5 并设置 `QT_VERSION_MAJOR`。第二次加载该版本的 Core 和 Gui。选择 Qt 6.9 或更高版本的套件来构建示例。Core 提供临时文件、路径和日志类。Gui 提供 `QGuiApplication`、`QPdfWriter` 和 `QPainter`。

```cmake
find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Core Gui)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Core Gui)
```

### 添加 Aspose.PDF SDK

示例将 `AsposePdfSdkDir` 指向项目根目录，并在 `lib/` 下定义指向两个捆绑的 Linux x86-64 共享库的路径。如果任一库缺失，CMake 会在配置阶段停止。当可执行文件链接到它时，`AsposePdfSdk` 接口目标会将 SDK 和 CodePorting 的头文件目录及库传递给 `SimplePdfIntegration`。这使得一个目标能够携带所有 SDK 设置。[CMake 接口库](https://cmake.org/cmake/help/latest/command/add_library.html#interface-libraries)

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

可执行文件的`BUILD_RPATH`指向项目的`lib/`目录。如果您安装该示例，安装规则会将可执行文件和共享库放置在平台的标准二进制和库目录中。`INSTALL_RPATH`相对于可执行文件定位已安装的库。

在示例项目根目录下，配置并构建可执行文件。

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. 使用 Qt 写入临时 PDF

在`main.cpp`中，在构造`QGuiApplication`之前，将`QT_QPA_PLATFORM`设置为`offscreen`。控制台应用程序在没有显示器的情况下初始化 Qt 的绘图类，在`main()`中运行处理步骤，然后退出。

在系统临时目录中打开一个`QTemporaryFile`。Qt 将模板中的`XXXXXX`替换为唯一值。如果打开失败，记录错误并以状态`1`退出。保存生成的文件名并关闭文件句柄，以便`QPdfWriter`能够打开相同的路径。`QTemporaryFile`对象保持在作用域内，以在`main()`返回时删除该文件。[Qt QTemporaryFile 参考文档](https://doc.qt.io/qt-6/qtemporaryfile.html)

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

将临时路径传递给 `QPdfWriter`。将页面大小设置为 A4，分辨率设置为 300 DPI，并设置文档标题和作者。绘制 16 点 Arial 示例文本前，检查 painter 是否处于活动状态。调用 `painter.end()` 完成写入，然后在 Aspose.PDF 打开文件之前。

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

## 3. 将 Qt 生成的 PDF 转换为 PDF/A-3a

从当前工作目录构建两个输出路径。使用 `toSystemString()` 将 Qt 路径转换为 SDK 的 `System::String` 类型。调用 `convertToPdfA3a()`，并传入临时的 PDF 路径以及 `converted_pdfa_3a.pdf` 的路径。

该辅助程序将源文件以 Aspose.PDF `Document` 的形式打开，并在 `PdfFormatConversionOptions` 中传递 `PDF_A_3A`。如果 `Convert()` 报告失败，辅助程序会记录错误并返回 `false`，并且 `main()` 以状态码 `1` 退出。转换成功后，辅助程序保存归档副本并返回 `true`。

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

## 4. 单独保存加密副本

在归档副本保存后，`main()` 调用 `createEncryptedPdf()`，并提供原始临时 PDF 路径以及 `encrypted.pdf` 的路径。辅助程序将源文件作为全新的 `Document` 打开，应用加密设置并保存结果。这使得归档副本可用于 PDF/A 验证。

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

`Encrypt()` 调用使用 `AESx256` 和 `ForbidAll` 权限预设。空的用户密码允许文件在不提示的情况下打开，`Demo!123` 是示例的拥有者密码。最终的 `false` 是 `usePdf20` 选项的值。随后的 `Save()` 写入加密文件。

如果任一步骤抛出标准的 C++ 异常，`main()` 会记录其消息并返回状态 `1`。当两个保存都成功时，应用程序会打印它们的路径并返回状态 `0`。

## 5. 运行并检查结果

在示例项目根目录下，在可写的工作目录中运行可执行文件。

```bash
cd build
./SimplePdfIntegration
```

1. 检查控制台以获取报告两个输出路径的消息。如果 PDF/A 转换失败，程序将在创建加密副本之前退出。
2. 打开 `converted_pdfa_3a.pdf` 并确认其中包含 Qt 绘制的文本。要使用 veraPDF 检查文件是否符合 PDF/A-3a 标准，运行 `verapdf --flavour 3a converted_pdfa_3a.pdf`。
3. 打开 `encrypted.pdf` 并在能够显示加密和权限的 PDF 阅读器中检查其安全属性。

在 Linux 上，Poppler 的 `pdfinfo encrypted.pdf` 报告 `algorithm:AES-256`，并将打印、复制、编辑和注释标记为不允许。临时源 PDF 在程序退出时被删除。

[返回 Qt 中的 PDF 操作指南](/pdf/zh/cpp/work-with-pdf-documents-in-qt/)
