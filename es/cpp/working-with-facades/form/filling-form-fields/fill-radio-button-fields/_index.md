---
title: Rellenar campos de botones de opción en C++
linktitle: Rellenar campos de botones de opción
type: docs
weight: 30
url: /es/cpp/fill-radio-button-fields/
description: Rellenar campos de botones de opción en C++ con la fachada Form en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Rellenar campos de botones de opción con la fachada Form
Abstract: Seleccionar el índice de opción 0 en el campo de género.
---

Utilice [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para esta tarea. Los ejemplos a continuación conservan el código original de C++ y los pasos de la Referencia de API.

## Rellenar campos de botón de opción

Seleccionar el índice de opción 0 en el campo de género.

1. Cree [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Rellenar los campos nombrados con [Form::FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/fillfield/).
1. Guarde el PDF resultante con [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void FillRadioButtonFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FillField(u"gender", 0);
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
