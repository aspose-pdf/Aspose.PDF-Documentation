---
title: C++ 中的 PDF 认证
linktitle: PDF 认证
type: docs
weight: 30
url: /zh/cpp/pdf-certification/
description: 在 C++ 中使用 Aspose.PDF 的 PdfFileSignature 外观进行 PDF 认证。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 PdfFileSignature 外观进行 PDF 认证
Abstract: 创建 PKCS7 签名并对第 1 页进行认证，使用 FillingInForms 修改权限并显示可见签名。
---

在此任务中使用 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)。以下示例保留原始 C++ 代码和 API 参考步骤。

## 使用 mdp 签名对 PDF 进行认证

创建 PKCS7 签名并对第 1 页进行认证，使用 FillingInForms 修改权限并显示可见签名。

1. 加载证书并配置一个 [PKCS7](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7/) 签名对象。
1. 使用 [DocMDPSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/docmdpsignature/) 设置认证权限。
1. 创建 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)。
1. 将 PDF 输入绑定至 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfFileSignature::Certify()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/certify/) 应用认证签名。
1. 使用 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)::`Save()`. 保存生成的 PDF。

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
