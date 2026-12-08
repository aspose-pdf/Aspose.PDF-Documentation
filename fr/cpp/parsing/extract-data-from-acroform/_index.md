---
title: Extraire les données de AcroForm en C++
linktitle: Extraire les données d’un AcroForm
type: docs
weight: 50
url: /fr/cpp/extract-data-from-acroform/
description: Lire les champs de formulaire PDF et exporter les valeurs vers XML, FDF, XFDF ou un fichier de type JSON à l’aide de Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Lire et exporter les valeurs des champs de formulaire PDF en C++
Abstract: Découvrez comment lire les noms et les valeurs des champs AcroForm à l’aide de Aspose.PDF for C++. Les exemples exportent les données du formulaire vers XML, FDF et XFDF, et écrivent les valeurs des champs dans un fichier de type JSON.
---

Lire les champs de formulaire PDF et exporter les valeurs vers XML, FDF, XFDF ou un fichier de type JSON à l’aide de Aspose.PDF for C++.

## Lire les noms et valeurs des champs

Imprimer le nom partiel et la valeur de chaque champ de formulaire.

1. Ouvrez le PDF d'entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Récupérez les champs de formulaire du document.
1. Parcourez les champs et lire PartialName et Value.
1. Imprimez chaque nom et valeur.

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFields(System::String inputFile)
{
    // Open document
    auto document = MakeObject<Document>(inputFile);

    // Get values from all fields
    for (auto& formField : document->get_Form()->get_Fields()) {
        System::Console::WriteLine(u"Field Name : {0}", formField->get_PartialName());
        System::Console::WriteLine(u"Value : {0}", formField->get_Value());
    }
}
```

## Exporter les données du formulaire vers XML

Écrire les données du formulaire dans un flux de sortie XML.

1. Créez une façade [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) à partir du fichier d’entrée.
1. Ouvrez un flux de sortie en écriture.
1. Appelez [ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) avec le flux.
1. Fermez le flux de sortie.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormFieldsToXML(System::String inputFile, System::String outputFile)
{

    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportXml(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## Exporter les données de formulaire vers FDF

Écrire les données de formulaire dans un flux de sortie FDF.

1. Créez une interface [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) à partir du fichier d'entrée.
1. Ouvrez un flux de sortie en écriture.
1. Appelez [ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) avec le flux.
1. Fermez le flux de sortie.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormExportFDF(System::String inputFile, System::String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);

    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportFdf(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## Exporter les données de formulaire vers XFDF

Écrire les données de formulaire dans un flux de sortie XFDF.

1. Créez une facade [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) à partir du fichier d'entrée.
1. Ouvrez un flux de sortie en écriture.
1. Appelez [ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) avec le flux.
1. Fermez le flux de sortie.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormExportXFDF(System::String inputFile, System::String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);

    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportXfdf(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## Exporter les valeurs des champs vers un fichier de style JSON

Construisez un mappage d'objets reliant les noms de champs aux valeurs et écrivez-le à côté du fichier PDF d'entrée.

L'assistant n'échappe que les antislashs et les guillemets. Les valeurs contenant des caractères de contrôle tels que les sauts de ligne nécessitent un échappement JSON supplémentaire. L'exemple remplace le chemin de sortie JSON dérivé.

1. Créez une facade [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) à partir du fichier d'entrée.
1. Lisez les FieldNames et récupérer chaque valeur avec [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Échapper les antislashs et les guillemets à l’aide de la fonction d’aide fournie.
1. Construire le texte de l’objet à l’aide de StringBuilder.
1. Enregistrez le texte dans inputFile.json.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Form.h>

using namespace System;
using namespace Aspose::Pdf::Facades;

static String escapeJson(String value) {
    if (value == nullptr) {
        return String::Empty;
    }
    return value
        .Replace(u"\\", u"\\\\")
        .Replace(u"\"", u"\\\"");
}

void ExtractFormFieldsToJSON(System::String inputFile)
{
    auto form = MakeObject<Form>(inputFile);

    auto json = MakeObject<System::Text::StringBuilder>();
    json->Append(u"{\n");
    auto fieldNames = form->get_FieldNames();
    for (int i = 0; i < fieldNames->get_Length(); i++) {
        String fieldName = fieldNames[i];
        json->Append(u"    \"")
            ->Append(escapeJson(fieldName))
            ->Append(u"\": \"")
            ->Append(escapeJson(form->GetField(fieldName)))
            ->Append(u"\"");
        if (i < fieldNames->get_Length() - 1) {
            json->Append(u",");
        }
        json->Append(u"\n");
    }
    json->Append(u"}\n");
    System::IO::File::WriteAllText(inputFile + u".json", json->ToString());
}
```
