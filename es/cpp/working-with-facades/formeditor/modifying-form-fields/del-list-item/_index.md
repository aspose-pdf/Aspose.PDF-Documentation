---
title: Eliminar elemento de la lista en C++
linktitle: Eliminar elemento de la lista
type: docs
weight: 40
url: /es/cpp/del-list-item/
description: Eliminar elemento de la lista en C++ con la fachada FormEditor en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Eliminar elemento de la lista con la fachada FormEditor
Abstract: Eliminar UK del campo de selección de país.
---

Utilice [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) para esta tarea. Los ejemplos a continuación conservan el código original de C++ y los pasos de la Referencia de API.

## Eliminar elemento de lista

Eliminar UK del campo de selección de país.

1. Cree [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Elimine la opción seleccionada con [FormEditor::DelListItem()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/dellistitem/).
1. Guarde el PDF resultante con [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DeleteListItem(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->DelListItem(u"Country", u"UK");
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
