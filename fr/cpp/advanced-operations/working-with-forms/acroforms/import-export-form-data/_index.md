---
title: Importation et exportation des données de formulaire PDF en C++
linktitle: Importation et exportation de données de formulaire
type: docs
weight: 40
url: /fr/cpp/import-export-form-data/
description: Exportation et importation des données de formulaire PDF dans les formats FDF, XFDF et XML à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Échange de données AcroForm via FDF, XFDF et XML en C++
Abstract: Découvrez comment déplacer les données de champ entre des documents PDF et des fichiers de données externes à l’aide d’Aspose.PDF for C++++. Les exemples exportent trois formats et importent les fichiers de données correspondants avant d’enregistrer le PDF mis à jour.
---

## Exporter les données du formulaire vers FDF

1. Créez une facade [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pour l’PDF d’entrée.
1. Créez un flux de sortie inscriptible.
1. Appelez [ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) sur [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) avec le flux.
1. Fermez le flux et la façade.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>

using namespace System;

void ExportDataToFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportFdf(stream);
    stream->Close();
    form->Close();
}
```

## Exporter les données de formulaire vers XFDF

1. Créez une façade [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pour l’entrée PDF.
1. Créez un flux de sortie inscriptible.
1. Appelez [ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) sur [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) avec le flux.
1. Fermez le flux et la façade.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExportDataToXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportXfdf(stream);
    stream->Close();
    form->Close();
}
```

## Exporter les données du formulaire vers XML

1. Créez une façade [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pour l’PDF d’entrée.
1. Créez un flux de sortie inscriptible.
1. Appelez [ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) sur [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) avec le flux.
1. Fermez le flux et la façade.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExportDataToXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportXml(stream);
    stream->Close();
    form->Close();
}
```

## Importer les données du formulaire à partir de FDF

Le fichier de données est résolu par rapport à outputFile, et non pas par rapport à inputFile.

1. Créez une facade [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pour l’entrée PDF.
1. Ouvrez StudentInfoFormElectronic.fdf à partir du répertoire de sortie PDF.
1. Appelez [ImportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) sur [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) avec le flux.
1. Enregistrez le PDF modifié dans le fichier outputFile.
1. Fermez le flux d’entrée et la façade.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.fdf"));
    form->ImportFdf(stream);
    form->Save(outputFile);
    stream->Close();
    form->Close();
}
```

## Importer des données de formulaire à partir de XFDF

Le fichier de données est résolu par rapport à outputFile, et non pas par rapport à inputFile.

1. Créez une facade [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pour l’PDF d’entrée.
1. Ouvrez StudentInfoFormElectronic.xfdf à partir du répertoire PDF de sortie.
1. Appelez [ImportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) sur [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) avec le flux.
1. Enregistrez le PDF modifié dans le fichier outputFile.
1. Fermez le flux d’entrée et la façade.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.xfdf"));
    form->ImportXfdf(stream);
    form->Save(outputFile);
    stream->Close();
    form->Close();
}
```

## Importer des données de formulaire à partir de XML

L'exemple de XML ferme le flux et la facade après succès et lorsqu’une exception System::Exception est capturée, puis relance l’exception.

1. Créez une façade [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pour l’entrée PDF.
1. Ouvrez StudentInfoFormElectronic.xml à partir du répertoire de sortie PDF.
1. Appelez [ImportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) sur [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) avec le flux.
1. Enregistrez le PDF modifié dans le fichier outputFile.
1. Fermez le flux d’entrée et la façade.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.xml"));

    const auto cleanup = [&]() {
        stream->Close();
        form->Close();
    };

    try {
        form->ImportXml(stream);
        form->Save(outputFile);
    }
    catch (const System::Exception&) {
        cleanup();
        throw;
    }

    cleanup();
}
```
