---
title: 在 C++ 中创建 PDF 表单字段
linktitle: 创建 AcroForm
type: docs
weight: 10
url: /zh/cpp/create-form/
description: 使用 Aspose.PDF for C++ 在 PDF 文档中创建文本、复选框、选择框、条形码和未签名的签名字段。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中构建可填写的 PDF 字段并配置其外观
Abstract: 了解如何使用 Aspose.PDF for C++ 构建 AcroForm 字段。示例添加文本框、复选框、列表、单选按钮、条形码和未签名的签名字段。
---

## 添加文本框

源代码使用追加的页面构建字段，但调用 Form::Add(field, 1)。在改编此示例时，请检查预期的页面关联。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 追加页面并使用 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) 创建一个 [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/)。
1. 设置 PartialName、Value 和 [DefaultAppearance](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/defaultappearance/)。
1. 配置虚线的 [Border](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/border/) 以及边框和背景颜色。
1. 通过 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) 添加字段，使用页面号 1。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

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

## 添加一个具有多个小部件的文本字段

inputFile 参数未被使用。为提供的外观设置提供 Arial、Helvetica 和 Calibri 字体。

1. 创建一个新的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并添加页面。
1. 创建三个矩形和三个 [DefaultAppearance](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/defaultappearance/) 对象。
1. 从这些矩形构建一个 [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/) 并设置其名称和值。
1. 为每个小部件分配不同的默认外观。
1. 设置共享的边框和颜色，然后在第 1 页将字段添加到 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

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

## 添加复选框

此操作会创建一个新 PDF 并且不使用 inputFile。

1. 创建一个新的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并添加页面。
1. 使用提供的矩形构建一个 [CheckboxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/checkboxfield/)。
1. 设置其背景颜色和圆形框样式。
1. 在第 1 页将字段添加到 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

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

## 添加一个组合框

inputFile 参数未使用。

1. 创建一个新的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并添加页面。
1. 在提供的矩形处创建一个 [ComboBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/comboboxfield/)。
1. 添加红色、黄色、绿色和蓝色选项。
1. 将 Selected 设置为 3，并在第 1 页将字段添加到 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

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

## 添加一个列表框

inputFile 参数未使用。

1. 创建一个新的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并添加页面。
1. 创建一个 [ListBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/listboxfield/) 并命名为 list。
1. 添加红色、绿色和蓝色选项。
1. 将该字段添加到页面 1 的 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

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

## 添加单选按钮选项

inputFile 参数未使用。

1. 创建一个新的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并添加页面。
1. 为该页面创建一个 [RadioButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/radiobuttonfield/)。
1. 添加两个各自独立矩形的选项。
1. 将该字段添加到页面 1 的 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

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

## 添加条形码字段

inputFile 参数未使用。

1. 创建一个新的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并添加页面。
1. 创建一个 [BarcodeField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/barcodefield/) 并将其命名为 Barcode1。
1. 调用 [AddBarcode()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/barcodefield/)，示例值为 1234567890。
1. 将字段添加到第 1 页的 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).保存 PDF。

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

## 添加一个未签名的签名字段

这会添加一个未签名的字段；它不应用密码签名。正如文本框示例中所示，构造函数使用附加的页面，而 Form::Add 指定第 1 页。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).。
1. 追加一页并使用其矩形创建 [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/)。
1. 将 PartialName 设置为 Signature1。
1. 通过 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) 使用第 1 页添加字段。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).保存 PDF。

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
