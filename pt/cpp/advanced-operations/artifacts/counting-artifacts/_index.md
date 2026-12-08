---
title: Contar artefatos de paginação de PDF em C++
linktitle: Contagem de Artefatos
type: docs
weight: 40
url: /pt/cpp/counting-artifacts/
description: Contar artefatos de paginação de marca d'água, fundo, cabeçalho e rodapé na primeira página PDF usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Contar Artefatos de Paginação PDF por Subtipo em C++
Abstract: Filtrar a coleção de artefatos da primeira página para entrar na paginação e contar quatro subtipos padrão. A função imprime zero para subtipos ausentes e não modifica nem salva o PDF.
---

Inspecionar a coleção de artefatos da primeira página e contar os subtipos Marca d'Água, Fundo, Cabeçalho e Rodapé. Outros tipos e subtipos de artefatos são ignorados.

O PDF de entrada deve conter pelo menos uma página. Configure o SDK do Aspose.PDF for C++ e utilize um caminho de saída gravável para os exemplos que salvam um PDF.

## Contar artefatos de paginação por subtipo

Inicializar quatro contadores, pular artefatos cujo tipo não seja Pagination e incrementar o contador para cada subtipo reconhecido. Imprimir as contagens sem salvar um PDF modificado.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterar através da coleção da primeira página [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/).
1. Verifique [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) e pular artefatos que não sejam Pagination.
1. Ative [Artifact::get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) para contar Marcas d'água, Planos de fundo, Cabeçalhos e Rodapés.
1. Imprima os quatro contadores.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <iostream>

void CountPdfArtifacts(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    int watermarks = 0, backgrounds = 0, headers = 0, footers = 0;
    for (auto& artifact : document->get_Pages()->idx_get(1)->get_Artifacts()) {
        if (artifact->get_Type() != Artifact::ArtifactType::Pagination) continue;
        switch (artifact->get_Subtype()) {
        case Artifact::ArtifactSubtype::Watermark: ++watermarks; break;
        case Artifact::ArtifactSubtype::Background: ++backgrounds; break;
        case Artifact::ArtifactSubtype::Header: ++headers; break;
        case Artifact::ArtifactSubtype::Footer: ++footers; break;
        default: break;
        }
    }
    std::cout << "Watermarks: " << watermarks << "\nBackgrounds: " << backgrounds
              << "\nHeaders: " << headers << "\nFooters: " << footers << std::endl;
}
```

## Tópicos relacionados de artefatos

- [Extrair Detalhes da Marca d'Água](/pdf/pt/cpp/extract-watermarks/)
- [Remover Marcas d'Água](/pdf/pt/cpp/remove-watermarks/)
- [Remover Planos de Fundo](/pdf/pt/cpp/remove-backgrounds/)
- [Remover Cabeçalhos e Rodapés](/pdf/pt/cpp/remove-headers-footers/)
- [Trabalhar com PDF](/pdf/pt/cpp/artifacts/)
