---
title: Trabalhe com artefatos PDF em C++
linktitle: Trabalhando com Artefatos
type: docs
weight: 170
url: /pt/cpp/artifacts/
description: Adicione, inspecione e remova artefatos PDF em C++, incluindo planos de fundo, marcas d'água, cabeçalhos, rodapés e numeração de páginas (Bates).
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Gerenciar Artefatos de Página PDF em C++
Abstract: Escolha guias de tarefas para adicionar e remover artefatos PDF, ler detalhes de marcas d'água e contar subtipos de artefatos de paginação. Os exemplos utilizam as APIs nativas de artefatos em C++.
---

Artefatos PDF representam elementos de página, como planos de fundo decorativos, cabeçalhos e rodapés contínuos e marcas d'água. Em um PDF taggeado, os artefatos distinguem esses elementos do conteúdo significativo do documento.

## Escolha um guia

### Adicionar artefatos

- [Adicionar Fundos](/pdf/pt/cpp/add-backgrounds/)
- [Adicionar Marcas d'água](/pdf/pt/cpp/add-watermarks/)
- [Adicionar Numeração de Bates](/pdf/pt/cpp/add-bates-numbering/)
- [Adicionar Cabeçalhos e Rodapés](/pdf/pt/cpp/artifacts-header-footer/)

### Inspecionar artefatos

- [Contar Paginação de Artefatos por Subtipo](/pdf/pt/cpp/counting-artifacts/)
- [Extrair Detalhes da Marca d'Água](/pdf/pt/cpp/extract-watermarks/)

### Remover artefatos

- [Remover Fundos](/pdf/pt/cpp/remove-backgrounds/)
- [Remover Marca d'Água](/pdf/pt/cpp/remove-watermarks/)
- [Remover numeração de Bates](/pdf/pt/cpp/remove-bates-numbering/)
- [Remover cabeçalhos e rodapés](/pdf/pt/cpp/remove-headers-footers/)

## Trabalhar com a API de artefatos

Usar [Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) para acessar um [ArtifactCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/). A classe base [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) fornece propriedades comuns para [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/), [WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/), [HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/), [FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/), e [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).

| Tarefa | Propriedades e métodos da API |
| --- | --- |
| Classificar um artefato | Inspecionar `get_Type()` e `get_Subtype()`. |
| Ler detalhes da marca d'água | Usar `get_Text()` e `get_Rectangle()`. |
| Configurar texto | Usar `get_TextState()` ou `SetTextAndState()`. |
| Configurar posicionamento | Definir alinhamento e margens do artefato. |
| Configurar aparência | Definir rotação e opacidade; utilize `set_IsBackground(true)` para posicionamento atrás do conteúdo da página. |
| Adicionar ou excluir um artefato | Chame `ArtifactCollection::Add()` ou `Delete()`. |

A maioria dos exemplos processa a primeira página. A numeração de Bates utiliza a coleção de páginas do documento; ambos os exemplos de adição em C++ também anexam duas páginas em branco. Os guias de remoção indicam as classificações de artefatos que excluem.
