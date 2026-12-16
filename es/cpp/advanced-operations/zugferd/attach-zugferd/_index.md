---
title: Adjuntar factura ZUGFeRD XML a un PDF
linktitle: Adjuntar ZUGFeRD a PDF
type: docs
weight: 10
url: /es/cpp/attach-zugferd/
description: Adjuntar factura XML a un PDF en C++, configurar los metadatos del archivo asociado y convertir el documento a PDF/A-3A.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Adjuntar factura XML con metadatos de archivo asociado en C++
Abstract: Aprenda cómo incrustar un archivo de factura existente XML en un PDF con Aspose.PDF for C++. Configure el tipo MIME del adjunto y la relación de archivo asociado, luego convierta el documento a PDF/A-3A.
---

Incruste una factura existente XML en un PDF usando Aspose.PDF for C++. El ejemplo establece el tipo MIME del adjunto y la relación de archivo asociado, agrega el XML al documento y convierte el resultado a PDF/A-3A.

## Adjuntar factura XML y convertir a PDF/A-3A

Proporcione una factura PDF existente y sus datos XML. Configure su proyecto para incluir y enlazar Aspose.PDF for C++, y cree el directorio de salida antes de ejecutar la función.

1. Abra el PDF de origen como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) con la ruta de archivo XML y una descripción.
1. Establezca el tipo MIME a text/xml en el [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/).
1. Establezca el [AFRelationship](https://reference.aspose.com/pdf/cpp/aspose.pdf/afrelationship/) a Alternative.
1. Añada el adjunto con [EmbeddedFileCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) usando la clave factur.
1. Deriva la ruta del registro de conversión a partir de la ruta del archivo de salida.
1. Llame a [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) con [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/) configurado en PDF_A_3A y [ConvertErrorAction](https://reference.aspose.com/pdf/cpp/aspose.pdf/converterroraction/) configurado en Delete.
1. Guarde el PDF de salida con [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).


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


