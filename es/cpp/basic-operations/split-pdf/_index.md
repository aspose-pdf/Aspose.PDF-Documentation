---
title: Dividir archivos PDF en C++
linktitle: Dividir archivos PDF
type: docs
weight: 60
url: /es/cpp/split-pdf/
description: Dividir un PDF en archivos de una sola página separados en C++ usando Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar cada página PDF a un archivo separado en C++
Abstract: Aprenda cómo dividir un PDF en documentos individuales de una sola página con Aspose.PDF for C++. Copie cada página de origen en un nuevo documento y guárdelo con un nombre de archivo único, informando errores de página mientras continúa el procesamiento.
---

Exportar cada página de un PDF a su propio archivo para revisión o procesamiento adicional.

## Dividir un PDF en archivos de una sola página

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterar a través del [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/), empezando en el índice 1.
1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vacío para cada página.
1. Copie la página fuente en el nuevo documento con [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Guarde cada documento con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) usando un nombre único como page_1.pdf.
1. Informe cualquier error de procesamiento de página y continúe con las páginas restantes.

```cpp
#include <system/io/path.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocument(String inputFile, String outputDir) {
    auto document = MakeObject<Document>(inputFile);
    try {
        
        for (int pageCount = 1; pageCount <= document->get_Pages()->get_Count(); pageCount++) {
            auto newDocument = MakeObject<Document>();
            try {
                auto page = document->get_Pages()->idx_get(pageCount);
                newDocument->get_Pages()->CopyPage(page);
                auto outputFile = System::IO::Path::Combine(outputDir, System::String::Format(u"page_{0}.pdf", pageCount));
                newDocument->Save(outputFile);
            }
            catch (std::exception& e) {
                std::cerr << e.what();
            }            
        }
    }
    catch (std::exception& e) {
        std::cerr << e.what();
    }
}
```
