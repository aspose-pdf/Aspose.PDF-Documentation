---
title: 使用 LowCode 在 C++ 中处理 PDF
linktitle: LowCode PDF 处理
type: docs
weight: 220
url: /zh/cpp/lowcode-pdf-processing/
description: 使用 C++ LowCode API 将 PDF 转换、合并、线性化、加密和签名，提取文本，扁平化表单字段，并添加表格。
lastmod: "2026-12-03"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 C++ LowCode API 进行 PDF 转换和处理
Abstract: 了解如何配置文件输入和输出，并使用 Aspose.PDF for C++ LowCode 处理器运行 PDF 操作。示例涵盖 DOCX 转换、文本提取、表单扁平化、线性化、加密、签名、表格生成和合并。
---

[Aspose::Pdf::LowCode](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/) 命名空间提供用于常见 PDF 任务的处理器。创建处理器及其选项，使用 [FileDataSource](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/filedatasource/), 注册输入和输出路径，并调用 `Process()`。文本提取通过 [ResultContainer](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/resultcontainer/) 返回其内容。

将相关源代码添加到使用 Aspose.PDF for C++ 配置的 C++ 项目中，应用您的许可证，并使用您的文件路径调用示例函数。使用不同的输入和输出路径，并在运行写入文件的示例之前创建输出目录。

## 将 PDF 转换为 DOCX

使用 DOCX 输出格式将 PDF 转换为 Word 文档。

1. 创建一个 [DocConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/docconverter/) 和 [PdfToDocOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/pdftodocoptions/)。
2. 将保存格式设置为 `SaveFormat::DocX`。
3. 添加输入 PDF 路径和输出 `.docx` 路径，然后调用 `Process()`。

```cpp
#include <Aspose.PDF.Cpp/LowCode/DocConverter/DocConverter.h>
#include <Aspose.PDF.Cpp/LowCode/DocConverter/PdfToDocOptions.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void ConvertPdfToDocx(String inputFile, String outputFile)
    {
        auto processor = MakeObject<DocConverter>();
        auto options = MakeObject<PdfToDocOptions>();
        options->set_SaveFormat(SaveFormat::DocX);
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## 从 PDF 中提取文本

从 PDF 中读取文本并将每个结果打印到控制台。

1. 创建一个 [TextExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/textextractor/) 和 [TextExtractorOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/textextractoroptions/)。
2. 添加输入 PDF 路径并调用 `Process()`。
3. 遍历结果集合并使用 `ToString()` 打印每个结果。

```cpp
#include <Aspose.PDF.Cpp/LowCode/TextExtractor/TextExtractor.h>
#include <Aspose.PDF.Cpp/LowCode/TextExtractor/TextExtractorOptions.h>
#include <Aspose.PDF.Cpp/LowCode/ResultContainer.h>
#include <Aspose.PDF.Cpp/LowCode/IOperationResult.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>
#include <system/console.h>
#include <system/collections/list.h>
namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void ExtractPdfText(String inputFile)
    {
        auto processor = MakeObject<TextExtractor>();
        auto options = MakeObject<TextExtractorOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));

        // Text extraction returns text through the result collection.
        auto results = processor->Process(options);
        for (const auto& result : results->get_ResultCollection())
        {
            Console::WriteLine(result->ToString());
        }
    }
}
```

## 将所有 PDF 表单字段展平

将已填写的 PDF 表单中的每个字段进行扁平化，使其可见外观成为页面内容的一部分。

1. 创建一个 [FormFlattener](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/formflattener/) 和 [FormFlattenAllFieldsOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/formflattenallfieldsoptions/)。
2. 添加已填充的 PDF 表单以及输出 PDF 路径。
3. 调用 `Process()` 来保存已展平的表单。

```cpp
#include <Aspose.PDF.Cpp/LowCode/FormFlattener/FormFlattener.h>
#include <Aspose.PDF.Cpp/LowCode/FormFlattener/FormFlattenAllFieldsOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void FlattenFormFields(String inputFile, String outputFile)
    {
        auto processor = MakeObject<FormFlattener>();
        // Use a PDF containing filled form fields as input.
        auto options = MakeObject<FormFlattenAllFieldsOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## 线性化 PDF

通过保存线性化副本来准备 PDF 以实现渐进加载。

1. 创建一个 [Optimizer](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/optimizer/) 和 [OptimizeOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/optimizeoptions/)。
2. 添加输入和输出 PDF 路径。
3. 调用 `Process()` 来写入线性化 PDF。

```cpp
#include <Aspose.PDF.Cpp/LowCode/Optimizer/Optimizer.h>
#include <Aspose.PDF.Cpp/LowCode/Optimizer/OptimizeOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void OptimizePdf(String inputFile, String outputFile)
    {
        auto processor = MakeObject<Optimizer>();
        // OptimizeOptions requests document linearization.
        auto options = MakeObject<OptimizeOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## 使用 AES-256 加密 PDF

使用所有者密码和用户密码保护 PDF，并使用 ForbidAll 预设来限制用户权限。

1. 创建一个 [Security](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/security/) 处理器。
2. 使用所有者密码和用户密码、ForbidAll 权限预设以及 AES-256 算法创建 [EncryptionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/encryptionoptions/)。
3. 添加输入和输出 PDF 路径，然后调用 `Process()`。
4. 读取第一个操作结果，并打印 `ToFile()` 返回的输出路径。

```cpp
#include <Aspose.PDF.Cpp/LowCode/Security/Security.h>
#include <Aspose.PDF.Cpp/LowCode/Security/EncryptionOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <Aspose.PDF.Cpp/LowCode/ResultContainer.h>
#include <Aspose.PDF.Cpp/LowCode/IOperationResult.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileResult.h>
#include <system/string.h>
#include <system/console.h>
#include <system/collections/list.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void EncryptPdf(String inputFile, String outputFile, String ownerPassword, String userPassword)
    {
        auto processor = MakeObject<Aspose::Pdf::LowCode::Security>();
        auto options = MakeObject<EncryptionOptions>(ownerPassword, userPassword,
            Aspose::Pdf::Facades::DocumentPrivilege::get_ForbidAll(),
            Aspose::Pdf::CryptoAlgorithm::AESx256);
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        auto result = processor->Process(options)->get_ResultCollection()->idx_get(0);
        Console::WriteLine(u"Encrypted PDF saved to: " + result->ToFile());
    }
}
```

## 向 PDF 添加可见数字签名

在 PDF 的第一页签名，并在指定的矩形区域放置可见签名。使用至少包含一页的 PDF，以及包含私钥的 PFX 或 P12 证书。

1. 创建一个 [Signature](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/signature/) 处理器，并使用证书路径和密码初始化 [SignOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/signoptions/)。
2. 将页码设置为 1，启用签名可见性，并指定矩形和签名原因。
3. 添加输入和输出 PDF 路径，然后调用 `Process()` 保存已签名的 PDF。

```cpp
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <Aspose.PDF.Cpp/LowCode/Signature/Signature.h>
#include <Aspose.PDF.Cpp/LowCode/Signature/SignOptions.h>
#include <Aspose.PDF.Cpp/LowCode/IDataSource.h>
#include <system/string.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void SignPdf(String inputFile, String outputFile, String certificateFile, String certificatePassword)
    {
        auto processor = MakeObject<Signature>();
        // Supply a PFX/P12 certificate containing the private key.
        auto options = MakeObject<SignOptions>(certificateFile, certificatePassword);
        options->set_PageNumber(1);
        options->set_Visible(true);
        options->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(50, 50, 250, 120));
        options->set_Reason(u"Document approval");
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

