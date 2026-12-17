---
title: "Qt Widgets アプリで PDF ファイルを変換する"
linktitle: "Qt での PDF 変換"
type: docs
weight: 10
url: /ja/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/
description: "コンバーターのインタフェースにQt Widgetsを使用し、Aspose.PDF for C++を使用してPDFをDOCX、XLSX、またはPDF/A-2bとして保存します。"
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "DOCX、XLSX、そして PDF/A-2b 用の Qt PDF コンバータを構築する"
Abstract: "Qt Widgets ダイアログを作成し、PDF パスを検証して、変換されたファイルを元のファイルの隣に保存する。PDF/A-2b の変換が失敗した場合は、出力を確認し、変換ログをレビューしてください。"
---

`pdf-cpp-qt-converter`のサンプルは、最小限の結合でQtとAspose.PDF for C++を1つのアプリケーション内で如何に使用するかを示しています。Qt Widgetsは、PDFの選択、出力形式の選択、および結果の報告のためのデスクトップ・インターフェースを提供します。Aspose.PDFは選択されたPDFを開き、それをDOCX、XLSX、またはPDF/A-2bに変換し、結果をソース・ファイルと同じ場所に保存します。

ボタン・ハンドラは、この2つの部分を接続します。Qtコントロールから選択されたパスと形式を読み取り、その後、Aspose.PDF APIを使用してドキュメントを処理します。

## 1. コンバーターのビルド

