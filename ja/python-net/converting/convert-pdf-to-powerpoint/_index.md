---
title: Python で PDF を PowerPoint（PPTX）に変換
linktitle: PDF を PowerPoint に変換
type: docs
weight: 30
url: /ja/python-net/convert-pdf-to-powerpoint/
description: Python コードで PDF を PowerPoint（PPTX）に変換します。テキストを編集できるスライドと、ページ全体を画像にしたスライドの出力方法を説明します。
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Python で PDF を PPTX パワーポイントスライドに変換
Abstract: この記事では、.NET 経由で Aspose.PDF for Python を使用して PDF ファイルを PowerPoint プレゼンテーションに変換する方法を説明します。PDF から PPTX への変換、スライドを画像として変換、およびプレゼンテーション出力用の画像解像度の設定について説明します。
---

## Python で PDF を PowerPoint に変換 {#python-で-pdf-をパワーポイントに変換}

次のサンプルは、Aspose.PDF for Python via .NET を使用して `input.pdf` を `output.pptx` に変換します。PDF の各ページは、PowerPoint の 1 枚のスライドになります。

### Python で PDF を PPTX に変換

```python
import aspose.pdf as ap

document = ap.Document("input.pdf")
save_options = ap.PptxSaveOptions()
document.save("output.pptx", save_options)
```

通常の変換では、PDF のテキストを PowerPoint で編集できるテキストとして出力できます。ページ全体を 1 枚の画像として配置するには、`slides_as_images` を `True` に設定してください。この場合、スライド上でテキストを個別に編集できません。

## スライドを画像としてPDFをPPTXに変換

{{% alert color="success" %}}
**オンラインでPDFをパワーポイントに変換してみてください**

Aspose.PDF はオンラインで提供します [「PDF から PPTX へ」](https://products.aspose.app/pdf/conversion/pdf-to-pptx) 変換品質をテストできるアプリケーション。


[![Aspose.PDF アプリで PDF から PPTX に変換](pdf_to_pptx.png)](https://products.aspose.app/pdf/conversion/pdf-to-pptx)
{{% /alert %}}

[`PptxSaveOptions`](https://reference.aspose.com/pdf/python-net/aspose.pdf/pptxsaveoptions/) の `slides_as_images` を `True` に設定すると、PDF の各ページを画像として出力できます。

```python
import aspose.pdf as ap
from os import path
import sys


def convert_PDF_to_PPTX_slides_as_images(infile, outfile):

    document = ap.Document(infile)
    save_options = ap.PptxSaveOptions()
    save_options.slides_as_images = True

    document.save(outfile, save_options)
```

## カスタム画像解像度でPDFをPPTXに変換

この方法では、品質を向上させるためにカスタム画像解像度（300 DPI）を設定しながら、PDF ドキュメントを PowerPoint（PPTX）ファイルに変換します。

1. PDF を「AP.Document」オブジェクトに読み込みます。
1. 「PPTXSaveOptions」インスタンスを作成します。
1. 高品質のレンダリングを行うには、「image_resolution」プロパティを 300 DPI に設定します。
1. 定義した保存オプションを使用して PDF を PPTX ファイルとして保存します。

```python
import aspose.pdf as ap
from os import path
import sys


def convert_PDF_to_PPTX_image_resolution(infile, outfile):
    document = ap.Document(infile)
    save_options = ap.PptxSaveOptions()
    save_options.image_resolution = 300

    document.save(outfile, save_options)
```

## 関連コンバージョン

- [PDF をワードに変換](/pdf/ja/python-net/convert-pdf-to-word/) スライドの代わりに編集可能なドキュメント出力用。
- [PDF をエクセルに変換](/pdf/ja/python-net/convert-pdf-to-excel/) ソース PDF に表形式のビジネスデータが含まれている場合。
- [PDF ファイルを HTML 形式に変換](/pdf/ja/python-net/convert-pdf-to-html/) ブラウザ対応のパブリッシングワークフロー用。
