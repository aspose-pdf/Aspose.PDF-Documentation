---
title: Champs de boutons et images en C++
linktitle: Champs de boutons et images
type: docs
weight: 40
url: /fr/cpp/button-fields-and-images/
description: Champs de boutons et images en C++ avec la facade de formulaire dans Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Champs de boutons et images avec la facade de formulaire
Abstract: Remplir le champ d’image du bouton Image1_af_image à partir d’un flux d’image.
---

Utiliser [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) pour cette tâche. Les exemples ci-dessous conservent le code C++ et les étapes de la documentation de référence d’origine.

## Ajouter l'apparence d'image au champ bouton

Remplir le champ d’image du bouton Image1_af_image à partir d’un flux d’image.

1. Créez [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Liez l'entrée PDF avec [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Définissez l'apparence d'image du champ avec [Form::FillImageField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/fillimagefield/).
1. Enregistrez le PDF résultant avec [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;
	using Form = Aspose::Pdf::Facades::Form;

	void AddImageAppearanceToButtonField(String inputFile, String imageFile, String outputFile)
	{
		auto form = MakeObject<Form>();
		auto imageStream = System::IO::File::OpenRead(imageFile);

		form->Facade::BindPdf(inputFile);
		form->FillImageField(u"Image1_af_image", imageStream);
		form->Save(outputFile);
	}
}
```
