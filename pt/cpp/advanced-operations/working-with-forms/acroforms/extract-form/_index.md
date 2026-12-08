---
title: Extrair dados de formulário PDF em C++
linktitle: Extrair AcroForm
type: docs
weight: 30
url: /pt/cpp/extract-form/
description: Ler os valores dos campos de formulário PDF e exportar um objeto JSON nome-para-valor usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ler valores AcroForm e exportar dados de campo para JSON em C++
Abstract: Saiba como enumerar os nomes dos campos e recuperar valores por meio da fachada de formulário em Aspose.PDF for C++. O exemplo JSON escapa strings, enquanto um segundo ponto de entrada delega para essa mesma implementação.
---

Ler os valores dos campos de formulário PDF e exportar um objeto JSON nome-para-valor usando Aspose.PDF for C++.

## Imprimir nomes e valores dos campos

O parâmetro outputFile não é utilizado; os resultados são impressos no console.

1. Crie uma fachada [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para o PDF de entrada.
1. Iterar através dos FieldNames.
1. Chame [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) em [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para cada nome e imprimir o valor.
1. Imprima a contagem de campos e fechar a fachada.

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

Isso exporta nomes e valores, não definições completas de campo, geometria de widget ou configurações de aparência.

1. Crie uma [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para a entrada PDF.
1. Defina a função auxiliar que escapa aspas, barras invertidas e caracteres de controle.
1. Iterar por FieldNames e recuperar cada valor com [GetField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) em [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/).
1. Construa um objeto JSON cujas propriedades mapeiam nomes de campo para valores de string.
1. Grave o texto JSON no arquivo outputFile e feche a fachada.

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

## Usar o ponto de entrada JSON delegado

Apesar do sufixo Doc, este wrapper não utiliza uma API de serialização JSON baseada em Document separada.

1. Mantenha a declaração e a implementação de ExtractFormFieldsToJson() disponíveis.
1. Chame ExtractFormFieldsToJsonDoc() com os caminhos de entrada e saída JSON do PDF.
1. Deixe-o delegar para o exportador JSON anterior.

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
