---
title: 在 C++ 中添加列表项
linktitle: 添加列表项
type: docs
weight: 10
url: /zh/cpp/add-list-item/
description: 在 C++ 中使用 Aspose.PDF 的 FormEditor 外观添加列表项。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 FormEditor 外观添加列表项
Abstract: 在 Country 字段中将新西兰添加为选项。
---

使用 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) 完成此任务。下面的示例保留原始 C++ 代码和 API 参考步骤。

## 添加列表项

在 Country 字段中将新西兰添加为选项。

1. 创建 [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [FormEditor::AddListItem()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/addlistitem/) 添加选择项。
1. 使用 [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/) 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FormEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;
	using FormEditor = Aspose::Pdf::Facades::FormEditor;

	void AddListItem(String inputFile, String outputFile)
	{
		auto editor = MakeObject<FormEditor>();

		editor->BindPdf(inputFile);
		editor->AddListItem(u"Country", MakeArray<String>({ u"New Zealand", u"New Zealand" }));
		editor->SaveableFacade::Save(outputFile);
	}
} // namespace Facades::Examples::PDF_FormEditor
```
