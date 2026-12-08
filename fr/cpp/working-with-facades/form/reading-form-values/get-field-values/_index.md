---
title: Obtenir les valeurs des champs en C++
linktitle: Obtenir les valeurs des champs
type: docs
weight: 50
url: /fr/cpp/get-field-values/
description: Obtenir les valeurs des champs en C++ à l’aide de la façade Form dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Obtenir les valeurs des champs avec la façade Form
Abstract: Énumérer les noms des champs et afficher la valeur actuelle de chaque champ.
---

Utiliser [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pour cette tâche. Les exemples ci-dessous conservent le code C++ et les étapes de référence de l’API d’origine.

## Inspecter les champs du formulaire

Énumérer les noms des champs et afficher la valeur actuelle de chaque champ.

1. Créez [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Liez l’entrée PDF avec [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Lisez les noms des champs via [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Lisez chaque valeur de champ avec [Form::GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/getfield/).
1. Affichez les résultats ou les messages de diagnostic montrés dans l’exemple.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void InspectFormFields(String inputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);

    for (auto fieldName : form->get_FieldNames())
    {
        std::cout << fieldName << " = " << form->GetField(fieldName) << std::endl;
    }
}
}
```
