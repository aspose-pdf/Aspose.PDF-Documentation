---
title: Convertir PDF/A en PDF standard en C++
linktitle: Convertir PDF/A en PDF
type: docs
weight: 120
url: /fr/cpp/convert-pdfa-to-pdf/
description: Supprimer les informations de conformité PDF/A et enregistrer un document PDF standard en C++ à l’aide de Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Supprimer les informations de conformité PDF/A et enregistrer des PDF standards en C++
Abstract: Découvrez comment ouvrir un document PDF/A existant et supprimer ses informations de conformité à l’aide d’Aspose.PDF for C++++. L’exemple utilise l’API Document pour enregistrer le résultat en tant que PDF standard.
---

Utiliser Aspose.PDF for C++ afin de supprimer les informations de conformité PDF/A d’un document PDF/A existant et d’enregistrer le résultat en tant que PDF standard. L’exemple suivant utilise l’API Document plutôt qu’une option de chargement spécifique au format.

## Supprimer les informations de conformité PDF/A

Ouvrir un document PDF/A et supprimer ses informations de conformité PDF/A avant d’enregistrer.

Cette opération supprime les informations de conformité PDF/A. Elle ne convertit pas le document vers une autre norme PDF d’archivage.

1. Ouvrez le fichier PDF/A d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Appelez [RemovePdfaCompliance()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/removepdfacompliance/).
1. Enregistrez le fichier de sortie avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertPDFAtoPDF(String path_infile, String path_outfile)
	{
		auto document = MakeObject<Document>(path_infile);
		// Remove PDF/A compliance information
		document->RemovePdfaCompliance();
		// Save updated document
		document->Save(path_outfile);
	}
}
```
