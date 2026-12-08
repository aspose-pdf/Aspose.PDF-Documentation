---
title: "PDF 브로슈어를 C++로 생성"
linktitle: "PDF 브로슈어 생성"
type: docs
weight: 20
url: /ko/cpp/create-pdf-booklet/
description: "Aspose.PDF의 PdfFileEditor 페이스드를 사용하여 PDF 브로슈어를 C++로 생성."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileEditor 페이스드를 사용하여 PDF 브로슈어 생성"
Abstract: "기본 MakeBooklet 오버로드를 사용하여 브로슈어 출력 생성. 브로슈어를 생성하고, MakeBooklet이 false를 반환하면 실패 메시지를 출력합니다."
---

이 작업에 [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 사용합니다. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## PDF 브로슈어 생성

기본 MakeBooklet 오버로드를 사용하여 소책자 출력을 생성합니다.

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 생성하세요.
1. [PdfFileEditor::MakeBooklet()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/makebooklet/)를 사용하여 소책자 출력을 생성하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CreatePdfBooklet(String inputFile, String outputFile)
{
    auto bookletMaker = MakeObject<PdfFileEditor>();
    bookletMaker->MakeBooklet(inputFile, outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```

## PDF 소책자 생성을 시도합니다

소책자를 생성하고, MakeBooklet이 false를 반환하면 오류 메시지를 출력합니다.

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)를 생성하세요.
1. [PdfFileEditor::MakeBooklet()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/makebooklet/)를 사용하여 소책자 출력을 생성하세요.
1. 예제에 표시된 결과 또는 진단 메시지를 출력하세요.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <iostream>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void TryCreatePdfBooklet(String inputFile, String outputFile)
{
    auto bookletMaker = MakeObject<PdfFileEditor>();
    if (!bookletMaker->MakeBooklet(inputFile, outputFile))
    {
        std::cout << "Failed to create booklet." << std::endl;
    }
}
} // namespace  Facades::Examples::PDF_FileEditor
```
