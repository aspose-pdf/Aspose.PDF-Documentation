---
title: Extraer datos de formulario PDF en C++
linktitle: Extraer AcroForm
type: docs
weight: 30
url: /es/cpp/extract-form/
description: Leer los valores de los campos de formulario PDF y exportar un objeto JSON de nombre‑valor usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Leer los valores de AcroForm y exportar los datos del campo a JSON en C++
Abstract: Aprenda cómo enumerar los nombres de los campos y recuperar los valores a través de la fachada Form en Aspose.PDF for C++. El ejemplo JSON escapa cadenas, mientras que un segundo punto de entrada delega en esa misma implementación.
---

Lea los valores de los campos de formulario PDF y exporte un objeto JSON de nombre a valor usando Aspose.PDF for C++.

## Imprimir los nombres de los campos y sus valores

El parámetro outputFile no se usa; los resultados se imprimen en la consola.

1. Cree una [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) fachada para la entrada PDF.
1. Itera a través de FieldNames.
1. Llame a [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) en [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para cada nombre e imprime el valor.
1. Imprima el recuento de campos y cierra la fachada.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void GetValuesFromAllFields(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    for (const auto &name : form->get_FieldNames())
        std::cout << name << ": " << form->GetField(name) << std::endl;

    std::cout << "Fields: " << form->get_FieldNames()->get_Length() << std::endl;
    form->Close();
}
```

## Exportar valores de campo como JSON

Esto exporta nombres y valores, no definiciones de campo completas, geometría de widgets ni configuraciones de apariencia.

1. Cree una fachada [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para el PDF de entrada.
1. Defina la función auxiliar que escapa comillas, barras invertidas y caracteres de control.
1. Iterar a través de FieldNames y recuperar cada valor con [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) en [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Construir un objeto JSON cuyas propiedades asignen nombres de campo a valores de cadena.
1. Escriba el texto JSON en outputFile y cerrar la fachada.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFieldsToJson(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto escape = [](const String &value) {
        String result;
        for (int i = 0; i < value.get_Length(); ++i)
        {
            char16_t c = value[i];
            if (c == u'"' || c == u'\\')
            {
                result += u'\\';
                result += c;
            }
            else if (c < 0x20)
                result += String::Format(u"\\u{0:x4}", static_cast<int>(c));
            else
                result += c;
        }
        return result;
    };
    String json = u"{\n";
    auto names = form->get_FieldNames();
    for (int i = 0; i < names->get_Length(); ++i)
    {
        auto name = names->idx_get(i);
        json += u"    \"" + escape(name) + u"\": \"" + escape(form->GetField(name)) + u"\"";
        if (i + 1 < names->get_Length())
            json += u",";
        json += u"\n";
    }
    json += u"}\n";
    System::IO::File::WriteAllText(outputFile, json);
    form->Close();
}
```

## Utilizar el punto de entrada JSON delegante

A pesar del sufijo Doc, este envoltorio no utiliza una API de serialización JSON basada en Document separada.

1. Mantenga la declaración y la implementación de ExtractFormFieldsToJson() disponibles.
1. Llame a ExtractFormFieldsToJsonDoc() con la entrada PDF y las rutas JSON de salida.
1. Permita que delegue al exportador JSON anterior.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFieldsToJsonDoc(String inputFile, String outputFile)
{
    ExtractFormFieldsToJson(inputFile, outputFile);
}
```
