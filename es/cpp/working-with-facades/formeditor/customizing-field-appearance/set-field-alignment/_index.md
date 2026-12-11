---
title: Establecer alineación del campo en C++
linktitle: Establecer alineación del campo
type: docs
weight: 30
url: /es/cpp/set-field-alignment/
description: Establecer alineación del campo en C++ con la fachada FormEditor en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Establecer alineación del campo con la fachada FormEditor
Abstract: Centrar el texto en Nombre.
---

Utilice [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) para esta tarea. Los ejemplos a continuación conservan el código C++ original y los pasos de Referencia de API.

## Establecer alineación del campo

Centrar el texto en Nombre.

1. Cree [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Establezca alineación del campo con [FormEditor::SetFieldAlignment()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/setfieldalignment/).
1. Guarde el PDF resultante con [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <Aspose.PDF.Cpp/Facades/FormFieldFacade.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SetFieldAlignment(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->SetFieldAlignment(u"First Name", FormFieldFacade::AlignCenter);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
