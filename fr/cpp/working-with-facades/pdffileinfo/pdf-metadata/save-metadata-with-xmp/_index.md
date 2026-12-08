---
title: Enregistrer les métadonnées avec XMP en C++
linktitle: Enregistrer les métadonnées avec XMP
type: docs
weight: 30
url: /fr/cpp/save-metadata-with-xmp/
description: Enregistrer les métadonnées avec XMP en C++ à l’aide du PdfFileInfo dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Enregistrer les métadonnées avec XMP à l’aide du PdfFileInfo
Abstract: Définir le sujet, le titre, les mots-clés et le créateur, puis enregistrer les informations mises à jour sur le document avec XMP.
---

Utiliser [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) pour cette tâche. Les exemples ci-dessous conservent le code C++ et les étapes de référence de l’API originaux.

## Enregistrer les informations avec XMP

Définir le sujet, le titre, les mots-clés et le créateur, puis enregistrer les informations mises à jour sur le document avec XMP.

1. Créez [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) à partir du chemin d’accès PDF fourni.
1. Définissez le sujet via [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) en utilisant les valeurs d’exemple.
1. Définissez le titre via [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) en utilisant les valeurs d’exemple.
1. Définissez les mots-clés via [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) en utilisant les valeurs d’exemple.
1. Définissez le créateur via [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) en utilisant les valeurs d’exemple.
1. Enregistrez les informations du document et XMP avec [PdfFileInfo::SaveNewInfoWithXmp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/savenewinfowithxmp/).
1. Fermez la facade avec [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void SaveInfoWithXmp(String inputFile, String outputFile)
	{
		auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
		pdfInfo->set_Subject(u"Aspose PDF for C++");
		pdfInfo->set_Title(u"Aspose PDF for C++");
		pdfInfo->set_Keywords(u"Aspose, PDF, C++");
		pdfInfo->set_Creator(u"Aspose Team");
		pdfInfo->SaveNewInfoWithXmp(outputFile);
		pdfInfo->Close();
	}
}
```
