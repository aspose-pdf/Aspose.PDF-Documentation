---
title: Importar dados XML em C++
linktitle: Importar dados XML
type: docs
weight: 40
url: /pt/cpp/import-xml-data/
description: Importar dados XML em C++ com a fachada Form no Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Importar dados XML com a Fachada Form
Abstract: Ler dados XML do arquivo de dados e importá-los no formulário vinculado.
---

Use [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para esta tarefa. Os exemplos abaixo mantêm o código C++ original e as etapas da Referência da API.

## Importar XML

Ler dados XML do arquivo de dados e importá-los no formulário vinculado.

1. Crie [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Vincule a entrada PDF com [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Importe dados XML com [Form::ImportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/importxml/).
1. Salve o PDF resultante com [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`.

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

void ImportXml(String inputFile, String dataFile, String outputFile)
{
    auto form = MakeObject<Form>();
    auto inputStream = System::IO::File::OpenRead(dataFile);

    form->Facade::BindPdf(inputFile);
    form->ImportXml(inputStream);
    form->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Form
```
