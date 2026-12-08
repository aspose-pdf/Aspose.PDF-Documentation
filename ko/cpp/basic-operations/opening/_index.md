---
title: "PDF 문서를 프로그래밍 방식으로 열기"
linktitle: "PDF 열기"
type: docs
weight: 20
url: /ko/cpp/open-pdf-document/
description: "C++에서 경로, 스트림 또는 메모리에서 PDF 파일을 열고 비밀번호로 보호된 문서를 로드합니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 경로, 스트림 및 메모리에서 PDF 파일 로드하기"
Abstract: "Aspose.PDF for C++를 사용하여 파일 경로, 파일 스트림 또는 메모리에서 PDF 문서를 여는 방법을 알아보세요. 이 예제는 비밀번호로 보호된 파일도 로드하고 문서의 페이지 수를 읽습니다."
---

## 파일에서 PDF 열기

1. 입력 파일 경로를 [문서 생성자](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/)에 전달하세요.
1. [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/)를 사용하여 페이지 수를 읽으세요.
1. 페이지 수를 인쇄합니다.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Exceptions/InvalidPasswordException.h>

using namespace System;

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void OpenDocument(String path_infile)
{
    auto document = MakeObject<Document>(path_infile);
    int countPages = document->get_Pages()->get_Count();
    std::cout << "Number of Pages :" << countPages << std::endl;
}
```

## 파일 스트림에서 PDF를 엽니다

1. [System::IO::File::OpenRead()](https://reference.aspose.com/pdf/cpp/system.io/file/openread/)를 사용하여 읽기 가능한 스트림을 여세요.
1. 스트림을 [문서 생성자](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/)에 전달하세요.
1. [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/)를 사용하여 페이지 수를 읽으세요.
1. 페이지 수를 인쇄합니다.

```cpp
#include <system/io/file.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Exceptions/InvalidPasswordException.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

//Open existing PDF document from stream
void OpenDocumentStream(String path_infile)
{
    auto document = MakeObject<Document>(System::IO::File::OpenRead(path_infile));
    int countPages = document->get_Pages()->get_Count();
    std::cout << "Number of Pages :" << countPages << std::endl;
}
```

## 메모리에서 PDF를 엽니다

1. 입력 PDF를 바이트 배열로 읽으세요.
1. 바이트 배열에서 [System::IO::MemoryStream](https://reference.aspose.com/pdf/cpp/system.io/memorystream/)를 생성하세요.
1. 메모리 스트림을 [문서 생성자](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/)에 전달하세요.
1. [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/)로 페이지 수를 읽으세요.
1. 페이지 수를 인쇄합니다.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void OpenDocumentMemory(String path_infile)
{
    auto bytes = System::IO::File::ReadAllBytes(path_infile);
    auto document = MakeObject<Document>(MakeObject<System::IO::MemoryStream>(bytes));

    int countPages = document->get_Pages()->get_Count();
    std::cout << "Pages " << countPages << std::endl;
}
```

## 비밀번호로 보호된 PDF를 엽니다

1. 입력 파일 경로와 암호를 [문서 생성자](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/)에 전달하세요.
1. [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/)를 사용하여 페이지 수를 읽으세요.
1. 페이지 수를 인쇄합니다.
1. 암호가 잘못된 경우 [InvalidPasswordException](https://reference.aspose.com/pdf/cpp/aspose.pdf/)를 캡처합니다.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Exceptions/InvalidPasswordException.h>

using namespace System;

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

// Open encrypted PDF document
void OpenDocumentWithPassword(String path_infile)
{
	const String OWNER_PASSWORD (u"ownerpassword");

    auto document = MakeObject<Document>(path_infile, OWNER_PASSWORD);
    int countPages = document->get_Pages()->get_Count();

    std::cout << "Pages " << countPages << std::endl;

}
```
