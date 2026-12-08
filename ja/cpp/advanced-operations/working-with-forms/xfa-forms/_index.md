---
title: C++ で XFA フォームを AcroForms に変換する
linktitle: XFA フォーム
type: docs
weight: 80
url: /ja/cpp/xfa-forms/
description: XFA フォームを標準の AcroForm に変換し、Aspose.PDF for C++ を使用してオプションで NeedsRendering フラグを無視します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で XFA フォームタイプを標準 AcroForm に変更する
Abstract: PDF フォームタイプを Aspose.PDF for C++ で標準に設定する方法を学びます。 2つ目の例では、XFA のレンダリングフラグを確認し、IgnoreNeedsRendering を有効にして変換されたドキュメントを保存します。
---

## 動的な XFA フォームの変換

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) を取得し、その Type を [FormType](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/formtype/)::Standard. に設定してください。
1. PDF を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/FormType.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

void ConvertDynamicXfaToAcroform(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Form()->set_Type(FormType::Standard);
    document->Save(outputFile);
}
```

## XFA のレンダリングフラグチェックで変換する

変換されたフィールドと外観を入力に対して確認し、特にレンダリング要件を無視する場合は注意してください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) を取得し、それが null でないことを確認してください。
1. HasXfa および NeedsRendering が true の場合、IgnoreNeedsRendering を true に設定してください。
1. Type を [FormType](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/formtype/)::Standard. に設定してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/FormType.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void ConvertXfaFormWithIgnoreNeedsRendering(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto form = document->get_Form();

    if (form != nullptr)
    {
        if (form->get_HasXfa() && form->get_NeedsRendering())
        {
            form->set_IgnoreNeedsRendering(true);
        }
        form->set_Type(FormType::Standard);
    }

    document->Save(outputFile);
}
```
