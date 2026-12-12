---
title: "C++에서 PDF 파일 병합"
linktitle: "PDF 파일 병합"
type: docs
weight: 50
url: /ko/cpp/merge-pdf/
description: "C++에서 Aspose.PDF를 사용하여 두 PDF 파일을 페이지를 추가하여 하나의 문서로 결합"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 페이지 추가를 통해 두 PDF 문서 결합"
Abstract: "Aspose.PDF for C++를 사용하여 두 PDF 파일을 병합하는 방법 학습: 두 문서를 모두 열고 두 번째 문서의 페이지를 첫 번째 문서에 추가한 후 결합된 PDF를 저장"
---

페이지 컬렉션을 추가하여 관련 PDF 파일을 하나의 문서로 결합

## 두 PDF 문서 병합

1. 두 입력 파일을 모두 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 객체로 여세요.
1. 두 번째 문서의 페이지를 [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)를 사용하여 첫 번째 문서에 추가하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;


void MergeDocuments(String inputDir, String outputFile) {
	auto inputFile1 = System::IO::Path::Combine(inputDir, u"sample1.pdf");
	auto inputFile2 = System::IO::Path::Combine(inputDir, u"sample2.pdf");
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    document1->get_Pages()->Add(document2->get_Pages());
    document1->Save(outputFile);
}
```
