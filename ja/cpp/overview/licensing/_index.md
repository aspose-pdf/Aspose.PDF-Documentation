---
title: ライセンスと評価
linktitle: ライセンスと制限
type: docs
weight: 50
url: /ja/cpp/licensing/
description: Aspose.PDF for C++ を評価し、評価制限について理解した上で、ファイルまたはストリームからライセンスを適用する方法について説明します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Aspose.PDF for C++ にライセンスを適用する
Abstract: 文書の処理を行う前に、文書化された試用制限の範囲でライブラリを評価するか、ライセンスを適用します。ここでは、明示的なファイルパスまたは読み取り可能なストリームからライセンスを読み込む方法を示しています。
---

Aspose.PDF for C++ は、購入前に評価が可能です。評価ドキュメントには、ウォーターマーク付き出力や1つのコレクションあたり4件の処理制限について説明されています。

制限なく評価する必要がある場合は、[一時ライセンス](https://purchase.aspose.com/temporary-license/)を申請してください。商用ライセンスについては、[価格と購入オプション](https://purchase.aspose.com/pricing/pdf/cpp/)を参照してください。

## ファイルからライセンスの適用

1. [License](https://reference.aspose.com/pdf/cpp/aspose.pdf/license/)オブジェクトを作成してください。
1. PDFを処理する前に、ライセンスパスを指定して[SetLicense()](https://reference.aspose.com/pdf/cpp/aspose.pdf/license/setlicense/)を呼び出してください。

```cpp
#include <Aspose.PDF.Cpp/License.h>
#include <system/string.h>

void ApplyLicense(System::String licenseFile)
{
    auto license = System::MakeObject<Aspose::Pdf::License>();
    license->SetLicense(licenseFile);
}
```

## ストリームからライセンスの適用

ライセンスファイルを読み取り可能なストリームとして開き、それをSetLicense()に渡します。

```cpp
#include <Aspose.PDF.Cpp/License.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

void ApplyLicenseFromStream(System::String licenseFile)
{
    auto stream = System::IO::File::OpenRead(licenseFile);
    auto license = System::MakeObject<Aspose::Pdf::License>();
    license->SetLicense(stream);
    stream->Close();
}
```

作業ディレクトリの検索に依存しないよう、明示的なパスを使用してください。購入ライセンスまたは一時ライセンスに対して同じ初期化を実行してください。
