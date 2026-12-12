---
title: Extraire les données de formulaire PDF en C++
linktitle: Extraire AcroForm
type: docs
weight: 30
url: /fr/cpp/extract-form/
description: Lire les valeurs des champs de formulaire PDF et exporter un objet JSON nom-valeur à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Lire les valeurs AcroForm et exporter les données de champ au format JSON en C++
Abstract: Découvrez comment énumérer les noms des champs et récupérer les valeurs via la facade Form dans Aspose.PDF for C++. L’exemple JSON échappe les chaînes de caractères, tandis qu’un second point d’entrée délègue à cette même implémentation.
---

Lire les valeurs des champs de formulaire PDF et exporter un objet JSON nom-valeur à l’aide d’Aspose.PDF for C++++.

## Impression des noms de champ et des valeurs

Le paramètre outputFile n’est pas utilisé ; les résultats sont imprimés dans la console.

1. Créez une façade [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pour l’PDF d’entrée.
1. Parcourez FieldNames.
1. Appelez [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) sur [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pour chaque nom et imprimer la valeur.
1. Affichez le nombre de champs et fermer la façade.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void GetValuesFromAllFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    for (const auto &name : form->get_FieldNames())
        std::cout << name << ": " << form->GetField(name) << std::endl;

    std::cout << "Fields: " << form->get_FieldNames()->get_Length() << std::endl;
    form->Close();
}
```

## Exporter les valeurs de champ au format JSON

Cela exporte les noms et les valeurs, et non pas les définitions complètes des champs, la géométrie des widgets ou les paramètres d’apparence.

1. Créez une facade [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pour l’entrée PDF.
1. Définissez la fonction utilitaire qui échappe les guillemets, les antislashs et les caractères de contrôle.
1. Parcourez FieldNames et récupérer chaque valeur à l’aide de [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) sur [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Créer un objet JSON dont les propriétés associent les noms de champ aux valeurs sous forme de chaînes.
1. Écrivez le texte JSON dans outputFile et fermer la facade.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFieldsToJson(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto escape = [](const String &value) {
        String result;
        for (int i = 0; i < value.get_Length(); ++i)
        {
            char16_t c = value[i];
            if (c == u'"' || c == u'\\')
            {
                result += u'\\';
                result += c;
            }
            else if (c < 0x20)
                result += String::Format(u"\\u{0:x4}", static_cast<int>(c));
            else
                result += c;
        }
        return result;
    };
    String json = u"{\n";
    auto names = form->get_FieldNames();
    for (int i = 0; i < names->get_Length(); ++i)
    {
        auto name = names->idx_get(i);
        json += u"    \"" + escape(name) + u"\": \"" + escape(form->GetField(name)) + u"\"";
        if (i + 1 < names->get_Length())
            json += u",";
        json += u"\n";
    }
    json += u"}\n";
    System::IO::File::WriteAllText(outputFile, json);
    form->Close();
}
```

## Utiliser le point d’entrée JSON délégué

Malgré le suffixe Doc, ce wrapper n’utilise pas d’API de sérialisation JSON basée sur un Document séparé.

1. Garder la déclaration et l’implémentation de ExtractFormFieldsToJson() disponibles.
1. Appelez ExtractFormFieldsToJsonDoc() avec les chemins d’entrée et de sortie JSON PDF.
1. Laisser celui-ci déléguer à l’exportateur JSON précédent.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFieldsToJsonDoc(String inputFile, String outputFile)
{
    ExtractFormFieldsToJson(inputFile, outputFile);
}
```
