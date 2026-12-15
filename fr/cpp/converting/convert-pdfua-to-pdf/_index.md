---
title: Supprimer les informations de conformité PDF/UA en C++
linktitle: Convertir PDF/UA en PDF
type: docs
weight: 130
url: /fr/cpp/convert-pdfua-to-pdf/
description: Supprimer les informations de conformité PDF/UA d’un document existant et enregistrer le résultat.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exporter PDF/UA en PDF à l’aide de C++
Abstract: Ouvrir un document PDF/UA, supprimer ses informations de conformité, puis l’enregistrer en PDF. Cette opération ne supprime pas en soi toutes les balises du document.
---

Supprimer les informations de conformité PDF/UA d’un document existant et enregistrer le résultat.

Configurez le Aspose.PDF for C++ avant d’exécuter ces fonctions. Fournissez un fichier d’entrée existant et un chemin de destination accessible en écriture ; créez d’abord tous les répertoires de sortie requis. Chaque fonction constitue un exemple autonome, et ses options ne sont pas héritées par les autres exemples.

## Supprimer les informations de conformité PDF/UA

Appelez RemovePdfUaCompliance() avant l’enregistrement. La suppression des informations de conformité ne supprime pas en soi toutes les balises du document.

1. Ouvrez le document d’entrée PDF/UA.
1. Appelez [Document::RemovePdfUaCompliance()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/removepdfuacompliance/).
1. Enregistrez le résultat sous forme de PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfUaToPdf(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	document->RemovePdfUaCompliance();
	document->Save(outputFile);
}
}
```

## Guides de conversion liés

- [PDF Conversion](/pdf/fr/cpp/converting/)
