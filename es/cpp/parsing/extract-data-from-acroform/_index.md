---
title: Extraer datos de AcroForm en C++
linktitle: Extraer datos de AcroForm
type: docs
weight: 50
url: /es/cpp/extract-data-from-acroform/
description: Leer campos de formulario de PDF y exportar valores a XML, FDF, XFDF, o a un archivo de estilo JSON usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Leer y exportar valores de campos de formulario de PDF en C++
Abstract: Aprenda a leer los nombres y valores de los campos AcroForm con Aspose.PDF for C++. Los ejemplos exportan los datos de los formularios a los formatos XML, FDF y XFDF, y escriben los valores de los campos en un archivo de estilo en formato JSON.
---

Lea los campos de un formulario PDF y exporte sus valores a XML, FDF, XFDF o a un archivo de estilo JSON con Aspose.PDF for C++.

## Leer nombres y valores de campos

Imprima el nombre parcial y el valor de cada campo de formulario.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenga los campos de formulario del documento.
1. Itere por los campos y lea PartialName y Value.
1. Imprima cada nombre y valor.

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFormFields(System::String inputFile)
{
    // Open document
    auto document = MakeObject<Document>(inputFile);

    // Get values from all fields
    for (auto& formField : document->get_Form()->get_Fields()) {
        System::Console::WriteLine(u"Field Name : {0}", formField->get_PartialName());
        System::Console::WriteLine(u"Value : {0}", formField->get_Value());
    }
}
```

## Exportar datos del formulario a XML

Escribe los datos del formulario en un flujo de salida XML.

1. Cree una fachada [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) a partir del archivo de entrada.
1. Abra una corriente de salida escribible.
1. Llame a [ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) con el flujo.
1. Cierre el flujo de salida.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormFieldsToXML(System::String inputFile, System::String outputFile)
{

    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportXml(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## Exportar los datos del formulario a FDF

Escriba los datos del formulario en un flujo de salida FDF

1. Cree una fachada [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) a partir del archivo de entrada.
1. Abra una corriente de salida escribible.
1. Llame a [ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) con el flujo.
1. Cierre el flujo de salida.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormExportFDF(System::String inputFile, System::String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);

    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportFdf(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## Exportar datos del formulario a XFDF

Escribir los datos del formulario en un flujo de salida XFDF.

1. Cree una fachada [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) a partir del archivo de entrada.
1. Abra una corriente de salida escribible.
1. Llame a [ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) con el flujo.
1. Cierre el flujo de salida.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Facades/Form.h>

void ExtractFormExportXFDF(System::String inputFile, System::String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);

    auto fdfOutputStream = System::IO::File::OpenWrite(outputFile);

    // Export data
    form->ExportXfdf(fdfOutputStream);

    // Close file stream
    fdfOutputStream->Close();
}
```

## Exportar los valores de los campos a un archivo estilo JSON

Construye un objeto que mapee nombres de campo a valores y escríbelo junto al PDF de entrada.

El asistente solo escapa las barras invertidas y las comillas. Los valores que contienen caracteres de control, como saltos de línea, requieren un escape JSON adicional. El ejemplo sobrescribe la ruta de salida JSON derivada.

1. Cree una fachada [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) a partir del archivo de entrada.
1. Lea FieldNames y recupere cada valor con [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Escapa las barras invertidas y las comillas usando el asistente proporcionado.
1. Construye el texto del objeto con StringBuilder.
1. Guarde el texto en inputFile + .json.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Form.h>

using namespace System;
using namespace Aspose::Pdf::Facades;

static String escapeJson(String value) {
    if (value == nullptr) {
        return String::Empty;
    }
    return value
        .Replace(u"\\", u"\\\\")
        .Replace(u"\"", u"\\\"");
}

void ExtractFormFieldsToJSON(System::String inputFile)
{
    auto form = MakeObject<Form>(inputFile);

    auto json = MakeObject<System::Text::StringBuilder>();
    json->Append(u"{\n");
    auto fieldNames = form->get_FieldNames();
    for (int i = 0; i < fieldNames->get_Length(); i++) {
        String fieldName = fieldNames[i];
        json->Append(u"    \"")
            ->Append(escapeJson(fieldName))
            ->Append(u"\": \"")
            ->Append(escapeJson(form->GetField(fieldName)))
            ->Append(u"\"");
        if (i < fieldNames->get_Length() - 1) {
            json->Append(u",");
        }
        json->Append(u"\n");
    }
    json->Append(u"}\n");
    System::IO::File::WriteAllText(inputFile + u".json", json->ToString());
}
```
