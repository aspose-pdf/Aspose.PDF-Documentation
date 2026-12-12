---
title: Export vers XML en C++
linktitle: Export vers XML
type: docs
weight: 40
url: /fr/cpp/export-to-xml/
description: Export vers XML en C++ avec la facade Form dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Export vers XML avec la facade Form
Abstract: Export des données de formulaire liées vers un flux de sortie XML.
---

Utilisez [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pour cette tâche. Les exemples ci-dessous conservent le code C++ d’origine et les étapes de la référence API.

## Exporter XML

Export des données de formulaire liées vers un flux de sortie XML.

1. Créez [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Écrivez les données XML à l’aide de [Form::ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/exportxml/).
1. Utilisez le flux de sortie comme fichier de données exporté.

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

void ExportXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto outputStream = System::IO::File::Create(outputFile);

    form->Facade::BindPdf(inputFile);
    form->ExportXml(outputStream);
}
}
```
