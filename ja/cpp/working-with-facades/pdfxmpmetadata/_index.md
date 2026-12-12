---
title: C++でPDF XMPメタデータを管理する
linktitle: PdfXmpMetadataクラス
type: docs
weight: 130
url: /ja/cpp/pdfxmpmetadata-class/
description: Aspose.PDF for C++を使用してXMPプロパティの追加、更新、削除、読み取りおよびカスタムメタデータネームスペースの登録を行う。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++でPDF XMPプロパティを読み取り・カスタマイズする
Abstract: PdfXmpMetadataを使用して標準およびカスタムXMPプロパティの書き込みとネームスペースの登録を行う。対応する例では、期待されるプロパティを読み取り、テキストレポートを書き出します。
---

[PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/) を使用して、XMPプロパティの追加、更新、削除、読み取りおよびカスタムメタデータネームスペースの登録を行う。

読み取り例では、AddXmpMetadataが書き込んだ標準およびカスタムキーを想定しています。出力ファイルは修正されたPDFではなくテキストレポートです。

スニペットは、SDKのインクルードと例のネームスペースを持つ独立したサンプル関数です。Aspose.PDF for C++ SDKを設定し、サンプルが参照する入力リソースを用意し、書き込み可能な出力パスを選択してください。これらの例では、ソースのフィールド名、ページインデックス、座標、およびオプションをそのまま保持します。

## PdfXmpMetadata ワークフロー

- [XMPメタデータの追加](#add-xmp-metadata)
- [XMPメタデータの取得](#get-xmp-metadata)

## XMPメタデータの追加 {#add-xmp-metadata}

標準タイムスタンプと作成者ツールを設定し、ModifyDateを削除し、カスタムプロパティを登録および更新します。

1. [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/).の作成してください。
1. PDF入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).にバインド
1. [PdfXmpMetadata::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/add/).でXMPプロパティを追加してください。
1. XMPプロパティを削除する（[PdfXmpMetadata::Remove()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/remove/).）
1. カスタム名前空間を登録する（[PdfXmpMetadata::RegisterNamespaceURI()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/registernamespaceuri/).）
1. メタデータ値を更新する（[PdfXmpMetadata::idx_set()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/idx_set/).）
1. 結果のPDFを[PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/)::`Save()`.で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>
#include <Aspose.PDF.Cpp/Facades/DefaultMetadataProperties.h>
#include <Aspose.PDF.Cpp/Facades/PdfXmpMetadata.h>
#include <system/date_time_offset.h>
#include <system/string.h>

namespace Facades::Examples::PDF_XmpMetaData
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void AddXmpMetadata(String inputFile, String outputFile)
	{
		auto xmp = MakeObject<PdfXmpMetadata>();
		xmp->BindPdf(inputFile);
		auto timestamp = MakeObject<XmpValue>(DateTimeOffset::get_UtcNow().ToString(u"o"));
		xmp->Add(DefaultMetadataProperties::CreateDate, timestamp);
		xmp->Add(DefaultMetadataProperties::MetadataDate, timestamp);
		xmp->Add(DefaultMetadataProperties::CreatorTool, MakeObject<XmpValue>(u"Creator tool name"));
		xmp->Remove(DefaultMetadataProperties::ModifyDate);
		xmp->RegisterNamespaceURI(u"customNamespace", u"http://www.customNameSpaces.com/ns/");
		xmp->Add(u"customNamespace:UserPropertyName", MakeObject<XmpValue>(u"UserPropertyValue"));
		xmp->idx_set(u"customNamespace:UserPropertyName", MakeObject<XmpValue>(u"UserPropertyValue2"));
		xmp->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_XmpMetaData
```

## XMPメタデータの取得 {#get-xmp-metadata}

期待される標準およびカスタムXMPキーを読み取り、それらを表示し、テキストレポートを作成する。

1. [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/).を作成してください。
1. PDFを[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).でバインドする
1. [PdfXmpMetadata::idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/idx_get/). でメタデータの値を読み取ってください。
1. 収集した値を出力テキストファイルに書き込んでください。

```cpp
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>
#include <Aspose.PDF.Cpp/Facades/DefaultMetadataProperties.h>
#include <Aspose.PDF.Cpp/Facades/PdfXmpMetadata.h>
#include <iostream>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_XmpMetaData
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetXmpMetadata(String inputFile, String outputFile)
{
    auto xmp = MakeObject<PdfXmpMetadata>();
    xmp->BindPdf(inputFile);
    String report;
    for (auto key : {DefaultMetadataProperties::CreateDate, DefaultMetadataProperties::MetadataDate,
                     DefaultMetadataProperties::CreatorTool})
        report += xmp->idx_get(key)->ToString() + u"\n";
    report += xmp->idx_get(u"customNamespace:UserPropertyName")->ToString() + u"\n";
    std::cout << report << std::endl;
    System::IO::File::WriteAllText(outputFile, report);
}
} // namespace Facades::Examples::PDF_XmpMetaData
```
