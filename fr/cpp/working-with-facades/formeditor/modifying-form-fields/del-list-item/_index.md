---
title: Supprimer un élément de liste en C++
linktitle: Supprimer un élément de liste
type: docs
weight: 40
url: /fr/cpp/del-list-item/
description: Supprimer un élément de liste en C++ avec la façade FormEditor dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Supprimer un élément de liste avec la façade FormEditor
Abstract: Supprimer le Royaume-Uni du champ de choix Pays.
---

Utilisez [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) pour cette tâche. Les exemples ci-dessous conservent le code C++ et les étapes de la référence API originaux.

## Supprimer l’élément de liste

Supprimer le Royaume-Uni du champ de choix Pays.

1. Créez [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Supprimez le choix sélectionné avec [FormEditor::DelListItem()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/dellistitem/).
1. Enregistrez le PDF résultat avec [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DeleteListItem(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->DelListItem(u"Country", u"UK");
    editor->SaveableFacade::Save(outputFile);
}
}
```
