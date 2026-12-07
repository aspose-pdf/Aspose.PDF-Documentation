---
title: Guardar el documento PDF programáticamente
linktitle: Guardar PDF
type: docs
weight: 30
url: /es/cpp/save-pdf-document/
description: Guardar documentos PDF en C++ a archivos o flujos y convertir los documentos a PDF/A-3u usando Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Guardar PDFs a archivos o flujos y convertir a PDF/A en C++
Abstract: Aprenda cómo guardar los cambios del documento PDF en un archivo o flujo con Aspose.PDF for C++. Un ejemplo separado convierte y guarda un documento como PDF/A-3u.
---

Use [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) para persistir cambios a un PDF.

## Guardar un PDF en un archivo

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Agregue una página vacía con [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Guarde el documento modificado en la ruta de salida con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Guardar un PDF en un flujo

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Añada una página vacía con [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Abra un flujo de archivo escribible con [System::IO::File::OpenWrite()](https://reference.aspose.com/pdf/cpp/system.io/file/).
1. Pase el flujo a [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Convertir y guarda como PDF/A-3u

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/) con [PdfFormat::PDF_A_3U](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/).
1. Convierta el documento con [Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
