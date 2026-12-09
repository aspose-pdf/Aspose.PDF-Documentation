---
title: "使用 C++ 删除 PDF 表单 XObjects"
linktitle: "移除表单 XObjects"
type: docs
weight: 70
url: /zh/cpp/remove-form/
description: "使用 Aspose.PDF for C++ 从第一个 PDF 页面中删除所有表单 XObjects 或选定的打字机资源。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 删除页面表单 XObject 资源。"
Abstract: "学习如何使用 Aspose.PDF for C++ 清除或选择性删除页面表单 XObject 资源。这些示例作用于第一个页面资源集合，而不是删除交互式 AcroForm 字段。"
---

## 清除第一个页面的表单 XObjects

这会移除第 1 页上的所有表单 XObject 资源，包括任何不表示交互式表单字段的资源。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 从第 1 页资源中检索 [XFormCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/xformcollection/)。
1. 在集合上调用 Clear()。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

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

## 删除匹配的打字机 XObject

在删除之前收集名称可以避免在枚举集合时更改集合。要按名称删除 AcroForm 字段，请使用 Modify AcroForm 指南。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 在第一页上枚举 [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) 资源。
1. 当 IT 为打字机且子类型为表单时，收集资源名称。
1. 从 [XFormCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/xformcollection/) 中删除已收集的名称。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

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
