---
title: C++ における PDF 演算子の操作
linktitle: 演算子の使用
type: docs
weight: 80
url: /ja/cpp/operators/
description: PDF 演算子を使用して画像の追加、選択されたグラフィックス命令の削除、および Aspose.PDF for C++ を用いた再利用可能な XForm の描画を行います。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ での PDF コンテンツストリームの制御と XForm の再利用
Abstract: Aspose.PDF for C++ を使用したページコンテンツストリームの操作方法を学習します。これらの例では、グラフィックス状態および変換演算子を用いて画像を配置し、選択されたパス描画演算子を削除し、再利用可能な XForm を通じて画像を2回描画します。
---

PDF 演算子は、コンテンツストリーム内の命令であり、テキスト、画像、ベクターグラフィックスの描画方法を制御します。Aspose.PDF for C++ は、これらの命令をページの Contents コレクションおよび Aspose::Pdf::Operators 名前空間内のクラスを通じて提供します。

描画指示や変換を直接制御する必要がある場合は、演算子を使用してください。次の例は、既存の PDF の最初のページを変更します。各関数は、入力 PDF パスと出力 PDF パスを受け取ります。

## PDF 演算子を使用して画像の追加

この例は、入力 PDF と同じディレクトリから PDFOperators.jpg をロードし、最初のページリソースに追加します。その後、画像を描画するための演算子を付加します。

GSave は現在のグラフィックス状態を保持し、ConcatenateMatrix は画像を拡大縮小および位置決めし、Do は名前付き画像リソースを描画し、GRestore は以前の状態を復元します。マトリックスは、現在の座標系で (100, 100) に平行移動された 100×100 の配置を指定します。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を使用して入力 PDF を開いてください。
1. PDFOperators.jpg をファイルストリームとして開いてください。
1. 最初のページを取得し、そのページの [Resources.Images](https://reference.aspose.com/pdf/cpp/aspose.pdf/resources/get_images/) コレクションに画像を追加してください。
1. [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) を追加して、グラフィック状態を保持します。
1. [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/) を追加して、画像のスケールと位置を設定してください。
1. 返された画像リソース名で [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) を追加します。
1. [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) を追加して、グラフィック状態を復元します。
1. 出力 PDF を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存し、画像ストリームを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <system/collections/list.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void AddImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto image = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"PDFOperators.jpg"));
    auto page = document->get_Pages()->idx_get(1);
    auto name = page->get_Resources()->get_Images()->Add(image);
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(100, 0, 0, 100, 100, 100));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    document->Save(outputFile);
    image->Close();
}
```

## 選択したグラフィック演算子の削除

この例では、最初のページのコンテンツストリームから Stroke、ClosePathStroke、Fill 演算子を収集し、列挙後に削除します。演算子を先に収集することで、イテレーション中にコレクションを変更するのを防ぎます。

この例は、ページのコンテンツストリームからこれらの演算子タイプのみを削除します。画像リソースを削除したり、XForms を再帰的に編集したり、すべてのパス塗装演算子を対象にしたりはしません。ストリーム内の他の命令は残っているため、結果を元のドキュメントと比較して確認してください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. 最初のページ [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/) コレクションを取得してください。
1. 削除する [Operator](https://reference.aspose.com/pdf/cpp/aspose.pdf/operator/) オブジェクトを保持するリストを作成してください。
1. コンテンツストリームを繰り返し処理し、[Stroke](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/stroke/),、[ClosePathStroke](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/closepathstroke/),、および[Fill](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/fill/)オペレーターを収集します。
1. [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/operatorcollection/delete/) を呼び出して、[Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/). から収集された演算子を削除してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して更新された PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <system/collections/list.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void RemoveGraphics(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto contents = document->get_Pages()->idx_get(1)->get_Contents();
    auto removed = MakeObject<System::Collections::Generic::List<SharedPtr<Operator>>>();
    for (auto& item : contents)
    {
        if (System::ExplicitCast<Stroke>(item)
            || System::ExplicitCast<ClosePathStroke>(item)
            || System::ExplicitCast<Fill>(item))
            removed->Add(item);
    }
    contents->Delete(removed);
    document->Save(outputFile);
}
```

## ページ上に再利用可能な XForm を描画する

XForm は、コンテンツストリームを複数回描画できるフォーム XObject です。この例では sample-cover.jpg を含む XForm を作成し、最初のページに 2 回描画します。

画像ファイルは入力 PDF と同じディレクトリに配置する必要があります。フォーム内の行列は画像を 200×200 ユニットに拡大します。その後、ページ演算子はフォームを (100, 500) および (100, 300) に平行移動し、同じフォームリソースを再利用します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) で開き、sample-cover.jpg 画像ストリームを使用してください。
1. 最初のページとその [Contents](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_contents/) コレクションを取得してください。
1. 既存のページコンテンツの前に [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) を挿入し、後に [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) を追加してグラフィックス状態を分離します。
1. 新しい描画操作のために [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) を追加してください。
1. [XForm::CreateNewForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/createnewform/) を使用して [XForm](https://reference.aspose.com/pdf/cpp/aspose.pdf/xform/) を作成し、ページの [Resources.Forms](https://reference.aspose.com/pdf/cpp/aspose.pdf/resources/get_forms/) コレクションに登録してください。
1. [XImageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/add/). を使用して画像をフォームリソースに追加してください。
1. [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), および [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) をフォームのコンテンツ・ストリームに追加してください。
1. 各位置で、個別の [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), および [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) のシーケンスを使用してフォームを描画します。
1. ページのグラフィック状態を復元します。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) を使用して出力 PDF を保存し、画像ストリームを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/XForm.h>
#include <Aspose.PDF.Cpp/XFormCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;


void DrawXForm(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto image = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample-cover.jpg"));
    auto page = document->get_Pages()->idx_get(1);
    auto contents = page->get_Contents();
    contents->Insert(1, MakeObject<GSave>());
    contents->Add(MakeObject<GRestore>());
    contents->Add(MakeObject<GSave>());
    auto form = XForm::CreateNewForm(page, document);
    page->get_Resources()->get_Forms()->Add(form);
    form->get_Contents()->Add(MakeObject<GSave>());
    form->get_Contents()->Add(MakeObject<ConcatenateMatrix>(200, 0, 0, 200, 0, 0));
    auto name = form->get_Resources()->get_Images()->Add(image);
    form->get_Contents()->Add(MakeObject<Do>(name));
    form->get_Contents()->Add(MakeObject<GRestore>());
    for (int y : {500, 300})
    {
        contents->Add(MakeObject<GSave>());
        contents->Add(MakeObject<ConcatenateMatrix>(1, 0, 0, 1, 100, y));
        contents->Add(MakeObject<Do>(form->get_Name()));
        contents->Add(MakeObject<GRestore>());
    }
    contents->Add(MakeObject<GRestore>());
    document->Save(outputFile);
    image->Close();
}
```
