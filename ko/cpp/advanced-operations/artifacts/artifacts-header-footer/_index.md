---
title: "C++에서 PDF 헤더 및 푸터 아티팩트 추가"
linktitle: "헤더 및 푸터 추가"
type: docs
weight: 70
url: /ko/cpp/artifacts-header-footer/
description: "Aspose.PDF for C++를 사용하여 첫 번째 PDF 페이지에 스타일이 적용된 헤더 및 푸터 아티팩트 추가"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 중앙 정렬된 PDF 헤더 및 푸터 텍스트 추가"
Abstract: "HeaderArtifact 및 FooterArtifact를 사용하여 1페이지에 중앙 정렬된 텍스트 추가. 두 예제 모두 14포인트 Arial과 남색 텍스트를 사용합니다."
---

`HeaderArtifact` 및 `FooterArtifact`를 사용하여 페이지 아티팩트로 실행 중인 텍스트 추가. 각 예제는 첫 번째 페이지만 수정하며, Arial이 사용 가능해야 합니다.

입력 PDF에는 최소한 한 페이지 이상 포함되어야 합니다. Aspose.PDF for C++ SDK를 구성하고, PDF를 저장하는 예제에 대해 쓰기 가능한 출력 경로를 설정하세요.

## 헤더 아티팩트 추가하기

첫 번째 페이지에 중앙 정렬된 텍스트 샘플 헤더를 추가합니다.

1. PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/)를 생성하고 텍스트를 설정하세요.
1. 해당 [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/)를 Arial, 크기 14, 남색 텍스트로 구성하세요.
1. [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/)의 가로 정렬을 중앙 정렬(Center)로 설정하세요.
1. [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/)를 사용하여 첫 번째 페이지에 아티팩트를 추가하세요.
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 결과를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/HeaderArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddHeaderArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<HeaderArtifact>();
    artifact->set_Text(u"Sample Header");
    artifact->get_TextState()->set_FontSize(14);
    artifact->get_TextState()->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    artifact->get_TextState()->set_ForegroundColor(Color::get_Navy());
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## 풋터 아티팩트 추가

첫 번째 페이지에 중앙 정렬 텍스트 '샘플 풋터' 추가

1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/)를 생성하고 텍스트를 설정하세요.
1. [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/)를 Arial, 크기 14, 네이비 텍스트로 구성하세요.
1. [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/)의 수평 정렬을 중앙 정렬로 설정하세요.
1. 아티팩트를 첫 번째 페이지에 [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/)로 추가하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/FooterArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddFooterArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<FooterArtifact>();
    artifact->set_Text(u"Sample Footer");
    artifact->get_TextState()->set_FontSize(14);
    artifact->get_TextState()->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    artifact->get_TextState()->set_ForegroundColor(Color::get_Navy());
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## 검사 및 제거 가이드 이동

<a id="delete-header-and-footer-artifacts"></a>

이 작업에 대해서는 [머리글과 꼬리글 제거](/pdf/ko/cpp/remove-headers-footers/)를 참조하십시오.

## 관련 아티팩트 주제

- [머리글 및 바닥글 제거](/pdf/ko/cpp/remove-headers-footers/)
- [PDF 아티팩트 작업](/pdf/ko/cpp/artifacts/)
