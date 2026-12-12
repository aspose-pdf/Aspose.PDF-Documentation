---
title: Renommer le champ en C++
linktitle: Renommer le champ
type: docs
weight: 70
url: /fr/cpp/rename-field/
description: Renommer le champ en C++ à l’aide de la façade FormEditor dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Renommer le champ avec la façade FormEditor
Abstract: Renommer « City » en « Town ».
---

Utilisez [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) pour cette tâche. Les exemples ci-dessous conservent le code C++ et les étapes de référence de l’API d’origine.

## Renommer le champ

Renommer « City » en « Town ».

1. Créez [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Renommer le champ avec [FormEditor::RenameField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/renamefield/).
1. Enregistrez le PDF résultant avec [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void RenameField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->RenameField(u"City", u"Town");
    editor->SaveableFacade::Save(outputFile);
}
}
```
