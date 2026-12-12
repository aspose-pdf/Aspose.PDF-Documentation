---
title: Converter PDF/A para PDF padrão em C++
linktitle: Converter PDF/A para PDF
type: docs
weight: 120
url: /pt/cpp/convert-pdfa-to-pdf/
description: Remover informações de conformidade PDF/A e salvar um documento PDF padrão em C++ usando Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Remover Informações de Conformidade PDF/A e Salvar PDFs Regulares em C++
Abstract: Aprenda como abrir um documento PDF/A existente e remover suas informações de conformidade com Aspose.PDF for C++. O exemplo usa a API de Documento para salvar o resultado como um PDF regular.
---

Usar Aspose.PDF for C++ para remover informações de conformidade PDF/A de um documento PDF/A existente e salvar o resultado como um PDF regular. O exemplo a seguir utiliza a API de Documento em vez de uma opção de carregamento específica de formato.

## Remover as informações de conformidade com PDF/A

Abrir um documento PDF/A e remover suas informações de conformidade com PDF/A antes de salvar.

Esta operação remove as informações de conformidade com PDF/A. Ela não converte o documento para outro padrão PDF arquivístico.

1. Abra o arquivo de entrada PDF/A como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Chame [RemovePdfaCompliance()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/removepdfacompliance/).
1. Salve o arquivo de saída com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertPDFAtoPDF(String path_infile, String path_outfile)
	{
		auto document = MakeObject<Document>(path_infile);
		// Remove PDF/A compliance information
		document->RemovePdfaCompliance();
		// Save updated document
		document->Save(path_outfile);
	}
}
```
