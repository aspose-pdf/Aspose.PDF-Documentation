---
title: Importation des données FDF en C++
linktitle: Importation des données FDF
type: docs
weight: 10
url: /fr/cpp/import-fdf-data/
description: Importation des données FDF en C++ à l’aide de la facade Form dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Importation des données FDF avec la facade Form
Abstract: Lecture des données FDF à partir de dataFile et importation dans le formulaire lié.
---

Utilisez [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pour cette tâche. Les exemples ci-dessous conservent le code C++ d’origine et les étapes de référence de l’API.

## Importer FDF

Lecture des données FDF à partir de dataFile et importation dans le formulaire lié.

1. Créez [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Importez les données FDF avec [Form::ImportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/importfdf/).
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

void ImportFdf(String inputFile, String dataFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto inputStream = System::IO::File::OpenRead(dataFile);

    form->Facade::BindPdf(inputFile);
    form->ImportFdf(inputStream);
    form->Save(outputFile);
}
}
```
