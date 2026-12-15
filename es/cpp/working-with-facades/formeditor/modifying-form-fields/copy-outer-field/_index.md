---
title: Copiar campo externo en C++
linktitle: Copiar campo externo
type: docs
weight: 30
url: /es/cpp/copy-outer-field/
description: Copiar campo externo en C++ con la fachada FormEditor en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Copiar campo externo con la fachada FormEditor
Abstract: Crear un nuevo destino de una página PDF y copiar First Name del origen PDF sobre él.
---

Utilice [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) para esta tarea. Los ejemplos a continuación conservan el código original de C++ y los pasos de la Referencia de API.

## Copiar campo externo

Crear un nuevo destino de una página PDF y copiar First Name del origen PDF sobre él.

1. Cree [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Cree o abrir el [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y preparar sus páginas como se muestra.
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Copie el campo del otro PDF con [FormEditor::CopyOuterField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/copyouterfield/).
1. Guarde el PDF resultante con [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CopyOuterField(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();

    document->get_Pages()->Add();
    document->Save(outputFile);

    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(outputFile);
    editor->CopyOuterField(inputFile, u"First Name", 1, 200, 600);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
