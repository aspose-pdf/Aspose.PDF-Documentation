---
title: Eliminar PDF Form XObjects en C++
linktitle: Eliminar Form XObjects
type: docs
weight: 70
url: /es/cpp/remove-form/
description: Eliminar todos los Form XObjects o los recursos Typewriter seleccionados de la primera página PDF usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Eliminar recursos de Form XObject de la página con C++
Abstract: Aprenda cómo borrar o eliminar selectivamente los recursos de Form XObject de la página con Aspose.PDF for C++. Estos ejemplos operan sobre la colección de recursos de la primera página en lugar de eliminar campos interactivos AcroForm.
---

## Borrar los Form XObjects de la primera página

Esto elimina todos los recursos Form XObject en la página 1, incluyendo cualquiera que no represente campos de formulario interactivos.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Recupere [XFormCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/xformcollection/) de los recursos de la página 1.
1. Llame a Clear() en la colección.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Eliminar los XObjects Typewriter coincidentes

Recopilar nombres antes de la eliminación evita cambiar la colección mientras se está enumerando. Para eliminar un campo AcroForm por nombre, use la guía Modify AcroForm.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Enumere los recursos [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) en la página 1.
1. Recoja los nombres de recursos cuando IT es Typewriter y Subtype es Form.
1. Elimine los nombres recopilados de [XFormCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/xformcollection/)..
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
