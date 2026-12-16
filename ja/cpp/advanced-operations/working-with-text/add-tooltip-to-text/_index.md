---
title: C++ で PDF のテキストにツールチップを追加する
linktitle: PDF のツールチップ
type: docs
weight: 20
url: /ja/cpp/pdf-tooltip/
description: C++ のフォームフィールドとアクションを使用して、検索された PDF のテキストにツールチップを追加し、ホバー時に非表示のテキストフィールドを表示する
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF のテキストツールチップとホバーフィールドを作成する
Abstract: テキスト検索の結果を使用して、PDF のテキスト上にインタラクティブなフォームフィールドを配置します。これらの例では、ボタンのツールチップを設定し、読み取り専用テキストフィールドに対して表示および非表示のアクションをアタッチしています。
---

マッチするテキスト上にフォームフィールドを配置して PDF のテキストツールチップを作成します。これらの例では、1ページの PDF を生成し、保存して再読み込みしてテキストの境界を取得した後、インタラクティブなフィールドを追加します。ツールチップおよびホバーの動作は、PDF ビューアーがフォームフィールドとアクションをサポートしているかどうかに依存します。

## 開始する前に

C++ 用に Aspose.PDF を使用して C++ プロジェクトを設定し、利用可能な場合はライセンスを適用してください。スニペットは提供された例から適応された独立した関数です：example-project のヘッダーと名前空間の指定は削除され、PDF 操作は保持されています。各関数に示されたヘッダーをインクルードし、アプリケーションから呼び出してください。必要に応じて、ヘルパー関数は同じブロックに含まれています。

宛先の PDF パスを `outputFile` として渡してください。ほとんどの関数は独自にテキストを生成し、`inputFile` は使用しません；テキスト、画像、またはフォントを読み取る例外については以下に説明しています。各例で指定されたフォントが利用可能であることを確認してください。

ここで使用されている主な API は [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/),、[ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/),、[TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/),、[HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/). です。

## テキストツールチップ

### 検索されたテキストにツールチップの追加

生成されたテキストを全ページから検索し、一致する矩形領域上に ButtonField オブジェクトを作成します。AlternateName を短いまたは長いツールチップテキストに設定し、これらのフィールドをページ1（このサンプルで作成される唯一のページ）に追加します。

