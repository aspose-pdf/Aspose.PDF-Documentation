---
title: Criptografar e descriptografar PDF em C++
linktitle: Criptografar e descriptografar PDF
type: docs
weight: 70
url: /pt/cpp/protect-pdf-file/
description: Criptografar e descriptografar PDFs em C++, definir permissões, alterar senhas e verificar proteção por senha.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Gerenciar PDF Criptografia, Permissões e Senhas em C++
Abstract: Aprenda a criptografar e descriptografar arquivos PDF com Aspose.PDF for C++ e configurar permissões de documento. Os exemplos também alteram senhas de usuário e proprietário, inspecionam a criptografia e testam senhas candidatas.
---

Gerenciar criptografia e senhas do PDF por meio da API [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).

Uma senha de usuário é usada para abrir um documento protegido. Uma senha de proprietário controla o acesso às operações restritas. As constantes de senha de exemplo abaixo ilustram o uso da API; forneça seus próprios valores de senha para seus documentos.

## Criptografar um PDF com permissões restritas

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Proibir todas as operações com [DocumentPrivilege::get_ForbidAll()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/).
1. Habilitar o acesso por leitor de tela no objeto [DocumentPrivilege](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/).
1. Chame [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/) com senhas de usuário e proprietário, os privilégios e [CryptoAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/cryptoalgorithm/) definido para AESx128.
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Criptografar um PDF com todas as permissões permitidas

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Permitir todas as operações com [DocumentPrivilege::get_AllowAll()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/).
1. Chame [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/) com senhas de usuário e proprietário, os privilégios e [CryptoAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/cryptoalgorithm/) definidos como RC4x128.
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Descriptografar um PDF

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) usando sua senha de usuário.
1. Remova criptografia com [Decrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Salve o documento descriptografado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Alterar senhas de usuário e proprietário

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) usando a senha atual do proprietário.
1. Chame [ChangePasswords()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) com a senha atual do proprietário, a nova senha do usuário e a nova senha do proprietário.
1. Salve o resultado com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Verificar a criptografia e teste as senhas candidatas

1. Verifique se o arquivo está criptografado com [PdfFileInfo::get_IsEncrypted()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/get_isencrypted/).
1. Crie uma lista de senhas candidatas.
1. Para cada candidata, abra um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dentro do bloco try.
1. Leia a contagem de páginas com [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Relatar o candidato como correto se o documento contiver pelo menos uma página.
1. Capturar [InvalidPasswordException](https://reference.aspose.com/pdf/cpp/aspose.pdf/) e relatar um candidato incorreto.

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
