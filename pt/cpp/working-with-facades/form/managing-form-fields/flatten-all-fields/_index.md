---
title: Achatar todos os campos em C++
linktitle: Achatar todos os campos
type: docs
weight: 10
url: /pt/cpp/flatten-all-fields/
description: Achatar todos os campos em C++ com a fachada de Formulário no Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Achatar todos os campos com a Fachada de Formulário
Abstract: Achatar todos os campos do formulário no conteúdo da página antes de salvar o PDF.
---

Utilize [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para esta tarefa. Os exemplos abaixo mantêm o código C++ original e as etapas da Referência da API.

## Achatar todos os campos

Achatar todos os campos do formulário no conteúdo da página antes de salvar o PDF.

1. Crie [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Vincule a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Achatar os campos com [Form::FlattenAllFields()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/flattenallfields/).
1. Salve o PDF resultante com [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void FlattenAllFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FlattenAllFields();
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
