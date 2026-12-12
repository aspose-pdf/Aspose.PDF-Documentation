---
title: "C++에서 PDF 양식 XObjects 제거"
linktitle: "양식 XObjects 제거"
type: docs
weight: 70
url: /ko/cpp/remove-form/
description: "Aspose.PDF for C++를 사용하여 첫 번째 PDF 페이지에서 모든 양식 XObjects 또는 선택한 타자기 리소스 제거."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++으로 페이지 양식 XObject 리소스 삭제"
Abstract: "Aspose.PDF for C++를 사용하여 페이지 양식 XObject 리소스를 지우거나 선택적으로 삭제하는 방법 알아보기. 이러한 예제는 인터랙티브한 AcroForm 필드를 삭제하는 것이 아니라 첫 번째 페이지 리소스 컬렉션에 작동합니다."
---

## 첫 번째 페이지 양식 XObjects 지우기

이를 통해 페이지 1의 모든 양식 XObject 리소스가 제거되며, 이에는 대화형 양식 필드가 아닌 리소스도 포함됩니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 페이지 1 리소스에서 [XFormCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/xformcollection/)를 검색합니다.
1. 컬렉션에서 Clear()를 호출하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)와 함께 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>


using namespace System;
using namespace Aspose::Pdf;

void RemoveAllForms(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto forms = document->get_Pages()->idx_get(1)->get_Resources()->get_Forms();
    forms->Clear();
    document->Save(outputFile);
}
```

## 일치하는 타자기 XObjects를 제거합니다

삭제 전에 이름을 수집하면 컬렉션을 열거하는 동안 컬렉션이 변경되는 것을 방지할 수 있습니다. 이름으로 AcroForm 필드를 삭제하려면 ‘AcroForm 수정’ 가이드를 사용하세요.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 페이지 1의 [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) 리소스를 열거하세요.
1. IT가 타자기이고 하위 유형이 양식일 때 자원 이름을 수집하세요.
1. 수집된 이름을 [XFormCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/xformcollection/)에서 삭제하세요.
1. PDF를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void RemoveSpecifiedForm(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto forms = document->get_Pages()->idx_get(1)->get_Resources()->get_Forms();
    std::vector<String> formNames;
    for (auto& form : forms)
    {
        if (String(u"Typewriter") == form->get_IT() && String(u"Form") == form->get_Subtype())
        {
            formNames.push_back(forms->GetFormName(form));
        }
    }
    for (auto& formName : formNames)
    {
        forms->Delete(formName);
    }
    document->Save(outputFile);
}
```
