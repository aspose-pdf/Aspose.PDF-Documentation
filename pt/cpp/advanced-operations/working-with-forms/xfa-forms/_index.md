---
title: Converter formulários XFA em AcroForms em C++
linktitle: Formulários XFA
type: docs
weight: 80
url: /pt/cpp/xfa-forms/
description: Converter um formulário XFA em um AcroForm padrão e, opcionalmente, ignorar a bandeira NeedsRendering usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Alterar o tipo de formulário XFA para AcroForm padrão em C++
Abstract: Aprenda como definir o tipo de formulário PDF como Padrão com Aspose.PDF for C++. Um segundo exemplo verifica as bandeiras de renderização do XFA antes de habilitar IgnoreNeedsRendering e salvar o documento convertido.
---

## Converter um formulário dinâmico XFA

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenha [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) e definir seu Tipo como [FormType](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/formtype/)::Standard.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Converter com uma verificação de sinalizador de renderização XFA

Revisar os campos convertidos e a aparência da sua entrada, especialmente ao ignorar um requisito de renderização.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenha [Aspose::Pdf::Forms::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/) e verifique se ele não é nulo.
1. Quando HasXfa e NeedsRendering são verdadeiros, defina IgnoreNeedsRendering como verdadeiro.
1. Defina Type como [FormType](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/formtype/)::Standard.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
