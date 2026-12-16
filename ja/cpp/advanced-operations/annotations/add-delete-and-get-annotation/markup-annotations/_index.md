---
title: C++ のマークアップ注釈
linktitle: マークアップ注釈
type: docs
weight: 30
url: /ja/cpp/markup-annotations/
description: Aspose.PDF for C++ を使用して、PDF ファイル内の付箋、キャレット マーカー、およびグループ化された置換注釈を追加、検査、削除します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF にレビュー ノートと置換マークアップを追加する
Abstract: Aspose.PDF for C++ を使用して、付箋、キャレット マーカー、およびグループ化された置換マークアップを追加、検査、削除します。例では、基になるページテキストを変更せずに、返信プロパティを介して取り消し線をキャレットに関連付ける方法を示しています。
---

ステッキーノートとキャレットマークを使用して PDF を確認します。置換注釈は、キャレットとグループ化された取り消し線を組み合わせたもので、基盤となるページのテキストを置き換えることなく、レビューのマークアップを記録します。

スニペットには、例としての名前空間とインクルードファイルがそのまま維持されています。これらは Aspose.PDF for C++ SDK が設定済みであることを前提としています。既存の PDF を開く関数は、一般にその最初のページを使用します。期待されるテキスト、注釈、またはメディアリソースを含む PDF を提供してください。座標は提供されたフィクスチャから取得されるため、他のドキュメントに対しては調整が必要です。

## キャレット注釈を追加

ページ1にキャレット注釈を作成し、そのタイトル、件名、フラグ、色、ポップアップを設定して、更新されたPDFを保存してください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初の[Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)を取得し、指定された座標を使用して[CaretAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/caretannotation/)を作成してください。
1. 例に示されているアノテーションプロパティを構成してください。
1. [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/). を追加してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/CaretAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PopupAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

    void CaretAnnotationsAdd(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto page = document->get_Pages()->idx_get(1);

        auto caretAnnotation = MakeObject<CaretAnnotation>(
            page,
            MakeObject<Rectangle>(299.988, 713.664, 308.708, 720.769, true));
        caretAnnotation->set_Title(u"Aspose User");
        caretAnnotation->set_Subject(u"Inserted text 1");
        caretAnnotation->set_Flags(AnnotationFlags::Print);
        caretAnnotation->set_Color(Color::get_Blue());
        caretAnnotation->set_Popup(MakeObject<PopupAnnotation>(
            page,
            MakeObject<Rectangle>(310, 713, 410, 730, true)));
        page->get_Annotations()->Add(caretAnnotation);

        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Markup
```

## キャレット注釈を取得

最初のページのキャレット注釈を探し、そのバウンディング・レクタングルを印刷します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初のページ [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) コレクションを反復処理してください。
1. アノテーションを[AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/).でフィルタリングしてください。
1. 一致する[Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/)の矩形を読み取り、それらを出力してください。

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

namespace WorkingWithAnnotationsExamples::Markup {

void CaretAnnotationsGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    for (auto& annot : page->get_Annotations()) {
        if (annot->get_AnnotationType() == AnnotationType::Caret) {
            std::cout << annot->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Markup
```

## キャレット注釈を削除

最初のページでキャレット注釈を収集し、その後、収集したオブジェクトを削除します。列挙中、コレクションは変更されません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初のページ [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) コレクションを反復処理し、[AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/). でフィルターします
1. コレクションを変更する前に、一致するアノテーションを収集してください。
1. 各収集された注釈を [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/). で削除してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).で結果を保存してください。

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

namespace WorkingWithAnnotationsExamples::Markup {

