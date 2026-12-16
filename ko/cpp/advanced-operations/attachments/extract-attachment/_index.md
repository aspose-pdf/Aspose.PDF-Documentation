---
title: "C++에서 PDF에서 첨부 파일 추출하기"
linktitle: "PDF에서 첨부 파일 추출하기"
type: docs
weight: 50
url: /ko/cpp/extract-attachment/
description: "C++에서 이름으로 PDF 첨부 파일을 추출하고 메타데이터를 확인하는 방법과 파일 첨부 주석에서 파일을 저장하는 방법을 알아봅니다."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF 첨부 파일 저장 및 메타데이터 읽기"
Abstract: "포함된 파일 컬렉션에서 특정 파일을 검색하거나 모든 파일을 디렉터리에 저장합니다. 별도의 예제는 페이지 1에서 첫 번째 첨부 파일을 가져옵니다."
---

문서의 첨부 파일을 가져오려면 [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) 컬렉션을 사용하세요. 특정 페이지에 첨부된 파일을 가져오려면 해당 페이지의 주석을 확인하세요.

`inputFile`에 PDF 경로를 지정하세요. `outputFile`에는 쓰기 가능한 경로를, `outputDir`에는 기존 디렉터리를 지정하세요. 출력 파일 이름이 같으면 나중에 저장한 파일이 이전 파일을 덮어쓸 수 있습니다.

## 이름으로 첨부 파일 추출하기

이 예제에서는 이름이 `rfc822.txt`인 첫 번째 첨부 파일을 `outputFile`에 저장합니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 클래스를 사용하여 `inputFile`을 여세요.
1. [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) 메서드가 반환한 파일 사양을 하나씩 확인하세요.
1. 각 항목에 대해 [FileSpecification::get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/)와 `rfc822.txt`를 비교하세요.
1. 이름이 처음 일치하면 [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/) 메서드로 `outputFile`을 만드세요. [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) 메서드를 사용하여 [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/) 메서드가 반환한 스트림의 내용을 이 파일에 복사하세요.
1. 출력 스트림에서 [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) 메서드를 호출한 후 함수를 종료하세요. 일치하는 이름이 없으면 `std::runtime_error` 예외를 발생시키세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;

void ExtractSingle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& file : document->get_EmbeddedFiles()) {
        if (file->get_Name() == u"rfc822.txt") {
            auto output = System::IO::File::Create(outputFile);
            file->get_Contents()->CopyTo(output);
            output->Close();
            return;
        }
    }
    throw std::runtime_error("Attachment 'rfc822.txt' not found in PDF");
}
```

## 모든 첨부 파일 추출하고 메타데이터 표시하기

다음 예제는 각 포함된 파일을 `outputDir`에 저장하고 메타데이터를 콘솔에 출력합니다.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 클래스를 사용하여 `inputFile`을 여세요.
1. [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/)를 호출하고 컬렉션의 각 [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/)을 처리하세요.
1. [get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) 메서드로 이름을 읽으세요. 이름이 비어 있으면 [get_UnicodeName()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_unicodename/) 메서드를 호출하세요. 두 이름이 모두 비어 있으면 `attachment_1.bin`과 같은 이름을 생성하세요.
1. 파일 이름과 함께 [get_Description()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_description/) 메서드가 반환한 설명과 [get_MIMEType()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_mimetype/) 메서드가 반환한 MIME 유형을 출력하세요.
1. [get_Params()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_params/) 메서드가 [FileParams](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/) 객체를 반환하면 [get_CreationDate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_creationdate/), [get_ModDate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_moddate/), [get_Size()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_size/) 메서드로 만든 날짜, 수정한 날짜, 파일 크기를 각각 확인하여 출력하세요.
1. [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/) 메서드로 경로에서 파일 이름만 추출하세요. 이름이 비어 있거나 `.` 또는 `..`이면 새 이름을 생성하세요. 그런 다음 [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) 메서드로 `outputDir`에 저장할 파일의 경로를 만드세요.
1. [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/) 메서드로 출력 파일을 만드세요. [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) 메서드를 사용하여 [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/) 메서드가 반환한 스트림의 내용을 파일에 복사하세요. 그런 다음 출력 스트림에서 [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) 메서드를 호출하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/FileParams.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;

void ExtractAll(String inputFile, String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    int index = 1;
    for (auto& file : document->get_EmbeddedFiles()) {
        auto name = file->get_Name();
        if (String::IsNullOrWhiteSpace(name)) name = file->get_UnicodeName();
        if (String::IsNullOrWhiteSpace(name)) name = String::Format(u"attachment_{0}.bin", index);
        std::cout
            << "Name: " << name << std::endl
            << "Description: " << file->get_Description() << std::endl
            << "Mime Type: " << file->get_MIMEType() << std::endl;
        if (auto params = file->get_Params()) {
            std::cout << "Creation Date: " << params->get_CreationDate()
                << "\nModification Date: " << params->get_ModDate()
                << "\nSize: " << params->get_Size() << std::endl;
        }
        // Keep embedded paths within the selected output directory.
        name = System::IO::Path::GetFileName(name);
        if (name == u"." || name == u".." || String::IsNullOrWhiteSpace(name))
            name = String::Format(u"attachment_{0}.bin", index);
        auto output = System::IO::File::Create(System::IO::Path::Combine(outputDir, name));
        file->get_Contents()->CopyTo(output);
        output->Close();
        ++index;
    }
}
```

