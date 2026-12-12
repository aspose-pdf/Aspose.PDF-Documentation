---
title: "C++에서 PDF 폼 필드 수정"
linktitle: "AcroForm 수정"
type: docs
weight: 50
url: /ko/cpp/modifying-form/
description: "Aspose.PDF for C++를 사용하여 텍스트 필드 제한 읽기 및 설정, 필드 외형 변경, 이름이 지정된 필드 삭제, 선택한 Form XObject 내 텍스트 지우기"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 필드 제한, 폰트 및 폼 내용 업데이트"
Abstract: "Aspose.PDF for C++를 사용하여 텍스트 필드 설정 변경 및 이름이 지정된 AcroForm 필드 제거하는 방법 학습하기. 별도 예제는 첫 번째 페이지에서 일치하는 타이피터(Typewriter) Form XObject 내 텍스트를 지웁니다."
---

Aspose.PDF for C++를 사용하여 텍스트 필드 제한 읽기 및 설정, 필드 외형 변경, 이름이 지정된 필드 삭제, 선택한 Form XObject 내 텍스트 지우기

## 첫 번째 필드 텍스트 제한 읽기

양식에는 최소한 하나의 필드가 포함되어야 합니다. 첫 번째 필드만 검사되며, outputFile은 사용되지 않습니다.

1. 입력을 PDF로 열어 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 처리합니다.
1. 양식 Fields 배열에서 인덱스 0을 선택하세요.
1. 필드를 [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/)로 캐스팅합니다.
1. 캐스팅이 성공하면 MaxLen을 출력하세요.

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

## 지정된 이름의 필드에 문자 수 제한을 설정합니다

입력에는 대상 필드가 포함되어야 합니다. 이 스니펫은 소스에서 상속된 자격을 갖춘 기본 클래스 Save() 호출을 그대로 유지합니다.

1. [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)를 생성하고 입력 PDF를 바인딩합니다.
1. [SetFieldLimit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/)를 호출하여 첫 번째 이름에 대해 15자로 제한합니다.
1. SaveableFacade 기본 구현을 통해 저장하세요.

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

## 첫 번째 텍스트 필드의 글꼴을 변경합니다

해당 양식은 최소 한 개의 필드를 가져야 하며, Calibri 폰트를 사용할 수 있어야 합니다.

1. 입력PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 양식 필드 인덱스 0을 선택하고 [TextBoxField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/textboxfield/)로 캐스팅합니다.
1. Calibri 폰트를 사용하여 [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/)에서 크기 10, 검정색 텍스트로 [DefaultAppearance](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/defaultappearance/)를 생성하세요.
1. 캐스팅이 성공했을 때의 모양을 할당합니다.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)와 함께 PDF를 저장하세요.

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

## 이름이 지정된 AcroForm 필드를 삭제합니다

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/)에 대해 First Name이라는 이름의 필드에 Delete()를 호출하세요.
1. PDF를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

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

## 일치하는 타자기(XObject) 유형의 텍스트를 지웁니다

이 작업은 선택된 폼(Form) XObject를 수정하며, 모든 AcroForm 필드의 값을 수정하지는 않습니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 1페이지의 [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) 리소스를 나열합니다.
1. IT가 타자기(Type Writer)이고 하위 유형(Subtype)이 폼(Form)인 리소스를 선택하세요.
1. [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)(을)를 사용하여 선택한 각 리소스를 방문하세요.
1. 감지된 모든 프래그먼트 텍스트를 빈 문자열로 설정하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(을)를 사용하여 PDF을 저장하세요.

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
