---
title: "C++에서 PDF 페이지 회전"
linktitle: "페이지 회전"
type: docs
weight: 90
url: /ko/cpp/rotate-pages/
description: "Aspose.PDF for C++를 사용하여 PDF 문서의 모든 페이지 회전을 90도로 설정합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 모든 PDF 페이지를 90도 회전으로 설정"
Abstract: "PDF 문서를 반복하며 Aspose.PDF for C++로 각 페이지의 회전을 설정하는 방법을 알아봅니다. 이 예제는 모든 페이지에 90도 회전을 할당하고 결과를 저장합니다."
---

Aspose.PDF for C++를 사용하여 PDF 문서의 모든 페이지 회전을 90도로 설정합니다.

## 모든 페이지를 90도 회전으로 설정

이 예제는 기존 회전값에 90도를 더하는 것이 아니라 절대 회전값을 90도로 설정합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 모든 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)를 순회하세요.
1. 회전(Rotate)을[Rotation](https://reference.aspose.com/pdf/cpp/aspose.pdf/rotation/)에서 on90으로 설정하세요.
1. 결과를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>

using namespace System;
using namespace Aspose::Pdf;

void RotatePage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    for (const auto& page : document->get_Pages()) {
        page->set_Rotate(Rotation::on90);
    }
    document->Save(outputFile);
}
```
