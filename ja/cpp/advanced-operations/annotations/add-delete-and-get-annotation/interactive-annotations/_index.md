---
title: C++ におけるインタラクティブ アノテーション
linktitle: インタラクティブ アノテーション
type: docs
weight: 60
url: /ja/cpp/interactive-annotations/
description: PDF リンクを追加、検査、削除し、Aspose.PDF for C++ を使用して線アノテーション、ナビゲーション ボタン、印刷ボタンを作成します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ において PDF リンクとナビゲーション ボタンを作成する
Abstract: Aspose.PDF for C++ を使用して URI リンクの作成方法、リンク矩形の検査方法、リンクアノテーションの削除方法を学びます。サンプルでは、ポップアップ付きの線、前ページ・次ページ ボタン、名前付きアクションを使用した印刷ボタンも追加します。
---

これらの例では、URIリンク、ポップアップ付きの行、ページナビゲーションボタン、および印刷ボタンを作成します。リンクおよびボタンアクションを実行するには、対応するアクションをサポートするPDFビューアが必要です。

スニペットには、例の名前空間とインクルードファイルが保持され、Aspose.PDF for C++ SDKが構成されていることを前提としています。既存のPDFを開く関数は、通常その最初のページを使用します。期待されるテキスト、注釈、またはメディアリソースを含むPDFを指定してください。座標は指定されたフィクスチャから取得されるため、他のドキュメントに対しては調整が必要です。

## 行アンノテーションを追加

ページ1に線注釈を作成し、そのタイトル、色、開始スタイル、終了スタイル、幅、境界線、ポップアップを設定し、更新された PDF を保存してください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初の[Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)を取得し、指定された座標を使用して[LineAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/lineannotation/)を作成してください。
1. 例に示された注釈プロパティを構成してください。
1. [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/). を追加してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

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

namespace WorkingWithAnnotationsExamples::Interactive {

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

} // namespace WorkingWithAnnotations::Interactive
```

## URIリンクの追加

ページ1で"file"の最初の出現箇所を検索し、その矩形領域上にhttps://www.aspose.comへのリンクを配置してください。ソースページにはそのテキストが含まれている必要があります。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/). というテキストを検索する
1. 最初に一致するフラグメントの上に[LinkAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/linkannotation/)を作成してください。
1. リンクに [GoToURIAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotouriaction/) を割り当てます。
1. [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/). アノテーションオブジェクトを追加してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して結果を保存してください。

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/LinkAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToURIAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::Interactive {

    void LinkAdd(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        auto textFragmentAbsorber = MakeObject<TextFragmentAbsorber>(u"file");
        document->get_Pages()->idx_get(1)->Accept(textFragmentAbsorber);

        auto phoneNumberFragment = textFragmentAbsorber->get_TextFragments()->idx_get(1);
        auto linkAnnotation = MakeObject<LinkAnnotation>(
            document->get_Pages()->idx_get(1),
            phoneNumberFragment->get_Rectangle());
        linkAnnotation->set_Action(MakeObject<GoToURIAction>(u"https://www.aspose.com"));

        document->get_Pages()->idx_get(1)->get_Annotations()->Add(linkAnnotation);
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Interactive
```

## リンク注釈の取得

最初のページにあるリンク注釈を検索し、そのBounding rectangle（バウンディング・レクタングル）を出力してください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初のページ [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) コレクションを反復処理します。
1. 注釈を [AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/). を使用してフィルターします
1. 一致する[Annotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/)の長方形を読み取り、出力してください。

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

