---
title: Importar datos XML en C++
linktitle: Importar datos XML
type: docs
weight: 40
url: /es/cpp/import-xml-data/
description: Importar datos XML en C++ con la fachada Form en Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Importar datos XML con la fachada Form
Abstract: Leer datos XML del archivo dataFile e importarlos en el formulario vinculado.
---

Utilice [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para esta tarea. Los ejemplos a continuación conservan el código C++ original y los pasos de la Referencia de API.

## Importar XML

Leer datos XML del archivo dataFile e importarlos en el formulario vinculado.

1. Cree [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Importe datos XML con [Form::ImportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/importxml/).
1. Guarde el PDF resultante con [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/)::`Save()`.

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
