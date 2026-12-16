---
title: C++でのボタンフィールドと画像
linktitle: ボタンフィールドと画像
type: docs
weight: 40
url: /ja/cpp/button-fields-and-images/
description: Aspose.PDFにおけるFormファサード付きC++でのボタンフィールドと画像
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Formファサードを使用したボタンフィールドと画像
Abstract: 画像ストリームからButton1_af_imageボタン画像フィールドを入力します。
---

このタスクには[Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)を使用してください。以下の例では、元のC++コードおよびAPIリファレンスの手順をそのまま維持しています。

## ボタンフィールドに画像の外観の追加

画像ストリームからButton1_af_imageボタン画像フィールドを入力します。

1. [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).を作成してください。
1. PDF 入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/). にバインドする
1. フィールド画像の外観を [Form::FillImageField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/fillimagefield/). で設定してください。
1. 生成された PDF を [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`. で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;
	using Form = Aspose::Pdf::Facades::Form;

	void AddImageAppearanceToButtonField(String inputFile, String imageFile, String outputFile)
	{
		auto form = MakeObject<Form>();
		auto imageStream = System::IO::File::OpenRead(imageFile);

		form->Facade::BindPdf(inputFile);
		form->FillImageField(u"Image1_af_image", imageStream);
		form->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_Form
```
