---
title: Définir les métadonnées PDF en C++
linktitle: Définir les métadonnées PDF
type: docs
weight: 50
url: /fr/cpp/set-pdf-metadata/
description: Définir les métadonnées PDF en C++ avec le façade PdfFileInfo dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Définir les métadonnées PDF avec le façade PdfFileInfo
Abstract: Définir les informations standard du document et la valeur personnalisée CustomKey.
---

Utiliser [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) pour cette tâche. Les exemples ci-dessous conservent le code C++ et les étapes de la documentation de référence de l’API d’origine.

## Définir les métadonnées PDF

Définir les informations standard du document et la valeur personnalisée CustomKey.

1. Créez [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) avec le chemin d'accès PDF d'entrée.
1. Définissez le sujet via [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) en utilisant les valeurs d'exemple.
1. Définissez le titre via [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) en utilisant les valeurs d'exemple.
1. Définissez les mots-clés via [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) en utilisant les valeurs d'exemple.
1. Définissez le créateur via [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) en utilisant les valeurs d'exemple.
1. Définissez des métadonnées personnalisées avec [PdfFileInfo::SetMetaInfo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/setmetainfo/).
1. Enregistrez le PDF résultant avec [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Save()`.
1. Fermez la facade avec [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SetPdfMetadata(String inputFile, String outputFile)
{
    auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
    pdfInfo->set_Subject(u"Aspose PDF for C++");
    pdfInfo->set_Title(u"Aspose PDF for C++");
    pdfInfo->set_Keywords(u"Aspose, PDF, C++");
    pdfInfo->set_Creator(u"Aspose Team");
    pdfInfo->SetMetaInfo(u"CustomKey", u"CustomValue");
    pdfInfo->Save(outputFile);
    pdfInfo->Close();
}
}
```
