---
title: Créer un champ de zone de texte en C++
linktitle: Créer un champ de zone de texte
type: docs
weight: 60
url: /fr/cpp/create-textbox-field/
description: Créer un champ de zone de texte en C++ à l’aide de la façade FormEditor dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Créer un champ de zone de texte avec la façade FormEditor
Abstract: Ajouter les champs de texte « first_name » et « last_name » à la page 1 avec les valeurs initiales « Alexander » et « Smith ».
---

Utiliser [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) pour cette tâche. Les exemples ci-dessous conservent le code C++ et les étapes de référence de l’API d’origine.

## Créer un champ de zone de texte

Ajouter les champs de texte « first_name » et « last_name » à la page 1 avec les valeurs initiales « Alexander » et « Smith ».

1. Créez [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Liez l’entrée PDF avec [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Créez les champs avec [FormEditor::AddField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/addfield/).
1. Enregistrez le PDF résultant avec [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FieldType.h>
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void CreateTextBoxField(String inputFile, String outputFile)
	{
		auto editor = MakeObject<FormEditor>();

		editor->BindPdf(inputFile);
		editor->AddField(FieldType::Text, u"first_name", u"Alexander", 1, 50, 570, 150, 590);
		editor->AddField(FieldType::Text, u"last_name", u"Smith", 1, 235, 570, 330, 590);
		editor->SaveableFacade::Save(outputFile);
	}
}
```
