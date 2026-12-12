---
title: Remover PDF Form XObjects em C++
linktitle: Remover Form XObjects
type: docs
weight: 70
url: /pt/cpp/remove-form/
description: Remova todos os Form XObjects ou recursos selecionados de Typewriter da primeira página PDF usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Excluir recursos de Form XObject da página com C++
Abstract: Aprenda como limpar ou excluir seletivamente recursos de Form XObject de página com Aspose.PDF for C++. Esses exemplos operam na coleção de recursos da primeira página, em vez de excluir campos interativos AcroForm.
---

## Limpar os Form XObjects da primeira página

Isto remove todos os recursos de Form XObject na página 1, incluindo quaisquer recursos que não representem campos de formulário interativos.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Recupere [XFormCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/xformcollection/) dos recursos da página 1.
1. Chame Clear() na coleção.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>


using namespace System;
using namespace Aspose::Pdf;

void RemoveAllForms(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto forms = document->get_Pages()->idx_get(1)->get_Resources()->get_Forms();
    forms->Clear();
    document->Save(outputFile);
}
```

## Remover os Typewriter XObjects correspondentes

Coletar nomes antes da exclusão evita a modificação da coleção enquanto ela está sendo percorrida. Para excluir um campo AcroForm pelo nome, utilize o guia Modificar AcroForm.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Percorra os recursos [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) na página 1.
1. Colete os nomes dos recursos quando IT for Typewriter e Subtype for Form.
1. Exclua os nomes coletados do [XFormCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/xformcollection/).
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void RemoveSpecifiedForm(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto forms = document->get_Pages()->idx_get(1)->get_Resources()->get_Forms();
    std::vector<String> formNames;
    for (auto& form : forms)
    {
        if (String(u"Typewriter") == form->get_IT() && String(u"Form") == form->get_Subtype())
        {
            formNames.push_back(forms->GetFormName(form));
        }
    }
    for (auto& formName : formNames)
    {
        forms->Delete(formName);
    }
    document->Save(outputFile);
}
```
