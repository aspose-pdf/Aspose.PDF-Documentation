---
title: Rellenar campos de formulario PDF en C++
linktitle: Rellenar AcroForm
type: docs
weight: 20
url: /es/cpp/fill-form/
description: Rellenar los campos nombrados seleccionados en un formulario PDF existente utilizando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Poblar campos nombrados AcroForm con C++
Abstract: Aprenda cómo coincidir con los nombres de campos existentes y asignar valores con la fachada Form en Aspose.PDF for C++. El ejemplo rellena cuatro campos seleccionados y guarda el PDF actualizado.
---

## Rellenar campos nombrados seleccionados

Solo se rellenan los nombres de campo coincidentes. El ejemplo no inspecciona el resultado booleano de FillField().

1. Cree una fachada [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para la entrada PDF.
1. Prepara los nombres y valores suministrados para Nombre, Apellido, Ciudad y País.
1. Itera a través de FieldNames y coincide con los cuatro nombres de destino.
1. Llame a [FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) en [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para los campos coincidentes.
1. Guarde la fachada en outputFile y ciérrala.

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
