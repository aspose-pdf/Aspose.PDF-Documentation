---
title: "C++로 PDF 뷰어 환경 설정 가져오기"
linktitle: "PDF 뷰어 환경 설정 가져오기"
type: docs
weight: 20
url: /ko/cpp/get-viewer-preferences/
description: "Aspose.PDF의 PdfContentEditor 페이스드를 사용하여 C++로 PDF 뷰어 환경 설정 가져오기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfContentEditor 페이스드를 사용하여 PDF 뷰어 환경 설정 가져오기"
Abstract: "현재 뷰어 환경 설정 플래그 출력하기."
---

이 작업에 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)를 사용합니다. 아래 예제는 원본 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## 뷰어 환경 설정 가져오기

현재 뷰어-선호도 플래그를 출력합니다.

1. [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)에 바인딩합니다.
1. 뷰어 플래그를 [PdfContentEditor::GetViewerPreference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/getviewerpreference/)로 읽으세요.
1. 예제에 표시된 결과 또는 진단 메시지를 출력하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetViewerPreferences(String inputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    std::cout << "Current viewer preference: " << editor->GetViewerPreference() << std::endl;
}
} // namespace Facades::Examples::PDF_ContentEditor
```
