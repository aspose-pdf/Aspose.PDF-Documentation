---
title: C++ で PDF/A を標準の PDF に変換する
linktitle: PDF/A を PDF に変換する
type: docs
weight: 120
url: /ja/cpp/convert-pdfa-to-pdf/
description: C++ で Aspose.PDF を使用し、PDF/A との準拠情報を取り除いて標準の PDF ドキュメントを保存する
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF/A 準拠情報を削除して通常の PDF を保存する
Abstract: PDF/A ドキュメントを既存のものとして開き、Aspose.PDF for C++ を使用してその準拠情報を削除する方法を学びます。この例では Document API を使用して、結果を通常の PDF として保存します。
---

C++ 向けの Aspose.PDF を使用して、既存の PDF/A ドキュメントから PDF/A 準拠情報を削除し、結果を通常の PDF として保存します。以下の例では、フォーマット固有の読み込みオプションではなく Document API を使用しています。

## PDF/A のコンプライアンス情報の削除

PDF/A ドキュメントを開き、保存する前にその PDF/A コンプライアンス情報を削除する。

この操作は PDF/A のコンプライアンス情報を削除します。ドキュメントを別のアーカイブ用 PDF 標準に変換することはありません。

1. 入力 PDF/A ファイルを [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [RemovePdfaCompliance()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/removepdfacompliance/). を呼び出してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して出力ファイルを保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertPDFAtoPDF(String path_infile, String path_outfile)
	{
		auto document = MakeObject<Document>(path_infile);
		// Remove PDF/A compliance information
		document->RemovePdfaCompliance();
		// Save updated document
		document->Save(path_outfile);
	}
}
```
