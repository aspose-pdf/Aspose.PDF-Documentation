---
title: "使用本地证书和智能卡在 C++ 中签署 PDF"
linktitle: "本地证书和智能卡"
type: docs
weight: 50
url: /zh/cpp/sign-pdf-document-from-smart-card/
description: "查阅提供的本地证书辅助程序，以及 Aspose.PDF for C++ 中签名字段和智能卡示例的无签名回退行为。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "将证书选择功能集成到 PDF 的 C++ 签名示例中。"
Abstract: "在 Aspose.PDF for C++ 中，审查示例如何通过 ExternalSignature 使用选定的证书。提供的证书选择辅助函数返回 nullptr，因此示例会采取其未签名的备用路径，直到实现证书选择为止。"
---

## 证书选择占位符

这是一个占位符，而不是读取证书存储或与智能卡通信的实现。

1. 检查 SecuringAndSigning 命名空间中的 GetLocalCertificate()。
1. 注意该辅助函数返回 nullptr。
1. 在依赖示例签名 PDF 之前，请提供特定于应用程序的证书选择实现。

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

## 创建带证书回退的签名字段

尽管其函数名称暗示提取现有签名信息，但此示例实际创建的是签名字段。使用提供的辅助函数，它会保存一个未签名的字段。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 使用 Aspose::Pdf::Rectangle 在第 1 页创建一个 [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/)。
1. 调用 GetLocalCertificate()。
1. 当未返回证书时，添加未签名字段，保存 PDF 并返回。
1. 当有可用证书时，创建一个 [ExternalSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/externalsignature/) 并配置其属性。
1. 命名并添加该字段，调用其 [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) 方法，并保存 PDF。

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

## 带有无签名回退的智能卡示例

提供的代码未选择或访问智能卡。在期望签名输出之前，实现证书选择并使其私钥提供者可用。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 为文档创建一个 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) 门面。
1. 调用 GetLocalCertificate()。
1. 当辅助程序返回 nullptr 时，打印消息，保存一个无签名的 PDF，并返回。
1. 当证书可用时，创建 [ExternalSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/externalsignature/)。
1. 设置 PNG 签名外观，调用 [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/)，并通过 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) 保存。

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
