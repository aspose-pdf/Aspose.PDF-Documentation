---
title: Crear campo ComboBox en C++
linktitle: Crear campo ComboBox
type: docs
weight: 20
url: /es/cpp/create-combobox-field/
description: Crear campo ComboBox en C++ con la fachada FormEditor en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Crear campo ComboBox con la fachada FormEditor
Abstract: Crear combobox1 en la página 1 y agregar opciones de Australia y Nueva Zelanda.
---

Utilice [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) para esta tarea. Los ejemplos a continuación conservan el código original en C++ y los pasos de la Referencia de la API.

## Crear campo de cuadro combinado

Crear combobox1 en la página 1 y agregar opciones de Australia y Nueva Zelanda.

1. Cree [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Cree los campos con [FormEditor::AddField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/addfield/).
1. Agregue elementos de elección con [FormEditor::AddListItem()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/addlistitem/).
1. Guarde el PDF resultante con [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FieldType.h>
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CreateComboBoxField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->AddField(FieldType::ComboBox, u"combobox1", u"Australia", 1, 230, 498, 350, 514);
    editor->AddListItem(u"combobox1", MakeArray<String>({u"Australia", u"Australia"}));
    editor->AddListItem(u"combobox1", MakeArray<String>({u"New Zealand", u"New Zealand"}));
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
