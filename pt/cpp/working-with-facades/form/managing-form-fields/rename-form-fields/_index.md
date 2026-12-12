---
title: Renomear Campos de Formulário em C++
linktitle: Renomear Campos de Formulário
type: docs
weight: 30
url: /pt/cpp/rename-form-fields/
description: Renomear Campos de Formulário em C++ com a fachada Form no Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Renomear Campos de Formulário com a Fachada Form
Abstract: Renomear First Name e Last Name para NewFirstName e NewLastName.
---

Use [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para esta tarefa. Os exemplos abaixo mantêm o código original em C++ e as etapas da Referência da API.

## Renomear campos do formulário

Renomear First Name e Last Name para NewFirstName e NewLastName.

1. Crie [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Vincule a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Renomear o campo com [Form::RenameField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/renamefield/).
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
