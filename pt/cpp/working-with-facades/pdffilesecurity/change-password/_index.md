---
title: Alterar Senha do Arquivo PDF em C++
linktitle: Alterar Senha do Arquivo PDF
type: docs
weight: 10
url: /pt/cpp/change-password/
description: Alterar Senha do Arquivo PDF em C++ com a PdfFileSecurity usando Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Alterar Senha do Arquivo PDF com a Facade PdfFileSecurity
Abstract: Alterar ambas as senhas usando a senha do proprietário existente e redefinir os privilégios para impressão apenas com tamanho de chave x128. Alterar as senhas de usuário e proprietário usando a senha do proprietário existente. Verifique TryChangePassword e salve apenas quando ela retornar true; caso contrário, imprima um diagnóstico.
---

Use [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/) para esta tarefa. Os exemplos abaixo mantêm o código original em C++ e os passos da Referência da API.

## Alterar senha e redefinir segurança

Alterar ambas as senhas usando a senha de proprietário existente e redefinir permissões para impressão apenas com tamanho de chave x128.

1. Configure as sinalizações de permissão com [DocumentPrivilege](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/).
1. Crie [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/).
1. Vincule a entrada do PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Alterar senhas e configurações de segurança com [PdfFileSecurity::ChangePassword()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/changepassword/).
1. Salve o PDF resultante com [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Save()`.
1. Feche a fachada com [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Close()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/KeySize.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSecurity.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSecurity
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ChangePasswordAndResetSecurity(String inputFile, String outputFile)
{
    auto fileSecurity = MakeObject<PdfFileSecurity>();
    fileSecurity->BindPdf(inputFile);
    auto privilege = DocumentPrivilege::get_ForbidAll();
    privilege->set_AllowPrint(true);
    fileSecurity->ChangePassword(u"owner_password", u"new_user_password", u"new_owner_password", privilege,
                                 KeySize::x128);
    fileSecurity->Save(outputFile);
    fileSecurity->Close();
}
} // namespace Facades::Examples::PDF_FileSecurity
```

## Alterar a senha do usuário e do proprietário

Alterar as senhas do usuário e do proprietário usando a senha existente do proprietário.

1. Crie [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/).
1. Vincule a entrada do PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Alterar senhas e configurações de segurança com [PdfFileSecurity::ChangePassword()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/changepassword/).
1. Salve o PDF resultante com [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Save()`.
1. Feche a fachada com [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Close()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSecurity.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSecurity
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ChangeUserAndOwnerPassword(String inputFile, String outputFile)
{
    auto fileSecurity = MakeObject<PdfFileSecurity>();
    fileSecurity->BindPdf(inputFile);
    fileSecurity->ChangePassword(u"owner_password", u"new_user_password", u"new_owner_password");
    fileSecurity->Save(outputFile);
    fileSecurity->Close();
}
} // namespace Facades::Examples::PDF_FileSecurity
```

## Tentar alterar a senha sem exceção

Verificar TryChangePassword e salvar apenas quando ela retornar true; caso contrário, exibir uma diagnostic.

1. Crie [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/).
1. Ligar a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Tentar a alteração de senha e verificar o resultado de [PdfFileSecurity::TryChangePassword()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/trychangepassword/).
1. Salve o PDF com [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Save()` somente após a operação ser bem-sucedida.
1. Feche a fachada com [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Close()`.
1. Imprima os resultados ou mensagens de diagnóstico apresentados no exemplo.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSecurity.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSecurity
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void TryChangePasswordWithoutException(String inputFile, String outputFile)
{
    auto fileSecurity = MakeObject<PdfFileSecurity>();
    fileSecurity->BindPdf(inputFile);
    if (fileSecurity->TryChangePassword(u"owner_password", u"new_user_password", u"new_owner_password"))
    {
        fileSecurity->Save(outputFile);
    }
    else
    {
        std::cout << "Password change failed. Check owner password or document security." << std::endl;
    }
    fileSecurity->Close();
}
} // namespace Facades::Examples::PDF_FileSecurity
```
