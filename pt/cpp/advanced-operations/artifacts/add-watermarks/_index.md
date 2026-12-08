---
title: Adicionar artefatos de marca d'água PDF em C++
linktitle: Adicionar Marca d'Água
type: docs
weight: 30
url: /pt/cpp/add-watermarks/
description: Adicionar um artefato de marca d'água de texto estilizado à primeira página PDF usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Colocar um Artefato de Marca d'Água de Texto Estilizado em C++
Abstract: Criar um WatermarkArtifact centralizado com texto Arial em negrito, rotação de 60 graus e opacidade de 0,2. O exemplo em C++ o posiciona atrás do conteúdo da primeira página.
---

Usar `WatermarkArtifact` para adicionar uma marca d'água de texto na página 1. O exemplo usa Arial, portanto, torne essa fonte disponível para o aplicativo.

O PDF de entrada deve conter pelo menos uma página. Configure o SDK do Aspose.PDF for C++ e utilize um caminho de saída gravável para os exemplos que salvam um PDF.

## Adicionar uma marca d'água de texto

Criar uma WATERMARK centralizada, em negrito, com tamanho de fonte 72-point Arial, texto BlueViolet, rotação de 60 graus e opacidade de 0,2. O parâmetro IsBackground posiciona-a atrás do conteúdo da página.

1. Abra o PDF de entrada com o [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Configure um [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) com Arial, tamanho, cor e estilo em negrito.
1. Crie um [WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/) e definir seu texto e estado com o [Artifact::SetTextAndState()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/settextandstate/).
1. Defina alinhamento horizontal e vertical no [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).
1. Defina rotação, opacidade e IsBackground no [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/).
1. Adicione o artefato à primeira página com [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/WatermarkArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddWatermarkArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto state = MakeObject<Aspose::Pdf::Text::TextState>();
    state->set_FontSize(72);
    state->set_ForegroundColor(Color::get_BlueViolet());
    state->set_FontStyle(Aspose::Pdf::Text::FontStyles::Bold);
    state->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    auto artifact = MakeObject<WatermarkArtifact>();
    artifact->SetTextAndState(u"WATERMARK", state);
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    artifact->set_ArtifactVerticalAlignment(VerticalAlignment::Center);
    artifact->set_Rotation(60);
    artifact->set_Opacity(0.2);
    artifact->set_IsBackground(true);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## Guias de inspeção e remoção movidas

<a id="read-watermark-text-and-bounds"></a>

Consulte [Extract Watermark Details](/pdf/pt/cpp/extract-watermarks/) para esta operação.

<a id="delete-watermark-artifacts"></a>

Veja [Remover Marcas d'água](/pdf/pt/cpp/remove-watermarks/) para esta operação.

## Tópicos relacionados de artefatos

- [Extrair Detalhes da Marca d'Água](/pdf/pt/cpp/extract-watermarks/)
- [Remover Marcas d'Água](/pdf/pt/cpp/remove-watermarks/)
- [Trabalhar com Artefatos de PDF](/pdf/pt/cpp/artifacts/)
