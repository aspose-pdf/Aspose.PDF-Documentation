---
title: "Сохранение PDF-документа программно"
linktitle: "Сохранение PDF"
type: docs
weight: 30
url: /ru/cpp/save-pdf-document/
description: "Сохраните PDF-документы на C++ в файлы или потоки и конвертируйте документы в PDF/A-3u с помощью Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Сохраняйте PDF-файлы в файлы или потоки и конвертируйте в PDF/A на C++"
Abstract: "Узнайте, как сохранять изменения в документе PDF в файл или поток с помощью Aspose.PDF for C++. Отдельный пример конвертирует и сохраняет документ как PDF/A-3u."
---

Используйте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) для сохранения изменений в PDF.

## Сохранение PDF в файл

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Добавьте пустую страницу с помощью [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Сохраните измененный документ по пути вывода с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Сохранение PDF в поток

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Добавьте пустую страницу с помощью [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Откройте письменный поток файла с помощью [System::IO::File::OpenWrite()](https://reference.aspose.com/pdf/cpp/system.io/file/).
1. Передайте поток в [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Преобразование и сохранение в формате PDF/A-3u

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/) с [PdfFormat::PDF_A_3U](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/).
1. Преобразуйте документ с помощью [Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
