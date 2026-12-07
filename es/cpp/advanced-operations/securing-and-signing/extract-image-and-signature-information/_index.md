---
title: Extraer información de firma PDF en C++
linktitle: Extraer información de firma
type: docs
weight: 40
url: /es/cpp/extract-image-and-signature-information/
description: Leer los detalles del algoritmo de firma, extraer un certificado o la imagen de apariencia de la firma, y comprobar la extracción del certificado usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Leer los detalles de firma de PDF y exportar los recursos de firma en C++
Abstract: Aprenda cómo inspeccionar la información de la firma y extraer recursos de los campos de firma PDF con Aspose.PDF for C++. Los ejemplos guardan el primer certificado disponible o la imagen de apariencia y muestran una verificación separada del éxito de extracción del certificado.
---

## Imprimir información del algoritmo de firma

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree una fachada [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) para el documento.
1. Llame [GetSignaturesInfo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. Imprima ToString() para cada objeto de información devuelto.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/Security/SignatureAlgorithmInfo.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void GetSignaturesInfo(System::String inputFile)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto signature = MakeObject<PdfFileSignature>(document);

        for (const auto& signatureInfo : signature->GetSignaturesInfo()) {
            std::cout << signatureInfo->ToString() << std::endl;
        }
    }
}

} // namespace SecuringAndSigning
```

## Guardar un certificado de un campo de firma

La función puede terminar sin crear un archivo si ningún campo proporciona un certificado. Guarda solo el primer resultado disponible.

1. Abra el [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) con la contraseña de propietario de muestra.
1. Itere a través de los campos del formulario y seleccione objetos [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/).
1. Llame a [ExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) y omite los flujos nulos.
1. Copie el primer flujo de certificado disponible a outputFile, cierre la salida y retorne.

```cpp
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/stream.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/SignatureField.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

namespace SecuringAndSigningExamples {

	void ExtractCertificate(System::String inputFile, System::String outputFile)
	{

		auto document = MakeObject<Document>(inputFile, String(u"owner"));

		for (const auto& field : document->get_Form()) {
			if (!System::ExplicitCast<SignatureField>(field)) {
				continue;
			}

			auto signatureField = System::ExplicitCast<SignatureField>(field);
			{
				auto certificateStream = signatureField->ExtractCertificate();

				if (certificateStream == nullptr) {
					continue;
				}
				auto output = System::IO::File::Create(outputFile);
				certificateStream->CopyTo(output);
				output->Close();
				return;
			}
		}
	}

} // namespace SecuringAndSigningExamples
```

## Verificar extracción de certificado

Esta muestra recibe un flujo de certificado pero no lo escribe en un archivo.

1. Abra el [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) con la contraseña de propietario de la muestra.
1. Cree una fachada [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) para el documento.
1. Enumere los nombres de firma.
1. Llame a [TryExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) para cada nombre.
1. Imprima un mensaje cuando la extracción tenga éxito.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/stream.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

	void ExtractCertificateTryExtractCertificateMethod(System::String inputFile)
	{

		auto document = MakeObject<Document>(inputFile, String(u"owner"));
		auto signature = MakeObject<PdfFileSignature>(document);

		for (const auto& signatureName : signature->GetSignatureNames(true)) {
			SharedPtr<System::IO::Stream> certificate;
			if (signature->TryExtractCertificate(signatureName, certificate)) {
				std::cout << "The certificate extraction succeeded" << std::endl;
			}
		}

	}

} // namespace SecuringAndSigning
```

## Guardar una imagen de apariencia de firma

Una imagen de apariencia es un recurso de firma visual, no una prueba de validez criptográfica. No se crea ningún archivo cuando no se encuentra un flujo de imagen coincidente.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Itere a través de los campos del formulario y seleccione objetos [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/).
1. Llame a [ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) con formato JPEG y omita los flujos nulos.
1. Copie la primera secuencia de imágenes disponible a outputFile, cierre la salida y devuelva.

```cpp
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/stream.h>
#include <system/io/path.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/SignatureField.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

namespace SecuringAndSigningExamples {

	void ExtractImagesFromSignatureField(System::String inputFile, System::String outputFile)
	{

		auto document = MakeObject<Document>(inputFile);

		for (const auto& field : document->get_Form()) {
			if (!System::ExplicitCast<SignatureField>(field)) {
				continue;
			}

			auto signatureField = System::ExplicitCast<SignatureField>(field);
			{
				auto imageStream = signatureField->ExtractImage(System::Drawing::Imaging::ImageFormat::get_Jpeg());

				if (imageStream == nullptr) {
					continue;
				}
				auto output = System::IO::File::Create(outputFile);
				imageStream->CopyTo(output);
				output->Close();
				return;
			}
		}
	}

} // namespace SecuringAndSigning
```
