---
title: C++ のシェイプ アノテーション
linktitle: シェイプ アノテーション
type: docs
weight: 20
url: /ja/cpp/shape-annotations/
description: PDF ドキュメントにおいて、Aspose.PDF for C++ を使用して、正方形、円、多角形、ポリライン、線のアノテーションを追加、検査、削除します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF シェイプ アノテーションを描画および管理する
Abstract: Aspose.PDF for C++ を使用して正方形、円、多角形、ポリライン、線のアノテーションを追加します。例では、色、塗り、透明度、枠線、ポップアップを設定し、アノテーションのジオメトリを検査する方法と、タイプ別にアノテーションを削除する方法を示します。
---

shapeアノテーションは、領域をマークし、最初のページにチェック用の形状を描画します。この例では、正方形、円、多角形、折れ線、直線を作成し、各タイプの形状を検査および削除する方法を示します。

スニペットには、例として使用される名前空間およびインクルードファイルがそのまま保持されています。これらはAspose.PDF for C++ SDKが設定されていることを前提としています。既存のPDFを開く関数は、通常、その最初のページを使用します。期待されるテキスト、注釈、またはメディアリソースを含むPDFを指定してください。座標は提供されたfixtureから取得されるため、他のドキュメントに対しては調整が必要です。

## 円の注釈を追加

