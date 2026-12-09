---
title: "以编程方式打开 PDF 文档"
linktitle: "打开 PDF"
type: docs
weight: 20
url: /zh/cpp/open-pdf-document/
description: "从路径、流或内存中以 C++ 打开 PDF 文件，并加载受密码保护的文档。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中从路径、流和内存加载 PDF 文件"
Abstract: "了解如何使用 Aspose.PDF for C++ 从文件路径、文件流或内存中打开 PDF 文档。这些示例还演示了如何加载受密码保护的文件以及读取文档页数。"
---

## 从文件中打开一个 PDF

1. 将输入文件路径传递给 [文档构造函数](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/)。
1. 使用 [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/) 读取页数。
1. 打印页数。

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

## 从文件流中打开一个 PDF

1. 使用 [System::IO::File::OpenRead()](https://reference.aspose.com/pdf/cpp/system.io/file/openread/) 打开一个可读流。
1. 将该流传递给 [文档构造函数](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/)。
1. 使用 [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/) 读取页数。
1. 打印页数。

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

## 从内存中打开一个 PDF

1. 将输入 PDF 读取到一个字节数组中。
1. 从该字节数组创建一个 [System::IO::MemoryStream](https://reference.aspose.com/pdf/cpp/system.io/memorystream/)。
1. 将内存流传递给 [文档构造函数](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/)。
1. 使用 [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/) 读取页数。
1. 打印页数。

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

## 打开一个带密码保护的 PDF

1. 将输入文件路径和密码传递给 [文档构造函数](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/)。
1. 使用 [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/) 读取页数。
1. 打印页数。
1. 如果密码不正确，则捕获 [InvalidPasswordException](https://reference.aspose.com/pdf/cpp/aspose.pdf/)。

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
