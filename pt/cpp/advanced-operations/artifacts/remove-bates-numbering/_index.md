---
title: Remover numeração Bates do PDF em C++
linktitle: Remover numeração Bates
type: docs
weight: 100
url: /pt/cpp/remove-bates-numbering/
description: Remover numeração Bates da coleção de páginas do documento usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Remover identificadores Bates das páginas do PDF em C++
Abstract: Passe todas as páginas do documento para PageCollectionExtensions::DeleteBatesNumbering e salve o resultado. A operação visa a numeração Bates e não um texto numérico de página arbitrário.
---

Passe toda a coleção de páginas do documento para DeleteBatesNumbering(). Ao contrário dos exemplos de artifact de primeira página, esta função processa a numeração Bates ao longo do documento.

Configure o SDK e escolha um caminho de saída gravável.

## Excluir numeração de betes

Remover a numeração de betes por meio do método de extensão da coleção de páginas.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Passe as páginas do documento para [PageCollectionExtensions::DeleteBatesNumbering()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/deletebatesnumbering/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>

void DeleteBatesNumbering(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    PageCollectionExtensions::DeleteBatesNumbering(document->get_Pages());
    document->Save(outputFile);
}
```

## Tópicos relacionados a artefatos

- [Adicionar numeração de Bates](/pdf/pt/cpp/add-bates-numbering/)
- [Trabalhar com PDF Artefatos](/pdf/pt/cpp/artifacts/)
