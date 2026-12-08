---
title: C++ で PDF ファイルのメタデータを操作する
linktitle: PDF ファイルのメタデータ
type: docs
weight: 200
url: /ja/cpp/pdf-file-metadata/
description: PDF ドキュメントの情報を読み取って更新し、XMP 名前空間のプレフィックスを登録し、Aspose.PDF for C++ を使って XMP 値を設定します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF ドキュメントのプロパティと XMP メタデータを取得および設定する
Abstract: Aspose.PDF for C++ を使って、著者、タイトル、キーワード、日付、その他の PDF 情報フィールドを読み取って更新する方法を学びます。また、これらの例では XMP 名前空間のプレフィックスを登録し、XmpValue を通じてタイムスタンプおよび文字列の値を追加します。
---

このページでは、ファイル情報を読み取る、XMP 名前空間プレフィックスを登録する、標準プロパティを更新する、XMP 値を追加するという4つの提供済みの例を解説します。

著者、タイトル、テーマ、キーワード、日付などのフィールドには [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/) を使用します。XMP プロパティには [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) を使用し、C++ の値は [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/). でラップします。

C++ 用に Aspose.PDF をインクルードおよびリンクするようにプロジェクトを設定し、入力 PDF を提供し、例を呼び出す前に出力ディレクトリを作成します。スニペットはプロジェクト固有の pdf-file-metadata.h インクルードを省略しています。読み取り関数はファイルを保存せずに情報を出力し、各書き込み関数はそれぞれの出力パスを受け取ります。

## PDF ファイル情報の取得

標準のドキュメント情報を読み取り、PDF を変更せずに値を出力します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. get_Info() を通じてその [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/) にアクセスします。
1. Author、CreationDate、Keywords、ModDate、Subject、Title を読み取ってください。
1. コンソールに値を出力してください。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocumentInfo.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: GetPdfFileInformation(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto docInfo = document->get_Info();

    std::cout << "Author: " << docInfo->get_Author() << std::endl;
    std::cout << "Creation Date: " << docInfo->get_CreationDate().ToString() << std::endl;
    std::cout << "Keywords: " << docInfo->get_Keywords() << std::endl;
    std::cout << "Modify Date: " << docInfo->get_ModDate().ToString() << std::endl;
    std::cout << "Subject: " << docInfo->get_Subject() << std::endl;
    std::cout << "Title: " << docInfo->get_Title() << std::endl;
}
```

## 名前空間プレフィックスを使用して XMP メタデータの設定

Adobe XMP 名前空間の xmp プレフィックスを登録し、変更タイムスタンプを追加します。

1. 入力の PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) にアクセスし、xmp プレフィックスと名前空間 URI を使用して [RegisterNamespaceUri()](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) を呼び出してください。
1. 現在の [DateTimeOffset](https://reference.aspose.com/pdf/cpp/system/datetimeoffset/) を取得し、ラウンドトリップ o 形式で書式設定してください。
1. 書式設定されたタイムスタンプを [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) で囲み、xmp:ModifyDate に対して [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) を呼び出します。
1. 更新された PDF を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <iostream>
#include <system/date_time_offset.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Metadata.h>
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetPrefixMetadata(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Metadata()->RegisterNamespaceUri(u"xmp", u"http://ns.adobe.com/xap/1.0/");
    document->get_Metadata()->Add(u"xmp:ModifyDate", MakeObject<XmpValue>(DateTimeOffset::get_Now().ToString(u"o")));
    document->Save(outputFile);

    std::cout << "Prefix metadata saved to " << outputFile << std::endl;
}
```

## PDF のファイル情報の設定

ドキュメント情報フィールドを更新し、別途出力 PDF を保存します。

この例では、現在の時刻を CreationDate と ModDate の両方に割り当て、既存の作成日時を置き換えています。元の日時を保持したい場合は、これらの割り当てを適宜変更してください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開き、その [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/). にアクセスします。
1. [DateTime::get_Now()](https://reference.aspose.com/pdf/cpp/system/datetime/). を使用して現在時刻を取得してください。
1. Author、CreationDate、Keywords、ModDate、Subject、および Title を設定してください。
1. Producer と Creator を設定してください。
1. PDF を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存し、出力パスを表示してください。

```cpp
#include <iostream>
#include <system/date_time.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocumentInfo.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetFileInformation(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto docInfo = document->get_Info();
    auto now = DateTime::get_Now();

    docInfo->set_Author(u"Aspose");
    docInfo->set_CreationDate(now);
    docInfo->set_Keywords(u"Aspose.Pdf, DOM, API");
    docInfo->set_ModDate(now);
    docInfo->set_Subject(u"PDF Information");
    docInfo->set_Title(u"Setting PDF Document Information");
    docInfo->set_Producer(u"Custom producer");
    docInfo->set_Creator(u"Custom creator");
    document->Save(outputFile);

    std::cout << "File information saved to " << outputFile << std::endl;
}
```

## XMP プロパティ値の設定

サンプルの作成日、ニックネーム、およびカスタムプロパティを PDF メタデータに追加します。

この例は、提供された xmp:CustomProperty 名を保持します。それを標準の XMP プロパティではなく、サンプルアプリケーションデータとして扱ってください。

1. 入力の PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. get_Metadata() を介して [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) にアクセスします。
1. 現在の [DateTimeOffset](https://reference.aspose.com/pdf/cpp/system/datetimeoffset/) ラウンドトリップ文字列を [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) で囲み、xmp:CreateDate を追加します。
1. xmp:Nickname および xmp:CustomProperty を [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) 文字列を使用して追加してください。
1. 更新された PDF を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存し、出力パスを印刷してください。

```cpp
#include <iostream>
#include <system/date_time_offset.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Metadata.h>
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetXmpMetadata(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Metadata()->Add(u"xmp:CreateDate", MakeObject<XmpValue>(DateTimeOffset::get_Now().ToString(u"o")));
    document->get_Metadata()->Add(u"xmp:Nickname", MakeObject<XmpValue>(u"Nickname"));
    document->get_Metadata()->Add(u"xmp:CustomProperty", MakeObject<XmpValue>(u"Custom Value"));
    document->Save(outputFile);

    std::cout << "XMP metadata saved to " << outputFile << std::endl;
}
```
