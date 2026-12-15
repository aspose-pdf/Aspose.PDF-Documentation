---
title: Exportar para XFDF em C++
linktitle: Exportar para XFDF
type: docs
weight: 20
url: /pt/cpp/export-to-xfdf/
description: Exportar para XFDF em C++ com a Facade de Formulário no Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Exportar para XFDF com a Facade de Formulário
Abstract: Exportar os dados do formulário vinculados para um fluxo de saída XFDF.
---

Utilize [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para esta tarefa. Os exemplos abaixo mantêm o código C++ original e as etapas da Referência da API.

## Exportar XFDF

Exportar os dados do formulário vinculados para um fluxo de saída XFDF.

1. Crie [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Vincule a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Escreva dados XFDF com [Form::ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/exportxfdf/).
1. Use o fluxo de saída como o arquivo de dados exportado.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Form
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Form = Aspose::Pdf::Facades::Form;

void ExportXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto outputStream = System::IO::File::Create(outputFile);

    form->Facade::BindPdf(inputFile);
    form->ExportXfdf(outputStream);
}
} // namespace Facades::Examples::PDF_Form
```
