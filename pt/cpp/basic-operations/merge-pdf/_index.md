---
title: Mesclar arquivos PDF em C++
linktitle: Mesclar arquivos PDF
type: docs
weight: 50
url: /pt/cpp/merge-pdf/
description: Combinar dois arquivos PDF em um único documento em C++ anexando páginas com Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Combinar Dois Documentos PDF Anexando Páginas em C++
Abstract: Saiba como mesclar dois arquivos PDF com Aspose.PDF for C++. Abra ambos os documentos, anexe as páginas do segundo documento ao primeiro e salve o PDF combinado.
---

Combinar arquivos PDF relacionados em um único documento anexando suas coleções de páginas.

## Mesclar dois documentos PDF

1. Abra ambos os arquivos de entrada como objetos [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Anexe as páginas do segundo documento ao primeiro com [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;


void MergeDocuments(String inputDir, String outputFile) {
	auto inputFile1 = System::IO::Path::Combine(inputDir, u"sample1.pdf");
	auto inputFile2 = System::IO::Path::Combine(inputDir, u"sample2.pdf");
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    document1->get_Pages()->Add(document2->get_Pages());
    document1->Save(outputFile);
}
```