namespace WorkingWithAnnotationsExamples::Interactive {

void LinkGet(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Link) {
            std::cout << annotation->get_Rect()->ToString() << std::endl;
        }
    }
}

} // namespace WorkingWithAnnotations::Interactive
```

## リンク注釈の削除

最初のページでリンク注釈を収集し、その後、収集したオブジェクトを削除します。列挙中は、収集対象が変更されません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初のページ [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) コレクションを繰り返し処理し、[AnnotationType](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationtype/). でフィルタリングしてください。
1. collection を変更する前に、一致する注釈を収集してください。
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

namespace WorkingWithAnnotationsExamples::Interactive {

    void LinkDelete(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile);
        std::vector<SharedPtr<Annotation>> toDelete;
        for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
            if (annotation->get_AnnotationType() == AnnotationType::Link) {
                toDelete.push_back(annotation);
            }
        }
        for (auto& annotation : toDelete) {
            document->get_Pages()->idx_get(1)->get_Annotations()->Delete(annotation);
        }
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Interactive
```

## ページナビゲーションボタンの追加

ページを追加し、各ページに「前へ」ボタンと「次へ」ボタンを追加します。各ボタンは、あらかじめ定義された名前付きアクションを実行します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/). を通じてページを追加する
1. [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) を、その矩形、ラベル、および外観とともに作成してください。
1. 前のページまたは次のページへのナビゲーションに [NamedAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/namedaction/) を割り当てます。
1. [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/). でボタンを登録する
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/NamedAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/PredefinedAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;

namespace WorkingWithAnnotationsExamples::Interactive {

void NavigationButtonsAdd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Pages()->Add();

    struct ButtonConfig { String name; double xPos; PredefinedAction action; };
    const ButtonConfig buttonConfigs[] = {
        {u"Previous Page", 120.0, PredefinedAction::PrevPage},
        {u"Next Page", 230.0, PredefinedAction::NextPage}
    };
    for (auto& page : document->get_Pages()) {
        for (const auto& config : buttonConfigs) {
            auto rect = MakeObject<Rectangle>(config.xPos, 10.0, config.xPos + 100, 40.0, true);
            auto button = MakeObject<ButtonField>(page, rect);
            button->set_PartialName(config.name);
            button->set_Value(config.name);
            button->get_Characteristics()->set_Border(Color::get_Red()->ToRgb());
            button->get_Characteristics()->set_Background(Color::get_Orange()->ToRgb());
            button->get_Actions()->set_OnReleaseMouseBtn(MakeObject<NamedAction>(config.action));
            document->get_Form()->Add(StaticCast<Field>(button));
        }
    }
    document->Save(outputFile);
}

} // namespace WorkingWithAnnotations::Interactive
```

## 印刷ボタンの追加

新しい1ページのPDFを作成し、ユーザーがボタンを離した際に印刷アクションを要求するボタンを配置します。

1. PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で作成してください。
1. [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/). を通じてページを追加してください。
1. [ButtonField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/buttonfield/) を作成し、そのラベルと境界線を設定してください。
1. File_Print を使用して [NamedAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/namedaction/) を割り当てます。
1. [Form::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/add/).のフィールドを追加してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationActionCollection.h>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Border.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/BorderStyle.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Characteristics.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ButtonField.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/NamedAction.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/PredefinedAction.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Forms;

namespace WorkingWithAnnotationsExamples::Interactive {

    void PrintButtonAdd(System::String outputFile)
    {
        auto document = MakeObject<Document>();
        auto page = document->get_Pages()->Add();

        auto rect = MakeObject<Rectangle>(72, 748, 164, 768, true);
        auto printButton = MakeObject<ButtonField>(page, rect);
        printButton->set_AlternateName(u"Print current document");
        printButton->set_Color(Color::get_Black());
        printButton->set_PartialName(u"printBtn1");
        printButton->set_Value(u"Print Document");
        printButton->get_Actions()->set_OnReleaseMouseBtn(
            MakeObject<NamedAction>(PredefinedAction::File_Print));

        auto border = MakeObject<Border>(printButton);
        border->set_Style(BorderStyle::Solid);
        border->set_Width(2);
        printButton->set_Border(border);

        printButton->get_Characteristics()->set_Border(Color::get_Blue()->ToRgb());
        printButton->get_Characteristics()->set_Background(Color::get_LightBlue()->ToRgb());

        document->get_Form()->Add(StaticCast<Field>(printButton));
        document->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::Interactive
```
