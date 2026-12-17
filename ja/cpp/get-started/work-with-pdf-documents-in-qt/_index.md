---
title: QtでPDFドキュメントを操作する
linktitle: QtでPDFを操作する
type: docs
weight: 40
url: /ja/cpp/work-with-pdf-documents-in-qt/
description: QtとAspose.PDF for C++を組み合わせて、Qt GUIからPDFを変換したり、Qtが生成したPDFを後処理したり、Aspose.PDFで作成したPDFをプレビューしたりします。
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
---

QtとAspose.PDF for C++は、単一プロジェクト内で簡易的な連携により共同動作可能です。変換機能においては、Qtがグラフィカルユーザーインターフェースを提供し、選択されたファイルパスと出力形式を変換コードに渡します。変換コードはAspose.PDFを使用して処理を行います。他の2つの例では、保存されたPDFを1つのライブラリからもう1つのライブラリへ渡しています。

## ガイドを選ぶ

- [Qt WidgetsアプリケーションでPDFファイルを変換する](/pdf/ja/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/)。QtダイアログでソースPDFと出力形式を選択し、Aspose.PDFを使用して結果をDOCX、XLSX、またはPDF/A-2bとして保存します。
- [ によって生成された PDF を処理します ](/pdf/ja/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/)。 `QPdfWriter` を使用して PDF を作成した後、Aspose.PDF を使用して、別々のアーカイブ用コピーと暗号化されたコピーを保存します。
- [ Qt で生成された PDF を表示します ](/pdf/ja/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/)。 Aspose.PDF を使用して CSV データから PDF テーブルを作成した後、保存したファイルを Qt の PDF ビューアーで開きます。

## 始める前に {#before-you-begin}

- 互換性のある glibc および libstdc++ ランタイムを備えた Linux x86-64、CMake 3.16 以降、および C++17 コンパイラーを使用してください。 サンプルの CMake プロジェクトは Linux 共有ライブラリーを参照しています。
- ガイドに記載されているバージョンの Qt および開発モジュールをインストールしてください。 ビルドおよび実行コマンドは、Ubuntu 24.04 x86-64、Qt 6.9.3、GCC 13.3、CMake 3.28 を使用して検証されました。
- スタンドアロンの Qt インストールの場合、CMake を実行する前に `CMAKE_PREFIX_PATH` を Qt kit ディレクトリに設定してください。 例として `export CMAKE_PREFIX_PATH=/path/to/Qt/6.9.3/gcc_64` を使用し、インストールパスを適宜置き換えてください。
- テスト対象のQtキット用に、 desktop OpenGL 開発用ライブラリ（Ubuntu 24.04上の`libgl-dev`）をインストールしてください。変換ツールおよびビューアーには、グラフィカルセッションとそのQtプラットフォームプラグイン用の依存関係も必要です。X11の場合、これらの依存関係にはUbuntu 24.04上で`libxcb-cursor0`および`libxcb-shape0`が含まれます。[Linux用Qtの要件](https://doc.qt.io/qt-6/linux-requirements.html)
- 名前付きサンプルプロジェクトのルートディレクトリから開始してください。Aspose.PDFヘッダーとCodePortingランタイムヘッダーは`include/`配下に、2つのSDK共有ライブラリは`lib/`配下に配置してください。サンプルのターゲットには、両方のヘッダーディレクトリが含まれており、またビルドRPATHが設定されているため、実行可能ファイルが共有ライブラリを検出できます。
