---
title: Attacher la facture ZUGFeRD en XML à un PDF
linktitle: Attacher ZUGFeRD à PDF
type: docs
weight: 10
url: /fr/cpp/attach-zugferd/
description: Attacher la facture XML à un PDF en C++ , configurer les métadonnées du fichier associé et convertir le document en PDF/A-3A.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Attacher une facture XML avec métadonnées de fichier associé en C++
Abstract: Découvrir comment intégrer un fichier de facture XML existant dans un PDF à l’aide d’Aspose.PDF for C++++. Configurer le type MIME de la pièce jointe et la relation de fichier associé, puis convertir le document en PDF/A-3A.
---

Intégrer une facture XML existante dans un PDF à l’aide d’Aspose.PDF for C++++. L’exemple définit le type MIME de la pièce jointe et la relation de fichier associé, ajoute le XML au document, puis convertit le résultat en PDF/A-3A.

## Joindre la facture XML et convertir en PDF/A-3A

Fournir une facture PDF existante et ses données XML. Configurer votre projet pour inclure et lier Aspose.PDF for C++ et créer le répertoire de sortie avant d’exécuter la fonction.

1. Ouvrez la source PDF comme un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) avec le chemin du fichier XML et une description.
1. Définissez le type MIME sur text/xml sur le [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/).
1. Définissez le [AFRelationship](https://reference.aspose.com/pdf/cpp/aspose.pdf/afrelationship/) sur Alternative.
1. Ajoutez la pièce jointe avec [EmbeddedFileCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) en utilisant la clé factur.
1. Déduisez le chemin du journal de conversion à partir du chemin du fichier de sortie.
1. Appelez [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) avec [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/) défini sur PDF_A_3A et [ConvertErrorAction](https://reference.aspose.com/pdf/cpp/aspose.pdf/converterroraction/) défini sur Delete.
1. Enregistrez le PDF de sortie avec [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).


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
