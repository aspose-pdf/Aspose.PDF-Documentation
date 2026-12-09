---
title: "以编程方式保存 PDF 文档"
linktitle: "保存 PDF"
type: docs
weight: 30
url: /zh/cpp/save-pdf-document/
description: "将 PDF 文档保存为 C++ 中的文件或流，并使用 Aspose.PDF 将文档转换为 PDF/A-3u。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中将 PDF 保存到文件或流，并转换为 PDF/A"
Abstract: "了解如何使用 Aspose.PDF for C++ 将 PDF 文档的修改保存到文件或流中。另一个独立示例将文档转换并保存为 PDF/A-3u."
---

使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 持久化对 PDF 的修改。

## 将 PDF 保存到文件

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 使用 [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) 添加空页。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 将修改后的文档保存到输出路径。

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

## 将 PDF 保存到流中

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 使用 [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) 添加空页。
1. 使用 [System::IO::File::OpenWrite()](https://reference.aspose.com/pdf/cpp/system.io/file/) 打开一个可写文件流。
1. 将流传递给 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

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

## 转换并另存为 PDF/A-3u

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 使用 [PdfFormat::PDF_A_3U](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/) 创建 [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/)。
1. 使用 [Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) 转换文档。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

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
