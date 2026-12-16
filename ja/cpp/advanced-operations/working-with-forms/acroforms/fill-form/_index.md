---
title: C++ で PDF のフォームフィールドに入力する。
linktitle: AcroForm に入力する。
type: docs
weight: 20
url: /ja/cpp/fill-form/
description: 既存の PDF フォームで、選択された名前付きフィールドに Aspose.PDF for C++ を使用して入力する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++で名前付き AcroForm フィールドに入力
Abstract: Aspose.PDF for C++ の Form ファサードを使用して、既存のフィールド名と一致させ、値を割り当てる方法を学びます。例では、選択した 4 つのフィールドに入力し、更新された PDF を保存します。
---

## 選択した名前付きフィールドに入力

一致するフィールド名のみが入力されます。サンプルは FillField() のブール結果を検査しません。

1. 入力 PDF 用の [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) ファサードを作成してください。
1. 氏名（名）、氏名（姓）、都市、国向けに指定された名前と値を準備します。
1. FieldNames を走査し、4つの対象名と一致させます。
1. 一致するフィールドに対して [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) 上で [FillField()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) を呼び出してください。
1. ファサードを outputFile に保存し、それを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void FillForm(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    const String names[] = {u"First Name", u"Last Name", u"City", u"Country"};
    const String values[] = {u"Alexander_New", u"Greenfield_New", u"Yellowtown_New", u"Redland_New"};
    for (const auto &fieldName : form->get_FieldNames())
        for (int i = 0; i < 4; ++i)
            if (fieldName == names[i])
                form->FillField(fieldName, values[i]);
    form->Save(outputFile);
    form->Close();
}
```
