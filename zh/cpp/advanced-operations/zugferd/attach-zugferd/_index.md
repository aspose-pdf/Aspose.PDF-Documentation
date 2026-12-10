---
title: 将 ZUGFeRD 发票 XML 附加到 PDF
linktitle: 将 ZUGFeRD 附加到 PDF
type: docs
weight: 10
url: /zh/cpp/attach-zugferd/
description: 在 C++ 中将发票 XML 附加到 PDF，配置 associated-file 元数据，并将文档转换为 PDF/A-3A。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中附加带有 Associated-File 元数据的发票 XML
Abstract: 了解如何使用 Aspose.PDF for C++ 将现有发票 XML 文件嵌入 PDF。配置附件的 MIME 类型和 associated-file 关系，然后将文档转换为 PDF/A-3A。
---

使用 Aspose.PDF for C++将现有 XML 发票嵌入 PDF。示例设置附件的 MIME 类型和 associated-file 关系，将 XML 添加到文档中，并将结果转换为 PDF/A-3A。

## 将发票 XML 附加并转换为 PDF/A-3A

提供现有的 PDF 发票及其 XML 数据。将项目配置为包含并链接 Aspose.PDF for C++（适用于 C++），并在运行函数之前创建输出目录。

1. 将源 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 创建一个包含 XML 文件路径和描述的 [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/)。
1. 在 [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) 上将 MIME 类型设置为 text/xml。
1. 将 [AFRelationship](https://reference.aspose.com/pdf/cpp/aspose.pdf/afrelationship/) 设置为 Alternative。
1. 使用密钥 factur 添加带有 [EmbeddedFileCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) 的附件。
1. 从输出文件路径推导转换日志路径。
1. 调用 [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)，将 [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/) 设置为 PDF_A_3A，并将 [ConvertErrorAction](https://reference.aspose.com/pdf/cpp/aspose.pdf/converterroraction/) 设置为 Delete。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出 PDF。


```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/AFRelationship.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>

using namespace System;
using namespace Aspose::Pdf;

namespace AttachZugferdExamples
{
	void AttachInvoiceZugferdFormat(System::String inputFile, System::String invoiceFile, System::String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		String description = u"Invoice metadata conforming to ZUGFeRD standard";
		auto fileSpecification = MakeObject<FileSpecification>(invoiceFile, description);

		fileSpecification->set_MIMEType(u"text/xml");
		fileSpecification->set_AFRelationship(AFRelationship::Alternative);
		document->get_EmbeddedFiles()->Add(u"factur", fileSpecification);

		String logPath = outputFile.Replace(u".pdf", u"_log.xml");
		document->Convert(logPath, PdfFormat::PDF_A_3A, ConvertErrorAction::Delete);
		document->Save(outputFile);

		std::cout << "ZUGFeRD invoice attached to " << outputFile << std::endl;
	}
}
```
