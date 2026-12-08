---
title: C++ における PDF フォーム Xオブジェクトの削除
linktitle: フォーム Xオブジェクトの削除
type: docs
weight: 70
url: /ja/cpp/remove-form/
description: Aspose.PDF for C++ を使用して、最初の PDF ページからすべてのフォーム Xオブジェクトまたは選択されたタイプライター リソースを削除します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ でページ Form XObject リソースを削除
Abstract: Aspose.PDF for C++ を使用してページ Form XObject リソースをクリアまたは選択的に削除する方法を学びます。これらの例は、インタラクティブな AcroForm フィールドを削除するのではなく、最初のページのリソース コレクションに対して操作します。
---

## 最初のページの Form XObjects をクリア

これは、ページ1のすべてのForm XObjectリソースを削除します。インタラクティブなフォームフィールドを表さないものも含まれます。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ページ1のリソースから [XFormCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/xformcollection/) を取得してください。
1. コレクションに対して Clear() を呼び出してください。
1. PDF を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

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

## 一致する Typewriter XObjects の削除

削除前に名前を収集することで、列挙中にそのコレクションを変更することを回避できます。AcroForm フィールドを名前で削除するには、「変更 AcroForm ガイド」をご参照ください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. 1 ページ目の [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) リソースを列挙してください。
1. IT がタイプライターで、サブタイプがフォームの場合にリソース名を収集します。
1. 収集した名前を [XFormCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/xformcollection/). から削除してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して PDF を保存してください。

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
