---
title: "C++에서 PDF 워터마크 아티팩트 추가"
linktitle: "워터마크 추가"
type: docs
weight: 30
url: /ko/cpp/add-watermarks/
description: "Aspose.PDF for C++를 사용하여 첫 번째 PDF 페이지에 스타일이 적용된 텍스트 워터마크 아티팩트 추가"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 스타일이 적용된 텍스트 워터마크 아티팩트 배치"
Abstract: "볼드 스타일의 Arial 글꼴, 60도 회전 및 0.2 불투명도를 가진 중앙 정렬 워터마크 아티팩트를 생성합니다. C++ 예제는 이를 첫 번째 페이지 콘텐츠 뒤에 배치합니다."
---

`WatermarkArtifact`를 사용하여 1페이지에 텍스트 워터마크를 추가합니다. 예제에서는 Arial 글꼴을 사용하므로, 애플리케이션에서 해당 글꼴을 사용할 수 있도록 설정해야 합니다.

입력 PDF에는 최소한 한 페이지 이상 포함되어 있어야 합니다. Aspose.PDF for C++ SDK를 구성하고, PDF를 저장하는 예제에 대해 쓰기 가능한 출력 경로를 사용하세요.

## 텍스트 워터마크 추가

볼드체 72포인트 Arial, 파란보라색 텍스트, 60도 회전, 0.2 불투명도로 중앙 정렬된 워터마크 생성. IsBackground는 페이지 콘텐츠 뒤에 배치합니다.

1. 입력PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. Arial, 크기, 색상 및 볼드 스타일을 갖춘 [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/)를 구성하세요.
1. [WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/)를 생성하고 [Artifact::SetTextAndState()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/settextandstate/)로 텍스트 및 상태를 설정하세요.
1. [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/)에 수평 및 수직 정렬을 설정하세요.
1. [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/)에 회전, 불투명도 및 IsBackground를 설정하세요.
1. [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/)를 첫 번째 페이지에 아티팩트로 추가하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)와 함께 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/WatermarkArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddWatermarkArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto state = MakeObject<Aspose::Pdf::Text::TextState>();
    state->set_FontSize(72);
    state->set_ForegroundColor(Color::get_BlueViolet());
    state->set_FontStyle(Aspose::Pdf::Text::FontStyles::Bold);
    state->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    auto artifact = MakeObject<WatermarkArtifact>();
    artifact->SetTextAndState(u"WATERMARK", state);
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    artifact->set_ArtifactVerticalAlignment(VerticalAlignment::Center);
    artifact->set_Rotation(60);
    artifact->set_Opacity(0.2);
    artifact->set_IsBackground(true);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## 검사 및 제거 가이드 이동됨

<a id="read-watermark-text-and-bounds"></a>

이 작업에 대해서는 [워터마크 세부 정보 추출](/pdf/ko/cpp/extract-watermarks/)를 참조하십시오.

<a id="delete-watermark-artifacts"></a>

이 작업에 대해서는 [워터마크 제거](/pdf/ko/cpp/remove-watermarks/)를 참조하십시오.

## 관련 아티팩트 주제

- [워터마크 세부 정보 추출](/pdf/ko/cpp/extract-watermarks/)
- [워터마크 제거](/pdf/ko/cpp/remove-watermarks/)
- [PDF 아티팩트 작업](/pdf/ko/cpp/artifacts/)
