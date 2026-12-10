---
title: 以编程方式打开 PDF 文档
linktitle: 打开 PDF
type: docs
weight: 20
url: /zh/cpp/open-pdf-document/
description: 在 C++ 中从路径、流或内存打开 PDF 文件并加载受密码保护的文档。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中从路径、流和内存加载 PDF 文件
Abstract: 了解如何使用 Aspose.PDF for C++ 从文件路径、文件流或内存打开 PDF 文档。示例还演示了加载受密码保护的文件并读取文档页数。
---

## 从文件打开 PDF

1. 将输入文件路径传递给 [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/)。
1. 使用 [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/) 读取页面数量。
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

## 从文件流打开 PDF

1. 使用 [System::IO::File::OpenRead()](https://reference.aspose.com/pdf/cpp/system.io/file/openread/) 打开可读流。
1. 将流传递给 [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/)。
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

## 从内存打开 PDF

1. 将输入 PDF 读取到字节数组中。
1. 从字节数组创建 [System::IO::MemoryStream](https://reference.aspose.com/pdf/cpp/system.io/memorystream/)。
1. 将内存流传递给 [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/)。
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

## 打开受密码保护的 PDF

1. 将输入文件路径和密码传递给 [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/)。
1. 使用 [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/) 读取页数。
1. 打印页数。
1. 如果密码不正确，捕获 [InvalidPasswordException](https://reference.aspose.com/pdf/cpp/aspose.pdf/)。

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
