---
title: "Sign PDF Documents in C++"
linktitle: "Sign PDF Documents"
type: docs
weight: 10
url: /ja/cpp/pdf-signing/
description: "Sign PDF Documents in C++ with the PdfFileSignature facade in Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Sign PDF Documents with the PdfFileSignature Facade"
Abstract: "Set the certificate and sign page 1 with approval details and the visible flag set to false. Configure a PKCS7 certificate object and sign page 1 with the visible flag set to false."
---

本タスクには [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) を使用してください。以下の例では、元の C++ コードおよび API リファレンスの手順をそのまま保持しています。

## PDF を基本パラメータで署名します

証明書を設定し、承認詳細と表示フラグを false に設定してページ 1 を署名します。

1. [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) を作成してください。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) にバインドします。
1. [PdfFileSignature::SetCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/setcertificate/) を使用して署名証明書を設定してください。
1. デジタル署名を[PdfFileSignature::Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/)で適用してください。
1. 生成されたPDFを[PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)::`Save()`で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <drawing/rectangle.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSignature
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SignPdfWithBasicParameters(String inputFile, String certificateFile, String outputFile)
{
    auto pdfSignature = MakeObject<PdfFileSignature>();
    pdfSignature->BindPdf(inputFile);
    pdfSignature->SetCertificate(certificateFile, u"Aspose2021");
    pdfSignature->Sign(1, u"Document approval", u"qa@example.com", u"New York, USA", false,
                       System::Drawing::Rectangle(10, 10, 200, 60));
    pdfSignature->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileSignature
```

## 証明書オブジェクトでPDFに署名します

PKCS7証明書オブジェクトを設定し、表示フラグをfalseに設定してページ1に署名します。

1. 証明書を読み込み、[PKCS7](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7/)署名オブジェクトを設定してください。
1. [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)を作成してください。
1. は、PDF 入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) と結合してください。
1. [PdfFileSignature::Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/)を使用してデジタル署名を適用してください。
1. 結果のPDFを[PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)::`Save()`で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/PKCS7.h>
#include <drawing/rectangle.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSignature
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using PKCS7 = Aspose::Pdf::Forms::PKCS7;

void SignPdfWithCertificateObject(String inputFile, String certificateFile, String outputFile)
{
    auto certificateSignature = MakeObject<PKCS7>(certificateFile, u"Aspose2021");
    certificateSignature->set_Reason(u"Document approval");
    certificateSignature->set_ContactInfo(u"qa@example.com");
    certificateSignature->set_Location(u"New York, USA");
    certificateSignature->set_Authority(u"Aspose.PDF Example");

    auto pdfSignature = MakeObject<PdfFileSignature>();
    pdfSignature->BindPdf(inputFile);
    pdfSignature->Sign(1, false, System::Drawing::Rectangle(10, 10, 200, 60), certificateSignature);
    pdfSignature->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileSignature
```
