---
title: C++ でローカル証明書とスマートカードを使用して PDF に署名する
linktitle: ローカル証明書とスマートカード
type: docs
weight: 50
url: /ja/cpp/sign-pdf-document-from-smart-card/
description: Aspose.PDF for C++ における提供されたローカル証明書ヘルパーと、署名フィールドおよびスマートカードのサンプルの未署名フォールバック動作を確認してください。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ の PDF 署名サンプルに証明書選択を統合する
Abstract: Aspose.PDF for C++ において、サンプルが ExternalSignature を通じて選択された証明書をどのように使用するかを確認してください。提供された証明書選択ヘルパーは nullptr を返すため、証明書選択が実装されるまでサンプルは未署名のフォールバックパスを取ります。
---

## 証明書選択プレースホルダー

これはプレースホルダーであり、証明書ストアを読み取ったりスマートカードと通信する実装ではありません。

1. SecuringAndSigning 名前空間内の GetLocalCertificate() を確認してください。
1. ヘルパーが nullptr を返すことを確認してください。
1. 依存する例が PDF の署名を期待する前に、アプリケーション固有の証明書選択実装を提供してください。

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

## 証明書のフォールバックを用いて署名フィールドを作成

関数名とは異なり、このサンプルは既存の署名情報を抽出するのではなく、署名フィールドを作成します。 supplied ヘルパーを用いて、署名されていないフィールドを保存します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. Aspose::Pdf::Rectangle を使用して、ページ 1 に [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) を作成してください。
1. GetLocalCertificate() を呼び出してください。
1. 証明書が返されない場合、未署名フィールドを追加し、PDF を保存して終了する。
1. 証明書が利用可能な場合、[ExternalSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/externalsignature/) を作成し、そのプロパティを設定する。
1. フィールドに名前を付けて追加し、その [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) メソッドを呼び出し、PDF を保存する。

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

## 未署名フォールバック付きスマートカード例

提供されたコードはスマートカードを選択したりアクセスしたりしません。署名された出力を期待する前に、証明書の選択を実装し、そのプライベートキー・プロバイダーを利用可能にしてください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ドキュメントのために [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) ファサードを作成してください。
1. GetLocalCertificate() を呼び出してください。
1. ヘルパーが nullptr を返したとき、メッセージを表示し、未署名の PDF を保存して、戻ります。
1. 証明書が利用可能になったら、[ExternalSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/externalsignature/). を作成する
1. PNG署名の表示を設定し、[Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/), を呼び出し、[PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/). を通じて保存してください。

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
