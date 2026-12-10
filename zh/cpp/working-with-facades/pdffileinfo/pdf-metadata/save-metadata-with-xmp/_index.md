---
title: 在 C++ 中使用 XMP 保存元数据
linktitle: 使用 XMP 保存元数据
type: docs
weight: 30
url: /zh/cpp/save-metadata-with-xmp/
description: 使用 Aspose.PDF 中的 PdfFileInfo 门面在 C++ 中使用 XMP 保存元数据。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 PdfFileInfo 门面通过 XMP 保存元数据
Abstract: 设置主题、标题、关键字和创建者，并使用 XMP 保存更新后的文档信息。
---

在此任务中使用 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)。下面的示例保留原始 C++ 代码和 API 参考步骤。

## 使用 XMP 保存信息

设置主题、标题、关键字和创建者，并使用 XMP 保存更新后的文档信息。

1. 使用输入的 PDF 路径创建 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)。
1. 通过 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) 使用示例值设置主题。
1. 通过 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) 使用示例值设置标题。
1. 通过 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) 使用示例值设置关键字。
1. 通过 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) 使用示例值设置创建者。
1. 使用 [PdfFileInfo::SaveNewInfoWithXmp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/savenewinfowithxmp/) 保存文档信息和 XMP。
1. 使用 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`. 关闭外观。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void SaveInfoWithXmp(String inputFile, String outputFile)
	{
		auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
		pdfInfo->set_Subject(u"Aspose PDF for C++");
		pdfInfo->set_Title(u"Aspose PDF for C++");
		pdfInfo->set_Keywords(u"Aspose, PDF, C++");
		pdfInfo->set_Creator(u"Aspose Team");
		pdfInfo->SaveNewInfoWithXmp(outputFile);
		pdfInfo->Close();
	}
} // namespace Facades::Examples::PDF_FileInfo
```
