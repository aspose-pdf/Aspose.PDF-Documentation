---
title: Licence et évaluation
linktitle: Licence et limitations
type: docs
weight: 50
url: /fr/cpp/licensing/
description: Évaluez Aspose.PDF for C++, comprenez les restrictions d’évaluation et appliquez une licence à partir d’un fichier ou d’un flux.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Appliquer une licence à Aspose.PDF for C++
Abstract: Évaluez la bibliothèque avec les restrictions documentées pour l’essai ou appliquez une licence avant le traitement des documents. Les exemples montrent comment charger une licence à partir d’un chemin de fichier explicite ou d’un flux lisible.
---

Aspose.PDF for C++ peut être évalué avant l’achat. La documentation d’évaluation décrit une sortie marquée d’un filigrane et une limite de quatre éléments traités par collection.

Demander une [ licence temporaire ](https://purchase.aspose.com/temporary-license/) lorsque vous devez évaluer le produit sans ces restrictions. Voir [ les tarifs et options d’achat ](https://purchase.aspose.com/pricing/pdf/cpp/) pour la licence commerciale.

## Appliquer une licence à partir d’un fichier

1. Créez un objet [License](https://reference.aspose.com/pdf/cpp/aspose.pdf/license/).
1. Appelez [SetLicense()](https://reference.aspose.com/pdf/cpp/aspose.pdf/license/setlicense/) en fournissant le chemin d’accès à la licence avant le traitement des fichiers PDF.

```cpp
#include <Aspose.PDF.Cpp/License.h>
#include <system/string.h>

void ApplyLicense(System::String licenseFile)
{
    auto license = System::MakeObject<Aspose::Pdf::License>();
    license->SetLicense(licenseFile);
}
```

## Appliquer une licence à partir d’un flux

Ouvrir le fichier de licence en tant que flux lisible, puis le transmettre à SetLicense().

```cpp
#include <Aspose.PDF.Cpp/License.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

void ApplyLicenseFromStream(System::String licenseFile)
{
    auto stream = System::IO::File::OpenRead(licenseFile);
    auto license = System::MakeObject<Aspose::Pdf::License>();
    license->SetLicense(stream);
    stream->Close();
}
```

Utilisez un chemin explicite pour éviter de dépendre de la recherche du répertoire de travail. Utilisez la même initialisation pour une licence achetée ou temporaire.
