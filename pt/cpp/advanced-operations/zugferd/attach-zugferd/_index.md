---
title: Anexar fatura ZUGFeRD XML a um PDF
linktitle: Anexar ZUGFeRD a PDF
type: docs
weight: 10
url: /pt/cpp/attach-zugferd/
description: Anexar fatura XML a um PDF em C++, configurar metadados de arquivo associado e converter o documento para PDF/A-3A.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Anexar fatura XML com metadados de arquivo associado em C++
Abstract: Aprenda como incorporar um arquivo de fatura XML existente em um PDF com Aspose.PDF for C++. Configure o tipo MIME do anexo e o relacionamento do arquivo associado, em seguida converta o documento para PDF/A-3A.
---

Incorporar uma fatura XML existente em um PDF usando Aspose.PDF for C++. O exemplo define o tipo MIME do anexo e o relacionamento do arquivo associado, adiciona o XML ao documento e converte o resultado para PDF/A-3A.

## Anexar fatura XML e converter para PDF/A-3A

Fornecer uma fatura PDF existente e seus dados XML. Configurar seu projeto para incluir e vincular Aspose.PDF for C++ e criar o diretório de saída antes de executar a função.

1. Abra o PDF de origem como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) com o caminho do arquivo XML e uma descrição.
1. Defina o tipo MIME como text/xml no [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/).
1. Defina o [AFRelationship](https://reference.aspose.com/pdf/cpp/aspose.pdf/afrelationship/) como Alternativa.
1. Adicione o anexo com [EmbeddedFileCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) usando a chave "fatur".
1. Derive o caminho do registro de conversão a partir do caminho do arquivo de saída.
1. Chame [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) com [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/) definido como PDF_A_3A e [ConvertErrorAction](https://reference.aspose.com/pdf/cpp/aspose.pdf/converterroraction/) definido como Delete.
1. Salve o PDF de saída com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).


```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/AFRelationship.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>

using namespace System;
using namespace Aspose::Pdf;

namespace AttachZugferdExamples
{
	void AttachInvoiceZugferdFormat(System::String inputFile, System::String invoiceFile, System::String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		String description = u"Invoice metadata conforming to ZUGFeRD standard";
		auto fileSpecification = MakeObject<FileSpecification>(invoiceFile, description);

		fileSpecification->set_MIMEType(u"text/xml");
		fileSpecification->set_AFRelationship(AFRelationship::Alternative);
		document->get_EmbeddedFiles()->Add(u"factur", fileSpecification);

		String logPath = outputFile.Replace(u".pdf", u"_log.xml");
		document->Convert(logPath, PdfFormat::PDF_A_3A, ConvertErrorAction::Delete);
		document->Save(outputFile);

		std::cout << "ZUGFeRD invoice attached to " << outputFile << std::endl;
	}
}
```
