---
title: Signer des PDF avec des certificats locaux et des cartes à puce en C++
linktitle: Certificats locaux et cartes à puce
type: docs
weight: 50
url: /fr/cpp/sign-pdf-document-from-smart-card/
description: Examiner le assistant de certificat local fourni et le comportement de secours non signé des exemples de champ de signature et de carte à puce dans Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Intégrer la sélection de certificat dans les exemples de signature PDF en C++
Abstract: Examiner comment les exemples utiliseraient un certificat sélectionné via ExternalSignature dans Aspose.PDF for C++. L'assistant de sélection de certificat fourni renvoie nullptr, de sorte que les exemples suivent leurs chemins de secours non signés jusqu'à ce que la sélection de certificat soit implémentée.
---

## Placeholder de sélection de certificat

Ceci est un espace réservé, et non une implémentation qui lit un magasin de certificats ou communique avec une carte à puce.

1. Examinez GetLocalCertificate() dans l’espace de noms SecuringAndSigning.
1. Remarquez que l’assistant renvoie nullptr.
1. Fournissez une implémentation personnalisée de sélection de certificat avant d’attendre que les exemples dépendants signent un PDF.

```cpp
namespace SecuringAndSigningExamples {

	// Placeholder retained from SecuringAndSigningExamples.getLocalCertificate.
	System::SharedPtr<System::Security::Cryptography::X509Certificates::X509Certificate2> GetLocalCertificate()
	{
		//// Sign with certificate selection in the windows certificate store
		//auto store = MakeObject<System::Security::Cryptography::X509Certificates::X509Store>(
		//	StoreLocation::CurrentUser);
		//store->Open(OpenFlags::ReadOnly);
		//auto sel = System::Security::Cryptography::X509Certificates::X509Certificate2UI::SelectFromCollection(store->get_Certificates(),
		//	nullptr, nullptr, X509SelectionFlag::SingleSelection);
		//return sel;
		throw System::NotImplementedException(u"GetLocalCertificate is not implemented. Please implement this function to retrieve a local certificate.");
	}

}
```

## Créer un champ de signature avec une alternative de certificat

Malgré son nom de fonction, cet exemple crée un champ de signature plutôt qu’il n’extraie des informations de signature existantes. À l’aide de l’assistant fourni, il enregistre un champ non signé.

1. Ouvrez le PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) sur la page 1 à l’aide d’un Aspose::Pdf::Rectangle.
1. Appelez GetLocalCertificate().
1. Lorsqu’aucun certificat n’est retourné, ajoutez le champ non signé, enregistrez le PDF, puis retournez.
1. Lorsqu’un certificat est disponible, créez un [ExternalSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/externalsignature/) et configurez ses propriétés.
1. Nommez et ajoutez le champ, appelez sa méthode [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/), puis enregistrez le PDF.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ExternalSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Signature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/SignatureField.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

namespace SecuringAndSigningExamples {

	void GetSignatureInfoUsingSignatureField(System::String inputFile, System::String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);

		auto signatureField = MakeObject<SignatureField>(
			document->get_Pages()->idx_get(1),
			MakeObject<Rectangle>(100, 400, 110, 410, true));
		auto selectedCertificate = GetLocalCertificate();
		if (selectedCertificate == nullptr) {
			std::cout << "Local certificate was not found." << std::endl;
			document->get_Form()->Add(signatureField, 1);
			document->Save(outputFile);
			return;
		}

		auto externalSignature = MakeObject<ExternalSignature>(selectedCertificate);
		externalSignature->set_Authority(u"Me");
		externalSignature->set_Reason(u"Reason");
		externalSignature->set_ContactInfo(u"Contact");
		signatureField->set_PartialName(u"sig1");
		document->get_Form()->Add(signatureField, 1);
		signatureField->Sign(externalSignature);
		document->Save(outputFile);
	}

}
```

## Exemple de carte à puce avec une valeur par défaut non signée

Le code fourni ne sélectionne ni n'accède à une carte à puce. Implémentez la sélection de certificat et mettez à disposition son fournisseur de clé privée avant d'attendre une sortie signée.

1. Ouvrez le PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un facade [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) pour le document.
1. Appelez GetLocalCertificate().
1. Lorsque la fonction d'aide renvoie nullptr, affichez un message, enregistrez un PDF non signé, puis quittez.
1. Lorsqu'un certificat est disponible, créez un [ExternalSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/externalsignature/).
1. Définissez l'apparence de la signature PNG, appeler [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/), et enregistrer via [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <drawing/rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ExternalSignature.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void SignWithSmartCard(System::String inputFile, System::String outputFile, System::String pngFile)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto pdfSignature = MakeObject<PdfFileSignature>(document);

        auto selectedCertificate = GetLocalCertificate();
        if (selectedCertificate == nullptr) {
            std::cout << "Local certificate was not found." << std::endl;
            document->Save(outputFile);
            return;
        }

        auto externalSignature = MakeObject<ExternalSignature>(selectedCertificate);
        pdfSignature->set_SignatureAppearance(pngFile);
        pdfSignature->Sign(1, u"Reason", u"Contact", u"Location", true,
        System::Drawing::Rectangle(100, 100, 200, 200), externalSignature);
        pdfSignature->Save(outputFile);
    }
}

}
```
