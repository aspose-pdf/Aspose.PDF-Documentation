---
title: Adicionar numeração Bates ao PDF em C++
linktitle: Adicionar Numeração Bates
type: docs
weight: 10
url: /pt/cpp/add-bates-numbering/
description: Aplicar numeração Bates com seis dígitos por meio das APIs diretas ou de paginação usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Aplicar Identificadores Bates Sequenciais às Páginas do PDF em C++
Abstract: Configurar um BatesNArtifact compartilhado e aplicá-lo com AddBatesNumbering ou AddPagination. Ambos os exemplos em C++ fornecidos inserem duas páginas em branco antes de numerar todas as páginas do documento.
---

A numeração Bates atribui identificadores sequenciais às páginas. Ambos os exemplos em C++ inserem duas páginas em branco no documento de entrada antes de numerar toda a coleção de páginas. Esse comportamento difere dos exemplos em Python, que numeram as páginas existentes.

O helper compartilhado define seis dígitos começando em `000001`, sem prefixo ou sufixo, e posicionamento no canto inferior direito. Salve-o como `bates-artifact.h` ao lado de qualquer exemplo de adição. Configure o SDK e escolha um caminho de saída gravável.

## Configurar o artefato Bates compartilhado

Salve o seguinte helper como bates-artifact.h ao lado dos exemplos de adição. Ele configura seis dígitos começando em 1, todas as páginas até o final do documento, sem prefixo ou sufixo, alinhamento no canto inferior direito e margens explícitas.

1. Crie um [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).
1. Defina seu intervalo de páginas e subconjunto usando as propriedades [PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/).
1. Defina o número de dígitos, o número inicial, o prefixo e o sufixo no [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).
1. Configure o alinhamento e as margens por meio das propriedades do [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).

```cpp
#pragma once
#include <Aspose.PDF.Cpp/Artifacts/BatesNArtifact.h>
#include <Aspose.PDF.Cpp/Artifacts/Pagination/Subset.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

inline System::SharedPtr<Aspose::Pdf::BatesNArtifact> CreateBatesArtifact()
{
    using namespace Aspose::Pdf;
    auto artifact = System::MakeObject<BatesNArtifact>();
    artifact->set_StartPage(1);
    artifact->set_EndPage(0);
    artifact->set_Subset(Subset::All);
    artifact->set_NumberOfDigits(6);
    artifact->set_StartNumber(1);
    artifact->set_Prefix(u"");
    artifact->set_Suffix(u"");
    artifact->set_ArtifactVerticalAlignment(VerticalAlignment::Bottom);
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Right);
    artifact->set_RightMargin(72);
    artifact->set_LeftMargin(72);
    artifact->set_TopMargin(36);
    artifact->set_BottomMargin(36);
    return artifact;
}
```

## Adicionar a numeração de Bates diretamente

Anexe duas páginas em branco e aplique o artefato de Bates compartilhado às páginas do documento.

1. Abra o PDF de entrada com o [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Anexe duas páginas com o [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Chame CreateBatesArtifact() para obter o [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/). configurado.
1. Aplicá-lo com [PageCollectionExtensions::AddBatesNumbering()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/addbatesnumbering/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include "bates-artifact.h"
#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>

void AddBatesNArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 0; i < 2; ++i) {
        document->get_Pages()->Add();
    }
    auto artifact = CreateBatesArtifact();
    PageCollectionExtensions::AddBatesNumbering(document->get_Pages(), artifact);
    document->Save(outputFile);
}
```

## Adicionar numeração de Bates por meio da paginação

Usar o mesmo helper, mas passar o artefato de Bates em uma coleção de objetos PaginationArtifact para AddPagination().

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Anexe duas páginas com [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Chame CreateBatesArtifact() e adicione o resultado a uma lista de objetos [PaginationArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/paginationartifact/).
1. Chame [PageCollectionExtensions::AddPagination()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/addpagination/) para a coleção de páginas do documento.
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include "bates-artifact.h"
#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>
#include <Aspose.PDF.Cpp/Artifacts/PaginationArtifact.h>
#include <system/collections/list.h>

void AddBatesNArtifactPagination(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 0; i < 2; ++i) {
        document->get_Pages()->Add();
    }
    auto artifact = CreateBatesArtifact();
    auto artifacts = MakeObject<System::Collections::Generic::List<SharedPtr<PaginationArtifact>>>();
    artifacts->Add(artifact);
    PageCollectionExtensions::AddPagination(document->get_Pages(), artifacts);
    document->Save(outputFile);
}
```

## Guias de inspeção e remoção movidos

<a id="delete-bates-numbering"></a>

Consulte [Remover Numeração de Bates](/pdf/pt/cpp/remove-bates-numbering/) para esta operação.

## Tópicos relacionados a artefatos

- [Remover numeração de Bates](/pdf/pt/cpp/remove-bates-numbering/)
- [Trabalhar com PDF Artifacts](/pdf/pt/cpp/artifacts/)
