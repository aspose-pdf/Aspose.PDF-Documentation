---
title: C++ で PDF 署名情報を抽出する
linktitle: 署名情報の抽出
type: docs
weight: 40
url: /ja/cpp/extract-image-and-signature-information/
description: 署名アルゴリズムの詳細を読み取り、証明書または署名外観画像を抽出し、Aspose.PDF for C++ を使用して証明書抽出を確認します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF の署名詳細を読み取り、署名リソースをエクスポートする
Abstract: Aspose.PDF for C++ を使用して、PDF の署名フィールドから署名情報を検査し、リソースを抽出する方法を学びます。サンプルは利用可能な最初の証明書または外観画像を保存し、証明書抽出の成功チェックを別途示します。
---

## 署名アルゴリズム情報の出力

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ドキュメント用の[PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)ファサードを作成してください。
1. [GetSignaturesInfo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).を呼び出してください。
1. 各返却された情報オブジェクトに対して ToString() を出力してください。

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

## 署名フィールドから証明書の保存

フィールドが証明書を提供しない場合、この関数はファイルを作成せずに終了します。利用可能な結果のうち、最初のものだけを保存します。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) をサンプルの所有者パスワードで開いてください。
1. フォームフィールドを反復処理し、[SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) オブジェクトを選択してください。
1. [ExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) を呼び出し、null ストリームはスキップします。
1. 利用可能な最初の証明書ストリームを outputFile にコピーし、出力を閉じて返します。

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

## 証明書の抽出の確認

このサンプルは証明書ストリームを受け取りますが、ファイルには書き込みません。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) をサンプル所有者パスワードで開いてください。
1. ドキュメント用の[PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/)ファサードを作成してください。
1. 署名名を列挙してください。
1. 各署名名に対して[TryExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/)を呼び出してください。
1. 抽出が成功した場合にメッセージを表示してください。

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

## 署名の外観画像の保存

外観画像は視覚的署名リソースであり、暗号的有効性の証明ではありません。対応する画像ストリームが見つからない場合、ファイルは作成されません。

1. 入力の PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. フォームフィールドを反復処理し、[SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) オブジェクトを選択してください。
1. JPEG形式で [ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) を呼び出し、nullストリームをスキップします。
1. 最初に利用可能な画像ストリームを outputFile にコピーし、出力を閉じてから戻ります。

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