## 在 PDF 中添加表格

向现有 PDF 添加一个两列的表格，其中包含一行标题行和一行数据行。

1. 创建一个 [TableGenerator](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablegenerator/) 和 [TableOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tableoptions/).，并添加输入和输出 PDF 路径。
2. 在 options 上调用 AddTable 方法，然后使用 [TableBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablebuilder/) 和 [TableRowBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablerowbuilder/) 创建两行，每行有两个单元格。
3. 使用 [TableCellBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/tablecellbuilder/) 向每个单元格添加文本片段，然后调用 Process 方法保存 PDF。

```cpp
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/TableGenerator.h>
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/TableOptions.h>
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/Builder/TableRowBuilder.h>
#include <Aspose.PDF.Cpp/LowCode/PdfGenerator/Builder/TableCellBuilder.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>
#include <Aspose.PDF.Cpp/Generator/BaseParagraph.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <system/array.h>
namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void AddTableToPdf(String inputFile, String outputFile)
    {
        auto processor = MakeObject<TableGenerator>();
        auto options = MakeObject<TableOptions>();
        options->AddInput(MakeObject<FileDataSource>(inputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));

        auto table = options->AddTable();
        auto header = table->AddRow();
        header->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Document") }));
        header->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Status") }));

        auto row = table->AddRow();
        row->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Annual report") }));
        row->AddCell()->AddParagraph(MakeArray<SharedPtr<Aspose::Pdf::BaseParagraph>>({
            MakeObject<Aspose::Pdf::Text::TextFragment>(u"Approved") }));
        processor->Process(options);
    }
}
```

## 合并两个 PDF 文档

将两个 PDF 合并为一个文件。第一个输入的页面位于第二个输入的页面之前。

1. 创建一个 [Merger](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/merger/) 和 [MergeOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.lowcode/mergeoptions/)。
2. 按照页面出现的顺序添加两个输入 PDF 路径。
3. 添加输出 PDF 路径并调用 `Process()` 来写入合并后的文件。

```cpp
#include <Aspose.PDF.Cpp/LowCode/Merger/Merger.h>
#include <Aspose.PDF.Cpp/LowCode/Merger/MergeOptions.h>
#include <Aspose.PDF.Cpp/LowCode/Implementations/FileDataSource.h>
#include <system/string.h>

namespace LowCodePdfProcessingExamples
{
    using namespace System;
    using namespace Aspose::Pdf::LowCode;

    void MergePdfDocuments(String firstInputFile, String secondInputFile, String outputFile)
    {
        auto processor = MakeObject<Merger>();
        auto options = MakeObject<MergeOptions>();
        // Input order determines the page order in the merged document.
        options->AddInput(MakeObject<FileDataSource>(firstInputFile));
        options->AddInput(MakeObject<FileDataSource>(secondInputFile));
        options->AddOutput(MakeObject<FileDataSource>(outputFile));
        processor->Process(options);
    }
}
```

请参阅 [Aspose.PDF for C++ API Reference](https://reference.aspose.com/pdf/cpp/) 了解完整的 API。
