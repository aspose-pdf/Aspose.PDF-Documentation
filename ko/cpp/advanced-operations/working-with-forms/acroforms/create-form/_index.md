---
title: "C++에서 PDF 서식 필드 생성하기"
linktitle: "AcroForm 생성하기"
type: docs
weight: 10
url: /ko/cpp/create-form/
description: "Aspose.PDF for C++를 사용하여 PDF 문서에 텍스트, 체크박스, 선택, 바코드 및 서명되지 않은 서명 필드 생성하기"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 입력 가능한 PDF 필드 빌드 및 외관 구성하기"
Abstract: "Aspose.PDF for C++를 사용하여 AcroForm 필드를 구성하는 방법 알아보기. 이 예제에서는 텍스트 상자, 체크박스, 목록, 라디오 버튼, 바코드 및 서명되지 않은 서명 필드를 추가합니다."
---

## 텍스트 상자 추가하기

소스 코드는 추가된 페이지를 사용하여 필드를 구성하지만 Form::Add(field, 1)을 호출합니다. 이 예제를 적용할 때 의도된 페이지 연결을 검토하십시오.

1. PDF를 입력으로 열고 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 페이지를 추가하고 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/)를 사용하여 [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/)를 생성하세요.
1. PartialName, Value, 및 [DefaultAppearance](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/defaultappearance/)를 설정하세요.
1. 점선 [Border](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/border/)와 테두리 및 배경 색상을 구성하세요.
1. 페이지 번호 1을 사용하여 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/)를 통해 필드를 추가하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 PDF를 저장하세요.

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

## 여러 위젯이 포함된 텍스트 필드 추가

inputFile 매개변수는 사용되지 않습니다. 지정된 외형 설정에 대해 Arial, Helvetica 및 Calibri를 사용할 수 있도록 설정합니다.

1. 새 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 페이지를 추가하세요.
1. 사각형 3개와 [DefaultAppearance](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/defaultappearance/) 객체 3개를 생성하세요.
1. 사각형을 사용하여 [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/)를 생성하고 이름과 값을 설정합니다.
1. 위젯마다 다른 기본 모양을 지정합니다.
1. 공유되는 테두리와 색상을 설정한 후, 1페이지의 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/)에 필드를 추가하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 PDF를 저장하세요.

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

## 확인란 추가

이 작업은 새로운 PDF를 생성하며 inputFile을 사용하지 않습니다.

1. 새 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 페이지를 추가하세요.
1. 제공된 사각형을 사용하여 [CheckboxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/checkboxfield/)를 구성합니다.
1. 배경 색상 및 원형 박스 스타일을 설정하세요.
1. 1페이지의 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/)에 필드를 추가하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 PDF를 저장하세요.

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

## 콤보 박스를 추가합니다

inputFile 매개변수는 사용되지 않습니다.

1. 새 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 페이지를 추가하세요.
1. 제공된 사각형 영역에 [ComboBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/comboboxfield/)를 생성하세요.
1. 빨강, 노랑, 초록, 파랑 옵션을 추가하세요.
1. 설정을 3으로 선택하고 페이지 1에 있는 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/)에 필드를 추가하세요.
1. PDF를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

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

## 목록 상자 추가

inputFile 매개변수는 사용되지 않습니다.

1. 새로운 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 페이지를 추가하세요.
1. [ListBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/listboxfield/)를 생성하여 list라는 이름을 지정하세요.
1. 빨강, 초록, 파랑 옵션을 추가하세요.
1. 1페이지의 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/)에 필드를 추가하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 PDF를 저장하세요.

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

## 라디오 버튼 옵션을 추가합니다

inputFile 매개변수는 사용되지 않습니다.

1. 새 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 페이지를 추가하세요.
1. 페이지에 대한 [RadioButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/radiobuttonfield/)를 생성하세요.
1. 별도의 사각형이 있는 두 가지 옵션을 추가하세요.
1. 1페이지의 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/)에 필드를 추가하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 PDF를 저장하세요.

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

## 바코드 필드 추가

inputFile 매개변수는 사용되지 않습니다.

1. 새로운 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 페이지를 추가하세요.
1. [BarcodeField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/barcodefield/)를 생성하고 이름을 Barcode1으로 지정하세요.
1. 샘플 값 1234567890을 사용하여 [AddBarcode()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/barcodefield/)를 호출하세요.
1. 1페이지의 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/)에 필드를 추가하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 PDF를 저장하세요.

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

## 서명되지 않은 서명 필드를 추가합니다

이를 통해 서명되지 않은 필드가 추가되며, 암호화 서명은 적용되지 않습니다. 텍스트 상자 예시와 마찬가지로 생성자는 추가된 페이지를 사용하며, Form::Add는 1페이지를 지정합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 페이지를 추가하고 해당 사각형을 사용하여 [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/)를 생성하세요.
1. PartialName을 Signature1으로 설정하세요.
1. 페이지 번호 1을 사용하여 [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/)를 통해 필드를 추가하세요.
1. PDF를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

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
