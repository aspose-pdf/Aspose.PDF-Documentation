---
title: Remover artefatos de cabeçalho e rodapé do PDF em C++
linktitle: Remover Cabeçalhos e Rodapés
type: docs
weight: 110
url: /pt/cpp/remove-headers-footers/
description: Remover artefatos de numeração de página no cabeçalho e rodapé da primeira página do PDF usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Remover artefatos de numeração de página no Cabeçalho e Rodapé do PDF em C++
Abstract: Remover artefatos da primeira página classificados como Numeração de Página com subtipo Cabeçalho ou Rodapé. O exemplo preserva outras classificações de artefatos e o conteúdo normal da página.
---

O exemplo processa apenas a página 1 e remove artefatos de Numeração de Página com subtipo Cabeçalho ou Rodapé. Texto, imagens ou anotações que simplesmente tenham a aparência de um cabeçalho ou rodapé não são selecionados por este filtro.

O PDF de entrada deve conter pelo menos uma página. Configure o SDK do Aspose.PDF for C++ e utilize um caminho de saída gravável para exemplos que salvam um PDF.

## Excluir artefatos de cabeçalho e rodapé

Remover ambos os artefatos de numeração de cabeçalho e rodapé da primeira página. Outros tipos e subtipos de artefatos permanecem na coleção.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenha a coleção da primeira página [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/).
1. Iterar de forma decrescente de [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) até o índice 1.
1. Ver [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) para Paginação e [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) para Cabeçalho ou Rodapé.
1. Exclua correspondências com [ArtifactCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/delete/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;


void DeleteHeaderFooterArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            (artifact->get_Subtype() == Artifact::ArtifactSubtype::Header
                || artifact->get_Subtype() == Artifact::ArtifactSubtype::Footer)) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## Tópicos relacionados de artefatos

- [Adicionar Cabeçalhos e Rodapés](/pdf/pt/cpp/artifacts-header-footer/)
- [Trabalhar com Artefatos do PDF](/pdf/pt/cpp/artifacts/)
