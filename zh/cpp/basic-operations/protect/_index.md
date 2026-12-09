---
title: "使用 C++ 对 PDF 文件进行加密和解密"
linktitle: "加密和解密 PDF 文件"
type: docs
weight: 70
url: /zh/cpp/protect-pdf-file/
description: "在 C++ 中加密和解密 PDF，设置权限、更改密码并检查密码保护。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中管理 PDF 的加密、权限和密码"
Abstract: "学习如何使用 PDF 和 Aspose.PDF for C++ 对文件进行加密和解密，并配置文档权限。示例还涵盖更改用户和所有者密码、检查加密情况，以及测试候选密码。"
---

通过 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) API 管理 PDF 的加密和密码。

用户密码用于打开受保护的文档；所有者密码则控制对受限操作的访问。下面的示例密码常量展示了 API 的用法；请为您的文档提供您自己的密码值。

## 使用受限权限对 PDF 进行加密

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 禁止对 [DocumentPrivilege::get_ForbidAll()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/) 执行所有操作。
1. 在 [DocumentPrivilege](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/) 对象上启用屏幕阅读器访问权限。
1. 调用 [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/)，传入用户密码和所有者密码、权限设置，以及 [CryptoAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/cryptoalgorithm/) 设置为 AESx128。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Security/CryptoAlgorithm.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>

constexpr auto USER_PASSWORD = u"userpassword";
constexpr auto OWNER_PASSWORD = u"ownerpassword";

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void EncryptPassword(System::String path_infile, System::String path_outfile)
{
    const auto document = MakeObject<Document>(path_infile);

    auto documentPrivilege = DocumentPrivilege::get_ForbidAll();
    documentPrivilege->set_AllowScreenReaders(true);

    document->Encrypt(
        USER_PASSWORD,
        OWNER_PASSWORD,
        documentPrivilege,
        CryptoAlgorithm::AESx128,
        false);
    document->Save(path_outfile);
}
```

## 使用所有权限允许加密 PDF

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 允许对 [DocumentPrivilege::get_AllowAll()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/) 执行所有操作。
1. 调用 [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/)，使用用户密码与所有者密码、权限以及 [CryptoAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/cryptoalgorithm/)，并将其设置为 RC4x128。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Security/CryptoAlgorithm.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <Aspose.PDF.Cpp/Exceptions/InvalidPasswordException.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void EncryptPdfFile(String path_infile, String path_outfile) {
	const String USER_PASSWORD(u"userpassword");
	const String OWNER_PASSWORD(u"ownerpassword");

    const auto document = MakeObject<Document>(path_infile);
    document->Encrypt(
        USER_PASSWORD,
        OWNER_PASSWORD,
        DocumentPrivilege::get_AllowAll(),
        CryptoAlgorithm::RC4x128,
        false);
    document->Save(path_outfile);
}
```

## 解密一个 PDF

1. 使用用户密码将输入的 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 使用 [Decrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 移除加密。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存未加密的文档。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Security/CryptoAlgorithm.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>

constexpr auto USER_PASSWORD = u"userpassword";
constexpr auto OWNER_PASSWORD = u"ownerpassword";

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DecryptPdfFile(String path_infile, String path_outfile) {
    const auto document = MakeObject<Document>(path_infile, String(OWNER_PASSWORD));
    document->Decrypt();
    document->Save(path_outfile);
}
```

## 更改用户和所有者密码

1. 使用当前所有者密码，将输入文件 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 调用 [ChangePasswords()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，传入当前所有者密码、新用户密码和新所有者密码。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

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

## 检查加密状态并测试候选密码

1. 检查文件是否使用 [PdfFileInfo::get_IsEncrypted()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/get_isencrypted/) 进行了加密。
1. 创建候选密码列表。
1. 对于每个候选密码，在 try 块内打开一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/) 读取页数。
1. 若文档至少包含一页，则将该候选结果标记为正确。
1. 捕获 [InvalidPasswordException](https://reference.aspose.com/pdf/cpp/aspose.pdf/) 并报告错误的候选结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Security/CryptoAlgorithm.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <Aspose.PDF.Cpp/Exceptions/InvalidPasswordException.h>

constexpr auto USER_PASSWORD = u"userpassword";
constexpr auto OWNER_PASSWORD = u"ownerpassword";

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DetermineCorrectPasswordFromList(String path_infile) {
	const auto info = MakeObject<PdfFileInfo>(path_infile);

	std::cout << "File is password protected: " << info->get_IsEncrypted() << std::endl;

	auto passwords = MakeArray<String>({ u"test", u"test1", u"test2", USER_PASSWORD, OWNER_PASSWORD });
	for (auto& password : passwords) {
		try {
			const auto document = MakeObject<Document>(path_infile, password);

			int pageCount = document->get_Pages()->get_Count();
			if (pageCount > 0) {
				std::cout << "Password '" << password << "' is correct. Pages: " << pageCount << std::endl;
			}
		}
		catch (InvalidPasswordException ex) {
			std::cout << "Wrong password: " << password << std::endl;
		}
	}
}
```
