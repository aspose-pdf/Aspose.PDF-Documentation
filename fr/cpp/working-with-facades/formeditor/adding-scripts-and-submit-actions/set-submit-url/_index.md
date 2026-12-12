---
title: Définir l'URL de soumission en C++
linktitle: Définir l'URL de soumission
type: docs
weight: 40
url: /fr/cpp/set-submit-url/
description: Définir l'URL de soumission en C++ à l'aide de la façade FormEditor dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Définir l'URL de soumission à l'aide de la façade FormEditor
Abstract: Configurer Script_Demo_Button pour soumettre XFDF au point de terminaison HTTPS de démonstration.
---

Utiliser [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) pour cette tâche. Les exemples ci-dessous conservent le code C++ original et les étapes de la référence d'API.

## Définir l'URL de soumission

Configurer Script_Demo_Button pour soumettre XFDF au point de terminaison HTTPS de démonstration.

1. Créez [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Liez l'entrée PDF avec [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Définissez le point de terminaison de soumission avec [FormEditor::SetSubmitUrl()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/setsubmiturl/).
1. Définissez le format de soumission avec [FormEditor::SetSubmitFlag()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/setsubmitflag/).
1. Enregistrez le PDF résultant avec [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <Aspose.PDF.Cpp/Facades/SubmitFormFlag.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SetSubmitUrl(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->SetSubmitUrl(u"Script_Demo_Button", u"https://www.example.com/submit");
    editor->SetSubmitFlag(u"Script_Demo_Button", SubmitFormFlag::Xfdf);
    editor->SaveableFacade::Save(outputFile);
}
}
```
