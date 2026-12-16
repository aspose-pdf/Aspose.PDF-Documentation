---
title: Cifrar y descifrar PDF archivos en C++
linktitle: Cifrar y Descifrar PDF
type: docs
weight: 10
url: /es/cpp/set-privileges-encrypt-and-decrypt-pdf-file/
description: Establecer permisos de PDF, cifrar o descifrar documentos, cambiar contraseñas y probar candidatos de contraseña suministrados usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Administrar contraseñas, cifrado y permisos de PDF en C++
Abstract: Aprende a aplicar el cifrado de contraseñas y los privilegios de documento con Aspose.PDF for C++. Los ejemplos también eliminan el cifrado, cambian contraseñas y prueban una lista fija de contraseñas candidatas.
---

## Cifrar un PDF con contraseñas

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Seleccione [Permissions](https://reference.aspose.com/pdf/cpp/aspose.pdf/permissions/)::ExtractContent y [CryptoAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/cryptoalgorithm/)::AESx128.
1. Llame [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/) con las contraseñas de muestra de usuario y propietario.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Establecer privilegios del documento

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Comienza con [DocumentPrivilege](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/)::get_ForbidAll().
1. Activar AllowScreenReaders.
1. Llame a [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/) con las contraseñas, privilegios, AESx128 y false para encryptMetadata.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Descifrar un PDF

La contraseña literal debe coincidir con la entrada PDF. El System::String explícito selecciona la sobrecarga del constructor de contraseña.

1. Abra el [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) usando la contraseña de muestra envuelta en System::String.
1. Llame [Decrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/decrypt/).
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Cambiar contraseñas del usuario y del propietario

1. Abra el [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) con la contraseña de propietario existente.
1. Llame a [ChangePasswords()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/changepasswords/) con la contraseña antigua del propietario y las nuevas contraseñas de usuario y propietario.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Probar una lista fija de contraseñas

Este ejemplo registra contraseñas candidatas. Su amplio manejador de excepciones etiqueta cada System::Exception capturada como una contraseña incorrecta, incluso cuando otro error causó la falla.

1. Cree [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/), print IsEncrypted, y cerrar la fachada.
1. Iterar a través de los candidatos de contraseña suministrados.
1. Intente abrir el [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) con cada candidato.
1. Imprima la contraseña correcta y el recuento de páginas cuando haya al menos una página disponible.
1. Captura System::Exception y continúa con el siguiente candidato.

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

## Cifrado de contraseña en el ejemplo PubSecEncryption

A pesar de su nombre, esta función no realiza cifrado de clave pública. Los parámetros del certificado solo se imprimen; no se usan para cifrar o descifrar el PDF.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) con metadatos y una página de texto.
1. Llame a [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/) con contraseñas de usuario y propietario, permisos de PrintDocument y el algoritmo suministrado.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Reabra la salida con la contraseña del usuario y muestre sus metadatos y el texto extraído.
1. Llame a [Decrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/decrypt/) y guarde pubsec_decrypted_out.pdf.
1. Imprima los nombres de archivo del certificado y la contraseña de muestra.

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
