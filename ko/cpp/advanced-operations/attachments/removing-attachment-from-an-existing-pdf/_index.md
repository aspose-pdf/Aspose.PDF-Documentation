---
title: "C++에서 PDF에서 첨부 파일 삭제하기"
linktitle: "PDF에서 첨부 파일 삭제하기"
type: docs
weight: 30
url: /ko/cpp/removing-attachment-from-an-existing-pdf/
description: "Aspose.PDF for C++를 사용하여 컬렉션 키로 특정 파일을 삭제하거나 PDF에 포함된 모든 파일을 삭제하는 방법을 알아봅니다."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF에 포함된 파일을 개별 또는 일괄 삭제하기"
Abstract: "DeleteByKey 메서드로 포함 파일 컬렉션에서 특정 항목을 삭제할 수 있습니다. 컬렉션을 비우려면 인수 없이 Delete 메서드를 호출한 후 PDF를 저장하세요."
---

원본 PDF를 유지하려면 `inputFile`에 원본 PDF 경로를 지정하고 `outputFile`에 다른 경로를 지정하세요.

## 키로 첨부 파일 하나 삭제하기

파일을 추가할 때 지정한 키를 사용하세요. 이 키는 [FileSpecification::get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) 메서드가 반환하는 파일 이름과 다를 수 있습니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 클래스를 사용하여 `inputFile`을 여세요.
1. 문서의 [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/)에 접근하려면 [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/)를 호출하세요.
1. 해당 키의 항목을 제거하려면 [DeleteByKey()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/deletebykey/)에 `rfc822.txt`를 전달하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 메서드로 업데이트된 PDF를 `outputFile`에 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>

void RemoveSingle(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_EmbeddedFiles()->DeleteByKey(u"rfc822.txt");
    document->Save(outputFile);
}
```

## 포함된 파일 모두 삭제하기

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 클래스를 사용하여 `inputFile`을 여세요.
1. 문서의 [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/)에 접근하려면 [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/)를 호출하세요.
1. 컬렉션의 모든 항목을 제거하려면 인수를 제공하지 않고 [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/delete/)를 호출하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 메서드로 업데이트된 PDF를 `outputFile`에 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>

void RemoveAll(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_EmbeddedFiles()->Delete();
    document->Save(outputFile);
}
```

## 첨부 파일 관련 항목

- [PDF 첨부 파일 관리하기](/pdf/ko/cpp/attachments/)
- [PDF에 첨부 파일 추가하기](/pdf/ko/cpp/add-attachment-to-pdf-document/)
- [PDF에서 첨부 파일 추출하기](/pdf/ko/cpp/extract-attachment/)
- [PDF 포트폴리오 만들기 및 관리하기](/pdf/ko/cpp/portfolio/)
