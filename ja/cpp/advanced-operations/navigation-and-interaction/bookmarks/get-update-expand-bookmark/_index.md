---
title: C++ における PDF のブックマークの取得、更新および展開
linktitle: ブックマークの取得、更新および展開
type: docs
weight: 20
url: /ja/cpp/get-update-and-expand-bookmark/
description: Aspose.PDF for C++ を使用して、ブックマークのタイトル、スタイル、ページ番号を読み取り、子ブックマークを更新し、最上位レベルのアウトラインを展開します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ における PDF のアウトラインターゲットの検査およびブックマーク表示の更新
Abstract: Aspose.PDF for C++ を使用してブックマークのプロパティおよび宛先ページ番号を読み取ります。また、これらの例では、最初の子ブックマークを更新し、ドキュメントを最上位レベルのアウトラインが展開された状態で表示するように設定します。
---

これらの例を使用して、アウトラインのプロパティを検査または既存のブックマークを変更します。更新の例では、少なくとも1つの子を備えた最上位レベルの最初のエントリが必要です。

C++ SDK の Aspose.PDF を設定し、ファイルを保存するサンプルを実行する前に出力ディレクトリを作成してください。スニペットには、プロジェクト・ランナーのヘッダーを除き、ソースのインクルード、関数のパラメータ、座標、およびアクション設定がそのまま保持されます。

## トップレベルのブックマークを読み取ります

各トップレベルブックマークのタイトル、斜体フラグ、太字フラグ、および色を表示します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 1始まりの [OutlineCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/) インデックスを順に処理します。
1. [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) のタイトルとスタイルプロパティを読み取り、表示してください。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetBookmarks(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto outlineItem = document->get_Outlines()->idx_get(i);
        std::cout << outlineItem->get_Title() << std::endl;
        std::cout << outlineItem->get_Italic() << std::endl;
        std::cout << outlineItem->get_Bold() << std::endl;
        std::cout << outlineItem->get_Color().ToString() << std::endl;
    }
}
```

## 子ブックマークを読む

最上位ブックマークのプロパティと、その直下の子ブックマークの同じプロパティを出力します。例では、より深いレベルには再帰しません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. ドキュメント [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/). を反復処理する
1. 各 [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) を読み取り、そのタイトルとスタイルを出力してください。
1. 項目の直下の子要素を列挙し、それらのプロパティを出力してください。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/Bookmarks.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetChildBookmarks(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto outlineItem = document->get_Outlines()->idx_get(i);
        std::cout << outlineItem->get_Title() << std::endl;
        std::cout << outlineItem->get_Italic() << std::endl;
        std::cout << outlineItem->get_Bold() << std::endl;
        std::cout << outlineItem->get_Color().ToString() << std::endl;
        int count = outlineItem->get_Count();
        if (count > 0) {
            std::cout << "Child Bookmarks" << std::endl;
            for (int j = 1; j <= outlineItem->get_Count(); j++) {
                auto childOutlineItem = outlineItem->idx_get(j);
                std::cout << childOutlineItem->get_Title() << std::endl;
                std::cout << childOutlineItem->get_Italic() << std::endl;
                std::cout << childOutlineItem->get_Bold() << std::endl;
                std::cout << childOutlineItem->get_Color().ToString() << std::endl;
            }
        }
    }
}
```

## ブックマークのページ番号を読み取る

PdfBookmarkEditor を使用してブックマークを抽出し、タイトル、対象ページ、アクションを出力します。インデントは各ブックマークのレベルから構築されます。

1. [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/) を作成し、入力 PDF をバインドします。
1. [ExtractBookmarks()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/extractbookmarks/). を呼び出してください。
1. 各 [Bookmark](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/bookmark/) のレベル、タイトル、ページ番号、アクションを読み取り、出力してください。
1. [PdfBookmarkEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfbookmarkeditor/). を閉じてください。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Facades/Bookmark.h>
#include <Aspose.PDF.Cpp/Facades/Bookmarks.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfBookmarkEditor.h>
#include <Aspose.PDF.Cpp/Page.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetBookmarkPageNumber(System::String inputFile)
{
    auto bookmarkEditor = MakeObject<PdfBookmarkEditor>();

    bookmarkEditor->BindPdf(inputFile);
    for (const auto& bookmark : bookmarkEditor->ExtractBookmarks()) {
        String levelSeparator = u"";
        for (int i = 0; i < bookmark->get_Level(); i++) {
            levelSeparator += u"----";
        }

        std::cout << levelSeparator << " Title: " << bookmark->get_Title() << std::endl;
        std::cout << levelSeparator << " Page Number: " << bookmark->get_PageNumber() << std::endl;
        std::cout << levelSeparator << " Page Action: " << bookmark->get_Action() << std::endl;
    }

    bookmarkEditor->Close();
}
```

## 子のブックマークを更新する

最初の最上位ブックマークの最初の子を選択し、名前を「Updated Outline」に変更して、太字および斜体のテキストを有効にします。入力にはその階層構造が含まれている必要があります。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を使用して入力 PDF を開いてください。
1. ドキュメントの概要ツリーから最初の [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) を取得してください。
1. [idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/idx_get/). を使用してその最初の子を選択してください。
1. 子のタイトル、斜体フラグ、および太字フラグを設定してください。
1. 結果を[Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void UpdateBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto outline = document->get_Outlines()->idx_get(1);
    auto childOutline = outline->idx_get(1);
    childOutline->set_Title(u"Updated Outline");
    childOutline->set_Italic(true);
    childOutline->set_Bold(true);

    document->Save(outputFile);
}
```

## トップレベルのブックマークを展開する

文書のページモードを UseOutlines に設定し、各トップレベルのブックマークを開いた状態にマークします。例では、すべての子孫に対して再帰的に Open を設定しません。

1. PDF を[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).で開いてください。
1. [Document::set_PageMode()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_pagemode/) を UseOutlines に設定してください。
1. トップレベルの [OutlineCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/). を反復処理する
1. 各項目に対して [OutlineItemCollection::set_Open()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/set_open/) を true に設定してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/DOM/PageMode.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExpandedBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->set_PageMode(PageMode::UseOutlines);
    for (int i = 1; i <= document->get_Outlines()->get_Count(); i++) {
        auto item = document->get_Outlines()->idx_get(i);
        item->set_Open(true);
    }
    document->Save(outputFile);
}
```
