---
title: C++ でタグ付けされた PDF のコンテンツを検証する
linktitle: タグ付けされたコンテンツの抽出
type: docs
weight: 20
url: /ja/cpp/extract-tagged-content-from-tagged-pdfs/
description: C++ でタグ付けされた PDF コンテンツにアクセスし、構造のルートと子要素を検証して、アクセシビリティメタデータを更新する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF 構造のルートを検証し、タグ付けされたコンテンツを更新する
Abstract: Aspose.PDF for C++ を使用して、タグ付けされたコンテンツコンテナおよび論理構造のルートにアクセスする方法を学びます。子要素を検証し、そのコンテンツおよびアクセシビリティメタデータを更新します。
---

Aspose.PDF for C++ を使用して、タグ付けされたコンテンツコンテナにアクセスし、PDF ドキュメントの論理構造を検証します。これらの例では、メタデータの初期化、構造ルートへのアクセス、および子要素の検証・変更を示します。

## タグ付けされたコンテンツコンテナの取得

タグ付けされたコンテンツにアクセスし、ドキュメントのメタデータを定義する。

この例は新しいドキュメントを作成します；既存の PDF からテキストを抽出しません。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、[get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/). を使用してその [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) を取得してください。
1. [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) と [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/). を使用して文書のタイトルと語言語を設定してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用してドキュメントを保存してください。

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void GetTaggedContent(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Simple Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");
    document->Save(outputFile);
}
```

## 構造ルートにアクセス

構造ツリーのルートとドキュメントのルート要素を取得します。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、[ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) を [get_TaggedContent()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_taggedcontent/). で取得してください。
1. [SetTitle()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/) と [SetLanguage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/). を使用してドキュメントのタイトルと言語を設定してください。
1. [get_StructTreeRootElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/). を使用して構造ツリーのルートを取得してください。
1. [get_RootElement()](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/). を使用してドキュメントのルートを取得してください。
1. 両方の根の文字列表現を出力してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). でドキュメントを保存してください。

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/Element.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/ElementList.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructTreeRootElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void GetRootStructure(System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto taggedContent = document->get_TaggedContent();
    taggedContent->SetTitle(u"Tagged Pdf Document");
    taggedContent->SetLanguage(u"en-US");

    std::cout << "StructTreeRootElement: " << taggedContent->get_StructTreeRootElement()->ToString() << std::endl;
    std::cout << "RootElement: " << taggedContent->get_RootElement()->ToString() << std::endl;

    document->Save(outputFile);
}
```

## 子要素を検査して更新する

既存の構造ツリーからアクセシビリティプロパティを読み取り、入れ子になった要素を更新する。

このサンプルでは、根がインデックス1に子要素を含んでいることを前提としています。同じインデックス付けを別のドキュメントに適用する前に、入力構造を検査してください。

1. タグ付けされた入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開き、その [ITaggedContent](https://reference.aspose.com/pdf/cpp/aspose.pdf.tagged/itaggedcontent/). を取得してください。
1. [get_ChildElements()](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/element/). を使用して構造ツリーのルート子要素を読み取ってください。
1. 該当する各子要素を [StructureElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.logicalstructure/structureelement/) にキャストし、そのタイトル、言語、実際のテキスト、展開テキスト、代替テキストを出力します。
1. インデックス 1 のルート子要素を選択し、その子要素を順番に処理します。
1. 該当する各子要素のメタデータを更新します。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用してドキュメントを保存してください。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Tagged/ITaggedContent.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/Element.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/ElementList.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructTreeRootElement.h>
#include <Aspose.PDF.Cpp/Tagged/LogicalStructure/StructureElement.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Tagged;
using namespace Aspose::Pdf::LogicalStructure;

void AccessChildElements(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto taggedContent = document->get_TaggedContent();

    auto elementList = taggedContent->get_StructTreeRootElement()->get_ChildElements();
    for (const auto& element : elementList) {
        if (auto structureElement = System::ExplicitCast<StructureElement>(element)) {
            std::cout << "StructureElement properties - "
            << "title: " << structureElement->get_Title()
            << ", language: " << structureElement->get_Language()
            << ", actual_text: " << structureElement->get_ActualText()
            << ", expansion_text: " << structureElement->get_ExpansionText()
            << ", alternative_text: " << structureElement->get_AlternativeText() << std::endl;
        }
    }

    auto firstChild = taggedContent->get_RootElement()->get_ChildElements()->idx_get(1);
    for (const auto& element : firstChild->get_ChildElements()) {
        if (auto structureElement = System::ExplicitCast<StructureElement>(element)) {
            structureElement->set_Title(u"title");
            structureElement->set_Language(u"fr-FR");
            structureElement->set_ActualText(u"actual text");
            structureElement->set_ExpansionText(u"exp");
            structureElement->set_AlternativeText(u"alt");
        }
    }

    document->Save(outputFile);
}
```
