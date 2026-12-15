---
title: "Шифрование и расшифровка файлов PDF на C++"
linktitle: "Шифрование и расшифровка файлов PDF"
type: docs
weight: 70
url: /ru/cpp/protect-pdf-file/
description: "Шифрование и расшифровка PDF-файлов на C++, настройка разрешений, изменение паролей и проверка защиты паролем."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Управление шифрованием PDF, разрешениями и паролями в C++"
Abstract: "Узнайте, как шифровать и расшифровывать файлы PDF с помощью Aspose.PDF for C++ и настраивать разрешения документа. Примеры также демонстрируют изменение пользовательских и владельческих паролей, проверку шифрования и тестирование возможных паролей."
---

Управление шифрованием и паролями PDF через API [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).

Пароль пользователя используется для открытия защищенного документа. Пароль владельца управляет доступом к ограниченному функционалу. Константы примеров паролей, приведенные ниже, иллюстрируют использование API; укажите собственные значения паролей для ваших документов.

## Шифрование PDF с ограниченными разрешениями

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Запретите все операции с объектом [DocumentPrivilege::get_ForbidAll()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/).
1. Включите доступ для средств чтения экрана для объекта [DocumentPrivilege](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/).
1. Вызовите [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/) с паролями пользователя и владельца, привилегиями и [CryptoAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/cryptoalgorithm/), установленными на AESx128.
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Шифрование PDF со всеми разрешенными разрешениями

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Разрешите все операции с [DocumentPrivilege::get_AllowAll()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/).
1. Вызовите [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/) с паролями пользователя и владельца, привилегиями и [CryptoAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/cryptoalgorithm/), установленными на RC4x128.
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Расшифровка PDF

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с использованием пароля пользователя.
1. Удалите шифрование с [Decrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Сохраните незашифрованный документ с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Изменение паролей пользователя и владельца

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с использованием текущего пароля владельца.
1. Вызовите [ChangePasswords()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с текущим паролем владельца, новым паролем пользователя и новым паролем владельца.
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Проверка шифрования и заданных паролей

1. Проверьте, зашифрован ли файл с помощью [PdfFileInfo::get_IsEncrypted()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/get_isencrypted/).
1. Создайте список кандидатских паролей.
1. Для каждого кандидата откройте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) внутри блока try.
1. Считайте количество страниц с помощью [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Если документ содержит хотя бы одну страницу, отметьте кандидата как верный.
1. Перехватите [InvalidPasswordException](https://reference.aspose.com/pdf/cpp/aspose.pdf/) и сообщите о неверном кандидате.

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
