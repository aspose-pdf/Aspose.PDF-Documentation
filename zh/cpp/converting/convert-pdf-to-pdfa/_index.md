---
title: "使用 C++ 将 PDF 转换为 PDF/A"
linktitle: "将 PDF 转换为 PDF/A"
type: docs
weight: 100
url: /zh/cpp/convert-pdf-to-pdfa/
description: "使用日志记录、字体替换、附件和自动标记功能，将 PDF 转换为 PDF/A-1b、PDF/A-3a 或 PDF/A-4。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 将 PDF 导出为 PDF/A"
Abstract: "创建包含转换报告、可选字体替换、附件嵌入或自动标记的 PDF/A 输出。另一个示例验证 PDF/A-1b 而不保存转换后的 PDF。"
---

使用日志记录、字体替换、附件和自动标记功能，将 PDF 转换为 PDF/A-1b、PDF/A-3a 或 PDF/A-4。

在运行这些函数之前，配置 Aspose.PDF for C++ SDK。传入一个现有输入文件和可写入的目标路径；首先创建任何必需的输出目录。每个函数都是独立的示例，其选项不会传递给其他示例。

转换示例使用 `ConvertErrorAction::Delete`，它可以删除无法符合所选标准的元素。在依赖其合规性之前，请查看转换日志并验证保存的 PDF。示例不会检查 `Convert()` 的返回值。

## 将 PDF 转换为 PDF/A-1b

转换为 PDF_A_1B，并在输出旁边编写一个 .log.xml 转换报告 PDF。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 从 `outputFile` 中推导 `.log.xml` 报告路径。
1. 为 [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) 选择 `PdfFormat::PDF_A_1B` 并使用 `ConvertErrorAction::Delete`。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfA(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## 替换缺失的字体

尝试查找 AgencyFB。如果缺失，请在转换为 PDF/A-1b. 前，先注册从 AgencyFB 到 Arial 的 SimpleFontSubstitution。确保 Arial 已安装。

1. 查找 AgencyFB 中的 [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/)。如果缺失，请从 AgencyFB 添加一个 [SimpleFontSubstitution](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/simplefontsubstitution/) 到 Arial。
1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 推导转换报告路径并选择 `PdfFormat::PDF_A_1B`。
1. 使用所选格式和 `ConvertErrorAction::Delete` 调用 [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Exceptions/FontNotFoundException.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/SimpleFontSubstitution.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/FontSubstitutionCollection.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithFontSubstitution(String inputFile, String outputFile)
	{
		try {
			Aspose::Pdf::Text::FontRepository::FindFont(u"AgencyFB");
		}
		catch (FontNotFoundException&) {
			Aspose::Pdf::Text::FontRepository::get_Substitutions()->Add(MakeObject<Aspose::Pdf::Text::SimpleFontSubstitution>(u"AgencyFB", u"Arial"));
		}
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## 使用附件转换 PDF

打开附件文件，以原始文件名嵌入，并描述为“图像附件”，然后转换为 PDF_A_3A。保存前保持附件流可用。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 推导转换报告路径并以可读流方式打开 `attachmentFile`。
1. 使用原始附件名称创建一个 [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/)，并将其添加到文档的 [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/)。
1. 转换为 `PdfFormat::PDF_A_3A`，使用 [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <system/io/file.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithAttachment(String inputFile, String attachmentFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto attachment = System::IO::File::OpenRead(attachmentFile);
		auto attachmentName = System::IO::Path::GetFileName(attachmentFile);
		document->get_EmbeddedFiles()->Add(MakeObject<FileSpecification>(attachment, attachmentName, u"Image attachment"));
		document->Convert(logFile, PdfFormat::PDF_A_3A, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## 启用自动标记

为 PDF_A_1B 配置 PdfFormatConversionOptions，启用 AutoTaggingSettings，并在转换前选择 HeadingRecognitionStrategy::Auto。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 使用报告路径、`PDF_A_1B` 和 `ConvertErrorAction::Delete` 创建 [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/)。
1. 创建 [AutoTaggingSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf/autotaggingsettings/)，将 `EnableAutoTagging` 设置为 `true`，并选择 `HeadingRecognitionStrategy::Auto`。
1. 将标签设置分配给转换选项，并将选项传递给 [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/AutoTaggingSettings.h>
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/HeadingRecognitionStrategy.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfAWithAutomaticTagging(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto options = MakeObject<PdfFormatConversionOptions>(logFile, PdfFormat::PDF_A_1B, ConvertErrorAction::Delete);
		auto tagging = MakeObject<AutoTaggingSettings>();
		tagging->set_EnableAutoTagging(true);
		tagging->set_HeadingRecognitionStrategy(HeadingRecognitionStrategy::Auto);
		options->set_AutoTaggingSettings(tagging);
		document->Convert(options);
		document->Save(outputFile);
	}
}
```

## 将 PDF 转换为 PDF/A-4

先转换为 PDF 版本 2.0，然后再转换为 PDF_A_4。示例会分别生成 .pdf20.log.xml 和 .log.xml 报告。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 从 `outputFile` 中推导出独立的 `.pdf20.log.xml` 和 `.log.xml` 报告路径。
1. 为 `PdfFormat::v_2_0` 调用 [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)，然后为 `PdfFormat::PDF_A_4` 调用，两次调用均使用 `ConvertErrorAction::Delete`。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfA4(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(System::IO::Path::ChangeExtension(outputFile, u".pdf20.log.xml"), PdfFormat::v_2_0, ConvertErrorAction::Delete);
		document->Convert(logFile, PdfFormat::PDF_A_4, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## 验证 PDF/A-1b 合规性

调用 Validate() 用于 PDF_A_1B 并打印其布尔结果。此处 outputFile 是验证报告路径，而非 PDF 文件；示例不会修改或保存输入的 PDF。

1. 打开输入 PDF。
1. 使用报告路径和 [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)::PDF_A_1B 调用 [Document::Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/)。
1. 打印验证是否成功。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <iostream>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ValidatePdfA(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		const bool isValid = document->Validate(outputFile, PdfFormat::PDF_A_1B);
		std::cout << (isValid ? "Conforms to PDF/A." : "Does not conform to PDF/A.") << std::endl;
	}
}
```

## 相关转换指南

- [PDF 转换](/pdf/zh/cpp/converting/)
- [删除 PDF/A 合规信息](/pdf/zh/cpp/convert-pdfa-to-pdf/)
