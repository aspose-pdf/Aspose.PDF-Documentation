---
title: "使用 C++ 对 PDF 文件进行加密和解密"
linktitle: "加密和解密 PDF"
type: docs
weight: 10
url: /zh/cpp/set-privileges-encrypt-and-decrypt-pdf-file/
description: "使用 Aspose.PDF for C++ 设置 PDF 权限、加密或解密文档、更改密码，并测试提供的密码候选。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "管理 PDF 密码、加密和权限（C++）"
Abstract: "学习如何使用 Aspose.PDF for C++ 应用密码加密和文档权限。示例还包含移除加密、更改密码以及测试固定密码列表的操作。"
---

## 使用密码加密 PDF

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 选择 [Permissions](https://reference.aspose.com/pdf/cpp/aspose.pdf/permissions/)::ExtractContent 和 [CryptoAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/cryptoalgorithm/)::AESx128。
1. 使用示例用户和所有者密码调用 [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Permissions.h>
#include <Aspose.PDF.Cpp/Security/CryptoAlgorithm.h>

using namespace System;
using namespace Aspose::Pdf;

namespace SecuringAndSigningExamples {

	void EncryptPdfFile(System::String inputFile, System::String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);

		document->Encrypt(u"user", u"owner", Permissions::ExtractContent, CryptoAlgorithm::AESx128);
		document->Save(outputFile);
	}

} // namespace SecuringAndSigning
```

## 设置文档权限

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 从 [DocumentPrivilege](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/)::get_ForbidAll() 开始。
1. 启用 AllowScreenReaders。
1. 使用密码、权限、AESx128 和 false 作为 encryptMetadata 调用 [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Security/CryptoAlgorithm.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void SetPrivilegesOnExistingPdfFile(System::String inputFile, System::String outputFile)
{
    {
        auto document = MakeObject<Document>(inputFile);

        auto documentPrivilege = DocumentPrivilege::get_ForbidAll();
        documentPrivilege->set_AllowScreenReaders(true);
        document->Encrypt(u"user", u"owner", documentPrivilege, CryptoAlgorithm::AESx128, false);
        document->Save(outputFile);
    }
}

} // namespace SecuringAndSigning
```

## 解密一个 PDF

字面密码必须与输入的 PDF 匹配。显式 System::String 选择密码构造函数重载。

1. 使用封装在 System::String 中的示例密码打开 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 调用 [Decrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/decrypt/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;

namespace SecuringAndSigningExamples {

    void DecryptPdfFile(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile, String(u"password"));

        document->Decrypt();
        document->Save(outputFile);
    }

} //namespace SecuringAndSigning
```

## 更改用户和所有者密码

1. 使用现有所有者密码打开 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用旧的所有者密码以及新的用户和所有者密码调用 [ChangePasswords()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/changepasswords/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;

namespace SecuringAndSigningExamples {

    void ChangePassword(System::String inputFile, System::String outputFile)
    {

        auto document = MakeObject<Document>(inputFile, String(u"owner"));
        document->ChangePasswords(u"owner", u"newuser", u"newowner");
        document->Save(outputFile);
    }
} // namespace SecuringAndSigning
```

## 测试固定密码列表

本示例记录候选密码。其宽泛的异常处理器将捕获到的任何 System::Exception 都标记为错误密码，即使失败是由其他错误引起的。

1. 创建 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)，打印 IsEncrypted，并关闭外观对象。
1. 遍历提供的密码候选值。
1. 使用每个候选值尝试打开 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 当至少有一页可用时，打印成功密码和页数。
1. 捕获 System::Exception 并继续下一个候选值。

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

    void DetermineCorrectPasswordFromArray(System::String inputFile)
    {
        auto pdfFileInfo = MakeObject<PdfFileInfo>(inputFile);
        {
            std::cout << "File is password protected " << pdfFileInfo->get_IsEncrypted() << std::endl;

            pdfFileInfo->Close();
        }

        const String passwords[] = { u"test", u"test1", u"test2", u"test3", u"sample" };

        for (const auto& password : passwords) {
            try {
                auto document = MakeObject<Document>(inputFile, password);

                if (document->get_Pages()->get_Count() > 0) {
                    std::cout << "Password = " << password << " is correct" << std::endl;
                    std::cout << "Number of pages in document = " << document->get_Pages()->get_Count() << std::endl;
                    break;
                }
            }
            catch (const System::Exception&) {
                std::cout << "Password = " << password << " is not correct" << std::endl;
            }
        }
    }

} // namespace SecuringAndSigning
```

## PubSecEncryption 示例中的密码加密

尽管名称如此，此函数并不执行公钥加密。证书参数仅被打印出来；它们不用于加密或解密 PDF。

1. 使用元数据和文本页面创建 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用用户和所有者密码、PrintDocument 权限以及提供的算法调用 [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。
1. 用用户密码重新打开输出文件，并打印其元数据和提取的文本。
1. 调用 [Decrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/decrypt/) 并保存 pubsec_decrypted_out.pdf。
1. 打印证书文件名和示例密码。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocumentInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Permissions.h>
#include <Aspose.PDF.Cpp/Security/CertificateEncryptionOptions.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <iostream>
#include <system/collections/list.h>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace System::Collections::Generic;
using namespace System::Security::Cryptography::X509Certificates;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Security;
using namespace Aspose::Pdf::Text;

namespace SecuringAndSigningExamples {

void PubSecEncryption(CryptoAlgorithm cryptoAlgorithm, System::String publicCertificate, System::String inputPfx, System::String outputFile)
{
    const String pfxPassword = u"12345";
    auto publicCert = MakeObject<X509Certificate2>(System::IO::File::ReadAllBytes(publicCertificate));
    auto recipientCertificates = MakeObject<List<SharedPtr<X509Certificate2>>>();
    recipientCertificates->Add(publicCert);

    {
        auto document = MakeObject<Document>();

        document->get_Info()->set_Title(u"TestTitle");
        document->get_Info()->set_Author(u"TestAuthor");

        auto page = document->get_Pages()->Add();
        page->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Hello World!"));

        document->Encrypt(Permissions::PrintDocument, cryptoAlgorithm, recipientCertificates);
        document->Save(outputFile);
    }

    {
        auto certOptions = MakeObject<CertificateEncryptionOptions>(publicCertificate, inputPfx, pfxPassword);
        auto document = MakeObject<Document>(outputFile, certOptions);

        std::cout << document->get_Info()->get_Title() << std::endl;
        std::cout << document->get_Info()->get_Author() << std::endl;

        auto textAbsorber = MakeObject<TextAbsorber>();
        document->get_Pages()->idx_get(1)->Accept(textAbsorber);
        std::cout << textAbsorber->get_Text() << std::endl;

        document->Save(System::IO::Path::Combine(System::IO::Path::GetDirectoryName(outputFile), u"pubsec_decrypted_out.pdf"));
    }

    std::cout << "Used certificate files: "
              << System::IO::Path::GetFileName(publicCertificate)
              << ", " << System::IO::Path::GetFileName(inputPfx)
              << " with password " << pfxPassword << std::endl;
}

} // namespace SecuringAndSigningExamples
```
