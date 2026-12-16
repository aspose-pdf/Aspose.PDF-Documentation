---
title: Dividir arquivos PDF em C++
linktitle: Dividir arquivos PDF
type: docs
weight: 60
url: /pt/cpp/split-pdf/
description: Dividir um PDF em arquivos individuais de uma única página em C++ usando Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar Cada Página do PDF para um Arquivo Separado em C++
Abstract: Aprenda como dividir um PDF em documentos individuais de uma única página com Aspose.PDF for C++. Copie cada página de origem para um novo documento e salve-o com um nome de arquivo único, relatando erros na página enquanto continua o processamento.
---

Exportar cada página de um PDF para seu próprio arquivo para revisão ou processamento adicional.

## Separar um PDF em arquivos de página única

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterar pelo [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/), começando no índice 1.
1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vazio para cada página.
1. Copie a página de origem para o novo documento com [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Salve cada documento com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) usando um nome único, como page_1.pdf.
1. Relate qualquer erro de processamento de página e continue com as páginas restantes.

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
