---
title: Remplir les champs de code-barres en C++
linktitle: Remplir les champs de code-barres
type: docs
weight: 50
url: /fr/cpp/fill-barcode-fields/
description: Remplir les champs de code-barres en C++ à l’aide de la facade Form dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Remplir les champs de code-barres avec la facade Form
Abstract: Définir product_barcode sur 123456789012.
---

Utiliser [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pour cette tâche. Les exemples ci-dessous conservent le code C++ et les étapes de référence de l’API originaux.

## Remplir les champs de code-barres

Définir product_barcode sur 123456789012.

1. Créez [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Liez l'entrée PDF avec [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Définissez la valeur du champ de code-barres avec [Form::FillBarcodeField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/fillbarcodefield/).
1. Enregistrez le PDF résultat avec [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void FillBarcodeFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FillBarcodeField(u"product_barcode", u"123456789012");
    form->Save(outputFile);
}
}
```
