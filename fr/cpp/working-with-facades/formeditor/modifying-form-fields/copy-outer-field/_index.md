---
title: Copier le champ externe en C++
linktitle: Copier le champ externe
type: docs
weight: 30
url: /fr/cpp/copy-outer-field/
description: Copier le champ externe en C++ à l’aide de la façade FormEditor dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Copier le champ externe avec la façade FormEditor
Abstract: Créer une nouvelle PDF destination comportant une seule page et copier le prénom depuis le PDF source.
---

Utiliser [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) pour cette tâche. Les exemples ci-dessous conservent le code C++ et les étapes de référence de l’API d’origine.

## Copier le champ externe

Créer une nouvelle PDF destination comportant une seule page et copier le prénom depuis le PDF source.

1. Créez [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Créez ou ouvrir le [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) et préparer ses pages comme indiqué.
1. Liez l’entrée PDF avec [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Copiez le champ depuis l’autre PDF avec [FormEditor::CopyOuterField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/copyouterfield/).
1. Enregistrez le PDF résultant avec [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CopyOuterField(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();

    document->get_Pages()->Add();
    document->Save(outputFile);

    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(outputFile);
    editor->CopyOuterField(inputFile, u"First Name", 1, 200, 600);
    editor->SaveableFacade::Save(outputFile);
}
}
```
