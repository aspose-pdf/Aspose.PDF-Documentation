---
title: "프로그래밍 방식으로 PDF 문서 저장"
linktitle: "PDF 저장"
type: docs
weight: 30
url: /ko/cpp/save-pdf-document/
description: "C++에서 PDF 문서를 파일 또는 스트림에 저장하고 Aspose.PDF를 사용하여 PDF/A-3u(으)로 변환"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 PDF를 파일 또는 스트림에 저장하고 PDF/A(으)로 변환"
Abstract: "Aspose.PDF for C++를 사용하여 PDF 문서 변경 사항을 파일 또는 스트림에 저장하는 방법을 학습합니다. 별도의 예제는 PDF/A-3u(으)로 문서를 변환하여 저장합니다."
---

[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 사용하여 PDF에 대한 변경 사항을 영구 저장합니다.

## PDF를 파일에 저장

1. 입력 파일 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 형태로 여세요.
1. [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)를 사용해 빈 페이지를 추가하세요.
1. 수정된 문서를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용해 출력 경로에 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;



//Save PDF document
void SaveDocument(String path_infile, String path_outfile)
{
    // String for path name
    auto document = MakeObject<Document>(path_infile);
    // make some manipation, i.g add new empty page
    document->get_Pages()->Add();
    document->Save(path_outfile);
}
```

## 스트림에 PDF를 저장합니다

1. 입력 파일 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 형태로 여세요.
1. [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)를 사용해 빈 페이지를 추가하세요.
1. [System::IO::File::OpenWrite()](https://reference.aspose.com/pdf/cpp/system.io/file/)를 사용해 쓰기 가능한 파일 스트림을 여세요.
1. 스트림을 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)에 전달하세요.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


//Save PDF document to stream

void SaveDocumentStream(String path_infile, String path_outfile)
{
    auto document = MakeObject<Document>(path_infile);

    // make some manipation, i.g add new empty page
    document->get_Pages()->Add();

    auto fileStream = System::IO::File::OpenWrite(path_outfile);
    document->Save(fileStream);
}
```

## 변환 및 PDF/A-3u(으)로 저장

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)(으)로 여세요.
1. [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/)를 [PdfFormat::PDF_A_3U](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)(으)로 생성하세요.
1. 문서를 [Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)를 사용하여 변환하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>


using namespace System;

using namespace System;
using namespace Aspose::Pdf;


// Save PDF/A or PDF/X format

void SaveDocumentAsPDFx(String path_infile, String path_outfile)
{
    auto document = MakeObject<Document>(path_infile);
    auto options = MakeObject<PdfFormatConversionOptions>(Aspose::Pdf::PdfFormat::PDF_A_3U);
    document->Convert(options);
    document->Save(path_outfile);
}
```
