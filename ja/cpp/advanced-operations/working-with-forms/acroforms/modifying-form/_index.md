---
title: C++ での PDF のフォームフィールドの変更
linktitle: AcroForm の変更
type: docs
weight: 50
url: /ja/cpp/modifying-form/
description: Aspose.PDF for C++ を使用して、テキストフィールドの制限の読み取りと設定、フィールド外観の変更、名前付きフィールドの削除、および選択された Form XObject 内のテキストのクリアを行う方法。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ での PDF のフィールド制限、フォント、フォームコンテンツの更新
Abstract: Aspose.PDF for C++ を使用してテキストフィールドの設定を変更し、名前付き AcroForm フィールドを削除する方法について学習します。また、別の例として、1 ページ目の一致するタイプライター Form XObject 内のテキストをクリアする方法も示しています。
---

C++ で Aspose.PDF を使用して、テキストフィールドの制限の読み取りと設定、フィールド外観の変更、名前付きフィールドの削除、および選択された Form XObject 内のテキストのクリアを行う方法。

## 最初のフィールドのテキスト制限を読み取ります

フォームには少なくとも1つのフィールドが必要です。最初のフィールドのみが検査され、outputFileは使用されません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. フォームの Fields 配列からインデックス 0 を選択してください。
1. フィールドを [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/). にキャストします。
1. キャストが成功したら MaxLen を出力してください。

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TextBoxField.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Text;

void GetFieldLimit(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto field = document->get_Form()->get_Fields()->idx_get(0);
    if (auto textBoxField = System::ExplicitCast<TextBoxField>(field))
    {
        std::cout << (String::Format(u"Limit: {0}", textBoxField->get_MaxLen())) << std::endl;
    }
}
```

## 名前付きフィールドの文字数制限の設定

入力には対象フィールドを含める必要があります。このスニペットは、ソースからの修飾された基底クラス Save() 呼び出しを保持します。

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) を作成し、入力 PDF をバインドします。
1. First Name に対し、制限15で [SetFieldLimit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) を呼び出してください。
1. SaveableFacade の基底実装を通じて保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>

using namespace System;

void SetFieldLimit(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::FormEditor>();
    form->BindPdf(inputFile);
    form->SetFieldLimit(String(u"First Name"), 15);
    form->Aspose::Pdf::Facades::SaveableFacade::Save(outputFile);
}
```

## 最初のテキストフィールドのフォントの変更

フォームには少なくとも1つのフィールドが必要であり、Calibri が利用可能でなければなりません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. フォームフィールドのインデックス0を選択し、それを [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/). にキャストします
1. Calibri を使用して、サイズ10の [DefaultAppearance](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/defaultappearance/) を [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/), から作成し、黒色のテキストとします。
1. キャストが成功した場合に外観を割り当てます。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TextBoxField.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void SetFormFieldFont(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto field = document->get_Form()->get_Fields()->idx_get(0);
    if (auto textBoxField = System::ExplicitCast<TextBoxField>(field))
    {
        textBoxField->set_DefaultAppearance(MakeObject<DefaultAppearance>(
            FontRepository::FindFont(String(u"Calibri")), 10, Color::get_Black()->ToRgb()));
    }

    document->Save(outputFile);
}
```

## 名前付き AcroForm フィールドの削除

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) の Delete() を呼び出し、名前が First Name のフィールドに対して実行してください。
1. PDF を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

void DeleteFormField(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Form()->Delete(String(u"First Name"));
    document->Save(outputFile);
}
```

## 対応する Typewriter XObject のテキストをクリアする

これは選択された Form XObject を変更し、すべての AcroForm フィールドの値は変更しません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. 1 ページ上の [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) リソースを列挙してください。
1. IT が「タイプライター」、サブタイプが「フォーム」であるリソースを選択してください。
1. 各選択されたリソースを [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/). で開いてください。
1. 検出されたすべてのフラグメントテキストを空文字列に設定してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使って PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>

#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/FormType.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Text;

void ClearTextInForm(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& form : document->get_Pages()->idx_get(1)->get_Resources()->get_Forms())
    {
        if (String(u"Typewriter") == form->get_IT() && String(u"Form") == form->get_Subtype())
        {
            auto absorber = MakeObject<TextFragmentAbsorber>();
            absorber->Visit(form);

            for (auto& fragment : absorber->get_TextFragments())
            {
                fragment->set_Text(String::Empty);
            }
        }
    }
    document->Save(outputFile);
}
```
