---
title: Importation des données XML en C++
linktitle: Importation des données XML
type: docs
weight: 40
url: /fr/cpp/import-xml-data/
description: Importation des données XML en C++ à l’aide de la facade Form dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Importation des données XML avec la facade Form
Abstract: Lire les données XML à partir du fichier de données et les importer dans le formulaire lié.
---

Utilisez [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pour cette tâche. Les exemples ci-dessous conservent le code C++ et les étapes de la documentation de référence d’API originaux.

## Importer XML

Lire les données XML à partir du fichier de données et les importer dans le formulaire lié.

1. Créez [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Liez l'entrée PDF avec [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Importez les données XML avec [Form::ImportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/importxml/).
1. Enregistrez le PDF résultant avec [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void ImportXml(String inputFile, String dataFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto inputStream = System::IO::File::OpenRead(dataFile);

    form->Facade::BindPdf(inputFile);
    form->ImportXml(inputStream);
    form->Save(outputFile);
}
}
```
