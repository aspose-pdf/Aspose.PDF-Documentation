---
title: "Удаление PDF Form XObjects в C++"
linktitle: "Удаление объектов Form XObject"
type: docs
weight: 70
url: /ru/cpp/remove-form/
description: "Удалить все Form XObjects или выбранные ресурсы Typewriter с первой страницы PDF, используя Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Удалить ресурсы Form XObject страницы с C++"
Abstract: "Узнайте, как очистить или выборочно удалить ресурсы Form XObject страницы с Aspose.PDF for C++. Эти примеры работают с коллекцией ресурсов первой страницы, а не удаляют интерактивные поля AcroForm."
---

## Очистить Form XObjects первой страницы

Это удаляет все ресурсы Form XObject на странице 1, включая те, которые не представляют интерактивные поля формы.

1. Откройте ввод PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите [XFormCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/xformcollection/) из ресурсов страницы 1.
1. Вызовите Clear() у коллекции.
1. Сохраните PDF с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Удаление соответствующих объектов Typewriter XObject

Сбор имен перед удалением предотвращает изменение коллекции во время её перечисления. Чтобы удалить поле AcroForm по имени, используйте руководство Modify AcroForm guide.

1. Откройте ввод PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Перечислите ресурсы [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) на странице 1.
1. Собирать имена ресурсов, когда IT — Typewriter и Subtype — Form.
1. Удалите собранные имена из [XFormCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/xformcollection/).
1. Сохраните PDF с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
