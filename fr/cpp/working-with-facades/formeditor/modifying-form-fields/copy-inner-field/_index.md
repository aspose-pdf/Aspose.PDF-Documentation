---
title: Copier le champ interne en C++
linktitle: Copier le champ interne
type: docs
weight: 20
url: /fr/cpp/copy-inner-field/
description: Copier le champ interne en C++ avec la facade FormEditor dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Copier le champ interne avec la facade FormEditor
Abstract: Copier le prénom dans le champ Prénom copié sur la page 2 aux coordonnées spécifiées.
---

Utilisez [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) pour cette tâche. Les exemples ci-dessous conservent le code C++ et les étapes de référence de l'API originaux.

## Copier le champ interne

Copier le prénom dans le champ Prénom copié sur la page 2 aux coordonnées spécifiées.

1. Créez [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Copiez le champ dans le document avec [FormEditor::CopyInnerField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/copyinnerfield/).
1. Enregistrez le PDF résultant avec [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CopyInnerField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->CopyInnerField(u"First Name", u"First Name Copy", 2, 200, 600);
    editor->SaveableFacade::Save(outputFile);
}
}
```
