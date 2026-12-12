---
title: Preencher campos de formulário PDF em C++
linktitle: Preencher AcroForm
type: docs
weight: 20
url: /pt/cpp/fill-form/
description: Preencher campos nomeados selecionados em um formulário PDF existente usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Preencher campos AcroForm nomeados com C++
Abstract: Saiba como corresponder nomes de campos existentes e atribuir valores com a fachada de formulário em Aspose.PDF for C++. O exemplo preenche quatro campos selecionados e salva o PDF atualizado.
---

## Preencher campos nomeados selecionados

Apenas os nomes de campo correspondentes são preenchidos. O exemplo não inspeciona o resultado booleano de FillField().

1. Crie uma fachada [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para o PDF de entrada.
1. Preparar os nomes e valores fornecidos para Nome, Sobrenome, Cidade e País.
1. Iterar por FieldNames e corresponder aos quatro nomes-alvo.
1. Chame [FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) em [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para os campos correspondentes.
1. Salve a fachada em outputFile e fechá-la.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void FillForm(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    const String names[] = {u"First Name", u"Last Name", u"City", u"Country"};
    const String values[] = {u"Alexander_New", u"Greenfield_New", u"Yellowtown_New", u"Redland_New"};
    for (const auto &fieldName : form->get_FieldNames())
        for (int i = 0; i < 4; ++i)
            if (fieldName == names[i])
                form->FillField(fieldName, values[i]);
    form->Save(outputFile);
    form->Close();
}
```
