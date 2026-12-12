---
title: C++ で PDF アーティファクトを扱う
linktitle: アーティファクトの操作
type: docs
weight: 170
url: /ja/cpp/artifacts/
description: C++ で PDF アーティファクトを追加、検査、削除し、背景、透かし、ヘッダー、フッター、ベーツ番号付けを含みます。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF ページアーティファクトを管理する
Abstract: PDF アーティファクトの追加と削除、透かしの詳細の読み取り、ページ付けアーティファクトのサブタイプ数のカウントに関するタスクガイドを選択します。これらの例ではネイティブの C++ アーティファクト API を使用しています。
---

PDF アーティファクトは、装飾的な背景、継続的ヘッダーおよびフッター、透かしなど、ページ要素を表します。タグ付けされた PDF では、アーティファクトはこれらの要素を文書の意味のあるコンテンツと区別します。

## ガイドを選択

### アーティファクトを追加

- [バックグラウンドを追加](/pdf/ja/cpp/add-backgrounds/)
- [透かしを追加](/pdf/ja/cpp/add-watermarks/)
- [ベテス番号付けを追加](/pdf/ja/cpp/add-bates-numbering/)
- [ヘッダーとフッターを追加](/pdf/ja/cpp/artifacts-header-footer/)

### アーティファクトを検査する

- [サブタイプ別にページネーションアーティファクトをカウント](/pdf/ja/cpp/counting-artifacts/)
- [透かしの詳細を抽出](/pdf/ja/cpp/extract-watermarks/)

### アーティファクトの削除

- [背景を削除](/pdf/ja/cpp/remove-backgrounds/)
- [透かしを削除](/pdf/ja/cpp/remove-watermarks/)
- [Bates番号の削除](/pdf/ja/cpp/remove-bates-numbering/)
- [ヘッダーとフッターの削除](/pdf/ja/cpp/remove-headers-footers/)

## アーティファクトAPIの操作

[Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/)を使用して[ArtifactCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/).にアクセスする[Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/)基底クラスは、[BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/),[WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/),[HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/),[FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/),および[BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/).の共通プロパティを提供します

| タスク | APIのプロパティとメソッド |
| --- | --- |
| アーティファクトを分類する | `get_Type()` および `get_Subtype()` を確認する。 |
| 透かしの詳細を読む | `get_Text()` および `get_Rectangle()` を使用する。 |
| テキストを設定する | `get_TextState()` または `SetTextAndState()` を使用する。 |
| 配置の設定 | アーティファクトの配置とマージンを設定します。 |
| 外観の設定 | 回転と不透明度を設定します。ページ コンテンツの背面に配置する場合は、`set_IsBackground(true)` を使用してください。 |
| アーティファクトの追加または削除 | `ArtifactCollection::Add()` または `Delete()` を呼び出します。 |

ほとんどの例では最初のページを処理します。バテス番号付けでは文書ページのコレクションを使用します。また、C++の追加処理の例では2枚の空白ページを追加しています。削除ガイドでは、削除するアーティファクトの分類を示しています。
