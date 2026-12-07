---
title: Rellenar campos de casilla de verificación en C++
linktitle: Rellenar campos de casilla de verificación
type: docs
weight: 20
url: /es/cpp/fill-check-box-fields/
description: Rellenar campos de casilla de verificación en C++ con la fachada Form en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Rellenar campos de casilla de verificación con la fachada Form
Abstract: Establecer subscribe_newsletter y accept_terms al valor de exportación Yes.
---

Utilizar [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para esta tarea. Los ejemplos a continuación conservan el código original C++ y los pasos de la Referencia de API.

## Rellenar los campos de casilla de verificación

Establecer subscribe_newsletter y accept_terms al valor de exportación Yes.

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

void FillCheckBoxFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FillField(u"subscribe_newsletter", String(u"Yes"));
    form->FillField(u"accept_terms", String(u"Yes"));
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
