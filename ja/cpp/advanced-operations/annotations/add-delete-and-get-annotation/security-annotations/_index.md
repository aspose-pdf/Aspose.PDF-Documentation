---
title: C++ のセキュリティ アノテーション
linktitle: セキュリティ アノテーション
type: docs
weight: 75
url: /ja/cpp/security-annotations/
description: テキストと画像領域をマークして削除（赤塗り）し、Aspose.PDF for C++ を使用して PDF ファイル内の既存の削除アノテーションを適用します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF コンテンツをマークし、削除を適用する
Abstract: Aspose.PDF for C++ を使用して、マッチするテキストと選択した画像領域を削除用にマークする方法を学びます。別々の例では、削除マーカーの保存と、最初のページで既存の削除を適用する Redact() の呼び出しを区別しています。
---

削除には 2 つの段階があります：コンテンツのマークと削除の適用です。MarkTextRedaction と RedactArea は Redact() を呼び出さずに削除アノテーションを保存します。ApplyRedaction は最初のページで既存の削除を適用します。

MarkTextRedaction はすべてのページを検索しますが、ApplyRedaction は最初のページのみを処理します。他のページに赤塗り消しを適用するには、そのイテレーションを拡張する必要があります。

スニペットには例示用の名前空間とインクルードファイルがそのまま保持され、C++ SDK の Aspose.PDF が設定されていることを前提としています。既存の PDF を開く関数は、通常、その最初のページを使用します。期待されるテキスト、注釈、またはメディアリソースを含む PDF を指定してください。座標は提供されたフィクスチャから取得されるため、他の文書に応じて調整してください。

## 既存の赤塗り消しの適用

ページ 1 の編集注釈を収集し、保存する前にそれぞれ適用します。Redact() が呼び出されると、マークされたコンテンツが削除されます。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初のページの注釈を [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/). でフィルタリングしてください。
1. マッチを [RedactionAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/redactionannotation/) オブジェクトとして収集します。
1. 各収集された注釈に対して [Redact()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/redactionannotation/redact/) を呼び出してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で結果を保存してください。

```cpp
#include <vector>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/RedactionAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Security {

void ApplyRedaction(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    std::vector<SharedPtr<RedactionAnnotation>> redactionAnnotations;
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Redaction) {
            redactionAnnotations.push_back(ExplicitCast<RedactionAnnotation>(annotation));
        }
    }
    for (auto redactionAnnotation : redactionAnnotations) {
        redactionAnnotation->Redact();
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Security
```

## 削除対象となる一致するテキストにマークを付けます

searchTermとして提供された正規表現を使用してすべてのページを検索します。 REDACTEDオーバーレイを繰り返し使用して削除注釈を追加します。この関数はそれらを実際に適用しません。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を使用して入力 PDF を開いてください。
1. [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) を作成し、検索語（searchTerm）と正規表現の有効化（[TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/).）を設定してください。
1. ドキュメントのページを検索し、一致するテキストの矩形を取得します
1. 各一致箇所に対して [RedactionAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/redactionannotation/) を作成し、オーバーレイと色を設定してください。
1. [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/). を使用して注釈を追加してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して結果を保存してください。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/RedactionAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Security {

void MarkTextRedaction(System::String inputFile, System::String outputFile, System::String searchTerm)
{
    auto document = MakeObject<Document>(inputFile);
    auto textFragmentAbsorber = MakeObject<TextFragmentAbsorber>(searchTerm);
    auto textSearchOptions = MakeObject<TextSearchOptions>(true);
    textFragmentAbsorber->set_TextSearchOptions(textSearchOptions);
    document->get_Pages()->Accept(textFragmentAbsorber);

    for (auto textFragment : textFragmentAbsorber->get_TextFragments()) {
        auto page = textFragment->get_Page();
        auto redactionAnnotation = MakeObject<RedactionAnnotation>(page, textFragment->get_Rectangle());
        redactionAnnotation->set_FillColor(Color::get_Gray());
        redactionAnnotation->set_BorderColor(Color::get_Red());
        redactionAnnotation->set_Color(Color::get_White());
        redactionAnnotation->set_OverlayText(u"REDACTED");
        redactionAnnotation->set_TextAlignment(HorizontalAlignment::Center);
        redactionAnnotation->set_Repeat(true);
        page->get_Annotations()->Add(redactionAnnotation, true);
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Security
```

## 画像の範囲を抹消対象としてマークします

ページ 1 の2番目の画像配置を見つけ、その矩形をレダクション用にマークしてください。画像配置は少なくとも2つ存在する必要があります。その名前にもかかわらず、この関数は Redact() を呼び出しません。

1. PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/). を使用して最初のページへ移動してください。
1. 2番目の [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) 矩形を取得してください。
1. [RedactionAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/redactionannotation/). を作成し、設定してください。
1. [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/). を通じてそれを追加してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).で結果を保存してください。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/RedactionAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Security {

void RedactArea(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto imagePlacementAbsorber = MakeObject<ImagePlacementAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    page->Accept(imagePlacementAbsorber);

    auto targetRect = imagePlacementAbsorber->get_ImagePlacements()->idx_get(2)->get_Rectangle();
    auto redactionAnnotation = MakeObject<RedactionAnnotation>(page, targetRect);
    redactionAnnotation->set_FillColor(Color::get_Gray());
    redactionAnnotation->set_BorderColor(Color::get_Red());
    redactionAnnotation->set_Color(Color::get_White());
    redactionAnnotation->set_OverlayText(u"REDACTED");
    redactionAnnotation->set_TextAlignment(HorizontalAlignment::Center);
    redactionAnnotation->set_Repeat(true);

    page->get_Annotations()->Add(redactionAnnotation, true);
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Security
```
