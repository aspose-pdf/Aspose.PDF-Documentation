---
title: "C++에서 PDF 연산자 사용하기"
linktitle: "연산자 작업하기"
type: docs
weight: 80
url: /ko/cpp/operators/
description: "PDF 연산자를 사용하여 이미지 추가, 선택한 그래픽 명령 제거, 그리고 Aspose.PDF for C++를 사용하여 재사용 가능한 XForm 그리기"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 콘텐츠 스트림 제어 및 XForm 재사용하기"
Abstract: "Aspose.PDF for C++를 사용하여 페이지 콘텐츠 스트림을 조작하는 방법 알아보기. 예제에서는 그래픽 상태 및 변환 연산자를 사용하여 이미지를 배치하고, 선택한 경로 페인팅 연산자를 제거하며, 재사용 가능한 XForm을 통해 이미지를 두 번 그리는 과정을 설명합니다."
---

PDF 연산자는 텍스트, 이미지 및 벡터 그래픽이 어떻게 렌더링될지를 제어하는 콘텐츠 스트림 내의 명령어입니다. Aspose.PDF for C++는 page Contents 컬렉션과 Aspose::Pdf::Operators 네임스페이스의 클래스를 통해 이러한 명령어를 노출합니다.

직접적인 그리기 명령 및 변환 제어가 필요할 때 연산자를 사용합니다. 다음 예제는 기존 PDF의 첫 번째 페이지를 수정합니다. 각 함수는 입력 PDF 경로와 출력 PDF 경로를 인자로 받아들입니다.

## PDF 연산자를 사용하여 이미지 추가

이 예제는 PDFOperators.jpg을 입력 PDF과 동일한 디렉터리에서 로드하여 첫 번째 페이지 리소스에 추가합니다. 그런 후 이미지를 그리기 위해 연산자들을 추가합니다.

GSave는 현재 그래픽스 상태를 보존하고, ConcatenateMatrix는 이미지의 크기와 위치를 조정하며, Do는 이름으로 지정된 이미지 리소스를 그립니다. GRestore는 이전 상태로 복구합니다. 매트릭스는 현재 좌표계에서 (100, 100) 위치로 이동된 100×100 크기의 배치를 지정합니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 사용하여 입력 PDF을 여세요.
1. PDFOperators.jpg을 파일 스트림으로 여세요.
1. 첫 번째 페이지를 가져와 이미지를 해당 [Resources.Images](https://reference.aspose.com/pdf/cpp/aspose.pdf/resources/get_images/) 컬렉션에 추가하세요.
1. 그래픽스 상태를 보존하기 위해 [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/)를 추가하세요.
1. 이미지의 크기와 위치를 설정하기 위해 [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/)를 추가하세요.
1. 반환된 이미지 리소스 이름으로 [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/)를 추가하세요.
1. 그래픽스 상태를 복원하기 위해 [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/)를 추가하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 출력 PDF를 저장하고 이미지 스트림을 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <system/collections/list.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void AddImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto image = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"PDFOperators.jpg"));
    auto page = document->get_Pages()->idx_get(1);
    auto name = page->get_Resources()->get_Images()->Add(image);
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(100, 0, 0, 100, 100, 100));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    document->Save(outputFile);
    image->Close();
}
```

## 선택한 그래픽 연산자 제거

이 예제는 첫 번째 페이지 콘텐츠 스트림에서 Stroke, ClosePathStroke, Fill 연산자를 수집한 후 열거 후 이를 삭제합니다. 먼저 연산자를 수집하면 반복 도중 수집본을 수정하는 것을 방지할 수 있습니다.

이 예제는 페이지 콘텐츠 스트림에서 이러한 연산자 유형만 제거합니다. 이미지 리소스를 제거하지 않으며, XForm을 재귀적으로 편집하지 않고, 모든 경로-페인팅 연산자를 다루지는 않습니다. 다른 명령어가 스트림 내에 그대로 남아 있으므로, 원본 문서와 비교하여 결과를 검토해야 합니다.

1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 첫 번째 페이지 [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/) 컬렉션을 가져오세요.
1. 제거할 [Operator](https://reference.aspose.com/pdf/cpp/aspose.pdf/operator/) 개체를 보관할 목록을 생성하세요.
1. 콘텐츠 스트림을 반복하면서 [Stroke](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/stroke/), [ClosePathStroke](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/closepathstroke/), [Fill](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/fill/) 연산자를 수집하세요.
1. [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/delete/)를 호출하여 [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/)에서 수집된 연산자를 제거하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 업데이트된 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <system/collections/list.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void RemoveGraphics(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto contents = document->get_Pages()->idx_get(1)->get_Contents();
    auto removed = MakeObject<System::Collections::Generic::List<SharedPtr<Operator>>>();
    for (auto& item : contents)
    {
        if (System::ExplicitCast<Stroke>(item)
            || System::ExplicitCast<ClosePathStroke>(item)
            || System::ExplicitCast<Fill>(item))
            removed->Add(item);
    }
    contents->Delete(removed);
    document->Save(outputFile);
}
```

