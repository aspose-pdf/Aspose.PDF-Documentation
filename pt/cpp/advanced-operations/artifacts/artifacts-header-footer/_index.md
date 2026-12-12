---
title: Adicionar artefatos de cabeçalho e rodapé PDF em C++
linktitle: Adicionar Cabeçalhos e Rodapés
type: docs
weight: 70
url: /pt/cpp/artifacts-header-footer/
description: Adicionar artefatos de cabeçalho e rodapé estilizados à primeira página PDF usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Adicionar Texto Centralizado de Cabeçalho e Rodapé PDF em C++
Abstract: Usar HeaderArtifact e FooterArtifact para adicionar texto centralizado à página 1. Ambos os exemplos utilizam Arial de 14 pontos e cor azul-marinho.
---

Usar `HeaderArtifact` e `FooterArtifact` para adicionar texto em execução como artefatos de página. Cada exemplo modifica apenas a primeira página e exige que a fonte Arial esteja disponível.

O PDF de entrada deve conter pelo menos uma página. Configure o SDK do Aspose.PDF for C++ e utilize um caminho de saída gravável para os exemplos que salvam um PDF.

## Adicionar um artefato de cabeçalho

Adicionar o texto centralizado “Cabeçalho de Exemplo” à primeira página.

1. Abra o PDF de entrada com o [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um [HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/) e definir seu texto.
1. Configure o [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) com Arial, tamanho 14 e texto azul-marinho.
1. Defina o alinhamento horizontal do [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) como Central.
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

#include <Aspose.PDF.Cpp/Artifacts/HeaderArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddHeaderArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<HeaderArtifact>();
    artifact->set_Text(u"Sample Header");
    artifact->get_TextState()->set_FontSize(14);
    artifact->get_TextState()->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    artifact->get_TextState()->set_ForegroundColor(Color::get_Navy());
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## Adicionar um artefato de rodapé

Adicione o texto centralizado Amostra de Rodapé à primeira página.

1. Abra o PDF de entrada com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um [FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/) e definir seu texto.
1. Configure seu [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) com Arial, tamanho 14 e texto azul-marinho.
1. Defina o [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) com alinhamento horizontal Centralizado.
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

#include <Aspose.PDF.Cpp/Artifacts/FooterArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddFooterArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<FooterArtifact>();
    artifact->set_Text(u"Sample Footer");
    artifact->get_TextState()->set_FontSize(14);
    artifact->get_TextState()->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    artifact->get_TextState()->set_ForegroundColor(Color::get_Navy());
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## Guias de inspeção e remoção movidos

<a id="delete-header-and-footer-artifacts"></a>

Veja [Remover Cabeçalhos e Rodapés](/pdf/pt/cpp/remove-headers-footers/) para esta operação.

## Tópicos relacionados de artefatos

- [Remover Cabeçalhos e Rodapés](/pdf/pt/cpp/remove-headers-footers/)
- [Trabalhar com PDF Artefatos](/pdf/pt/cpp/artifacts/)
