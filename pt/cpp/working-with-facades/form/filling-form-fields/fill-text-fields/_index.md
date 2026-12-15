---
title: Preencher Campos de Texto em C++
linktitle: Preencher Campos de Texto
type: docs
weight: 10
url: /pt/cpp/fill-text-fields/
description: Preencher Campos de Texto em C++ com a fachada Form da Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Preencher Campos de Texto com a Fachada Form
Abstract: Preencher nome, endereço e e-mail com os detalhes de contato de exemplo.
---

Use [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para esta tarefa. Os exemplos abaixo mantêm o código original em C++ e as etapas da Referência da API.

## Preencher os campos de texto

Preencher nome, endereço e e-mail com os detalhes de contato de exemplo.

1. Crie [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Vincule a entrada do PDF com o [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Preencha os campos nomeados com [Form::FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/fillfield/).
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

void FillTextFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    form->Facade::BindPdf(inputFile);
    form->FillField(u"name", String(u"John Doe"));
    form->FillField(u"address", String(u"123 Main St, Anytown, USA"));
    form->FillField(u"email", String(u"john.doe@example.com"));
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
