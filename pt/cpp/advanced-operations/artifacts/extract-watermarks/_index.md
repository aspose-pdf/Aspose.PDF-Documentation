---
title: Extrair detalhes da marca d'água PDF em C++
linktitle: Extrair Detalhes da Marca d'Água
type: docs
weight: 50
url: /pt/cpp/extract-watermarks/
description: Ler o texto e o retângulo dos artefatos de paginação da marca d'água na primeira página PDF usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Inspecionar o Texto e os Limites da Marca d'Água PDF em C++
Abstract: Ler as propriedades dos artefatos de marca d'água na primeira página PDF. O exemplo exibe texto e retângulos delimitadores para artefatos de Paginação com o subtipo Marca d'Água.
---

Este exemplo inspeciona apenas a página 1. Ele exibe as propriedades dos artefatos de marca d'água correspondentes, em vez de exportar imagens de marca d'água ou criar um PDF separado.

O PDF de entrada deve conter pelo menos uma página. Configure o SDK do Aspose.PDF for C++ e utilize um caminho de saída gravável para exemplos que salvam um PDF.

## Ler texto e limites da marca d'água

Imprimir texto e limites para artefatos de paginação da primeira página que correspondam. O filtro seleciona apenas o subtipo Marca d'água.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterar sobre [Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) na primeira página.
1. Filtre usando [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) e [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/).
1. Imprima [Artifact::get_Text()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_text/) e [get_Rectangle()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_rectangle/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <iostream>
#include <Aspose.PDF.Cpp/Rectangle.h>

void ExtractWatermarkFromPdf(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& artifact : document->get_Pages()->idx_get(1)->get_Artifacts()) {
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Watermark) {
            std::cout << artifact->get_Text() << " " << artifact->get_Rectangle()->ToString() << std::endl;
        }
    }
}
```

## Tópicos relacionados a artefatos

- [Adicionar Marcas d'Água](/pdf/pt/cpp/add-watermarks/)
- [Remover Marcas d'Água](/pdf/pt/cpp/remove-watermarks/)
- [Trabalhar com Artefatos PDF](/pdf/pt/cpp/artifacts/)
