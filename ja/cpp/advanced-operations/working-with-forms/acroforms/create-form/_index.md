---
title: C++で PDF フォームフィールドを作成する
linktitle: AcroForm を作成する
type: docs
weight: 10
url: /ja/cpp/create-form/
description: PDF ドキュメントに、テキスト、チェックボックス、選択肢、バーコード、および署名なし署名フィールドを Aspose.PDF for C++ を使用して作成します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で入力可能な PDF フィールドを構築し、その外観を設定します
Abstract: AcroForm のフィールドを Aspose.PDF for C++ で構築する方法を学びましょう。この例では、テキストボックス、チェックボックス、リスト、ラジオボタン、バーコード、および未署名の署名フィールドを追加します。
---

## テキストボックスの追加

ソースは、追加されたページを使用してフィールドを構築しますが、Form::Add(field, 1) を呼び出します。この例を Adapt（適応）する際には、意図されたページの関連付けを確認してください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ページを追加し、[Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/). を使用して [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/) を作成します
1. PartialName、Value、および [DefaultAppearance](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/defaultappearance/). を設定してください。
1. [Border](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/border/) を破線で設定し、境界線および背景色を適用してください。
1. ページ番号1を使用して [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) 経由でフィールドを追加してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TextBoxField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/BorderStyle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Dash.h>
#include <Aspose.PDF.Cpp/Color.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;

void AddTextBoxField(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->Add();

    auto rectangle = MakeObject<Aspose::Pdf::Rectangle>(10, 200, 110, 220, true);
    auto textBoxField = MakeObject<TextBoxField>(page, rectangle);
    textBoxField->set_PartialName(String(u"textbox1"));
    textBoxField->set_Value(String(u"Text Box"));
    textBoxField->set_DefaultAppearance(
        MakeObject<DefaultAppearance>(String(u"Arial"), 10, Color::get_DarkBlue()->ToRgb()));

    auto border = MakeObject<Border>(textBoxField);
    border->set_Width(1);
    border->set_Style(BorderStyle::Dashed);
    border->set_Dash(MakeObject<Dash>(3, 3));
    textBoxField->set_Border(border);

    textBoxField->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
    textBoxField->get_Characteristics()->set_Background(Color::get_Yellow()->ToRgb());

    document->get_Form()->Add(textBoxField, 1);
    document->Save(outputFile);
}
```

## 複数のウィジェットを持つテキストフィールドの追加

inputFileパラメータは使用されていません。指定された外観設定で、Arial、Helvetica、およびCalibriを使用可能にしてください。

1. 新しい[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)を作成し、ページを追加してください。
1. 3つの矩形と3つの[DefaultAppearance](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/defaultappearance/)オブジェクトを作成してください。
1. 矩形から[TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/)を構築し、その名前と値を設定します。
1. 各ウィジェットに別の既定の外観を割り当てます。
1. 共有の境界線と色を設定し、その後、1 ページの [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) にフィールドを追加してください。
1. PDF を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TextBoxField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/DefaultAppearance.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/BorderStyle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Dash.h>
#include <Aspose.PDF.Cpp/Color.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Text;

void AddTextBoxFieldNt(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->Add();

    auto rects =
        MakeArray<SharedPtr<Rectangle>>({ MakeObject<Aspose::Pdf::Rectangle>(10, 200, 110, 220, true),
                                         MakeObject<Aspose::Pdf::Rectangle>(10, 230, 110, 250, true),
                                         MakeObject<Aspose::Pdf::Rectangle>(10, 260, 110, 280, true) });

    auto defaultAppearances = MakeArray<SharedPtr<DefaultAppearance>>(
        { MakeObject<DefaultAppearance>(String(u"Arial"), 10, Color::get_DarkBlue()->ToRgb()),
         MakeObject<DefaultAppearance>(String(u"Helvetica"), 12, Color::get_DarkGreen()->ToRgb()),
         MakeObject<DefaultAppearance>(FontRepository::FindFont(String(u"Calibri")), 14,
                                       Color::get_DarkMagenta()->ToRgb()) });

    auto textBoxField = MakeObject<TextBoxField>(page, rects);
    textBoxField->set_PartialName(String(u"textbox1"));
    textBoxField->set_Value(String(u"Some text"));

    int index = 0;
    for (auto& widget : textBoxField)
    {
        widget->set_DefaultAppearance(defaultAppearances[index]);
        index++;
    }

    auto border = MakeObject<Border>(textBoxField);
    border->set_Width(1);
    border->set_Style(BorderStyle::Dashed);
    border->set_Dash(MakeObject<Dash>(3, 3));
    textBoxField->set_Border(border);

    textBoxField->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
    textBoxField->get_Characteristics()->set_Background(Color::get_Yellow()->ToRgb());

    document->get_Form()->Add(textBoxField, 1);
    document->Save(outputFile);

}
```

## チェックボックスを追加

これは新しい PDF を作成し、inputFile は使用しません。

