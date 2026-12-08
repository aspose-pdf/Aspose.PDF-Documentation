---
title: "C++에서 임포트 및 익스포트 주석"
linktitle: "임포트 및 익스포트 주석"
type: docs
weight: 80
url: /ko/cpp/import-export-annotations/
description: "Aspose.PDF for C++를 사용하여 기존 PDF의 첫 번째 페이지에서 주석을 새로운 PDF 문서로 복사하기."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 문서 간 PDF 주석 전송"
Abstract: "기존 PDF의 첫 번째 페이지에서 주석을 새로운 PDF 문서로 Aspose.PDF for C++를 사용하여 복사하는 방법을 배워보세요. 이 예제는 대상 페이지를 생성하고, AnnotationCollection::Add를 사용하여 각 소스 주석을 추가한 후 결과를 저장합니다."
---

Aspose.PDF for C++는 페이지 Annotations 컬렉션을 통해 PDF 문서 간에 주석을 전송할 수 있도록 지원합니다. 다음 예제는 기존 PDF의 첫 번째 페이지에서 주석을 새로운 문서의 페이지로 복사합니다.

## PDF 문서 간 주석 복사

ImportExport 함수는 소스 PDF 경로와 출력 PDF 경로를 인자로 받습니다. 이 함수는 빈 대상 페이지를 생성한 후 소스 주석을 Add(annot, true)를 사용하여 복사합니다. true 인자는 주석을 이동하는 것이 아니라 복사하도록 요청합니다.

본 예제는 주석만 전송합니다. 소스 페이지의 텍스트, 이미지 및 기타 페이지 콘텐츠는 복사되지 않습니다. 입력 PDF은 최소한 한 페이지를 포함해야 합니다.

1. 소스 PDF을 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 대상 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)을 생성하세요.
1. 대상 문서에 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)을 [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)를 사용하여 추가하세요.
1. [PageCollection::idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/idx_get/)을 통해 소스 첫 번째 페이지를 가져오세요.
1. 소스 페이지 [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) 컬렉션을 반복합니다.
1. 각 주석을 isCopy 인자로 true를 전달하여 대상 페이지에 [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/)을 사용하여 복사하세요.
1. 목적지를 PDF로 저장하고 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 지정하세요.

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::ImportExport {

    void ImportExport(System::String inputFile, System::String outputFile)
    {
        auto sourceDocument = MakeObject<Document>(inputFile);
        auto destinationDocument = MakeObject<Document>();
        auto page = destinationDocument->get_Pages()->Add();
        for (auto& annot : sourceDocument->get_Pages()->idx_get(1)->get_Annotations()) {
            page->get_Annotations()->Add(annot, true);
        }
        destinationDocument->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::ImportExport
```
