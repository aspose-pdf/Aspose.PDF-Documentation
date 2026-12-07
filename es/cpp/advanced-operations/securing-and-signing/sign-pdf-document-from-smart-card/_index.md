---
title: Firma PDFs con certificados locales y tarjetas inteligentes en C++
linktitle: Certificados locales y tarjetas inteligentes
type: docs
weight: 50
url: /es/cpp/sign-pdf-document-from-smart-card/
description: Revisa el asistente de certificado local suministrado y el comportamiento de reserva sin firmar de los ejemplos de campo de firma y tarjeta inteligente en Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Integra la selección de certificado en los ejemplos de firma de PDF en C++
Abstract: Revise cómo las muestras usarían un certificado seleccionado a través de ExternalSignature en Aspose.PDF for C++. El ayudante de selección de certificado suministrado devuelve nullptr, por lo que los ejemplos siguen sus rutas de respaldo sin firmar hasta que se implemente la selección de certificado.
---

## Marcador de posición de selección de certificado

Esto es un marcador de posición, no una implementación que lea un almacén de certificados o se comunique con una tarjeta inteligente.

1. Inspeccione GetLocalCertificate() en el espacio de nombres SecuringAndSigning.
1. Observe que el helper devuelve nullptr.
1. Proporcione una implementación de selección de certificado específica de la aplicación antes de esperar que los ejemplos dependientes firmen un PDF.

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

} // namespace SecuringAndSigningExamples
```

## Crear un campo de firma con una alternativa de certificado

A pesar del nombre de su función, este ejemplo crea un campo de firma en lugar de extraer la información de firma existente. Con el helper suministrado, guarda un campo sin firma.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) en la página 1 usando un Aspose::Pdf::Rectangle.
1. Llame a GetLocalCertificate().
1. Cuando no se devuelve ningún certificado, añada el campo sin firmar, guarde el PDF y retorne.
1. Cuando un certificado esté disponible, cree un [ExternalSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/externalsignature/) y configure sus propiedades.
1. Nombre y añada el campo, llame a su método [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) y guarde el PDF.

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

} // namespace SecuringAndSigning
```

## Ejemplo de tarjeta inteligente con una alternativa sin firma

El código suministrado no selecciona ni accede a una tarjeta inteligente. Implemente la selección de certificado y haga que su proveedor de clave privada esté disponible antes de esperar una salida firmada.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree una fachada [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) para el documento.
1. Llame a GetLocalCertificate().
1. Cuando el ayudante devuelve nullptr, imprima un mensaje, guarde un PDF sin signo, y retorne.
1. Cuando haya un certificado disponible, cree un [ExternalSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/externalsignature/).
1. Establezca la apariencia de la firma PNG, llame a [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/), y guarde a través de [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).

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

} // namespace SecuringAndSigning
```
