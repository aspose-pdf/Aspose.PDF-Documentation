---
title: C++ で PDF/UA のコンプライアンス情報を削除する
linktitle: PDF/UA を PDF に変換する
type: docs
weight: 130
url: /ja/cpp/convert-pdfua-to-pdf/
description: 既存のドキュメントから PDF/UA のコンプライアンス情報を削除し、結果を保存する
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ を使用して PDF/UA を PDF にエクスポートする
Abstract: PDF/UA ドキュメントを開き、そのコンプライアンス情報を削除して、PDF として保存します。この操作だけではドキュメントタグをすべて削除するわけではありません。
---

既存のドキュメントから PDF/UA のコンプライアンス情報を削除し、結果を保存する

これらの関数を実行する前に、C++ SDK の Aspose.PDF を設定してください。入力ファイルと書き込み可能な出力先パスを渡し、必要な出力ディレクトリは事前に作成してください。各関数は独立した例であり、そのオプションは他の例に引き継がれません。

## PDF/UA コンプライアンス情報の削除

保存する前に RemovePdfUaCompliance() を呼び出してください。コンプライアンス情報を削除しても、ドキュメントのすべてのタグが自動的に削除されるわけではありません。

1. 入力 PDF/UA ドキュメントを開いてください。
1. [Document::RemovePdfUaCompliance()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/removepdfuacompliance/). を呼び出してください。
1. 結果を PDF として保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfUaToPdf(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	document->RemovePdfUaCompliance();
	document->Save(outputFile);
}
}
```

## 関連する変換ガイド

- [PDF の変換](/pdf/ja/cpp/converting/)
