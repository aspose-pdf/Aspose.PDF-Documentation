---
title: "C++ でのベクトル图形の操作"
linktitle: "ベクトル图形の操作"
type: docs
weight: 110
url: /ja/cpp/working-with-vector-graphics/
description: "GraphicsAbsorber を使用して、PDF ページ間でベクトル图形を検査、移動、削除およびコピーする方法（Aspose.PDF for C++）。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++ での GraphicsAbsorber を使用した PDF ベクトル要素の検査および変更"
Abstract: "GraphicsAbsorber を使用して Aspose.PDF for C++ でベクトル要素とその演算子をPDFページ上で検査します。本例では、要素の移動、位置フィルターによる削除、および個々の要素またはコレクションに基づく方法での新しいページへの図形のコピーを実施します。"
---

Aspose.PDF for C++ は、既存の [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) 内のベクター画像を検査・修正するための PDF クラスを提供します。ページにアクセスしてそのグラフィック要素を取得し、その後、各要素のプロパティを検査・位置を変更・削除・または他のページにコピーすることが可能です。

以下の例は最初のページを対象としているため、入力 PDF には少なくとも1ページが含まれている必要があります。各関数は入力 PDF のパスを受け取ります。ドキュメントを修正する例は、出力 PDF のパスも受け取ります。スニペットを使用する前に Aspose.PDF for C++ SDK を設定してください。

## ベクター画像の検査

GraphicsAbsorber は、選択されたページからグラフィック要素を読み取ります。この例では、各要素のソースページ番号、位置、およびオペレータ数を表示します。修正された PDF を保存したり、グラフィックを別のファイルにエクスポートしたりは行いません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) で開いてください。
1. [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) を作成し、最初のページに対して [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) を呼び出してください。
1. [GraphicsAbsorber::get_Elements()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/get_elements/) を走査します。
1. [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/) のソースページ、位置、および演算子を読み取り、それらの値を出力してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <system/collections/list.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void UsingGraphicsAbsorber(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    graphicsAbsorber->Visit(page);
    for (auto element : graphicsAbsorber->get_Elements())
    {
        std::cout << "Page Number: " << element->get_SourcePage()->get_Number() << std::endl;
        std::cout << "Position: (" << element->get_Position()->get_X() << ", "
                  << element->get_Position()->get_Y() << ")" << std::endl;
        std::cout << "Number of Operators: " << element->get_Operators()->get_Count() << std::endl;
    }
}
```

## ベクターグラフィックの移動

最初のページにある抽出されたすべてのグラフィック要素を、X 座標に 150 を加算し、Y 座標から 10 を減算して移動します。この例では、保存前に absorber を介して変更を一括処理します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) で開いてください。
1. [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) を作成し、最初のページに対して [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) を呼び出してください。
1. ゾーン[GraphicsAbsorber::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/suppressupdate/)を交換する前に呼び出してください。
1. 各[GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/)の位置を読み取ってください。
1. [set_Position()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/set_position/)と、シフトされた座標を含む[Point](https://reference.aspose.com/pdf/cpp/aspose.pdf/point/)を使用して、その新しい位置を設定してください。
1. 待機中の更新を適用するために[GraphicsAbsorber::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/resumeupdate/)を呼び出してください。
1. 結果を[Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void MoveGraphics(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    graphicsAbsorber->Visit(page);
    graphicsAbsorber->SuppressUpdate();
    for (auto element : graphicsAbsorber->get_Elements())
    {
        auto position = element->get_Position();
        element->set_Position(MakeObject<Point>(position->get_X() + 150, position->get_Y() - 10));
    }
    graphicsAbsorber->ResumeUpdate();
    document->Save(outputFile);
}
```

## ベクター画像の削除

### 個々の要素の削除

