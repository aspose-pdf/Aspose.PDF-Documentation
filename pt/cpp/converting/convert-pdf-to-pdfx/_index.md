---
title: Converter PDF para PDF/X em C++
linktitle: Converter PDF para PDF/X
type: docs
weight: 115
url: /pt/cpp/convert-pdf-to-pdfx/
description: Converter PDFs para PDF/X-4 utilizando opções de conversão, uma intenção de saída e um perfil ICC opcional.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar PDF para PDF/X utilizando C++
Abstract: Configurar a conversão PDF/X-4 com uma intenção de saída FOGRA39. O exemplo utiliza um perfil ICC quando o arquivo esperado existir ao lado do PDF de entrada.
---

Converter PDFs para PDF/X-4 utilizando opções de conversão, uma intenção de saída e um perfil ICC opcional.

Configure o SDK do Aspose.PDF for C++ antes de executar estas funções. Passe um arquivo de entrada existente e um caminho de destino gravável; crie primeiro os diretórios de saída necessários. Cada função é um exemplo independente, e suas opções não são herdadas por outros exemplos.

Os exemplos de conversão utilizam `ConvertErrorAction::Delete`, que pode remover elementos que não conseguem conformar-se ao padrão selecionado. Revise o log de conversão e valide o PDF salvo antes de confiar em sua conformidade. Os exemplos não verificam o valor de retorno do `Convert()`.

## Converter PDF em PDF/X-4

Configurar a conversão PDF_X_4 e uma intenção de saída FOGRA39. Se ISOcoated_v2_eci.icc estiver presente ao lado do PDF de entrada, atribuí-lo como o perfil ICC; caso contrário, o exemplo deixa IccProfileFileName não definido.

1. Abra o PDF de entrada como [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/) com o caminho do relatório, `PDF_X_4` e `ConvertErrorAction::Delete`.
1. Se `ISOcoated_v2_eci.icc` existir ao lado do arquivo de entrada, atribua seu caminho a `IccProfileFileName`.
1. Defina `OutputIntent` para um novo [OutputIntent](https://reference.aspose.com/pdf/cpp/aspose.pdf/outputintent/) inicializado com `FOGRA39`.
1. Passe as opções para [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/OutputIntent.h>
#include <system/io/file.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfX(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto options = MakeObject<PdfFormatConversionOptions>(logFile, PdfFormat::PDF_X_4, ConvertErrorAction::Delete);
		auto profile = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"ISOcoated_v2_eci.icc");
		if (System::IO::File::Exists(profile)) {
			options->set_IccProfileFileName(profile);
		}
		options->set_OutputIntent(MakeObject<OutputIntent>(u"FOGRA39"));
		document->Convert(options);
		document->Save(outputFile);
	}
}
```

## Guias de conversão relacionados

- [PDF Conversão](/pdf/pt/cpp/converting/)