Qt 5 または Qt 6 をWidgets と共に使用し、[共通のビルド要件](/pdf/ja/cpp/work-with-pdf-documents-in-qt/#before-you-begin) を確認してください。

### Qt ターゲットの設定

`CMakeLists.txt` では、CMake 3.16 と C++17 を要求します。`CMAKE_AUTOUIC` を有効にすると、CMake が `dialog.ui` から `ui_dialog.h` を生成し、`CMAKE_AUTOMOC` を有効にすると、`dialog.h` 内の `Q_OBJECT` 宣言のためにメタオブジェクトコードが生成されます。サンプルは Qt リソースファイル用に `CMAKE_AUTORCC` も有効にしています。[CMake と Qt の連携](https://cmake.org/cmake/help/v3.28/manual/cmake-qt.7.html)

最初の `find_package()` 呼び出しは Qt 6 または Qt 5 を選択し、`QT_VERSION_MAJOR` を設定します。2 回目の呼び出しはそのバージョン用に Widgets をロードします。`main.cpp`、`dialog.cpp`、`dialog.h`、および `dialog.ui` から `SimplePdfConverter` をビルドし、`Qt${QT_VERSION_MAJOR}::Widgets` にリンクします。デスクトップ Linux では、サンプルは Qt 6 に `qt_add_executable()`、Qt 5 に `add_executable()` を使用します。Qt 6 の場合、`MANUAL_FINALIZATION` はファイル末尾の `qt_finalize_executable()` 呼び出しまで最終化を遅延させます。[Qt ターゲットの作成と最終処理](https://doc.qt.io/qt-6/qt-add-executable.html)

### Aspose.PDF SDK の追加

ターゲットを作成した後、ヘッダー パスとライブラリ パスをサンプル プロジェクト ディレクトリに対して相対的に設定します。バンドルされた Linux x86-64 SDK には 2 つの共有ライブラリがあります。Aspose.PDF ライブラリと CodePorting ランタイムをリンクし、`<Aspose.PDF.Cpp/Document.h>` や `<system/exception.h>` のようなインクルードが解決できるように、両方のヘッダー ディレクトリを追加します。

```cmake
set(ASPOSE_PDF_INCLUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/include")
set(ASPOSE_PDF_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so")
set(ASPOSE_PDF_TRANSLATOR_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so")
```

サンプルは設定時に `Document.h` と両方のライブラリが存在するかチェックし、欠けているファイルまたはディレクトリの名前を示すエラーで停止します。その後、インクルード パスを追加し、ライブラリをリンクし、`BUILD_RPATH` をサンプルの `lib/` ディレクトリに設定します。これにより、ビルドツリー内の実行ファイルが実行時にバンドルされたライブラリを見つけられるようになります。

```cmake
target_include_directories(SimplePdfConverter PRIVATE
    "${ASPOSE_PDF_INCLUDE_DIR}"
    "${ASPOSE_PDF_INCLUDE_DIR}/asposecpplib"
)

target_link_libraries(SimplePdfConverter PRIVATE
    "${ASPOSE_PDF_LIBRARY}"
    "${ASPOSE_PDF_TRANSLATOR_LIBRARY}"
)

set_target_properties(SimplePdfConverter PROPERTIES
    BUILD_RPATH "${CMAKE_CURRENT_SOURCE_DIR}/lib"
)
```

サンプル プロジェクトのルートでシェルを開き、ビルドを実行します。

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. 変換ダイアログの設定

`main.cpp` では、`QApplication` を作成し、`Dialog` を表示し、イベントループを開始します。Qt Designer で `dialog.ui` を開くと、**Simple PDF Converter** ウィンドウが表示されます。読み取り専用のステータスフィールドが上部に配置され、その下に編集可能な **Path** フィールドがあります。**Browse** は右側のパスフィールドの下にあります。左側には 3 つのフォーマット選択肢が積み重ねられ、**Convert** がその下に配置されています。

| コントロール | Qt Designer オブジェクト名 | 目的 |
| --- | --- | --- |
| 読み取り専用ステータスフィールド | `lineEdit_2` | 入力が準備完了か、保存されたパスか、エラーかを示します。 |
| **Path** フィールド | `lineEdit` | 手入力されたパスまたは **Browse** を介して選択されたパスを受け付けます。 |
| **Browse** ボタン | `pushButton` | PDF ファイルピッカーを開きます。 |
| **to DOCX**, **to XLSX**, **to PDF/A** | `radioButton`, `radioButton_2`, `radioButton_3` | 出力形式を選択します。ウィンドウが開いたときに DOCX が選択されます。 |
| **Convert** ボタン | `pushButton_2` | 変換を開始します。起動時にボタンは無効化されています。 |

コンストラクタは `ui->setupUi(this)` を呼び出してウィジェットを作成します。Qt は各ボタンの `clicked` シグナルを `on_<object_name>_<signal_name>()` を使用して `dialog.h` の対応するプライベートスロットに自動的に接続します。Qt Designer でボタンの名前を変更した場合は、オブジェクト名とスロット名を同期させてください。[Qt の自動スロット接続](https://doc.qt.io/qt-6/qmetaobject.html#connectSlotsByName)

### Browse のクリック処理

`on_pushButton_clicked()` は、ユーザーのホームディレクトリ内の **Select a PDF file** を `*.pdf` フィルタで開きます。ユーザーがファイルを選択すると、ハンドラはそのパスを `lineEdit` にコピーします。キャンセルすると空のパスが返されるため、既存のフィールド値は保持されます。

```cpp
void Dialog::on_pushButton_clicked()
{
    QString filePath = QFileDialog::getOpenFileName(
        this,
        tr("Select a PDF file"),
        QDir::homePath(),
        tr("PDF files (*.pdf)")
        );
    if (!filePath.isEmpty()) {
        ui->lineEdit->setText(filePath);
    }
}
```

ユーザーがパスを手入力する場合でも、**Browse** を介して選択する場合でも、フィールドの変更は `textChanged` シグナルを通じて `validateInputFile()` をトリガーします。検証ではパスの前後空白を除去し、既存のファイルであることを確認し、サフィックスを `pdf` と大文字小文字を区別せずに比較します。ダイアログはステータスを更新し、これらのチェックが合格した後にのみ **Convert** を有効にします。

## 3. 選択した PDF の変換と保存

### 入力の検証と出力先の選択

1. `Dialog::on_pushButton_2_clicked()` で、現在のパスを再度読み取り、トリムします。空のパス、欠落したファイル、または `.pdf` 以外のサフィックスがないか確認します。これにより、ダイアログが **Convert** を有効にした後にファイルが移動したなどの変更を検出します。失敗した場合は、理由を `lineEdit_2` に書き込み、戻ります。
2. チェックされたラジオボタンを読み取り、拡張子 `docx`、`xlsx`、または `pdf` を選択します。オプションが選択されていない場合は、エラーを表示して戻ります。
3. `QFileInfo::completeBaseName()` とソースディレクトリを使用して `<base>_convert.<extension>` を構築します。例えば、`report.v2.pdf` に対して **to PDF/A** を選択すると、入力の横に `report.v2_convert.pdf` が生成されます。

```cpp
const QString outputPath = sourceInfo.dir().filePath(
    QStringLiteral("%1_convert.%2").arg(sourceInfo.completeBaseName(), outputExtension));
```

### 選択した変換の実行

Qtハンドラが入力パス、出力パス、およびフォーマットを取得したら、ソースを`try`ブロック内のAspose.PDF `Document`に読み込みます。`toSystemString()`ヘルパーは、UTF-8を使用してQtパスをAspose文字列に変換します。DOCXまたはXLSXの場合は、対応する保存オプションを`Document::Save()`に渡します。PDF/A-2bの場合、保存前に`Document::Convert()`を呼び出します。

```cpp
auto document = System::MakeObject<Aspose::Pdf::Document>(toSystemString(sourcePath));

if (ui->radioButton->isChecked()) {
    auto options = System::MakeObject<Aspose::Pdf::DocSaveOptions>();
    options->set_Format(Aspose::Pdf::DocSaveOptions::DocFormat::DocX);
    document->Save(toSystemString(outputPath), options);
} else if (ui->radioButton_2->isChecked()) {
    auto options = System::MakeObject<Aspose::Pdf::ExcelSaveOptions>();
    options->set_Format(Aspose::Pdf::ExcelSaveOptions::ExcelFormat::XLSX);
    document->Save(toSystemString(outputPath), options);
} else {
    const QString logPath = outputPath + QStringLiteral(".log.xml");
    const bool converted = document->Convert(
        toSystemString(logPath),
        Aspose::Pdf::PdfFormat::PDF_A_2B,
        Aspose::Pdf::ConvertErrorAction::Delete);
    if (!converted) {
        ui->lineEdit_2->setText(tr("Error: PDF/A conversion failed. See %1").arg(logPath));
        return;
    }

    document->Save(toSystemString(outputPath));
}
```

PDF/A の場合、`ConvertErrorAction::Delete` は SDK が変換できないコンテンツを削除できるようにします。変換ログは `<output>.log.xml` に書き込まれます。`Convert()` が `false` を返す場合、ハンドラはログパスを表示し、PDF の保存前に戻ります。

ロード、変換、または保存時にAspose.PDFまたは標準のC++例外がスローされた場合、ハンドラはステータスフィールドに例外メッセージを表示して戻ります。保存が正常に完了した後、`Success:`を表示し、続いて出力パスを示します。

## 4. 実行と結果の確認

```bash
./build/SimplePdfConverter
```

1. **Browse** をクリックし、書き込み可能なディレクトリ（例: `report.pdf`）で PDF を選択してください。
2. **to DOCX** を選択し、次に **Convert** をクリックしてください。ステータスフィールドを確認し、`report_convert.docx` を開きます。
3. **to XLSX** と **to PDF/A** で繰り返してください。`report_convert.xlsx`、`report_convert.pdf`、および PDF/A 変換ログ `report_convert.pdf.log.xml` を確認してください。

[Qt での PDF 操作に戻る](/pdf/ja/cpp/work-with-pdf-documents-in-qt/)
