---
title: Extraia dados de AcroForm em C++
linktitle: Extraia dados de AcroForm
type: docs
weight: 50
url: /pt/cpp/extract-data-from-acroform/
description: Leia os campos do formulário PDF e exporte os valores para XML, FDF, XFDF ou um arquivo no estilo JSON usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Leia e exporte os valores dos campos do formulário PDF em C++
Abstract: Aprenda a ler os nomes e valores dos campos AcroForm com Aspose.PDF for C++. Os exemplos exportam dados do formulário para XML, FDF e XFDF, além de gravar os valores dos campos em um arquivo no estilo JSON.
---

Leia os campos do formulário PDF e exporte os valores para XML, FDF, XFDF ou um arquivo no estilo JSON usando Aspose.PDF for C++.

## Ler nomes e valores dos campos

Imprimir o nome parcial e o valor de cada campo de formulário.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Obtenha os campos de formulário do documento.
1. Iterar pelos campos e ler PartialName e Value.
1. Imprima cada nome e valor.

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

## Exportar dados do formulário para XML

Gravar os dados do formulário em um fluxo de saída XML.

1. Crie uma interface [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) a partir do arquivo de entrada.
1. Abra um fluxo de saída gravável.
1. Chame [ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) com o fluxo.
1. Feche o fluxo de saída.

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

## Exportar dados de formulário para FDF

Gravar os dados do formulário em um fluxo de saída FDF.

1. Crie uma fachada [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) a partir do arquivo de entrada.
1. Abra um fluxo de saída gravável.
1. Chame [ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) com o fluxo.
1. Feche o fluxo de saída.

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

## Exportar dados de formulário para XFDF

Gravar os dados do formulário em um fluxo de saída XFDF.

1. Crie uma fachada [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) a partir do arquivo de entrada.
1. Abra um fluxo de saída gravável.
1. Chame [ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) com o fluxo.
1. Feche o fluxo de saída.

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

## Exportar os valores dos campos para um arquivo no estilo JSON

Construa um mapeamento de objetos com os nomes dos campos para seus valores e grave-o ao lado do PDF de entrada.

A função auxiliar apenas escape (escapa) barras invertidas e aspas. Valores contendo caracteres de controle, como quebras de linha, exigem um escape adicional em JSON. O exemplo sobrescreve o caminho derivado do arquivo de saída JSON.

1. Crie uma fachada [Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) a partir do arquivo de entrada.
1. Leia FieldNames e recuperar cada valor com [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Escapar barras invertidas e aspas usando o auxiliar fornecido.
1. Construa o texto do objeto com StringBuilder.
1. Salve o texto em inputFile + .json.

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
