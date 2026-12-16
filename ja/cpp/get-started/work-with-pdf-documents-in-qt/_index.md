---
title: "Qt での PDF ドキュメントの操作"
linktitle: "Qt での PDF 操作"
type: docs
weight: 40
url: /ja/cpp/work-with-pdf-documents-in-qt/
description: "Qt C++ アプリケーションを作成し、PDF を変換し、Qt が生成した PDF を処理し、Qt ビューアで PDF を表示します。"
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Qt と C++ で PDF を変換、処理、表示します"
Abstract: "既存の PDF を変換し、QPdfWriter が作成したドキュメントを処理し、または QPdfView で PDF テーブルを表示する Qt サンプルを選択してください。3 つのプロジェクトすべてで共有されている Linux ビルド要件を確認してください。"
---

Aspose.PDF for C++ を使用して、Qt アプリケーションで PDF を変換または生成します。これらのガイドでは、既存の PDF を変換し、Qt が作成した PDF を処理し、または Qt ビューアで Aspose.PDF ドキュメントを表示する方法を示します。

## ガイドの選択

- [Qt Widgets アプリで PDF ファイルを変換する](/pdf/ja/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/) — 既存の PDF を DOCX、XLSX、または PDF/A-2b にデスクトップ ダイアログから変換します。
- [Qt で生成した PDF の処理](/pdf/ja/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/) — PDF を `QPdfWriter` で作成し、Aspose.PDF でアーカイブおよび暗号化されたコピーを保存します。
- [Qt での PDF 表示](/pdf/ja/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/) — Aspose.PDF で CSV テーブルを PDF として保存し、`QPdfView` で開きます。

## 事前準備 {#before-you-begin}

- 互換性のある glibc と libstdc++ ランタイム、CMake 3.16 以上、C++17 コンパイラを備えた Linux x86-64 を使用してください。サンプル CMake プロジェクトは Linux の共有ライブラリを参照しています。
- ガイドに記載されている Qt のバージョンと開発モジュールをインストールしてください。ビルドおよび実行コマンドは、Ubuntu 24.04 x86-64 環境で Qt 6.9.3、GCC 13.3、CMake 3.28 を使用して検証されています。
- スタンドアロンの Qt インストールの場合、CMake を実行する前に `CMAKE_PREFIX_PATH` を Qt キットディレクトリに設定してください。例として、`export CMAKE_PREFIX_PATH=/path/to/Qt/6.9.3/gcc_64` を使用し、インストールパスに置き換えてください。
- テスト済みの Qt キット用にデスクトップ OpenGL 開発ライブラリ（Ubuntu 24.04 の場合は `libgl-dev`）をインストールしてください。コンバータとビューアは、グラフィカルセッションと Qt プラットフォームプラグインの依存関係も必要です。X11 用のこれらの依存関係には、Ubuntu 24.04 の `libxcb-cursor0` と `libxcb-shape0` が含まれます。[Qt for Linux の要件](https://doc.qt.io/qt-6/linux-requirements.html)
- 名前付きサンプルプロジェクトのルートディレクトリから開始します。Aspose.PDF ヘッダーと CodePorting ランタイムヘッダーは `include/` の下に、2 つの SDK 共有ライブラリは `lib/` の下に保持してください。サンプルのターゲットにはヘッダーディレクトリが含まれ、実行ファイルが共有ライブラリを見つけられるようにビルド RPATH が設定されています。
