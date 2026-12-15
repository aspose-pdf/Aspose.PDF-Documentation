---
title: PDF Certificação em C++
linktitle: PDF Certificação
type: docs
weight: 30
url: /pt/cpp/pdf-certification/
description: PDF Certificação em C++ com a fachada PdfFileSignature no Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: PDF Certificação com a Fachada PdfFileSignature
Abstract: Crie uma assinatura PKCS7 e certifique a página 1 com permissões de modificação FillingInForms e uma assinatura visível.
---

Utilize [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) para esta tarefa. Os exemplos a seguir mantêm o código C++ e as etapas de Referência da API originais.

## Certificar PDF com assinatura mdp

Crie uma assinatura PKCS7 e certifique a página 1 com permissões de modificação FillingInForms e uma assinatura visível.

1. Carregue o certificado e configurar um objeto de assinatura [PKCS7](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7/).
1. Defina as permissões de certificação com [DocMDPSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/docmdpsignature/).
1. Crie [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. Vincule a entrada de PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Aplique a assinatura de certificação com [PdfFileSignature::Certify()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/certify/).
1. Salve o PDF resultante com [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/DocMDPAccessPermissions.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/DocMDPSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/PKCS7.h>
#include <drawing/rectangle.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSignature
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;
	using PKCS7 = Aspose::Pdf::Forms::PKCS7;
	using DocMDPSignature = Aspose::Pdf::Forms::DocMDPSignature;
	using DocMDPAccessPermissions = Aspose::Pdf::Forms::DocMDPAccessPermissions;

	void CertifyPdfWithMdpSignature(String inputFile, String certificateFile, String outputFile)
	{
		auto certificateSignature = MakeObject<PKCS7>(certificateFile, u"Aspose2021");
		certificateSignature->set_Reason(u"Certified for form filling and signing");
		certificateSignature->set_ContactInfo(u"qa@example.com");
		certificateSignature->set_Location(u"New York, USA");
		certificateSignature->set_Authority(u"Aspose.PDF Example");

		auto pdfSignature = MakeObject<PdfFileSignature>();
		pdfSignature->BindPdf(inputFile);
		auto signature = MakeObject<DocMDPSignature>(certificateSignature, DocMDPAccessPermissions::FillingInForms);
		pdfSignature->Certify(1, u"Certified for form filling and signing", u"security@example.com", u"New York, USA", true,
			System::Drawing::Rectangle(10, 10, 200, 60), signature);
		pdfSignature->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_FileSignature
```
