---
title: "PDF에서 C++를 사용하여 이미지 삭제하기"
linktitle: "이미지 삭제"
type: docs
weight: 20
url: /ko/cpp/delete-images-from-pdf-file/
description: "Aspose.PDF for C++를 사용하여 첫 번째 PDF 페이지에서 첫 번째 이미지 리소스 삭제하기"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF에서 내장된 이미지 리소스 제거하기"
Abstract: "Aspose.PDF for C++를 사용하여 PDF 페이지에서 이미지 리소스를 삭제하는 방법을 알아보세요. 이 예제는 첫 번째 페이지의 첫 번째 이미지를 삭제하고 수정된 문서를 저장합니다."
---

Aspose.PDF for C++를 사용하여 첫 번째 PDF 페이지에서 첫 번째 이미지 리소스 삭제하기

## 첫 번째 이미지 리소스 삭제하기

PDF는 페이지 1과 해당 페이지에 최소 한 개의 이미지 리소스를 포함해야 합니다. 이 예제는 모든 페이지 및 모든 이미지를 반복적으로 처리하지 않습니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 페이지 1을 선택하고 해당 [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/)를 검색합니다.
1. 이미지 컬렉션에서 [삭제(1)](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/)를 호출하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void DeleteImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->Delete(1);
    document->Save(outputFile);
}
```
