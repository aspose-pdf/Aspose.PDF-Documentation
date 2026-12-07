---
title: 在 C++ 中添加附件
linktitle: 添加附件
type: docs
weight: 10
url: /zh/cpp/add-attachment/
description: 在 Aspose.PDF 中使用 PdfContentEditor 门面在 C++ 中添加附件。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 PdfContentEditor Facade 添加附件
Abstract: 使用提供的文件流的文件名和示例描述来添加附件。
aliases:
    - "/zh/cpp/add-attachment-to-pdf-document/"
---

使用 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) 完成此任务。下面的示例保留原始 C++ 代码和 API 参考步骤。

## 添加附件

使用提供的文件流的文件名和示例描述来添加附件。

1. 创建 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)。
1. 将 PDF 输入与 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) 绑定。
1. 使用 [PdfContentEditor::AddDocumentAttachment()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/adddocumentattachment/) 附加文件。
1. 使用 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void AddAttachment(String inputFile, String attachmentFile, String outputFile)
	{
		auto editor = MakeObject<PdfContentEditor>();
		auto attachmentStream = System::IO::File::OpenRead(attachmentFile);

		editor->BindPdf(inputFile);
		editor->AddDocumentAttachment(attachmentStream, System::IO::Path::GetFileName(attachmentFile),
			u"Sample attachment.");
		editor->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_ContentEditor
```
