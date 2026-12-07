---
title: Establecer script de campo en C++
linktitle: Establecer script de campo
type: docs
weight: 30
url: /es/cpp/set-field-script/
description: Establecer script de campo en C++ con la fachada FormEditor en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Establecer script de campo con la fachada FormEditor
Abstract: Agregar un script de alerta a Script_Demo_Button, luego reemplazarlo con un segundo script de alerta.
---

Utilice [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) para esta tarea. Los ejemplos a continuación conservan el código original en C++ y los pasos de la Referencia de API.

## Configurar script de campo

Agregar un script de alerta a Script_Demo_Button, luego reemplazarlo con un segundo script de alerta.

1. Cree [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Agregue un script de campo con [FormEditor::AddFieldScript()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/addfieldscript/).
1. Reemplace el script de campo con [FormEditor::SetFieldScript()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/setfieldscript/).
1. Guarde el PDF resultante con [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SetFieldScript(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->AddFieldScript(u"Script_Demo_Button", u"app.alert('Script 1 has been executed');");
    editor->SetFieldScript(u"Script_Demo_Button", u"app.alert('Script 2 has been executed');");
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
