---
title: Remover informações de conformidade com PDF/UA em C++
linktitle: Converter PDF/UA para PDF
type: docs
weight: 130
url: /pt/cpp/convert-pdfua-to-pdf/
description: Remover informações de conformidade com PDF/UA de um documento existente e salvar o resultado.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar PDF/UA para PDF usando C++
Abstract: Abrir um documento PDF/UA, remover suas informações de conformidade e salvá-lo como PDF. Essa operação, por si só, não remove todas as tags do documento.
---

Remover informações de conformidade com PDF/UA de um documento existente e salvar o resultado.

Configure o SDK do Aspose.PDF for C++ antes de executar essas funções. Passe um arquivo de entrada existente e um caminho de destino gravável; crie primeiro quaisquer diretórios de saída necessários. Cada função é um exemplo independente, e suas opções não são transferidas para outros exemplos.

## Remover informações de conformidade com PDF/UA

Chame RemovePdfUaCompliance() antes de salvar. A remoção das informações de conformidade não remove, por si só, todas as tags do documento.

1. Abra o documento de entrada PDF/UA.
1. Chame [Document::RemovePdfUaCompliance()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/removepdfuacompliance/).
1. Salve o resultado como PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfUaToPdf(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	document->RemovePdfUaCompliance();
	document->Save(outputFile);
}
}
```

## Guias de conversão relacionados

- [PDF Conversão](/pdf/pt/cpp/converting/)
