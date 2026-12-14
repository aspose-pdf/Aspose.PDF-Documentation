---
title: Campos de botón e imágenes en C++
linktitle: Campos de botón e imágenes
type: docs
weight: 40
url: /es/cpp/button-fields-and-images/
description: Campos de botón e imágenes en C++ con la fachada Form en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Campos de botón e imágenes con la fachada Form
Abstract: Rellene el campo de imagen de botón Image1_af_image a partir de un flujo de imagen.
---

Utilice [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para esta tarea. Los ejemplos a continuación conservan el código C++ original y los pasos de la Referencia de API.

## Agregar apariencia de imagen al campo de botón

Rellene el campo de imagen de botón Image1_af_image a partir de un flujo de imagen.

1. Cree [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Configure la apariencia de imagen del campo con [Form::FillImageField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/fillimagefield/).
1. Guarde el PDF resultante con [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`.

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
} // namespace Facades::Examples::PDF_Form
```
