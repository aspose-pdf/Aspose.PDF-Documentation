---
title: Ajouter un élément de liste en C++
linktitle: Ajouter un élément de liste
type: docs
weight: 10
url: /fr/cpp/add-list-item/
description: Ajouter un élément de liste en C++ avec la FormEditor dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ajouter un élément de liste avec la FormEditor
Abstract: Ajouter la Nouvelle-Zélande comme choix dans le champ Pays.
---

Utiliser [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) pour cette tâche. Les exemples ci-dessous conservent le code C++ original et les étapes de la référence de l'API.

## Ajouter un élément de liste

Ajouter la Nouvelle-Zélande comme choix dans le champ Pays.

1. Créez [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Liez l’entrée PDF à [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Ajoutez des éléments de choix avec [FormEditor::AddListItem()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/addlistitem/).
1. Enregistrez le PDF résultant avec [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FormEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;
	using FormEditor = Aspose::Pdf::Facades::FormEditor;

	void AddListItem(String inputFile, String outputFile)
	{
		auto editor = MakeObject<FormEditor>();

		editor->BindPdf(inputFile);
		editor->AddListItem(u"Country", MakeArray<String>({ u"New Zealand", u"New Zealand" }));
		editor->SaveableFacade::Save(outputFile);
	}
}
```
