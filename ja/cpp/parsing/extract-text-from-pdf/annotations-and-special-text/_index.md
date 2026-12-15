---
title: C++での注釈と特殊テキストの抽出
linktitle: 注釈と特殊テキスト
type: docs
weight: 40
url: /ja/cpp/annotation-and-special-text/
description: Aspose.PDF for C++ を使用して PDF からハイライトされたテキスト、スタンプの表示テキスト、上付き・下付き文字のフラグを読み取ります。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ での PDF のハイライト、スタンプテキスト、テキストフラグの読み取り
Abstract: Aspose.PDF for C++ を使用してハイライトされたテキストおよびスタンプの表示テキストを読み取る方法を学びます。追加の例として、ページのテキストを読み取ったり、テキストフラグメントを検査して上付き・下付き文字のフラグを検出します。
---

Aspose.PDF for C++ を使用して PDF からハイライトされたテキスト、スタンプの表示テキスト、上付き・下付き文字のフラグを読み取ります。

## ハイライトされたテキストの抽出

ページ1のハイライト注釈でマークされたテキストを読み取ります。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開きます。 として開いてください。
1. 最初のページの注釈を反復処理します。
1. ハイライト注釈を選択し、[HighlightAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/highlightannotation/) にキャストします。
1. [GetMarkedText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/highlightannotation/) を呼び出し、結果を出力します。

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/HighlightAnnotation.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractHighlightedText(String inputFile) {
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Highlight) {
            auto highlightAnnotation = System::ExplicitCast<Aspose::Pdf::Annotations::HighlightAnnotation>(annotation);
            System::Console::WriteLine(highlightAnnotation->GetMarkedText());
        }
    }
}
```

## スタンプの外観テキストの抽出

ページ1のスタンプアノテーションの標準外観からテキストを読み取ります。

抽出可能なテキストを含む適切な標準外観が必要です。画像のみのスタンプには OCRは実行されません。

1. 入力の PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. 最初のページのアノテーションを反復処理し、スタンプを選択してください。
1. [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/). を作成してください。
1. 通常の外観エントリ N を取得し、XForm にキャストします。
1. 吸収体を使用して外観を検査し、そのテキストを出力してください。

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AppearanceDictionary.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/StampAnnotation.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/XForm.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void ExtractStampText(String inputFile) {
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        if (annotation->get_AnnotationType() == AnnotationType::Stamp) {
            auto textAbsorber = MakeObject<TextAbsorber>();
            auto ap = annotation->get_Appearance()->idx_get(u"N");
            textAbsorber->Visit(System::ExplicitCast<XForm>(ap));
            System::Console::WriteLine(textAbsorber->get_Text());
        }
    }
}
```

## 特別なテキストを含むページテキストの抽出

選択したページからテキスト断片を抽出し、それらを結合して保存します。

関数名は ExtractSuperSubText ですが、この例ではすべてのページテキストを抽出します。上付き文字や下付き文字のフィルタリングは行いません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開いてください。 として開いてください。
1. [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/). を作成してください。
1. ページ番号を選択し、アブソーバーで Accept() を呼び出してください。
1. 抽出したテキストをファイルに出力してください。

```cpp
#include <system/console.h>
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>


using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void ExtractSuperSubText(String inputFile, String outputFile, int pageNumber) {
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->idx_get(pageNumber)->Accept(absorber);
    System::IO::File::WriteAllText(outputFile, absorber->get_Text());
}
```

## 上付き文字と下付き文字のフラグを検証する

選択されたページ上のすべてのフラグメントについて、テキストとフォーマットのフラグを報告する

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/). を使用してページ番号を処理する
1. 抽出されたフラグメントを順に処理する。
1. 各フラグメントのテキストおよびそのテキスト状態から上付き文字・下付き文字のフラグを読み込んでください。
1. 詳細を出力ファイルに書き込んでください。

```cpp
#include <system/console.h>
#include <system/io/file.h>
#include <system/text/string_builder.h>
#include <system/environment.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

void ExtractSuperSubDetails(String inputFile, String outputFile, int pageNumber) {
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->idx_get(pageNumber)->Accept(absorber);
    auto details = MakeObject<System::Text::StringBuilder>();
    for (auto& fragment : absorber->get_TextFragments()) {
        details->Append(u"Text: '")->Append(fragment->get_Text())
            ->Append(u"' | Superscript: ")->Append(fragment->get_TextState()->get_Superscript())
            ->Append(u" | Subscript: ")->Append(fragment->get_TextState()->get_Subscript())
            ->Append(System::Environment::get_NewLine());
    }
    System::IO::File::WriteAllText(outputFile, details->ToString());
}
```
