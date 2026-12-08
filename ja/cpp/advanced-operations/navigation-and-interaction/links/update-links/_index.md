---
title: C++ の PDF リンクを更新
linktitle: リンクを更新
type: docs
weight: 20
url: /ja/cpp/update-links/
description: PDF リンクの色を変更し、リンク領域内のテキストの色を再設定し、Aspose.PDF for C++ を使用してウェブ先の URI を更新します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ の PDF リンク外観と URI ターゲットを変更
Abstract: Aspose.PDF for C++ を使用して、1 ページ目のリンク注釈の色、テキストの外観、ウェブ先を更新します。テキスト色サンプルはリンク矩形を拡張し、生成された領域でテキストフラグメントを検索します。
---

これらの例は、ページ 1 の既存のリンクを変更します。リンク注釈を含む PDF を使用してください。URI の更新は GoToURIAction を持つリンクにのみ適用されます。

C++ SDK の Aspose.PDF を設定し、ファイルを保存するサンプルを実行する前に出力ディレクトリを作成してください。スニペットには、ソースのインクルード、関数のパラメータ、座標、アクション設定が保持され、プロジェクトランナーヘッダーは省略されます。

## リンク注釈の色を変更

ページ1の各リンク注釈を赤に設定します。ファイル名とは異なり、このサンプルでは色のみを変更し、境界線の幅や点線の設定は変更しません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. ページ1の注釈を [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/). でフィルタリングしてください。
1. 一致するオブジェクトを [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/). にキャスト
1. 注釈 [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/set_color/) を赤に設定してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void LinkAnnotationUpdateBorder(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link && System::ExplicitCast<LinkAnnotation>(annotation)) {
            auto linkAnnotation = System::ExplicitCast<LinkAnnotation>(annotation);
            linkAnnotation->set_Color(Color::get_Red());
        }
    }

    document->Save(outputFile);
}
```

## リンク領域のテキストの色の変更

各ページの1つのリンクについて、その矩形を各辺方向に2単位拡大し、一致するテキスト断片を赤に設定します。このコードは注釈の矩形そのものを変更し、近くのテキストを含めることができます。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 各リンク注釈の矩形を [Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/). 経由で取得してください。
1. [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) プロパティを通じてその座標を拡張します。
1. [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) を作成し、[TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/). で制限します
1. ページ 1 にアクセスし、各フラグメントの[TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) 前景色を赤に設定してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void LinkAnnotationUpdateTextColor(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link) {
            auto absorber = MakeObject<TextFragmentAbsorber>();
            auto rect = annotation->get_Rect();
            rect->set_LLX(rect->get_LLX() - 2);
            rect->set_LLY(rect->get_LLY() - 2);
            rect->set_URX(rect->get_URX() + 2);
            rect->set_URY(rect->get_URY() + 2);
            absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(rect));
            absorber->Visit(document->get_Pages()->idx_get(1));
            for (const auto& textFragment : absorber->get_TextFragments()) {
                textFragment->get_TextState()->set_ForegroundColor(Color::get_Red());
            }
        }
    }

    document->Save(outputFile);
}
```

## ウェブリンクの宛先を更新します

ページ 1 上の既存の GoToURIAction のターゲットを https://www.aspose.com. に変更します。その他のリンクアクションタイプはスキップされます。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 1 ページ目に [LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/) オブジェクトをフィルタリングしてください。
1. 各アクションを[GoToURIAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/).で確認してください。
1. [URI](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/set_uri/)を置換用URLに設定してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).で結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToURIAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void LinkAnnotationUpdateWebDestination(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (const auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link && System::ExplicitCast<LinkAnnotation>(annotation)) {
            auto linkAnnotation = System::ExplicitCast<LinkAnnotation>(annotation);
            if (System::ExplicitCast<GoToURIAction>(linkAnnotation->get_Action())) {
                auto action = System::ExplicitCast<GoToURIAction>(linkAnnotation->get_Action());
                action->set_URI(u"https://www.aspose.com");
            }
        }
    }
    document->Save(outputFile);
}
```
