---
title: Convertir XFA formularios a AcroForms en C++
linktitle: XFA Formularios
type: docs
weight: 80
url: /es/cpp/xfa-forms/
description: Convertir un formulario XFA a un AcroForm estándar y, opcionalmente, ignorar la bandera NeedsRendering usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Cambiar el tipo de formulario XFA a AcroForm estándar en C++
Abstract: Aprenda cómo establecer un tipo de formulario PDF a estándar con Aspose.PDF for C++. Un segundo ejemplo verifica las banderas de renderizado XFA antes de habilitar IgnoreNeedsRendering y guardar el documento convertido.
---

## Convertir un formulario XFA dinámico

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenga [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) y establezca su Tipo a [FormType](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/formtype/)::Standard.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/FormType.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

void ConvertDynamicXfaToAcroform(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Form()->set_Type(FormType::Standard);
    document->Save(outputFile);
}
```

## Convertir con una verificación de bandera de renderizado XFA

Revise los campos convertidos y la apariencia de su entrada, especialmente al ignorar un requisito de renderizado.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenga [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) y verifica que no sea nulo.
1. Cuando HasXfa y NeedsRendering son verdaderos, establece IgnoreNeedsRendering en verdadero.
1. Establezca Type a [FormType](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/formtype/)::Standard.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/FormType.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void ConvertXfaFormWithIgnoreNeedsRendering(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto form = document->get_Form();

    if (form != nullptr)
    {
        if (form->get_HasXfa() && form->get_NeedsRendering())
        {
            form->set_IgnoreNeedsRendering(true);
        }
        form->set_Type(FormType::Standard);
    }

    document->Save(outputFile);
}
```
