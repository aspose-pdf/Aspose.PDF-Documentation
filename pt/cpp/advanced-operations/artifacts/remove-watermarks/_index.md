---
title: Remover artefatos de marca d’água do PDF em C++
linktitle: Remover marcas d’água
type: docs
weight: 90
url: /pt/cpp/remove-watermarks/
description: Remover apenas os artefatos de marca d’água na primeira página do PDF usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Excluir artefatos de marca d’água de paginação do PDF em C++
Abstract: Filtrar os artefatos da primeira página pelo tipo Paginação e subtipo Marca d’água, em seguida excluir as entradas correspondentes. Marcas d’água representadas por texto comum, imagens ou anotações permanecem no documento.
---

O exemplo exclui apenas os artefatos do tipo Paginação e subtipo Marca d’água na primeira página. As marcas d’água visíveis armazenadas como texto normal da página, imagens ou anotações permanecem no PDF. Ele não escaneia nem modifica os artefatos em outras páginas.

O PDF de entrada deve conter pelo menos uma página. Configure o SDK do Aspose.PDF for C++ e use um caminho de saída gravável para os exemplos que salvam um PDF.

## Remover artefatos de marca d'água

Verifique tanto o Tipo quanto o Subtipo antes de excluir cada artefato correspondente da primeira página. A iteração reversa evita pular entradas após a exclusão.

1. Abra o PDF de entrada com o [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)..
1. Obtenha a coleção da primeira página [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/).
1. Itere de trás para frente, a partir do [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) até o índice 1.
1. Ver [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) para Paginação e [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) para Marca d'Água.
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


void DeleteWatermarkArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Watermark) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## Tópicos relacionados de artefatos

- [Adicionar Marca d'Água](/pdf/pt/cpp/add-watermarks/)
- [Extrair Detalhes da Marca d'Água](/pdf/pt/cpp/extract-watermarks/)
- [Trabalhe com PDF Artefatos](/pdf/pt/cpp/artifacts/)
