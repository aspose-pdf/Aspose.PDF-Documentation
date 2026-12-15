---
title: Combinar archivos PDF en C++
linktitle: Combinar archivos PDF
type: docs
weight: 50
url: /es/cpp/merge-pdf/
description: Combinar dos archivos PDF en un solo documento en C++ añadiendo páginas con Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Combinar dos documentos PDF añadiendo páginas en C++
Abstract: Aprenda cómo combinar dos archivos PDF con Aspose.PDF for C++. Abra ambos documentos, añada las páginas del segundo documento al primero y guarde el PDF combinado.
---

Combinar archivos PDF relacionados en un solo documento añadiendo sus colecciones de páginas.

## Combinar dos documentos PDF

1. Abra ambos archivos de entrada como objetos [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Añade las páginas del segundo documento al primero con [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Guarde el resultado con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
