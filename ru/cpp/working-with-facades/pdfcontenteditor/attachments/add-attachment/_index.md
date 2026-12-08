---
title: "Добавление прикрепления на C++"
linktitle: "Добавление приложения"
type: docs
weight: 10
url: /ru/cpp/add-attachment/
description: "Добавить прикрепление на C++ с помощью PdfContentEditor фасада в Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Добавить прикрепление с помощью PdfContentEditor фасада"
Abstract: "Прикрепите поток файла, используя его имя файла и пример описания."
---

Использовать [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) для этой задачи. Пример ниже сохраняет оригинальный код C++ и шаги справочника API.

## Добавление вложения

Прикрепите поток файла, используя его имя файла и пример описания.

1. Создайте [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Привяжите ввод PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Прикрепите файл с [PdfContentEditor::AddDocumentAttachment()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/adddocumentattachment/).
1. Сохраните полученный PDF с помощью [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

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
