---
title: "Удаление объектов Form XObject из PDF на C++"
linktitle: "Удаление объектов Form XObject"
type: docs
weight: 70
url: /ru/cpp/remove-form/
description: "Удалить все объекты форм или выбранные ресурсы инструмента «Пишущая машинка» с первой страницы PDF с помощью Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Удаление формы страницы, объектные ресурсы XObject с C++"
Abstract: "Узнайте, как очистить или выполнить выборочное удаление объектных ресурсов XObject формы страницы с помощью Aspose.PDF for C++. Эти примеры работают с первой коллекцией объектных ресурсов страницы, а не с удалением интерактивных полей формы AcroForm."
---

## Очистка объектов XObject первой страницы

Это приводит к удалению всех объектных ресурсов XObject на странице 1, включая те, которые не представляют интерактивные поля формы.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Извлеките [XFormCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/xformcollection/) из ресурсов страницы 1.
1. Вызовите Clear() для коллекции.
1. Сохраните PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Удаление совпадающих объектов Typewriter XObjects

Сбор имён перед удалением позволяет избежать изменения коллекции во время её перечисления. Чтобы удалить поле AcroForm по имени, воспользуйтесь руководством по модификации AcroForm.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Перечислите ресурсы [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) на странице 1.
1. Соберите имена ресурсов, для которых `get_IT()` возвращает `Typewriter`, а `get_Subtype()` — `Form`.
1. Удалите собранные имена из [XFormCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/xformcollection/).
1. Сохраните PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
