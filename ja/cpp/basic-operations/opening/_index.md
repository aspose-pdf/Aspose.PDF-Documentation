---
title: PDFドキュメントをプログラムで開く
linktitle: PDFを開く
type: docs
weight: 20
url: /ja/cpp/open-pdf-document/
description: パス、ストリーム、またはメモリからC++でPDFファイルを開き、パスワードで保護されたドキュメントを読み込む。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++でのパス、ストリーム、およびメモリからのPDFファイルの読み込み
Abstract: Aspose.PDF for C++を使用して、ファイルパス、ファイルストリーム、またはメモリからPDFドキュメントを開く方法を学びます。これらの例では、パスワードで保護されたファイルの読み込みおよびドキュメントのページ数の取得も行います。
---

## ファイルからPDFを開く

1. 入力ファイルのパスを[Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).に渡してください。
1. [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).でページ数を読み取ってください。
1. ページ数を印刷してください。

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

## ファイル ストリームから PDF を開く

1. [System::IO::File::OpenRead()](https://reference.aspose.com/pdf/cpp/system.io/file/openread/). で読み取り可能なストリームを開いてください。
1. ストリームを [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/). に渡してください。
1. [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/). でページ数を読み取ってください。
1. ページ数を印刷してください。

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

## メモリから PDF を開く

1. 入力 PDF をバイト配列に読み込んでください。
1. バイト配列から [System::IO::MemoryStream](https://reference.aspose.com/pdf/cpp/system.io/memorystream/) を作成してください。
1. メモリストリームを [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/). に渡してください。
1. [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/). を使用してページ数を読み取ってください。
1. ページ数を印刷してください。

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

## パスワードで保護された PDF を開く

1. 入力ファイルのパスとパスワードを [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/). に渡してください。
1. [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/). を使用してページ数を読み取ってください。
1. ページ数を印刷してください。
1. パスワードが正しくない場合、[InvalidPasswordException](https://reference.aspose.com/pdf/cpp/aspose.pdf/) をキャッチする。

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
