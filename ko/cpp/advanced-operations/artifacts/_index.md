---
title: C++에서 PDF 아티팩트 사용하기
linktitle: 아티팩트 작업하기
type: docs
weight: 170
url: /ko/cpp/artifacts/
description: C++에서 PDF 아티팩트 추가, 검사 및 제거하기 (배경, 워터마크, 머리글, 바닥글, 베이츠 번호 포함).
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++에서 PDF 페이지 아티팩트 관리
Abstract: PDF 아티팩트 추가 및 제거 작업 가이드, 워터마크 세부 정보 읽기, 페이지 번호 관련 아티팩트 하위 유형 개수 계산을 위한 작업 가이드 선택. 예제는 네이티브 C++ 아티팩트 API를 사용합니다.
---

PDF 아티팩트는 장식용 배경, 상단 및 하단 반복 헤더/푸터, 워터마크와 같은 페이지 요소를 나타냅니다. 태그된 PDF 파일에서 아티팩트는 이러한 요소를 문서 내 의미 있는 콘텐츠와 구분합니다.

## 가이드 선택

### 아티팩트 추가

- [배경 추가](/pdf/ko/cpp/add-backgrounds/)
- [워터마크 추가](/pdf/ko/cpp/add-watermarks/)
- [베이츠 번호 추가](/pdf/ko/cpp/add-bates-numbering/)
- [머리글 및 꼬리글 추가](/pdf/ko/cpp/artifacts-header-footer/)

### 아티팩트 검사

- [하위 유형별 문서 페이징 아티팩트 개수 계산](/pdf/ko/cpp/counting-artifacts/)
- [워터마크 세부 정보 추출](/pdf/ko/cpp/extract-watermarks/)

### 아티팩트 제거

- [배경 제거](/pdf/ko/cpp/remove-backgrounds/)
- [워터마크 제거](/pdf/ko/cpp/remove-watermarks/)
- [ Bates 번호 제거 ](/pdf/ko/cpp/remove-bates-numbering/)
- [ 머리글 및 바닥글 제거 ](/pdf/ko/cpp/remove-headers-footers/)

## 아티팩트 API 사용하기

[Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/)을(를) 사용하여 [ArtifactCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/).에 액세스합니다. [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) 기본 클래스는 [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/),, [WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/),, [HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/),, [FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/),, 및 [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).에 대한 공통 속성을 제공합니다.

| 작업 | API 속성 및 메서드 |
| --- | --- |
| 아티팩트 분류하기 | `get_Type()` 및 `get_Subtype()` 검사하기. |
| 워터마크 세부 정보 읽기 | `get_Text()` 및 `get_Rectangle()` 사용하기. |
| 텍스트 구성하기 | `get_TextState()` 또는 `SetTextAndState()` 사용하기. |
| 배치 설정 | 아티팩트 정렬 및 여백 설정. |
| 모양 설정 | 회전 및 불투명도 설정; 페이지 콘텐츠 뒤에 배치하려면 `set_IsBackground(true)`를 사용합니다. |
| 아티팩트 추가 또는 삭제 | `ArtifactCollection::Add()` 또는 `Delete()`를 호출합니다. |

대부분의 예제는 첫 번째 페이지를 처리합니다. 배츠 번호 매기기는 문서 페이지 컬렉션을 사용합니다. 또한 C++ 추가 예제는 두 개의 빈 페이지를 추가합니다. 제거 가이드에서는 삭제하는 아티팩트의 분류를 명시합니다.