矩形（70、248、170、252）を定義し、Position が Rectangle::Contains(position, false) を満たす要素を削除します。これは位置ベースのフィルターであり、図形全体が矩形内にあるか、矩形と交差するかどうかをテストするものではありません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) で開いてください。
1. [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) を作成し、最初のページに対して [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) を呼び出してください。
1. ターゲット [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) を作成してください。
1. 要素を変更する前に [GraphicsAbsorber::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/suppressupdate/) を呼び出してください。
1. 各要素の位置を[Rectangle::Contains()](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/contains/)で確認してください。
1. 一致する要素に対して[GraphicElement::Remove()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/remove/)を呼び出してください。
1. 待機中の更新を適用するために[GraphicsAbsorber::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/resumeupdate/)を呼び出してください。
1. 結果を[Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void RemoveGraphicsMethod1(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    auto rectangle = MakeObject<Rectangle>(70, 248, 170, 252, true);
    graphicsAbsorber->Visit(page);
    graphicsAbsorber->SuppressUpdate();
    for (auto element : graphicsAbsorber->get_Elements())
    {
        if (rectangle->Contains(element->get_Position(), false))
        {
            element->Remove();
        }
    }
    graphicsAbsorber->ResumeUpdate();
    document->Save(outputFile);
}
```

### 要素のコレクションの削除

同じ位置フィルターを使用してまず一致する要素を収集し、その後そのコレクションをPage::DeleteGraphics()に渡します。このバージョンはページのContentsコレクションを通じて更新を一括で処理します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) で開いてください。
1. [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) を作成し、最初のページで [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) を呼び出してください。
1. [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) と空の [GraphicElementCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelementcollection/) を作成してください。
1. [Rectangle::Contains()](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/contains/) を使用して各要素の位置をテストし、一致する要素をコレクションに追加してください。
1. ページの「目次」コレクションで [OperatorCollection::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/suppressupdate/) を呼び出してください。
1. [Page::DeleteGraphics()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/deletegraphics/) を使用して、収集した要素を削除してください。
1. ページ「Contents」コレクション内で[OperatorCollection::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/resumeupdate/)を呼び出してください。
1. 結果を[Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void RemoveGraphicsMethod2(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);
    auto rectangle = MakeObject<Rectangle>(70, 248, 170, 252, true);
    graphicsAbsorber->Visit(page);
    auto removedElements = MakeObject<GraphicElementCollection>();
    for (auto element : graphicsAbsorber->get_Elements())
    {
        if (rectangle->Contains(element->get_Position(), false))
        {
            removedElements->Add(element);
        }
    }
    page->get_Contents()->SuppressUpdate();
    page->DeleteGraphics(removedElements);
    page->get_Contents()->ResumeUpdate();
    document->Save(outputFile);
}
```

## ベクター画像を別のページにコピーします

### 要素を個別に追加します

同一ドキュメントに新しいページを追加し、最初のページから各グラフィック要素をAddOnPage()でコピーします。入力ドキュメントに既に複数のページが含まれている場合、新しいページは必ずしもページ2とは限りません。本例では、抽出されたグラフィックをコピーしており、入力元ページ全体をコピーしているわけではありません。

1. 入力PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)で開いてください。
1. 最初のページを取得し、[PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) を使用して宛先ページを追加してください。
1. [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) を作成し、最初のページで [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) を呼び出してください。
1. 宛先ページのコンテンツ コレクションで [OperatorCollection::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/suppressupdate/) を呼び出してください。
1. 抽出された要素を繰り返し処理し、宛先ページに対して [GraphicElement::AddOnPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/addonpage/) を呼び出してください。
1. 宛先ページのコンテンツ コレクションで [OperatorCollection::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/resumeupdate/) を呼び出してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) を使用して保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void AddToAnotherPageMethod1(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page1 = document->get_Pages()->idx_get(1);
    auto page2 = document->get_Pages()->Add();
    graphicsAbsorber->Visit(page1);
    page2->get_Contents()->SuppressUpdate();
    for (auto element : graphicsAbsorber->get_Elements())
    {
        element->AddOnPage(page2);
    }
    page2->get_Contents()->ResumeUpdate();
    document->Save(outputFile);
}
```

### 要素コレクションの追加

新しいページを追加し、抽出されたグラフィック要素のコレクションを AddGraphics() に渡します。これにより、各要素に対して AddOnPage() を個別に呼び出す代わりに、コレクションベースの代替手段が提供されます。

1. PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) で開いてください。
1. [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) で宛先ページを追加します。
1. [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) を作成し、最初のページに対して [Visit()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/visit/) を呼び出してください。
1. 宛先ページの Contents コレクションに対して [OperatorCollection::SuppressUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/suppressupdate/) を呼び出してください。
1. [Page::AddGraphics()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addgraphics/) を使用して、抽出されたコレクションをコピーしてください。
1. ターゲットページの「Contents」コレクション上で [OperatorCollection::ResumeUpdate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/resumeupdate/) を呼び出してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void AddToAnotherPageMethod2(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page1 = document->get_Pages()->idx_get(1);
    auto page2 = document->get_Pages()->Add();
    graphicsAbsorber->Visit(page1);
    page2->get_Contents()->SuppressUpdate();
    page2->AddGraphics(graphicsAbsorber->get_Elements());
    page2->get_Contents()->ResumeUpdate();
    document->Save(outputFile);
}
```
