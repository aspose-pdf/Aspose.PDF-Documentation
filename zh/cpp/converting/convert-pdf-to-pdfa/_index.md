---
title: 在 C++ 中将 PDF 转换为 PDF/A
linktitle: 将 PDF 转换为 PDF/A
type: docs
weight: 100
url: /zh/cpp/convert-pdf-to-pdfa/
description: 将 PDF 转换为 PDF/A-1b、PDF/A-3a 或 PDF/A-4，并进行日志记录、字体替换、附件以及自动标记。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 C++ 将 PDF 导出为 PDF/A
Abstract: 创建带有转换报告的 PDF/A 输出，并可选择进行字体替换、附件嵌入或自动标记。另一个示例在不保存转换后 PDF 的情况下验证 PDF/A-1b。
---

将 PDF 转换为 PDF/A-1b、PDF/A-3a 或 PDF/A-4，并进行日志记录、字体替换、附件以及自动标记。

在运行这些函数之前，配置 C++ SDK 的 Aspose.PDF for C++。传入已有的输入文件和可写的目标路径；首先创建任何必需的输出目录。每个函数都是独立的示例，其选项不会传递到其他示例。

转换示例使用 `ConvertErrorAction::Delete`，它可以移除不符合所选标准的元素。查看转换日志并在依赖其合规性之前验证已保存的 PDF。示例未检查 `Convert()` 的返回值。

## 将 PDF 转换为 PDF/A-1b

转换为 PDF_A_1B，并在输出 PDF 旁边生成一个 .log.xml 转换报告。

1. 将输入 PDF 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 从 `outputFile` 派生 `.log.xml` 报告路径。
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

尝试查找 AgencyFB。如果它缺失，请在转换为 PDF/A-1b 之前注册一个从 AgencyFB 到 Arial 的 SimpleFontSubstitution。确保已安装 Arial。

1. 使用 [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/) 查找 AgencyFB。如果它缺失，添加一个从 AgencyFB 到 Arial 的 [SimpleFontSubstitution](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/simplefontsubstitution/)。
1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 获取转换报告路径并选择 `PdfFormat::PDF_A_1B`。
1. 调用 [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)，并使用选定的格式和 `ConvertErrorAction::Delete`。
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

## 转换带有附件的 PDF

打开 attachmentFile，将其嵌入并使用原始文件名以及描述 Image attachment，然后转换为 PDF_A_3A。保持附件流在保存之前可用。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 获取转换报告路径并将 `attachmentFile` 作为可读取流打开。
1. 创建一个带有原始附件名称的 [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/)，并将其添加到文档的 [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/)。
1. 转换为 `PdfFormat::PDF_A_3A`，并使用 [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)。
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

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用报告路径、`PDF_A_1B` 和 `ConvertErrorAction::Delete` 创建 [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/)。
1. 创建 [AutoTaggingSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf/autotaggingsettings/)，将 `EnableAutoTagging` 设置为 `true`，并选择 `HeadingRecognitionStrategy::Auto`。
1. 将标记设置分配给转换选项，并将这些选项传递给 [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)。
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

首先转换为 PDF 版本 2.0，然后转换为 PDF_A_4。示例会分别写入 .pdf20.log.xml 和 .log.xml 报告。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 从 `outputFile` 派生出单独的 `.pdf20.log.xml` 和 `.log.xml` 报告路径。
1. 为 `PdfFormat::v_2_0` 调用 [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)，然后为 `PdfFormat::PDF_A_4` 调用，使用 `ConvertErrorAction::Delete` 进行两次调用。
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

调用 Validate() 来验证 PDF_A_1B 并打印其布尔结果。这里 outputFile 是验证报告的路径，而不是 PDF 文件；示例不会修改或保存输入的 PDF。

1. 打开输入的 PDF。
1. 调用 [Document::Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/)，并使用报告路径和 [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)::PDF_A_1B。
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

- [PDF 转换 ](/pdf/zh/cpp/converting/)
- [删除 PDF/A 合规信息 ](/pdf/zh/cpp/convert-pdfa-to-pdf/)