## 파일 첨부 주석에서 파일 추출하기

[FileAttachmentAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/) 클래스는 파일을 PDF 페이지의 특정 위치에 연결합니다. 파일을 가져오려면 해당 페이지의 주석을 확인하세요.

이 예제에서는 첫 페이지만 확인합니다. 페이지에 여러 유형의 주석이 있으면 `ExplicitCast`를 호출하기 전에 주석 유형을 확인하세요.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 클래스를 사용하여 `inputFile`을 여세요.
1. [get_Pages()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_pages/) 메서드로 페이지 컬렉션을 가져온 다음 [PageCollection::idx_get(1)](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/idx_get/) 메서드로 첫 페이지를 선택하세요.
1. [Page::get_Annotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) 메서드를 호출한 후 [AnnotationCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/) 컬렉션의 주석을 하나씩 확인하세요.
1. `ExplicitCast`를 사용해 주석을 [FileAttachmentAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/) 형식으로 변환하세요. 결과가 null이면 다음 주석으로 넘어가세요.
1. [get_File()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/get_file/) 메서드를 호출하여 [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) 객체를 가져오세요. [get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) 메서드가 반환한 값을 [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/) 메서드에 전달하여 경로에서 파일 이름만 추출하세요.
1. 파일 이름 앞에 `extracted-`를 붙인 다음 [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) 메서드로 `outputDir`에 저장할 파일의 경로를 만드세요.
1. [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/) 메서드로 출력 파일을 만드세요. [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) 메서드를 사용하여 [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/) 메서드가 반환한 스트림의 내용을 파일에 복사하세요. 그런 다음 출력 스트림에서 [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) 메서드를 호출하세요.
1. 첫 번째 파일을 저장한 후 반환하세요. 루프가 파일을 저장하지 않고 종료되면 메시지를 출력하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/FileAttachmentAnnotation.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractAnnotation(String inputFile, String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        auto attachment = ExplicitCast<FileAttachmentAnnotation>(annotation);
        if (!attachment) continue;
        auto file = attachment->get_File();
        auto name = u"extracted-" + System::IO::Path::GetFileName(file->get_Name());
        auto output = System::IO::File::Create(System::IO::Path::Combine(outputDir, name));
        file->get_Contents()->CopyTo(output);
        output->Close();
        return;
    }
    std::cout << "File attachment annotation not found." << std::endl;
}
```

## 첨부 파일 관련 항목

- [PDF 첨부 파일 관리하기](/pdf/ko/cpp/attachments/)
- [PDF에 첨부 파일 추가하기](/pdf/ko/cpp/add-attachment-to-pdf-document/)
- [PDF에서 첨부 파일 삭제하기](/pdf/ko/cpp/removing-attachment-from-an-existing-pdf/)
- [PDF 포트폴리오 만들기 및 관리하기](/pdf/ko/cpp/portfolio/)