1. 検索対象のフレーズを含む、1ページの PDF を作成して保存してください。
1. PDF を再オープンし、[TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) を使用してドキュメント全体で両方のフレーズを検索します。
1. 各一致箇所上に [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) を作成し、その `AlternateName` をツールチップテキストに設定したうえで、これらのフィールドをページ1に追加してください。
1. PDF を `outputFile` として [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;

void AddToolTipToSearchedText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add()->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display a tooltip")));
    document->get_Pages()->idx_get(1)->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display a very long tooltip")));
    document->Save(outputFile);
    document->Dispose();

    document = MakeObject<Document>(outputFile);
    auto absorber =
        MakeObject<TextFragmentAbsorber>(String(u"Move the mouse cursor here to display a tooltip"));
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        auto field = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
        field->set_AlternateName(String(u"Tooltip for text."));
        document->get_Form()->Add(field, 1);
    }

    absorber = MakeObject<TextFragmentAbsorber>(
        String(u"Move the mouse cursor here to display a very long tooltip"));
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        auto field = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
        field->set_AlternateName(String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit,") +
                                 String(u" sed do eiusmod tempor incididunt ut labore et dolore magna") +
                                 String(u" aliqua. Ut enim ad minim veniam, quis nostrud exercitation") +
                                 String(u" ullamco laboris nisi ut aliquip ex ea commodo consequat.") +
                                 String(u" Duis aute irure dolor in reprehenderit in voluptate velit") +
                                 String(u" esse cillum dolore eu fugiat nulla pariatur. Excepteur sint") +
                                 String(u" occaecat cupidatat non proident, sunt in culpa qui officia") +
                                 String(u" deserunt mollit anim id est laborum."));
        document->get_Form()->Add(field, 1);
    }

    document->Save(outputFile);
    document->Dispose();
}
```

### ホバー時に隠されたテキストブロックを表示します

生成されたフレーズを検索し、その最初の一致をトリガー矩形として使用します。ページ1の (100, 700, 220, 740) に隠しの読み取り専用 TextBoxField を追加し、ボタンの OnEnter および OnExit イベントに HideAction オブジェクトを添付してフィールドの表示と非表示を切り替えます。

1. トリガーフレーズを含む 1 ページの PDF を作成して保存してください。
1. PDF を再度開き、[TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/), を使用してフレーズを検索し、最初の一致をトリガー矩形として使用します。
1. ページ1に隠しの読み取り専用 [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/) を追加し、マッチの上に [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) を配置します。
1. [HideAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/hideaction/) オブジェクトをボタンの `OnEnter` と `OnExit` イベントに添付して、テキストボックスを表示および非表示にします。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TextBoxField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/HideAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <drawing/color.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Annotations;
using Aspose::Pdf::Color;

void CreateHiddenTextBlock(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add()->get_Paragraphs()->Add(
        MakeObject<TextFragment>(String(u"Move the mouse cursor here to display floating text")));
    document->Save(outputFile);

    document->Dispose();

    document = MakeObject<Document>(outputFile);
    auto absorber =
        MakeObject<TextFragmentAbsorber>(String(u"Move the mouse cursor here to display floating text"));
    document->get_Pages()->Accept(absorber);
    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);

    auto floatingField = MakeObject<TextBoxField>(
        fragment->get_Page(), MakeObject<Aspose::Pdf::Rectangle>(100.0, 700.0, 220.0, 740.0, false));
    floatingField->set_Value(String(u"This is the \"floating text field\"."));
    floatingField->set_ReadOnly(true);
    floatingField->set_Flags(floatingField->get_Flags() | AnnotationFlags::Hidden);
    floatingField->set_PartialName(String(u"FloatingField_1"));
    floatingField->set_DefaultAppearance(
        MakeObject<DefaultAppearance>(String(u"Helv"), 10, System::Drawing::Color::get_Blue()));
    floatingField->get_Characteristics()->set_Background(System::Drawing::Color::get_Cyan());
    floatingField->get_Characteristics()->set_Border(System::Drawing::Color::get_Blue());
    floatingField->set_Border(MakeObject<Border>(floatingField));
    floatingField->get_Border()->set_Width(1);
    floatingField->set_Multiline(true);

    document->get_Form()->Add(floatingField, 1);

    auto buttonField = MakeObject<ButtonField>(fragment->get_Page(), fragment->get_Rectangle());
    buttonField->get_Actions()->set_OnEnter(MakeObject<HideAction>(floatingField, false));
    buttonField->get_Actions()->set_OnExit(MakeObject<HideAction>(floatingField));

    document->get_Form()->Add(buttonField, 1);
    document->Save(outputFile);
    document->Dispose();
}
```

## 関連するテキストトピック

- [テキストの操作](/pdf/ja/cpp/working-with-text/)
- [C++ で PDF にテキストを追加する](/pdf/ja/cpp/add-text-to-pdf-file/)
- [C++ で FloatingBox を使用して PDF のレイアウトを行う](/pdf/ja/cpp/floating-box/)
- [C++ で PDF のテキストを置換する](/pdf/ja/cpp/replace-text-in-pdf/)
- [C++ で PDF のテキストを回転させる](/pdf/ja/cpp/rotate-text-inside-pdf/)
- [C++ で PDF のテキストを検索および抽出する](/pdf/ja/cpp/search-and-get-text-from-pdf/)
- [C++ で PDF のテキストをフォーマットする](/pdf/ja/cpp/text-formatting-inside-pdf/)

その他の型およびメンバーについては、[Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/).を参照してください。