## 페이지에 재사용 가능한 XForm을 그립니다

XForm은 내용 스트림을 두 번 이상 그릴 수 있는 Form XObject입니다. 이 예제는 sample-cover.jpg를 포함하는 XForm을 생성하고, 이를 첫 번째 페이지에 두 번 그립니다.

이미지 파일은 입력 PDF과 동일한 디렉터리에 위치해야 합니다. 폼 내부의 행렬은 이미지를 200x200 단위로 확대합니다. 페이지 연산자는 그런 다음 동일한 폼 리소스를 재사용하여 폼을 (100, 500)과 (100, 300) 위치로 이동시킵니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 사용하여 입력 PDF을 열고, sample-cover.jpg 이미지 스트림을 열어줍니다.
1. 첫 번째 페이지와 해당 [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/) 컬렉션을 가져오세요.
1. 기존 페이지 콘텐츠 앞에 [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/)를 삽입하고, 뒤에 [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/)를 추가하여 해당 그래픽스 상태를 격리합니다.
1. 새 그림 작업을 위해 [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/)를 추가하세요.
1. [XForm::CreateNewForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/createnewform/)와 함께 [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/)를 생성하고, 페이지 [Resources.Forms](https://reference.aspose.com/pdf/cpp/aspose.pdf/resources/get_forms/) 컬렉션에 등록합니다.
1. 이미지를[XImageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/add/)를 사용하여 양식 리소스에 추가하세요.
1. [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/)를 폼 콘텐츠 스트림에 추가하세요.
1. 각 위치에서 [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) 시퀀스를 별도로 사용하여 폼을 그립니다.
1. 페이지 그래픽스 상태를 복원합니다.
1. 출력 PDF를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하고 이미지 스트림을 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;


void DrawXForm(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto image = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample-cover.jpg"));
    auto page = document->get_Pages()->idx_get(1);
    auto contents = page->get_Contents();
    contents->Insert(1, MakeObject<GSave>());
    contents->Add(MakeObject<GRestore>());
    contents->Add(MakeObject<GSave>());
    auto form = XForm::CreateNewForm(page, document);
    page->get_Resources()->get_Forms()->Add(form);
    form->get_Contents()->Add(MakeObject<GSave>());
    form->get_Contents()->Add(MakeObject<ConcatenateMatrix>(200, 0, 0, 200, 0, 0));
    auto name = form->get_Resources()->get_Images()->Add(image);
    form->get_Contents()->Add(MakeObject<Do>(name));
    form->get_Contents()->Add(MakeObject<GRestore>());
    for (int y : {500, 300})
    {
        contents->Add(MakeObject<GSave>());
        contents->Add(MakeObject<ConcatenateMatrix>(1, 0, 0, 1, 100, y));
        contents->Add(MakeObject<Do>(form->get_Name()));
        contents->Add(MakeObject<GRestore>());
    }
    contents->Add(MakeObject<GRestore>());
    document->Save(outputFile);
    image->Close();
}
```