    void CaretAnnotationsDelete(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto page = document->get_Pages()->idx_get(1);

        std::vector<SharedPtr<Annotation>> caretAnnotations;
        for (auto& annot : page->get_Annotations()) {
            if (annot->get_AnnotationType() == AnnotationType::Caret) {
                caretAnnotations.push_back(annot);
            }
        }
        for (auto& annot : caretAnnotations) {
            page->get_Annotations()->Delete(annot);
        }
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Markup
```

## グループ化された置換マーカーの追加

青いキャレットと取り消し線を作成し、その後、取り消し線をキャレットにリンクしてグループ化された返信として記録します。これにより、ページのテキストを変更せずに提案された置換を記録します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. ポップアップ付きの[CaretAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/caretannotation/)を作成してください。
1. [StrikeOutAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/strikeoutannotation/) を作成し、その四隅のポイントを設定してください。
1. [InReplyTo](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/markupannotation/set_inreplyto/) をキャレットに設定し、グループ返信タイプを使用してください。
1. [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/). で注釈オブジェクトを追加してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <system/array.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/CaretAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PopupAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/ReplyType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/StrikeOutAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

    void ReplaceAnnotationsAdd(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto page = document->get_Pages()->idx_get(1);

        auto caretAnnotation = MakeObject<CaretAnnotation>(
            page,
            MakeObject<Rectangle>(361.246, 727.908, 370.081, 735.107, true));
        caretAnnotation->set_Flags(AnnotationFlags::Print);
        caretAnnotation->set_Subject(u"Inserted text 2");
        caretAnnotation->set_Title(u"Aspose User");
        caretAnnotation->set_Color(Color::get_Blue());
        caretAnnotation->set_Popup(MakeObject<PopupAnnotation>(
            page,
            MakeObject<Rectangle>(310, 713, 410, 730, true)));

        auto strikeoutAnnotation = MakeObject<StrikeOutAnnotation>(
            page,
            MakeObject<Rectangle>(318.407, 727.826, 368.916, 740.098, true));
        strikeoutAnnotation->set_Color(Color::get_Blue());
        strikeoutAnnotation->set_QuadPoints(MakeArray<SharedPtr<Point>>({
                MakeObject<Point>(321.66, 739.416),
                MakeObject<Point>(365.664, 739.416),
                MakeObject<Point>(321.66, 728.508),
                MakeObject<Point>(365.664, 728.508)
            }));
        strikeoutAnnotation->set_Subject(u"Cross-out");
        strikeoutAnnotation->set_InReplyTo(caretAnnotation);
        strikeoutAnnotation->set_ReplyType(ReplyType::Group);

        page->get_Annotations()->Add(caretAnnotation);
        page->get_Annotations()->Add(strikeoutAnnotation);

        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Markup
```

## グループ化された置換マークアップの取得

最初のページにある取り消し線注釈を検査し、注釈にInReplyToターゲットおよびGroup返信タイプが存在する場合にのみ矩形を出力します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/) で注釈をフィルターし、打ち消し線を [StrikeOutAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/strikeoutannotation/). にキャストする
1. [MarkupAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/markupannotation/) の返信プロパティを確認し、一致する四角形を印刷してください。

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/ReplyType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/StrikeOutAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

void ReplaceAnnotationsGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    for (auto& annot : page->get_Annotations()) {
        if (annot->get_AnnotationType() == AnnotationType::StrikeOut) {
            auto sa = ExplicitCast<StrikeOutAnnotation>(annot);
            if (sa->get_InReplyTo() != nullptr && sa->get_ReplyType() == ReplyType::Group) {
                std::cout << "Replace annotation rect: " << sa->get_Rect()->ToString() << std::endl;
            }
        }
    }
}

} // namespace WorkingWithAnnotations::Markup
```

## ストライクアウト注釈の削除

最初のページにあるすべての削除注釈を収集し、削除します。この機能は削除対象をグループ化された置換マークアップに限定せず、また明示的に削除記号（カレット）を削除しません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初のページ [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) コレクションを反復処理し、[AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/). でフィルターします
1. コレクションを変更する前に、一致するアノテーションを収集してください。
1. [AnnotationCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/delete/). で収集された各アノテーションを削除してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).で結果を保存してください。

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/StrikeOutAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

    void ReplaceAnnotationsDelete(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto page = document->get_Pages()->idx_get(1);

        std::vector<SharedPtr<StrikeOutAnnotation>> replaceAnnotations;
        for (auto& annot : page->get_Annotations()) {
            if (annot->get_AnnotationType() == AnnotationType::StrikeOut) {
                replaceAnnotations.push_back(ExplicitCast<StrikeOutAnnotation>(annot));
            }
        }
        for (auto& annot : replaceAnnotations) {
            page->get_Annotations()->Delete(annot);
        }
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Markup
```

## テキスト注釈の追加

ページ1にテキスト注釈を作成し、そのタイトル、件名、内容、フラグ、色、アイコン、開閉状態、ポップアップ設定を構成したうえで、更新されたPDFを保存します。注釈のテキストは、提供された例から逐語的に保持されます。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初の[Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)を取得し、指定された座標を持つ[TextAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/textannotation/)を作成してください。
1. 例に示されているアノテーションプロパティを構成してください。
1. [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/). を通じて追加してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationFlags.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/PopupAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/TextAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/TextIcon.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Markup {

void TextAnnotationAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textAnnotation = MakeObject<TextAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(299.988, 613.664, 428.708, 680.769, true));
    textAnnotation->set_Title(u"Aspose User");
    textAnnotation->set_Subject(u"Sticky Note");
    textAnnotation->set_Contents(u"This is a text annotation added by Aspose.PDF for Java");
    textAnnotation->set_Flags(AnnotationFlags::Print);
    textAnnotation->set_Color(Color::get_Blue());
    textAnnotation->set_Icon(TextIcon::Help);

    auto popup = MakeObject<PopupAnnotation>(
            document->get_Pages()->idx_get(1),
            MakeObject<Rectangle>(428.708, 613.664, 528.708, 713.664, true));
    popup->set_Open(true);
    textAnnotation->set_Popup(popup);

    document->get_Pages()->idx_get(1)->get_Annotations()->Add(textAnnotation, false);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Markup
```

## テキスト注釈の取得

1ページ目のテキスト注釈を探し、そのバウンディング矩形を表示します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初のページ [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) コレクションを繰り返し処理します。
1. 注釈を [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/). を使用してフィルターします
1. 一致する[Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/)矩形を読み取り、出力してください。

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

namespace WorkingWithAnnotationsExamples::Markup {

    void TextAnnotationGet(System::String inputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
            if (annotation->get_AnnotationType() == AnnotationType::Text) {
                std::cout << annotation->get_Rect()->ToString() << std::endl;
            }
        }
    }

} // namespace WorkingWithAnnotations::Markup
```

## テキスト注釈を削除

最初のページでテキストアノテーションを収集し、その後、収集したオブジェクトを削除します。列挙中は収集内容は変更されません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初のページ [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) コレクションを反復処理し、[AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/). でフィルターします
1. コレクションを変更する前に、一致するアノテーションを収集してください。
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

namespace WorkingWithAnnotationsExamples::Markup {

void TextAnnotationDelete(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<Annotation>> toDelete;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Text) {
            toDelete.push_back(annotation);
        }
    }
    for (auto& annotation : toDelete) {
        document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Markup
```
