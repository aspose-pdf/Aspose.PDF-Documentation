---
title: Décrypter le fichier PDF en C++
linktitle: Décrypter le fichier PDF
type: docs
weight: 20
url: /fr/cpp/decrypt-pdf-file/
description: Décrypter le fichier PDF en C++ à l’aide de la facade PdfFileSecurity dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Décrypter le fichier PDF à l’aide de la facade PdfFileSecurity
Abstract: Décrypter le PDF à l’aide du mot de passe propriétaire et enregistrer le résultat. Vérifier TryDecryptFile et n’enregistrer que si celui-ci retourne true ; sinon, afficher un diagnostic.
---

Utiliser [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/) pour cette tâche. Les exemples ci-dessous conservent le code C++ original et les étapes de référence de l’API.

## Décrypter PDF avec le mot de passe du propriétaire

Décrypter le PDF à l'aide du mot de passe du propriétaire et enregistrer le résultat.

1. Créez [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/).
1. Liez l'entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Décrypter le PDF lié à l'aide de [PdfFileSecurity::MfDecryptFile()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/mfdecryptfile/).
1. Enregistrez le PDF résultant avec [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Save()`.
1. Fermez la façade avec [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Close()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSecurity.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSecurity
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DecryptPdfWithOwnerPassword(String inputFile, String outputFile)
{
    auto fileSecurity = MakeObject<PdfFileSecurity>();
    fileSecurity->BindPdf(inputFile);
    fileSecurity->MfDecryptFile(u"owner_password");
    fileSecurity->Save(outputFile);
    fileSecurity->Close();
}
}
```

## Essayez de décrypter PDF sans exception

Vérifiez TryDecryptFile et enregistrez uniquement si la valeur renvoyée est true ; sinon, affichez un diagnostic.

1. Créez [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/).
1. Lie l’entrée PDF avec [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Tentez le décryptage et vérifiez le résultat de [PdfFileSecurity::TryDecryptFile()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/trydecryptfile/).
1. Sauvegarder le PDF avec [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Save()` uniquement après que l’opération réussisse.
1. Fermez la façade avec [PdfFileSecurity](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesecurity/)::`Close()`.
1. Imprimez les résultats ou les messages diagnostiques affichés dans l’exemple.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileSecurity.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_FileSecurity
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void TryDecryptPdfWithoutException(String inputFile, String outputFile)
{
    auto fileSecurity = MakeObject<PdfFileSecurity>();
    fileSecurity->BindPdf(inputFile);
    if (fileSecurity->TryDecryptFile(u"owner_password"))
    {
        fileSecurity->Save(outputFile);
    }
    else
    {
        std::cout << "Decryption failed. Check password or document security." << std::endl;
    }
    fileSecurity->Close();
}
}
```
