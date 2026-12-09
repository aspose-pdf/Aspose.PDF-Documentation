---
title: "用 C++ 提取 PDF 的签名信息"
linktitle: "提取签名信息"
type: docs
weight: 40
url: /zh/cpp/extract-image-and-signature-information/
description: "读取签名算法详情，提取证书或签名外观图像，并使用 Aspose.PDF for C++ 检查证书提取。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "读取 PDF 签名详情，并在 C++ 中导出签名资源。"
Abstract: "学习如何检查签名信息并使用 Aspose.PDF for C++ 从 PDF 签名字段中提取资源。示例会保存第一个可用的证书或外观图像，并显示独立的证书提取成功检查。"
---

## 打印签名算法信息

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 为文档创建一个 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) 门面。
1. 调用 [GetSignaturesInfo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)。
1. 打印每个返回信息对象的 ToString()。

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

## 从签名字段保存证书

如果没有字段提供证书，该功能可以在不创建文件的情况下完成。仅保存第一个可用的结果。

1. 使用示例所有者密码打开 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 遍历表单字段并选择 [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) 对象。
1. 调用 [ExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) 并跳过空流。
1. 将第一个可用的证书流复制到 outputFile，关闭输出并返回。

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

## 检查证书提取

该示例接收证书流，但不将其写入文件。

1. 使用示例所有者密码打开 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 为文档创建一个 [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) 门面。
1. 枚举签名名称。
1. 对每个名称调用 [TryExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/)。
1. 提取成功时打印消息。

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

## 保存签名外观图像

外观图像是一种视觉签名资源，而非加密有效性的证明。当未找到匹配的图像流时，不会创建任何文件。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 遍历表单字段并选择 [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) 对象。
1. 以 JPEG 格式调用 [ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) 并跳过空流。
1. 将第一个可用的图像流复制到 outputFile，关闭输出并返回。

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
