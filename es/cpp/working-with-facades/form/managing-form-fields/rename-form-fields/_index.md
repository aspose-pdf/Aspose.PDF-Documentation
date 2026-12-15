---
title: Renombrar campos de formulario en C++
linktitle: Renombrar campos de formulario
type: docs
weight: 30
url: /es/cpp/rename-form-fields/
description: Renombrar campos de formulario en C++ con la fachada Form en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Renombrar campos de formulario con la fachada Form
Abstract: Renombrar Nombre y Apellido a NewFirstName y NewLastName.
---

Utilice [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para esta tarea. Los ejemplos a continuación conservan el código C++ original y los pasos de la Referencia de API.

## Renombrar campos del formulario

Renombrar Nombre y Apellido a NewFirstName y NewLastName.

1. Cree [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Renombrar el campo con [Form::RenameField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/renamefield/).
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

void RenameFormFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->RenameField(u"First Name", u"NewFirstName");
    form->RenameField(u"Last Name", u"NewLastName");
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
