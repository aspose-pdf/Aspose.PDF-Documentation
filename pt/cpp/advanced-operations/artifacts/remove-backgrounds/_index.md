---
title: Remover artefatos de fundo do PDF em C++
linktitle: Remover Fundos
type: docs
weight: 80
url: /pt/cpp/remove-backgrounds/
description: Remover artefatos de paginação de fundo da primeira página do PDF usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Excluir Artefatos de Paginação de Fundo em C++
Abstract: Remover artefatos classificados como Paginação e Fundo da página 1. O exemplo percorre a coleção de artefatos de trás para frente antes de salvar o documento.
---

O exemplo processa apenas a primeira página e exclui os artefatos cujo Tipo seja Paginação e Subtipo seja Fundo. Conteúdo com aparência de fundo armazenado como texto comum da página, imagens ou anotações foge a esse filtro.

O PDF de entrada deve conter pelo menos uma página. Configure o SDK do Aspose.PDF for C++ e use um caminho de saída gravável para exemplos que salvam um PDF.

## Remover artefatos de fundo

Excluir artefatos de paginação com o subtipo Fundo da página 1. A iteração reversa evita a pulagem de itens quando a coleção diminui.

1. Abra o PDF de entrada com o [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenha a coleção da primeira página [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/).
1. Iterar de trás para frente, partindo do [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) até o índice 1.
1. Ver [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) para Paginação e [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) para Fundo.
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


void RemoveBackground(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Background) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## Tópicos relacionados de artefatos

- [Adicionar Fundos](/pdf/pt/cpp/add-backgrounds/)
- [Trabalhar com Artefatos PDF](/pdf/pt/cpp/artifacts/)
