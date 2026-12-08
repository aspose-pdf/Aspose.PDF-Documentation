---
title: "C++에서 텍스트를 상태로 대체하기"
linktitle: "텍스트를 상태로 대체하기"
type: docs
weight: 50
url: /ko/cpp/replace-text-with-state/
description: "C++에서 Aspose.PDF의 PdfContentEditor 파사드를 사용하여 텍스트를 상태로 대체하기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfContentEditor 파사드를 사용하여 텍스트를 상태로 대체하기"
Abstract: "텍스트를 파란색 14포트 글꼴과 ReplaceAll 범위를 사용하여 SOFTWARE로 대체하기."
---

이 작업에 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)을(를) 사용합니다. 아래 예제는 원래의 C++ 코드 및 API 참조 단계를 그대로 유지합니다.

## 텍스트를 상태로 대체하기

소프트웨어를 파란색 14포트 글꼴을 사용한 SOFTWARE로 교체하고, ReplaceAll 범위를 지정합니다.

1. 텍스트 외형은 [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/)를 통해 구성하세요.
1. [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)를 생성하세요.
1. PDF 입력을 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)와 바인딩합니다.
1. 일치하는 텍스트를 [PdfContentEditor::ReplaceText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/replacetext/)로 교체합니다.
1. 결과 PDF를 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <Aspose.PDF.Cpp/Facades/ReplaceTextStrategy.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using namespace Aspose::Pdf::Text;
using PdfColor = Aspose::Pdf::Color;

void ReplaceTextWithState(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    auto textState = MakeObject<TextState>();
    textState->set_ForegroundColor(PdfColor::get_Blue());
    textState->set_FontSize(14);
    editor->get_ReplaceTextStrategy()->set_ReplaceScope(ReplaceTextStrategy::Scope::ReplaceAll);
    editor->ReplaceText(u"software", u"SOFTWARE", textState);
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
