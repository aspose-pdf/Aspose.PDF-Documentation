---
title: "Qt WidgetsアプリケーションでPDFファイルを変換する"
linktitle: "QtでのPDF変換"
type: docs
weight: 10
url: /ja/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/
description: "コンバーターのインタフェースにQt Widgetsを使用し、Aspose.PDF for C++を使用してPDFをDOCX、XLSX、またはPDF/A-2bとして保存します。"
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
---

`pdf-cpp-qt-converter`のサンプルは、最小限の結合でQtとAspose.PDF for C++を1つのアプリケーション内で如何に使用するかを示しています。Qt Widgetsは、PDFの選択、出力形式の選択、および結果の報告のためのデスクトップ・インターフェースを提供します。Aspose.PDFは選択されたPDFを開き、それをDOCX、XLSX、またはPDF/A-2bに変換し、結果をソース・ファイルと同じ場所に保存します。

ボタン・ハンドラは、この2つの部分を接続します。Qtコントロールから選択されたパスと形式を読み取り、その後、Aspose.PDF APIを使用してドキュメントを処理します。

## 1. コンバータをビルドする

Qt 5 または Qt 6 を Widgets および [共通のビルド要件](/pdf/ja/cpp/work-with-pdf-documents-in-qt/#before-you-begin) とともに使用します。

### Qt ターゲットの設定

`CMakeLists.txt` では、CMake 3.16 および C++17 を必要とします。`CMAKE_AUTOUIC` を有効にして、CMake が `dialog.ui` から `ui_dialog.h` を生成するように設定します。また、`dialog.h` 内の `Q_OBJECT` 宣言についてメタオブジェクトコードを生成するよう、`CMAKE_AUTOMOC` を有効にします。また、サンプルでは `CMAKE_AUTORCC` を Qt リソースファイル用に有効化しています。[CMake Qt integration](https://cmake.org/cmake/help/v3.28/manual/cmake-qt.7.html)

最初の `find_package()` 呼び出しでは Qt 6 または Qt 5 を選択し、`QT_VERSION_MAJOR` を設定します。2つ目の呼び出しでは、そのバージョン用に Widgets をロードします。`main.cpp`、`dialog.cpp`、`dialog.h`、および `dialog.ui` から `SimplePdfConverter` をビルドし、それを `Qt${QT_VERSION_MAJOR}::Widgets` にリンクします。デスクトップ Linux 上では、このサンプルは Qt 6 に `qt_add_executable()` を、Qt 5 に `add_executable()` を使用します。Qt 6 の場合、`MANUAL_FINALIZATION` は最終処理をファイル末尾の `qt_finalize_executable()` 呼び出しまで遅延させます。[Qt target creation and finalization](https://doc.qt.io/qt-6/qt-add-executable.html)

### Aspose.PDF SDK を追加する

ターゲットを作成した後、サンプルプロジェクトディレクトリを基準としてヘッダおよびライブラリのパスを設定します。同梱されている Linux x86-64 向け SDK には2つの共有ライブラリが含まれています。Aspose.PDF ライブラリおよび CodePorting ランタイムをリンクし、両方のヘッダディレクトリを追加して、`<Aspose.PDF.Cpp/Document.h>` および `<system/exception.h>` などのインクルードが解決されるようにします。

~~~cmake
set(ASPOSE_PDF_INCLUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/include")
set(ASPOSE_PDF_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so")
set(ASPOSE_PDF_TRANSLATOR_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so")
~~~

サンプルは、コンフィギュレーション時に`Document.h`および両方のライブラリをチェックし、不足しているファイルまたはディレクトリを特定するエラーで停止します。その後、インクルードパスを追加し、ライブラリをリンクし、`BUILD_RPATH`をサンプルの`lib/`ディレクトリに設定して、ビルドツリー内の実行可能ファイルが実行時にバンドルされたライブラリを検出できるようにします。

~~~cmake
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
~~~

サンプルプロジェクトのルートでシェルを開き、ビルドを実行します。

~~~bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
~~~

## 2. コンバーター・ダイアログの設定

`main.cpp`において、`QApplication`を作成し、`Dialog`を表示し、イベント・ループを開始します。Qt Designerで`dialog.ui`を開くと、**Simple PDF Converter**ウィンドウが表示されます。上部には読み取り専用のステータス・フィールドがあり、その下に編集可能な**Path**フィールドがあります。**Browse**は、右側のパス・フィールドの下に配置されます。3つのフォーマット選択肢が左側に縦に並べられ、その下に**Convert**が配置されます。

| 制御 | Qtデザイナーオブジェクト名 | 目的 |
| --- | --- | --- |
| 読み取り専用ステータスフィールド | `lineEdit_2` | 入力が準備できているか、保存されたパス、またはエラーのいずれかを示します。 |
| **Path**フィールド | `lineEdit` | 型指定されたパスまたは**Browse**によって選択されたパスを受け入れます。 |
| **Browse** ボタン | `pushButton` | PDF ファイルピッカーを開きます。 |
| **to DOCX**、**to XLSX**、**to PDF/A** | `radioButton`, `radioButton_2`, `radioButton_3` | 出力形式を選択します。ウィンドウを開くと、DOCXが選択されます。 |
| **Convert** ボタン | `pushButton_2` | 変換を開始します。このボタンは起動時に無効になります。 |

コンストラクタは`ui->setupUi(this)`を呼び出してウィジェットを作成します。Qtは、`on_<object_name>_<signal_name>()`を使用して、各ボタンの`clicked`シグナルを`dialog.h`の対応するプライベートスロットに自動的に接続します。Qt Designerでボタンの名前を変更する場合は、オブジェクトとスロットの名前を同期した状態に保ってください。[Qt automatic slot connections](https://doc.qt.io/qt-6/qmetaobject.html#connectSlotsByName)

### Browse ボタンのクリックを処理する

`on_pushButton_clicked()`は、ユーザーホームディレクトリ内に`*.pdf`フィルターを使用して**Select a PDF file**を開きます。ユーザーがファイルを選択すると、ハンドラはそのファイルのパスを`lineEdit`にコピーします。キャンセルした場合、空のパスが返されるため、既存のフィールド値が保持されます。

~~~cpp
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
~~~

ユーザーがパスを入力する場合も**Browse**経由で選択する場合も、フィールドの変更時に`textChanged`シグナルを通じて`validateInputFile()`がトリガーされます。検証処理では、パスの先頭および末尾の空白を削除し、既存のファイルを指していることを確認した上で、拡張子を大文字・小文字を区別せずに`pdf`と比較します。ダイアログはこれらのチェックがすべて通過した後でようやくステータスを更新し、**Convert**を有効化します。

## 3. 選択されたPDFを変換して保存する

### 入力を検証して出力パスを指定する

1. `Dialog::on_pushButton_2_clicked()`では、現在のパスを再読み込みしてTrim処理を行ってください。空のパス、ファイルの不足、または拡張子が`.pdf`以外の場合を確認してください。これは、ダイアログが**Convert**を有効化した後にファイルが移動されたような変化を捕捉します。失敗した場合は、理由を`lineEdit_2`に書き込み、終了してください。
2. 選択されているラジオボタンを読み込み、拡張子として`docx`、`xlsx`、または`pdf`を選択してください。いずれのオプションも選択されていない場合は、エラーを表示して終了してください。
3. `QFileInfo::completeBaseName()`とソースディレクトリを使用して`<base>_convert.<extension>`をビルドします。例えば、**to PDF/A**を`report.v2.pdf`として選択すると、入力の隣に`report.v2_convert.pdf`が生成されます。

~~~cpp
const QString outputPath = sourceInfo.dir().filePath(
    QStringLiteral("%1_convert.%2").arg(sourceInfo.completeBaseName(), outputExtension));
~~~

### 選択した変換を実行する

Qtハンドラが入力パス、出力パス、およびフォーマットを取得したら、ソースを`try`ブロック内のAspose.PDF `Document`に読み込みます。`toSystemString()`ヘルパーは、UTF-8を使用してQtパスをAspose文字列に変換します。DOCXまたはXLSXの場合は、対応する保存オプションを`Document::Save()`に渡します。PDF/A-2bの場合、保存前に`Document::Convert()`を呼び出します。

~~~cpp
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
~~~

PDF/A について、`ConvertErrorAction::Delete` は SDK が変換できないコンテンツを削除できるようにします。変換ログは `<output>.log.xml` に出力されます。`Convert()` が `false` を返す場合、ハンドラはログのパスを表示し、PDF を保存する前に処理を終了します。

読み込み、変換、または保存のいずれかで Aspose.PDF または標準の C++ 例外が発生した場合、ハンドラはステータスフィールドに例外メッセージを表示して処理を終了します。正常に保存された後、`Success:` と出力パスを表示します。

## 4. 実行して結果を確認する

~~~bash
./build/SimplePdfConverter
~~~

1. **Browse** をクリックし、書き込み可能なディレクトリ（例：`report.pdf`）内にある PDF を選択してください。
2. **to DOCX** を選択してから **Convert** をクリックしてください。ステータスフィールドを確認し、`report_convert.docx` を開きます。
3. **to XLSX**および**to PDF/A**で繰り返します。`report_convert.xlsx`、`report_convert.pdf`、およびPDF/A変換ログ`report_convert.pdf.log.xml`を確認します。

[Qt での PDF 操作に戻る](/pdf/ja/cpp/work-with-pdf-documents-in-qt/)
