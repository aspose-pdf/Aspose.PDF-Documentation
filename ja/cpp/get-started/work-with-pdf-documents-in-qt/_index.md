---
title: "Qt での PDF ドキュメントの操作"
linktitle: "Qt での PDF 操作"
type: docs
weight: 40
url: /ja/cpp/work-with-pdf-documents-in-qt/
description: QtとAspose.PDF for C++を組み合わせて、Qt GUIからPDFを変換したり、Qtが生成したPDFを後処理したり、Aspose.PDFで作成したPDFをプレビューしたりします。
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Qt と C++ で PDF を変換、処理、表示します"
Abstract: "既存の PDF を変換し、QPdfWriter が作成したドキュメントを処理し、または QPdfView で PDF テーブルを表示する Qt サンプルを選択してください。3 つのプロジェクトすべてで共有されている Linux ビルド要件を確認してください。"
---

QtとAspose.PDF for C++は、単一プロジェクト内で簡易的な連携により共同動作可能です。変換機能においては、Qtがグラフィカルユーザーインターフェースを提供し、選択されたファイルパスと出力形式を変換コードに渡します。変換コードはAspose.PDFを使用して処理を行います。他の2つの例では、保存されたPDFを1つのライブラリからもう1つのライブラリへ渡しています。

## ガイドの選択

- [Qt Widgets アプリで PDF ファイルを変換する](/pdf/ja/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/)。QtダイアログでソースPDFと出力形式を選択し、Aspose.PDFを使用して結果をDOCX、XLSX、またはPDF/A-2bとして保存します。
- [Qt で生成した PDF の処理](/pdf/ja/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/)。 `QPdfWriter` を使用して PDF を作成した後、Aspose.PDF を使用して、別々のアーカイブ用コピーと暗号化されたコピーを保存します。
- [Qt での PDF 表示](/pdf/ja/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/)。 Aspose.PDF を使用して CSV データから PDF テーブルを作成した後、保存したファイルを Qt の PDF ビューアーで開きます。

## 事前準備 {#before-you-begin}

- 互換性のある glibc と libstdc++ ランタイム、CMake 3.16 以上、C++17 コンパイラを備えた Linux x86-64 を使用してください。サンプル CMake プロジェクトは Linux の共有ライブラリを参照しています。
- ガイドに記載されている Qt のバージョンと開発モジュールをインストールしてください。ビルドおよび実行コマンドは、Ubuntu 24.04 x86-64 環境で Qt 6.9.3、GCC 13.3、CMake 3.28 を使用して検証されています。
- スタンドアロンの Qt インストールの場合、CMake を実行する前に `CMAKE_PREFIX_PATH` を Qt キットディレクトリに設定してください。例として、`export CMAKE_PREFIX_PATH=/path/to/Qt/6.9.3/gcc_64` を使用し、インストールパスに置き換えてください。
- テスト済みの Qt キット用にデスクトップ OpenGL 開発ライブラリ（Ubuntu 24.04 の場合は `libgl-dev`）をインストールしてください。コンバータとビューアは、グラフィカルセッションと Qt プラットフォームプラグインの依存関係も必要です。X11 用のこれらの依存関係には、Ubuntu 24.04 の `libxcb-cursor0` と `libxcb-shape0` が含まれます。[Qt for Linux の要件](https://doc.qt.io/qt-6/linux-requirements.html)
- 名前付きサンプルプロジェクトのルートディレクトリから開始します。Aspose.PDF ヘッダーと CodePorting ランタイムヘッダーは `include/` の下に、2 つの SDK 共有ライブラリは `lib/` の下に保持してください。サンプルのターゲットにはヘッダーディレクトリが含まれ、実行ファイルが共有ライブラリを見つけられるようにビルド RPATH が設定されています。
