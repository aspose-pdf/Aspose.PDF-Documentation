---
title: Copiar Campo Interno em C++
linktitle: Copiar Campo Interno
type: docs
weight: 20
url: /pt/cpp/copy-inner-field/
description: Copiar Campo Interno em C++ com a fachada FormEditor no Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Copiar Campo Interno com a Fachada FormEditor
Abstract: Copiar Nome para Nome Copiado na página 2 nas coordenadas especificadas.
---

Utilize [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/) para esta tarefa. Os exemplos a seguir mantêm o código original C++ e as etapas de Referência da API.

## Copiar campo interno

Copiar Nome para Nome Copiado na página 2 nas coordenadas especificadas.

1. Crie [FormEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/).
1. Vincule a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Copie o campo dentro do documento com [FormEditor::CopyInnerField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formeditor/copyinnerfield/).
1. Salve o PDF resultante com [SaveableFacade::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/saveablefacade/save/).

```cpp
#include <Aspose.PDF.Cpp/Facades/FormEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FormEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CopyInnerField(String inputFile, String outputFile)
{
    auto editor = MakeObject<FormEditor>();

    editor->BindPdf(inputFile);
    editor->CopyInnerField(u"First Name", u"First Name Copy", 2, 200, 600);
    editor->SaveableFacade::Save(outputFile);
}
} // namespace Facades::Examples::PDF_FormEditor
```
