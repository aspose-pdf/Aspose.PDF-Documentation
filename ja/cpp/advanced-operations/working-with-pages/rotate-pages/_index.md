---
title: C++ で PDF のページを回転させる
linktitle: ページの回転
type: docs
weight: 90
url: /ja/cpp/rotate-pages/
description: Aspose.PDF for C++ を使用して、PDF ドキュメントのすべてのページの回転角度を 90 度に設定する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF のすべてのページの回転角度を 90 度に設定する方法を学ぶ
Abstract: Aspose.PDF for C++ を使用して、PDF ドキュメント内の各ページを順次処理し、各ページの回転角度を設定する方法を学びます。この例では、すべてのページに 90 度の回転を適用し、結果を保存します。
---

C++ 用の Aspose.PDF を使用して、PDF のすべてのページの回転角度を 90 度に設定する。

## すべてのページを90度回転させます

この例では、既存の回転に90度を加えるのではなく、絶対的な回転値として90度を設定します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. すべての[Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).を繰り返し処理する
1. [Rotation](https://reference.aspose.com/pdf/cpp/aspose.pdf/rotation/).から回転を90度に設定してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).で結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>

using namespace System;
using namespace Aspose::Pdf;

void RotatePage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    for (const auto& page : document->get_Pages()) {
        page->set_Rotate(Rotation::on90);
    }
    document->Save(outputFile);
}
```
