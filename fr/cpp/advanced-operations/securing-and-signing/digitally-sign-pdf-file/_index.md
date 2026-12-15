---
title: Signer numériquement des fichiers PDF en C++
linktitle: Signer numériquement des fichiers PDF
type: docs
weight: 20
url: /fr/cpp/digitally-sign-pdf-file/
description: Signer des fichiers PDF avec des signatures PKCS#7 ou détachées et configurer un serveur d’horodatage à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Appliquer des signatures PDF numériques et des horodatages en C++
Abstract: Découvrez comment signer la première page PDF à l’aide de certificats PFX et Aspose.PDF for C++. Les exemples couvrent les signatures PKCS#7, les signatures détachées SHA-256, un exemple ECDSA et les paramètres d’horodatage.
---

## Signer avec PKCS#7

1. Ouvrez l'PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez une facade [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) pour le document.
1. Chargez [PKCS7](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7/) à partir du fichier PFX avec le mot de passe d'exemple 12345.
1. Appelez [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/) pour la page 1 avec un rectangle de signature visible.
1. Enregistrez l'PDF signé avec [PdfFileSignature::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/save/).

```cpp
#include <system/exceptions.h>
#include <drawing/rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/PKCS7.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

	void SignDocument(System::String inputFile, System::String outputFile, System::String pfxFile)
	{
			auto document = MakeObject<Document>(inputFile);
			auto signature = MakeObject<PdfFileSignature>(document);

			auto pkcs = MakeObject<PKCS7>(pfxFile, u"12345");
			signature->Sign(1, true, System::Drawing::Rectangle(300, 100, 400, 200), pkcs);
			signature->Save(outputFile);
	}

}
```

## Signer avec une signature SHA-256 détachée

1. Ouvrez le PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez une façade [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) pour le document.
1. Créez [PKCS7Detached](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7detached/) à partir du chemin PFX et du mot de passe avec [DigestHashAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/digesthashalgorithm/)::Sha256.
1. Appelez [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/) pour la page 1 avec le rectangle visible fourni.
1. Enregistrez le PDF signé avec [PdfFileSignature::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/save/).

```cpp
#include <system/exceptions.h>
#include <drawing/rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/PKCS7Detached.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Security/DigestHashAlgorithm.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void SignDocumentPkcs7Detached(System::String inputFile, System::String outputFile, System::String pfxFile, System::String password)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto signature = MakeObject<PdfFileSignature>(document);

        auto pkcs = MakeObject<PKCS7Detached>(pfxFile, password, DigestHashAlgorithm::Sha256);
        signature->Sign(1, true, System::Drawing::Rectangle(300, 100, 400, 200), pkcs);
        signature->Save(outputFile);
    }
}

}
```

## Exemple de signature ECDSA

Le README fourni indique que le SDK 26.7.0 a rejeté l’algorithme 1.2.840.10045.2.1 lors de l’exécution de cet exemple. Les appels sources sont conservés ; confirmez la prise en charge dans votre SDK avant d’utiliser ce flux de travail.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez une facade [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) pour le document.
1. Chargez le PFX ECDSA fourni dans [PKCS7Detached](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7detached/) avec SHA-256.
1. Appelez [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/) pour la page 1.
1. Enregistrez le PDF signé avec [PdfFileSignature::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/save/).

```cpp
#include <system/exceptions.h>
#include <drawing/rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/PKCS7Detached.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Security/DigestHashAlgorithm.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigning {

// Port of SecuringAndSigningExamples.signEcdsa.
void SignEcdsa(System::String inputFile, System::String outputFile, System::String pfxFile, System::String password)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto signature = MakeObject<PdfFileSignature>(document);

        auto pkcs = MakeObject<PKCS7Detached>(pfxFile, password, DigestHashAlgorithm::Sha256);
        signature->Sign(1, true, System::Drawing::Rectangle(300, 100, 400, 200), pkcs);
        signature->Save(outputFile);
    }
}

}
```

## Signer à l'aide d'un serveur d'horodatage

L'exécution de cet exemple contacte https://freetsa.org/tsr.. Elle nécessite un accès réseau et un service d'horodatage accessible ; les vérifications de génération de documentation ne contactent pas ce service.

1. Ouvrez le PDF d'entrée comme un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Créez un [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) façade pour le document.
1. Créez une signature [PKCS7](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7/) à l'aide du chemin PFX et du mot de passe.
1. Assigner [TimestampSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf/timestampsettings/) à l'aide de l'URL de l'exemple de serveur et de SHA-256.
1. Appelez [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/) pour la page 1 avec la raison, le contact, l’emplacement et le rectangle fournis.
1. Enregistrez le PDF signé avec [PdfFileSignature::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/save/).

```cpp
#include <system/exceptions.h>
#include <drawing/rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/PKCS7.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Signature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TimestampSettings.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Security/DigestHashAlgorithm.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void SignWithTimeStampServer(System::String inputFile, System::String outputFile, System::String pfxFile, System::String password)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto signature = MakeObject<PdfFileSignature>(document);

        auto pkcs = MakeObject<PKCS7>(pfxFile, password);
        pkcs->set_TimestampSettings(MakeObject<TimestampSettings>(u"https://freetsa.org/tsr", u"", DigestHashAlgorithm::Sha256));
        signature->Sign(1, u"Signature Reason", u"Contact", u"Location", true,
        System::Drawing::Rectangle(100, 100, 200, 100), pkcs);
        signature->Save(outputFile);
    }
}

}
```
