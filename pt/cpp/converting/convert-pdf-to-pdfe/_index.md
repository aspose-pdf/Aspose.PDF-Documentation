---
title: Converter e validar PDF/E em C++
linktitle: Converter PDF para PDF/E
type: docs
weight: 110
url: /pt/cpp/convert-pdf-to-pdfe/
description: Converter PDFs para PDF/E-1 e validar documentos em relação ao padrão PDF/E-1.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar PDF para PDF/E usando C++
Abstract: Converter um documento para PDF/E-1 com um relatório de conversão. Validar um PDF existente em relação ao PDF/E-1 e imprimir o resultado sem modificá-lo.
---

Converter PDFs para PDF/E-1 e validar documentos em relação ao padrão PDF/E-1.

Configure o SDK do Aspose.PDF for C++ antes de executar essas funções. Passe um arquivo de entrada existente e um caminho de destino gravável; crie primeiro os diretórios de saída necessários. Cada função é um exemplo independente, e suas opções não são transferidas para outros exemplos.

Exemplos de conversão usam `ConvertErrorAction::Delete`, que pode remover elementos que não possam conformar ao padrão selecionado. Revise o log de conversão e valide o PDF salvo antes de confiar em sua conformidade. Os exemplos não verificam o valor de retorno de `Convert()`.

## Converter PDF para PDF/E-1

Usar PdfFormat::PDF_E_1, gravar um relatório de conversão .log.xml e salvar o PDF resultante.

1. Abra o PDF de entrada como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Derivar o caminho do relatório `.log.xml` a partir de `outputFile`.
1. Converta para `PdfFormat::PDF_E_1` com [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) e `ConvertErrorAction::Delete`.
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfE(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_E_1, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## Validar conformidade com PDF/E-1

Chamar Validate() para PDF_E_1 e imprimir seu resultado booleano. outputFile nomeia o relatório de validação, não um PDF convertido. O documento de entrada não é salvo nem modificado.

1. Abra o PDF de entrada.
1. Chame [Document::Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/) com o caminho do relatório e [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)::PDF_E_1.
1. Imprima se o documento está em conformidade.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <iostream>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ValidatePdfE(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		const bool isValid = document->Validate(outputFile, PdfFormat::PDF_E_1);
		std::cout << (isValid ? "Conforms to PDF/E." : "Does not conform to PDF/E.") << std::endl;
	}
}
```

## Guias de conversão relacionados

- [PDF Conversion](/pdf/pt/cpp/converting/)
