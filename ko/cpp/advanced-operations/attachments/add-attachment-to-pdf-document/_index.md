---
title: "C++에서 PDF에 첨부 파일 추가하기"
linktitle: "PDF에 첨부 파일 추가하기"
type: docs
weight: 10
url: /ko/cpp/add-attachment-to-pdf-document/
description: "Aspose.PDF for C++를 사용하여 기존 PDF에 Word 문서를 첨부하고 파일 이름을 컬렉션 키로 지정하는 방법을 알아봅니다."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF에 Word 문서 첨부하기"
Abstract: "경로와 설명이 포함된 파일 사양을 생성합니다. 이를 포함된 파일 컬렉션에 추가하고 업데이트된 PDF를 저장합니다."
---

보조 파일을 PDF에 첨부하려면 문서의 포함 파일 컬렉션에 해당 파일을 추가하세요. `inputFile`에는 원본 PDF 경로를, `outputFile`에는 새 PDF 경로를 지정하세요.

다음 예제는 `sample_word.docx`를 기존 PDF에 첨부합니다. Word 문서를 입력 PDF와 동일한 디렉터리에 두세요.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 클래스를 사용하여 `inputFile`을 여세요.
1. [Path::GetDirectoryName()](https://reference.aspose.com/pdf/cpp/system.io/path/getdirectoryname/) 메서드로 입력 PDF가 있는 디렉터리를 찾으세요. [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) 메서드로 디렉터리 경로와 `sample_word.docx`를 결합하세요.
1. Word 문서 경로와 설명을 포함하는 [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/)을 생성하세요.
1. [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) 메서드로 [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) 컬렉션을 가져오세요. [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/) 메서드가 반환한 파일 이름을 키로, 파일 사양을 값으로 지정하여 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) 메서드를 호출하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 메서드로 업데이트된 PDF를 `outputFile`에 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void Add(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto attachment = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_word.docx");
    auto file = MakeObject<FileSpecification>(attachment, u"Sample text file");
    document->get_EmbeddedFiles()->Add(System::IO::Path::GetFileName(attachment), file);
    document->Save(outputFile);
}
```

## 첨부 파일 관련 항목

- [PDF 첨부 파일 관리하기](/pdf/ko/cpp/attachments/)
- [PDF에서 첨부 파일 추출하기](/pdf/ko/cpp/extract-attachment/)
- [PDF에서 첨부 파일 삭제하기](/pdf/ko/cpp/removing-attachment-from-an-existing-pdf/)
- [PDF 포트폴리오 만들기 및 관리하기](/pdf/ko/cpp/portfolio/)
