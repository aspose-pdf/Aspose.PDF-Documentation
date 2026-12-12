---
title: "C++에서 PDF 배경 추가"
linktitle: "배경 추가"
type: docs
weight: 20
url: /ko/cpp/add-backgrounds/
description: "첫 번째 PDF 페이지에 이미지 또는 단색 배경을 추가하고, Aspose.PDF for C++를 사용하여 이미지 불투명도를 설정합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 배경 아티팩트 생성"
Abstract: "기존 PDF의 첫 번째 페이지에 BackgroundArtifact 객체를 추가합니다. 예제는 이미지 스트림을 사용하고, 이미지 불투명도를 0.5로 설정하거나 DarkKhaki 배경 색상을 적용합니다."
---

`BackgroundArtifact`를 사용하여 페이지 콘텐츠 뒤에 이미지 또는 단색을 추가합니다. 세 가지 예제 모두 페이지 1을 수정합니다. 이미지 스트림은 문서가 저장될 때까지 활성 상태로 유지합니다.

입력 PDF에는 최소한 한 페이지 이상 포함되어야 합니다. Aspose.PDF for C++ SDK를 설정하고, PDF를 저장하는 예제의 경우 쓰기 가능한 출력 경로를 사용합니다.

## 배경 이미지 추가

이미지를 스트림으로 열어 첫 번째 페이지의 배경으로 사용합니다.

1. PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. imageFile을 파일 스트림으로 여세요.
1. [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/)를 생성하세요.
1. 스트림을 [set_BackgroundImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/set_backgroundimage/)에 할당합니다.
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

#include <Aspose.PDF.Cpp/Artifacts/BackgroundArtifact.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>

void AddBackgroundImageToPdf(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto imageStream = System::IO::File::OpenRead(imageFile);
    auto artifact = MakeObject<BackgroundArtifact>();
    artifact->set_BackgroundImage(imageStream);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
    imageStream->Close();
}
```

## 배경 이미지 불투명도 설정

불투명도가 0.5인 이미지 배경 추가.

1. PDF 입력창을 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 열기.
1. 이미지 파일을 파일 스트림으로 열고 [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/)를 생성하세요.
1. [set_BackgroundImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/set_backgroundimage/)를 사용하여 이미지를 설정하세요.
1. [Artifact::set_Opacity()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/set_opacity/)를 사용하여 투명도를 0.5로 설정하세요.
1. [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/)를 사용하여 아티팩트를 첫 번째 페이지에 추가하세요.
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 결과를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/BackgroundArtifact.h>

#include <system/io/file.h>
#include <system/io/file_stream.h>

using namespace System;
using namespace Aspose::Pdf;

void AddBackgroundImageWithOpacityToPdf(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto imageStream = System::IO::File::OpenRead(imageFile);
    auto artifact = MakeObject<BackgroundArtifact>();
    artifact->set_BackgroundImage(imageStream);
    artifact->set_Opacity(0.5);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## 배경색 추가

PDF Color를 직접 사용하여 DarkKhaki 배경을 생성합니다.

1. PDF 입력을 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/)를 생성하세요.
1. [set_BackgroundColor()](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/set_backgroundcolor/)를 사용하여 [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/)를 통해 DarkKhaki를 설정하세요.
1. [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/)를 사용하여 아티팩트를 첫 번째 페이지에 추가하세요.
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 결과를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/BackgroundArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>

using namespace System;
using namespace Aspose::Pdf;

void AddBackgroundColorToPdf(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<BackgroundArtifact>();
    artifact->set_BackgroundColor(Color::get_DarkKhaki());
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## 검사 및 제거 가이드 이동

<a id="remove-background-artifacts"></a>

이 작업에 대해서는 [배경 제거](/pdf/ko/cpp/remove-backgrounds/)를 참조하십시오.

## 관련 아티팩트 주제

- [배경 제거](/pdf/ko/cpp/remove-backgrounds/)
- [PDF 아티팩트 사용하기](/pdf/ko/cpp/artifacts/)
