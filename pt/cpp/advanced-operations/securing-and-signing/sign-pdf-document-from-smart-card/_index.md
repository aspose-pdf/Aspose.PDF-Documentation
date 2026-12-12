---
title: Assinar PDFs com certificados locais e cartões inteligentes em C++
linktitle: Certificados Locais e Cartões Inteligentes
type: docs
weight: 50
url: /pt/cpp/sign-pdf-document-from-smart-card/
description: Revisar o auxiliar de certificado local fornecido e o comportamento de fallback não assinado dos exemplos de campo de assinatura e cartão inteligente no Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Integrar a Seleção de Certificado nos Exemplos de Assinatura de PDF em C++
Abstract: Revisar como os exemplos utilizariam um certificado selecionado por meio de ExternalSignature no Aspose.PDF for C++. O auxiliar de seleção de certificado fornecido retorna nullptr, portanto os exemplos seguem seus caminhos de fallback não assinado até que a seleção de certificado seja implementada.
---

## Espaço reservado para seleção de certificado

Este é um espaço reservado, não uma implementação que lê um repositório de certificados ou se comunica com um cartão inteligente.

1. Insira GetLocalCertificate() no namespace SecuringAndSigning.
1. Observe que o auxiliar retorna nullptr.
1. Forneça uma implementação específica do aplicativo para seleção de certificados antes de esperar que os exemplos dependentes assinem um PDF.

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

## Criar um campo de assinatura com um fallback de certificado

Apesar do nome de sua função, esta amostra cria um campo de assinatura em vez de extrair informações de assinatura existentes. Com o auxiliar fornecido, ela salva um campo não assinado.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) na página 1 usando um Aspose::Pdf::Rectangle.
1. Chame GetLocalCertificate().
1. Quando nenhum certificado for retornado, adicione o campo não assinado, salve o PDF e retorne.
1. Quando um certificado estiver disponível, crie um [ExternalSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/externalsignature/) e configure suas propriedades.
1. Nomeie e adicione o campo, chame seu método [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) e salve o PDF.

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

## Exemplo de smart card com fallback não assinado

O código fornecido não seleciona nem acessa um smart card. Implemente a seleção de certificado e torne seu provedor de chave privada disponível antes de esperar uma saída assinada.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie uma fachada [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) para o documento.
1. Chame GetLocalCertificate().
1. Quando o auxiliar retornar nullptr, imprima uma mensagem, salve um PDF não assinado e retorne.
1. Quando um certificado estiver disponível, crie um [ExternalSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/externalsignature/).
1. Defina a aparência da assinatura PNG, chame [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/), e salve por meio de [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).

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
