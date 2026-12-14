---
title: Convertir des formulaires XFA en AcroForms en C++
linktitle: Formulaires XFA
type: docs
weight: 80
url: /fr/cpp/xfa-forms/
description: Converter un formulaire XFA en un AcroForm standard et, éventuellement, ignorer le drapeau NeedsRendering à l’aide d’Aspose.PDF for C++++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Changer le type de formulaire XFA en AcroForm standard en C++
Abstract: Découvrez comment définir le type de formulaire PDF sur Standard à l’aide d’Aspose.PDF for C++++. Un deuxième exemple vérifie les indicateurs de rendu XFA avant d’activer IgnoreNeedsRendering et d’enregistrer le document converti.
---

## Converter un formulaire XFA dynamique

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenez [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) et définir son type sur [FormType](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/formtype/)::Standard.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/FormType.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

void ConvertDynamicXfaToAcroform(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Form()->set_Type(FormType::Standard);
    document->Save(outputFile);
}
```

## Convertir en vérifiant l’indicateur de rendu XFA

Revoir les champs convertis et l’apparence de votre entrée, notamment lorsqu’une exigence de rendu est ignorée.

1. Ouvrez le PDF d’entrée en tant que [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenez [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) et vérifiez qu’il n’est pas nul.
1. Lorsque HasXfa et NeedsRendering sont true, définissez IgnoreNeedsRendering à true.
1. Définissez Type sur [FormType](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/formtype/)::Standard.
1. Enregistrez le PDF avec [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/FormType.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void ConvertXfaFormWithIgnoreNeedsRendering(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto form = document->get_Form();

    if (form != nullptr)
    {
        if (form->get_HasXfa() && form->get_NeedsRendering())
        {
            form->set_IgnoreNeedsRendering(true);
        }
        form->set_Type(FormType::Standard);
    }

    document->Save(outputFile);
}
```
