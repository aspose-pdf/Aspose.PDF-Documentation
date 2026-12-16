---
title: C++ の PDF から画像を削除する
linktitle: 画像を削除する
type: docs
weight: 20
url: /ja/cpp/delete-images-from-pdf-file/
description: Aspose.PDF for C++ を使用して、最初の PDF ページから最初の画像リソースを削除する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ の PDF から埋め込み画像リソースを削除する
Abstract: Aspose.PDF for C++ を使用して PDF ページから画像リソースを削除する方法を学びます。例では、最初のページから最初の画像を削除し、変更されたドキュメントを保存します。
---

C++ 用に Aspose.PDF を使用して、最初の PDF ページから最初の画像リソースを削除する。

## 最初の画像リソースの削除

The PDF must contain page 1 and at least one image resource on that page. This example does not iterate through every page or image.

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ページ1を選択し、その [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/). を取得してください。
1. 画像コレクションに対して [Delete(1)](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) を呼び出してください。
1. PDF を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void DeleteImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->Delete(1);
    document->Save(outputFile);
}
```
