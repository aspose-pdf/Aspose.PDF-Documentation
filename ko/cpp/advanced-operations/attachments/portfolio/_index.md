---
title: "C++에서 PDF 포트폴리오 만들기 및 관리하기"
linktitle: "PDF 포트폴리오 만들기 및 관리하기"
type: docs
weight: 20
url: /ko/cpp/portfolio/
description: "Excel, Word 및 PNG 파일로부터 PDF 포트폴리오를 만들거나 C++에서 기존 포트폴리오의 모든 파일을 제거합니다."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 여러 파일을 PDF 포트폴리오로 묶기"
Abstract: "컬렉션을 생성하고 각 원본 파일에 대한 설명과 함께 파일 사양을 추가합니다. 기존 포트폴리오의 모든 파일을 제거하고 결과를 저장하는 방법을 배우십시오."
---

A PDF 포트폴리오는 관련 파일들을 단일 PDF에 그룹화하면서 원래 형식을 유지합니다. [Aspose.PDF for C++](https://reference.aspose.com/pdf/cpp/)를 사용하여 포트폴리오를 만들거나 해당 내용을 제거하십시오.

## PDF 포트폴리오 만들기

이 예제를 실행하기 전에 `sample_excel.xlsx`, `sample_word.docx`, `sample_image.png`를 `inputDir`에 넣으세요.

1. 빈 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 객체를 만드세요.
1. [Collection](https://reference.aspose.com/pdf/cpp/aspose.pdf/collection/) 객체를 만들고 [set_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_collection/) 메서드로 문서에 할당하세요.
1. 각 파일 이름에 대해, [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/)를 사용하여 `inputDir`에 경로를 만들고 그 경로에서 [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/)을 생성하세요.
1. [set_Description()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/set_description/)를 사용하여 해당 설명을 설정하세요.
1. [get_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_collection/) 메서드로 포트폴리오를 가져온 후 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) 메서드를 호출하여 파일 사양을 추가하세요.
1. 세 파일을 모두 추가한 후 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 메서드로 포트폴리오를 `outputFile`에 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Collection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void CreatePortfolio(String inputDir, String outputFile)
{
    auto document = MakeObject<Document>();
    document->set_Collection(MakeObject<Collection>());
    const char16_t* names[] = {u"sample_excel.xlsx", u"sample_word.docx", u"sample_image.png"};
    const char16_t* descriptions[] = {u"Excel File", u"Word File", u"Image File"};
    for (int index = 0; index < 3; ++index) {
        auto file = MakeObject<FileSpecification>(System::IO::Path::Combine(inputDir, names[index]));
        file->set_Description(descriptions[index]);
        document->get_Collection()->Add(file);
    }
    document->Save(outputFile);
}
```

## PDF 포트폴리오에서 모든 파일 삭제하기

이전 예제에서 만든 포트폴리오나 다른 PDF 포트폴리오의 경로를 `inputFile`에 지정하세요.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 포트폴리오를 여세요.
1. [get_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_collection/) 메서드를 호출하여 포트폴리오의 [Collection](https://reference.aspose.com/pdf/cpp/aspose.pdf/collection/) 객체를 가져오세요.
1. 인수 없이 [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/delete/) 메서드를 호출하여 포트폴리오의 모든 파일을 삭제하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 메서드로 업데이트된 PDF를 `outputFile`에 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Collection.h>

void RemovePortfolioFiles(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_Collection()->Delete();
    document->Save(outputFile);
}
```

## 첨부 파일 관련 항목

- [PDF 첨부 파일 관리하기](/pdf/ko/cpp/attachments/)
- [PDF에 첨부 파일 추가하기](/pdf/ko/cpp/add-attachment-to-pdf-document/)
- [PDF에서 첨부 파일 추출하기](/pdf/ko/cpp/extract-attachment/)
- [PDF에서 첨부 파일 삭제하기](/pdf/ko/cpp/removing-attachment-from-an-existing-pdf/)
