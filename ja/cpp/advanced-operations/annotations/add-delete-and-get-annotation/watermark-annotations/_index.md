---
title: C++での透かし注釈
linktitle: 透かし注釈
type: docs
weight: 70
url: /ja/cpp/watermark-annotations/
description: PDF ページでテキスト透かし注釈を追加し、その矩形を検査し、Aspose.PDF for C++ を使用して透かし注釈を削除する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++でのテキスト透かし注釈の作成と管理
Abstract: Aspose.PDF for C++ を使用して複数行のテキスト透かし注釈を作成し、そのフォント、サイズ、色、不透明度を設定します。また、サンプルでは透かし注釈の矩形を読み取り、最初のページから透かし注釈を削除します。
---

3行のテキストを含む透かし注釈を作成し、透かし矩形を検査する、または最初のページから透かし注釈を削除します。作成サンプルでは Arial、25ポイント、青色のテキスト、不透明度0.5を使用しています。

スニペットは例の名前空間とインクルードファイルを保持します。Aspose.PDF が C++ SDK 用に設定されていることを前提としています。既存の PDF を開く関数は通常、最初のページを使用します。期待されるテキスト、注釈、またはメディアリソースを含む PDF を提供してください。座標は提供されたフィクスチャから取得されており、他のドキュメントに合わせて調整する必要があります。

## 透かし注釈の追加

Arial フォント、サイズ 25 ポイント、透明度 0.5 で、ページ 1 に 3 行の青い透かしを配置します。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を使用して入力の PDF を開いてください。
1. 対象矩形を使用して [WatermarkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/watermarkannotation/) を作成してください。
1. [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/). で追加してください。
1. [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) をフォント、サイズ、色で設定してください。
1. 不透明度を設定し、テキスト行に [SetTextAndState()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/watermarkannotation/settextandstate/). を提供します。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <system/array.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WatermarkAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Watermark {

void WatermarkAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);

    auto watermarkAnnotation = MakeObject<WatermarkAnnotation>(
            page,
            MakeObject<Rectangle>(100, 100, 400, 200, true));

    page->get_Annotations()->Add(watermarkAnnotation);

    auto textState = MakeObject<TextState>();
    textState->set_ForegroundColor(Color::get_Blue());
    textState->set_FontSize(25);
    textState->set_Font(FontRepository::FindFont(u"Arial"));

    watermarkAnnotation->set_Opacity(0.5);
    watermarkAnnotation->SetTextAndState(MakeArray<String>({u"HELLO", u"Line 1", u"Line 2"}), textState);

    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Watermark
```

## 透かし注釈の取得

最初のページ上の透かし注釈を検索し、その境界矩形を出力します。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で入力 PDF を開いてください。
1. 最初のページの [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) コレクションを反復処理します。
1. [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/). を使用して注釈をフィルタリングしてください。
1. 一致する [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) 四角形を読み取り、印刷してください。

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Watermark {

void WatermarkGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto a : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (a->get_AnnotationType() == AnnotationType::Watermark) {
            std::cout << a->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Watermark
```

## 透かし注釈の削除

最初のページの透かし注釈を収集し、収集したオブジェクトを削除します。列挙中にコレクションは変更されません。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で入力 PDF を開いてください。
1. 最初のページ [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) コレクションを繰り返し処理し、[AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/). でフィルターします。
1. コレクションを変更する前に、一致する注釈を収集します。
1. 収集した各注釈を [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/). で削除してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Watermark {

void WatermarkDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto a : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (a->get_AnnotationType() == AnnotationType::Watermark) {
            toDelete.push_back(a);
        }
    }
    for (auto a : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(a);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Watermark
```