1. 新しい [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、ページを追加してください。
1. supplied rectangle を使用して [CheckboxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/checkboxfield/) を作成します。
1. その背景色と円形ボックスのスタイルを設定してください。
1. ページ 1 の [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) にフィールドを追加してください。
1. PDF を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/BoxStyle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/CheckboxField.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Text;

void AddCheckboxFieldToPdf(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->Add();

    auto checkbox =
        MakeObject<CheckboxField>(page, MakeObject<Aspose::Pdf::Rectangle>(50, 420, 100, 456, true));
    checkbox->get_Characteristics()->set_Background(Color::get_Aqua()->ToRgb());
    checkbox->set_Style(BoxStyle::Circle);

    document->get_Form()->Add(checkbox, 1);
    document->Save(outputFile);
}
```

## コンボボックスの追加

inputFileパラメータは使用されていません。

1. 新しい[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)を作成し、ページを追加してください。
1. 指定された矩形に[ComboBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/comboboxfield/)を作成してください。
1. 赤、黄、緑、および青のオプションを追加してください。
1. 選択済みを3に設定し、フィールドを1ページ目の[Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/)に追加してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ComboBoxField.h>
#include <Aspose.PDF.Cpp/Document.h>

#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

void AddComboBox(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->Add();

    auto combo =
        MakeObject<ComboBoxField>(page, MakeObject<Aspose::Pdf::Rectangle>(100, 440, 150, 456, true));
    combo->AddOption(String(u"Red"));
    combo->AddOption(String(u"Yellow"));
    combo->AddOption(String(u"Green"));
    combo->AddOption(String(u"Blue"));
    combo->set_Selected(3);

    document->get_Form()->Add(combo, 1);
    document->Save(outputFile);
}
```

## リストボックスの追加

inputFile パラメータは使用されていません。

1. 新しい [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、ページを追加してください。
1. [ListBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/listboxfield/) を作成し、名前を list にしてください。
1. Red、Green、および Blue のオプションを追加してください。
1. ページ 1 の [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) にフィールドを追加してください。
1. PDF を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ListBoxField.h>
#include <Aspose.PDF.Cpp/Document.h>

#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

void AddListBoxFieldToPdf(String inputFile, String outputFile)
{
        auto document = MakeObject<Document>(inputFile);
        auto page = document->get_Pages()->Add();

        auto listBox =
            MakeObject<ListBoxField>(page, MakeObject<Aspose::Pdf::Rectangle>(50, 650, 100, 700, true));
        listBox->set_PartialName(String(u"list"));
        listBox->AddOption(String(u"Red"));
        listBox->AddOption(String(u"Green"));
        listBox->AddOption(String(u"Blue"));

        document->get_Form()->Add(listBox, 1);
        document->Save(outputFile);
}
```

## ラジオボタンオプションの追加

inputFile パラメータは使用されていません。

1. 新しい[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)を作成して、ページを追加してください。
1. ページ用の [RadioButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/radiobuttonfield/) を作成してください。
1. 別々の長方形を持つ2つのオプションを追加してください。
1. ページ1の[Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) にフィールドを追加してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/RadioButtonField.h>
#include <Aspose.PDF.Cpp/Document.h>

#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;


void AddRadioButton(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto radio = MakeObject<RadioButtonField>(page);
    radio->AddOption(String(u"Option 1"), MakeObject<Aspose::Pdf::Rectangle>(100, 440, 120, 480, true));
    radio->AddOption(String(u"Option 2"), MakeObject<Aspose::Pdf::Rectangle>(140, 440, 160, 480, true));

    document->get_Form()->Add(radio, 1);
    document->Save(outputFile);
}
```

## バーコードフィールドの追加

inputFileパラメータは使用されていません。

1. 新しい[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)を作成し、ページを追加してください。
1. [BarcodeField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/barcodefield/) を作成し、名前を Barcode1 としてください。
1. サンプル値 1234567890 を使用して [AddBarcode()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/barcodefield/) を呼び出してください。
1. フィールドを 1 ページ目の [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) に追加してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/BarcodeField.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

void AddBarcodeField(String inputFile, String outputFile)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto page = document->get_Pages()->Add();

        auto barcode =
            MakeObject<BarcodeField>(page, MakeObject<Aspose::Pdf::Rectangle>(100, 400, 200, 440, true));
        barcode->set_PartialName(String(u"Barcode1"));
        barcode->AddBarcode(String(u"1234567890"));
        document->get_Form()->Add(barcode, 1);
        document->Save(outputFile);
    }
}
```

## 符号なし署名フィールドを追加

これは符号なしフィールドを追加しますが、暗号化署名を適用しません。テキストボックスの例と同様に、コンストラクタは追加されたページを使用しますが、Form::Add はページ1を指定します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ページを追加し、その矩形を使用して [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) を作成します。
1. PartialName を Signature1 に設定してください。
1. ページ番号1を使用して [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) 経由でフィールドを追加してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/SignatureField.h>
#include <Aspose.PDF.Cpp/Document.h>

#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

void AddSignatureField(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->Add();

    auto signatureField =
        MakeObject<SignatureField>(page, MakeObject<Aspose::Pdf::Rectangle>(100, 200, 200, 250, true));
    signatureField->set_PartialName(String(u"Signature1"));
    document->get_Form()->Add(signatureField, 1);
    document->Save(outputFile);
}
```
