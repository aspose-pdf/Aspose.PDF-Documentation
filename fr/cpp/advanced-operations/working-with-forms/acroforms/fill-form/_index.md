---
title: Remplir les champs de formulaire PDF en C++
linktitle: Remplir AcroForm
type: docs
weight: 20
url: /fr/cpp/fill-form/
description: Remplir les champs nommés sélectionnés dans un formulaire PDF existant à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Remplir les champs nommés AcroForm en C++
Abstract: Découvrez comment faire correspondre les noms de champs existants et attribuer des valeurs à l’aide de la façade de formulaire dans Aspose.PDF for C++. L’exemple remplit quatre champs sélectionnés et enregistre le PDF mis à jour.
---

## Remplir les champs nommés sélectionnés

Seuls les noms de champ correspondants sont remplis. L'exemple n'inspecte pas le résultat booléen de FillField().

1. Créez une facade [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pour le PDF d'entrée.
1. Préparer les noms et les valeurs fournis pour le Prénom, le Nom, la Ville et le Pays.
1. Parcourez FieldNames et faire correspondre les quatre noms cibles.
1. Appelez [FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) sur [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pour les champs correspondants.
1. Enregistrez la facade dans outputFile et la fermer.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void FillForm(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    const String names[] = {u"First Name", u"Last Name", u"City", u"Country"};
    const String values[] = {u"Alexander_New", u"Greenfield_New", u"Yellowtown_New", u"Redland_New"};
    for (const auto &fieldName : form->get_FieldNames())
        for (int i = 0; i < 4; ++i)
            if (fieldName == names[i])
                form->FillField(fieldName, values[i]);
    form->Save(outputFile);
    form->Close();
}
```