ページ1に円の注釈を作成し、そのタイトル、色、内部色、不透明度、ポップアップを設定して、更新されたPDFを保存してください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初の[Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)を取得し、指定された座標を使用して[CircleAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/circleannotation/)を作成してください。
1. 例に示されたアノテーションのプロパティを設定してください。
1. [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/). を通じて追加してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/CircleAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PopupAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Shape {

void CircleAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto circleAnnotation = MakeObject<CircleAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(270, 160, 483, 383, true));
    circleAnnotation->set_Title(u"John Smith");
    circleAnnotation->set_Color(Color::get_Red());
    circleAnnotation->set_InteriorColor(Color::get_MistyRose());
    circleAnnotation->set_Opacity(0.5);
    circleAnnotation->set_Popup(MakeObject<PopupAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(842, 316, 1021, 459, true)));

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(circleAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Shape
```

## 円のアノテーションの取得

最初のページ上的の円の注釈を検索し、そのバウンディング・レクタングル（Bounding Rectangle）を出力してください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初のページ [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) コレクションを繰り返し処理します。
1. 注釈を[AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).でフィルタリングしてください。
1. 一致する[Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/)の長方形を読み取り、表示してください。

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

namespace WorkingWithAnnotationsExamples::Shape {

void CircleAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Circle) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Shape
```

## 円の注釈を削除

最初のページで円の注釈を収集し、その後、収集したオブジェクトを削除します。列挙中に収集内容は変更されません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初のページ [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) コレクションを反復処理し、[AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/). でフィルタリングしてください。
1. コレクションを修正する前に、一致する注釈を収集してください。
1. 各収集したアノテーションを削除します [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で結果を保存してください。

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

namespace WorkingWithAnnotationsExamples::Shape {

void CircleAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Circle) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Shape
```

## 行注釈の追加

ページ1に線注釈を作成し、そのタイトル、色、開始スタイル、終了スタイル、幅、枠線、ポップアップを設定し、更新されたPDFを保存してください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初の[Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)を取得し、指定された座標を使って[LineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/lineannotation/)を作成してください。
1. 例に示されたアノテーションのプロパティを設定してください。
1. [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/).を通じて追加してください。
1. 結果を[Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).で保存してください。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LineAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LineEnding.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PopupAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Shape {

void LineAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto lineAnnotation = MakeObject<LineAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(550, 93, 562, 439, true),
            MakeObject<Point>(556, 99),
            MakeObject<Point>(556, 443));
    lineAnnotation->set_Title(u"John Smith");
    lineAnnotation->set_Color(Color::get_Red());
    lineAnnotation->set_StartingStyle(LineEnding::OpenArrow);
    lineAnnotation->set_EndingStyle(LineEnding::OpenArrow);

    auto border = MakeObject<Border>(lineAnnotation);
    border->set_Width(3);
    lineAnnotation->set_Border(border);

    auto popup = MakeObject<PopupAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(842, 124, 1021, 266, true));
    lineAnnotation->set_Popup(popup);

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(lineAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Shape
```

## 行の注釈の取得

最初のページにある行アノテーションを検索し、その開始座標と終了座標を出力してください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初のページ [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) コレクションを反復処理します。
1. [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/). を使用して注釈をフィルタリングしてください。
1. 各マッチを[LineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/lineannotation/)にキャストし、その開始位置と終了位置を出力してください。

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LineAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Shape {

void LineAnnotationsGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Line) {
            auto la = ExplicitCast<LineAnnotation>(annotation);
            std::cout << "[" << la->get_Starting()->get_X() << "," << la->get_Starting()->get_Y()
        << "]-[" << la->get_Ending()->get_X() << "," << la->get_Ending()->get_Y() << "]" << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Shape
```

## 行アノテーションを削除

最初のページで線の注釈を収集し、その後、収集したオブジェクトを削除します。列挙中にコレクションは変更されません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初のページ [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) コレクションを繰り返し処理し、[AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/). でフィルタリングしてください。
1. コレクションを修正する前に、一致する注釈を収集してください。
1. 各収集された注釈を [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/). で削除してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で結果を保存してください。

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

namespace WorkingWithAnnotationsExamples::Shape {

void LineAnnotationsDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : page->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Line) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        page->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Shape
```

## 多角形の注釈を追加

ページ1にポリゴン注釈を作成し、そのタイトル、色、内部色、不透明度を設定し、更新されたPDFを保存してください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初の[Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)を取得し、指定された座標を使って[PolygonAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/polygonannotation/)を作成してください。
1. 例に示されたアノテーションのプロパティを設定してください。
1. [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/). を通じて追加してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <system/array.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PolygonAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Shape {

void PolygonAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto polygonAnnotation = MakeObject<PolygonAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(200, 300, 400, 400, true),
            MakeArray<SharedPtr<Point>>({
                    MakeObject<Point>(200, 300),
                    MakeObject<Point>(220, 300),
                    MakeObject<Point>(250, 330),
                    MakeObject<Point>(300, 304),
                    MakeObject<Point>(300, 400)
            }));
    polygonAnnotation->set_Title(u"John Smith");
    polygonAnnotation->set_Color(Color::get_Blue());
    polygonAnnotation->set_InteriorColor(Color::get_BlueViolet());
    polygonAnnotation->set_Opacity(0.25);

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(polygonAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Shape
```

## ポリゴンアノテーションの取得

1ページ目のポリゴン注釈を探して、そのバウンディング矩形を表示します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初のページ [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) コレクションを繰り返し処理します。
1. アノテーションを [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/). でフィルタリングしてください。
1. 一致する[Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/)矩形を読み取り、表示してください。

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

namespace WorkingWithAnnotationsExamples::Shape {

void PolygonAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Polygon) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Shape
```

## 多角形アノテーションの削除

最初のページでポリゴン注釈を収集し、その後、収集したオブジェクトを削除します。列挙中にコレクションは変更されません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初のページ[Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/)コレクションを反復処理し、[AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).でフィルタリングしてください。
1. コレクションを修正する前に、一致する注釈を収集してください。
1. 各収集された注釈を [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/). で削除してください。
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

namespace WorkingWithAnnotationsExamples::Shape {

void PolygonAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Polygon) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Shape
```

## ポリライン注釈を追加

ページ1にポリライン注釈を作成し、そのタイトル、色、ポップアップを設定した後、更新されたPDFを保存してください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初の[Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)を取得し、指定された座標を使用して[PolylineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/polylineannotation/)を作成してください。
1. 例に示されたアノテーションのプロパティを設定してください。
1. [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/). を追加してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).で結果を保存してください。

```cpp
#include <system/array.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PolylineAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PopupAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Shape {

void PolylineAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto polylineAnnotation = MakeObject<PolylineAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(270, 193, 571, 383, true),
            MakeArray<SharedPtr<Point>>({
                    MakeObject<Point>(545, 150),
                    MakeObject<Point>(545, 190),
                    MakeObject<Point>(667, 190),
                    MakeObject<Point>(667, 110),
                    MakeObject<Point>(626, 111)
            }));
    polylineAnnotation->set_Title(u"John Smith");
    polylineAnnotation->set_Color(Color::get_Red());
    polylineAnnotation->set_Popup(MakeObject<PopupAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(842, 196, 1021, 338, true)));

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(polylineAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Shape
```

## 折れ線アノテーションの取得

最初のページにあるポリラインアノテーションを探し、そのバウンディング矩形を表示します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初のページ [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) コレクションを繰り返し処理してください。
1. [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/). を使用して注釈をフィルタリングしてください。
1. 一致する [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) の長方形を読み取り、表示してください。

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

namespace WorkingWithAnnotationsExamples::Shape {

void PolylineAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::PolyLine) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Shape
```

## ポリライン注釈の削除

最初のページで折れ線注釈を収集し、その後、収集したオブジェクトを削除します。列挙中には収集内容が変更されません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初のページ [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) コレクションを反復処理し、[AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/). でフィルターします
1. コレクションを修正する前に、一致する注釈を収集してください。
1. [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/).で収集された各注釈を削除してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で結果を保存してください。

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

namespace WorkingWithAnnotationsExamples::Shape {

void PolylineAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::PolyLine) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Shape
```

## 四角形の注釈を追加

ページ1に四角形の注釈を作成し、そのタイトル、色、内部色、不透明度を設定して、更新されたPDFを保存してください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初の[Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)を取得し、指定された座標を使用して[SquareAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/squareannotation/)を作成してください。
1. 例に示されたアノテーションのプロパティを設定してください。
1. [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/). を通じて追加してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で結果を保存してください。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/SquareAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Shape {

void SquareAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto squareAnnotation = MakeObject<SquareAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(60, 600, 250, 450, true));
    squareAnnotation->set_Title(u"John Smith");
    squareAnnotation->set_Color(Color::get_Blue());
    squareAnnotation->set_InteriorColor(Color::get_BlueViolet());
    squareAnnotation->set_Opacity(0.25);

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(squareAnnotation);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Shape
```

## 正方形の注釈の取得

最初のページにある四角形の注釈を検索し、その境界矩形を表示します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初のページ [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) コレクションを反復処理します。
1. 注釈を[AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).でフィルターする
1. 一致する[Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/)の矩形を読み取り、出力してください。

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

namespace WorkingWithAnnotationsExamples::Shape {

void SquareAnnotationGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Square) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Shape
```

## 正方形の注釈を削除

1ページ目に四角形アノテーションを収集し、その後、収集されたオブジェクトを削除します。列挙中は、コレクションは変更されません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初のページ [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) コレクションを反復処理し、[AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/). でフィルターする
1. コレクションを修正する前に、一致する注釈を収集してください。
1. 各収集された注釈を [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/). で削除してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で結果を保存してください。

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

namespace WorkingWithAnnotationsExamples::Shape {

void SquareAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Square) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Shape
```
