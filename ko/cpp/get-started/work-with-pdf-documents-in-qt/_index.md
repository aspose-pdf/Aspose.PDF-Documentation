---
title: "Qt에서 PDF 문서 작업"
linktitle: "Qt에서 PDF 작업"
type: docs
weight: 40
url: /ko/cpp/work-with-pdf-documents-in-qt/
description: "Qt 및 Aspose.PDF for C++을 함께 사용하여 Qt GUI에서 PDF 변환, Qt로 생성된 PDF 후처리, Aspose.PDF에서 생성된 PDF 미리보기 수행하기."
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Qt에서 C++로 PDF를 변환하고, 처리하며, 표시합니다"
Abstract: "기존 PDF를 변환하고, QPdfWriter가 만든 문서를 처리하거나, QPdfView에서 PDF 테이블을 표시하기 위해 Qt 샘플을 선택하십시오. 세 프로젝트 모두에 공통된 Linux 빌드 요구사항을 검토하십시오."
---

Qt와 Aspose.PDF for C++는 단순한 전달 방식을 통해 단일 프로젝트에서 함께 작동할 수 있습니다. 컨버터에서 Qt는 그래픽 인터페이스를 제공하고, 선택된 파일 경로 및 출력 형식을 변환 코드에 전달하며, 해당 변환 코드는 Aspose.PDF를 사용합니다. 나머지 두 예제에서는 하나의 라이브러리에서 저장된 PDF를 다른 라이브러리로 전달합니다.

## 가이드 선택

- [Qt Widgets 앱에서 PDF 파일 변환](/pdf/ko/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/). Qt 대화상자에서 원본 PDF와 출력 형식을 선택한 후, Aspose.PDF를 사용하여 결과를 DOCX, XLSX 또는 PDF/A-2b로 저장합니다.
- [Qt에서 생성한 PDF 처리](/pdf/ko/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/). `QPdfWriter`를 사용하여 PDF를 생성한 후, Aspose.PDF를 사용하여 별도의 보관용 및 암호화된 복사본을 저장합니다.
- [Qt에서 PDF 표시](/pdf/ko/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/). Aspose.PDF를 사용하여 CSV 데이터로부터 PDF 테이블을 생성한 후, 저장된 파일을 Qt의 PDF 뷰어에서 엽니다.

## 시작하기 전에 {#before-you-begin}

- 호환 가능한 glibc와 libstdc++ 런타임을 갖춘 Linux x86-64, CMake 3.16 이상, 그리고 C++17 컴파일러를 사용하십시오. 샘플 CMake 프로젝트는 Linux 공유 라이브러리를 참조합니다.
- 가이드에 나열된 Qt 버전 및 개발 모듈을 설치하십시오. 빌드 및 실행 명령은 Ubuntu 24.04 x86-64에서 Qt 6.9.3, GCC 13.3, CMake 3.28을 사용하여 검증되었습니다.
- 독립형 Qt 설치의 경우, CMake를 실행하기 전에 `CMAKE_PREFIX_PATH`을 Qt 킷 디렉터리로 설정하십시오. 예를 들어, `export CMAKE_PREFIX_PATH=/path/to/Qt/6.9.3/gcc_64`를 사용하고 설치 경로를 대체하십시오.
- 테스트된 Qt 킷을 위해 데스크톱 OpenGL 개발 라이브러리(Ubuntu 24.04의 `libgl-dev`)를 설치하십시오. 변환기와 뷰어는 그래픽 세션 및 해당 Qt 플랫폼 플러그인의 종속성도 필요합니다. X11의 경우, 이러한 종속성에는 Ubuntu 24.04에서 `libxcb-cursor0`와 `libxcb-shape0`가 포함됩니다. [Linux용 Qt 요구 사항](https://doc.qt.io/qt-6/linux-requirements.html)
- 명명된 샘플 프로젝트의 루트 디렉터리에서 시작하십시오. Aspose.PDF 헤더와 CodePorting 런타임 헤더를 `include/` 아래에 두고, 두 개의 SDK 공유 라이브러리를 `lib/` 아래에 두십시오. 샘플 대상에는 헤더 디렉터리가 모두 포함되어 있으며, 실행 파일이 공유 라이브러리를 찾을 수 있도록 빌드 RPATH를 설정합니다.
