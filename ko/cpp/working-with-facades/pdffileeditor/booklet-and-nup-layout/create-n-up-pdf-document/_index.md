---
title: "C++에서 N-Up PDF 문서 생성"
linktitle: "N-Up PDF 문서 생성"
type: docs
weight: 10
url: /ko/cpp/create-n-up-pdf-document/
description: "Aspose.PDF의 PdfFileEditor 페이ç드를 사용하여 C++로 N-Up PDF 문서 생성"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileEditor 페이ç드를 사용한 N-Up PDF 문서 생성"
Abstract: "2×2 레이아웃을 사용하여 N-Up 출력 생성. 2×2 N-Up 문서를 생성하고, MakeNUp가 false를 반환하면 실패 메시지를 출력합니다."
---

이 작업에는 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 사용합니다. 아래 예제는 원래 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## N-Up PDF 문서 생성

2×2 레이아웃을 사용하여 N-up 출력을 생성합니다.

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 생성하세요.
1. [PdfFileEditor::MakeNUp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/makenup/)를 사용하여 N-up 출력을 생성하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CreateNupPdfDocument(String inputFile, String outputFile)
{
    auto nupMaker = MakeObject<PdfFileEditor>();
    nupMaker->MakeNUp(inputFile, outputFile, 2, 2);
}
} // namespace  Facades::Examples::PDF_FileEditor
```

## N-up PDF 문서 생성을 시도합니다

2×2 N-up 문서를 생성하고, MakeNUp가 false를 반환할 경우 오류 메시지를 인쇄합니다.

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 생성하세요.
1. [PdfFileEditor::MakeNUp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/makenup/)를 사용하여 N-up 출력을 생성하세요.
1. 예제에 표시된 결과 또는 진단 메시지를 인쇄합니다.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <iostream>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void TryCreateNupPdfDocument(String inputFile, String outputFile)
{
    auto nupMaker = MakeObject<PdfFileEditor>();
    if (!nupMaker->MakeNUp(inputFile, outputFile, 2, 2))
    {
        std::cout << "Failed to create N-Up PDF document." << std::endl;
    }
}
} // namespace  Facades::Examples::PDF_FileEditor
```
