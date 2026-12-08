---
title: "C++에서 PDF 파일 분할하기"
linktitle: "PDF 파일 분할하기"
type: docs
weight: 60
url: /ko/cpp/split-pdf/
description: "Aspose.PDF를 사용하여 C++에서 PDF를 개별 단일 페이지 파일로 분할하기"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF의 각 페이지를 별도 파일로 내보내기"
Abstract: "Aspose.PDF for C++를 사용하여 PDF를 개별 단일 페이지 문서로 분할하는 방법 알아보기. 각 소스 페이지를 새 문서로 복사한 후 고유한 파일 이름으로 저장하고, 오류가 발생한 페이지에 대한 보고를 수행하면서 처리를 계속 진행합니다."
---

PDF의 각 페이지를 고유 파일로 내보내어 검토 또는 추가 처리를 수행합니다.

## PDF를 단일 페이지 파일로 분할하기

1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 형태로 여세요.
1. 인덱스 1부터 시작하여 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)을(를) 순회하세요.
1. 각 페이지에 대해 빈 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)을(를) 생성하세요.
1. 소스 페이지를 새로운 문서에 [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 형태로 복사하세요.
1. 각 문서를 page_1.pdf와 같은 고유한 이름으로 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)을(를) 사용하여 저장하세요.
1. 페이지 처리 오류를 보고하고, 남은 페이지에 대해서는 계속 처리합니다.

```cpp
#include <system/io/path.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocument(String inputFile, String outputDir) {
    auto document = MakeObject<Document>(inputFile);
    try {
        
        for (int pageCount = 1; pageCount <= document->get_Pages()->get_Count(); pageCount++) {
            auto newDocument = MakeObject<Document>();
            try {
                auto page = document->get_Pages()->idx_get(pageCount);
                newDocument->get_Pages()->CopyPage(page);
                auto outputFile = System::IO::Path::Combine(outputDir, System::String::Format(u"page_{0}.pdf", pageCount));
                newDocument->Save(outputFile);
            }
            catch (std::exception& e) {
                std::cerr << e.what();
            }            
        }
    }
    catch (std::exception& e) {
        std::cerr << e.what();
    }
}
```
