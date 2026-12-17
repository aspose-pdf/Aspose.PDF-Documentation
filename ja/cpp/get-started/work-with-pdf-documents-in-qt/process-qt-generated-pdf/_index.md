---
title: "Qt で生成した PDF を C++ で処理する"
linktitle: "Qt で生成した PDF の処理"
type: docs
weight: 20
url: /ja/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/
description: QtのQPdfWriterによって生成されたPDFをAspose.PDF for C++で後処理し、個別のPDF/A-3aおよびAES-256で暗号化されたコピーを保存します。
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Qt PDF のアーカイブコピーと暗号化コピーを作成する"
Abstract: "QPdfWriterで一時的なPDFを書き込み、それを使って別々のPDF/A-3aとAES-256暗号化ファイルを作成する。アーカイブ形式を確認し、暗号化コピーの権限を検査する。"
---

`pdf-cpp-qt-integration` サンプルは、すでに Qt を使用している PDF 生成ワークフローにポストプロセスを追加する方法を示しています。Qt はページを `QPainter` で描画し、`QPdfWriter` を使用して一時的な PDF を書き込みます。Qt による書き込みが完了した後、Aspose.PDF for C++ は PDF をファイルパスで開き、2つのコピーを保存します。1つはアーカイブ用に PDF/A-3a に変換されたもの、もう1つは AES-256 で暗号化されたものです。

## 1. 連携サンプルのビルド

Qt 6.9以降を、Core、Gui、offscreen プラットフォームプラグインとともに使用し、さらに[共通のビルド要件](/pdf/ja/cpp/work-with-pdf-documents-in-qt/#before-you-begin)を確認してください。ソースは`QPdfWriter::setAuthor()`を呼び出します。これはQtが6.9で導入したものです。[Qt の QPdfWriter リファレンス](https://doc.qt.io/qt-6/qpdfwriter.html)

### Qt ターゲットの設定

`CMakeLists.txt` では、CMake 3.16 と C++17 が必要です。最初の `find_package()` 呼び出しは Qt 6 または Qt 5 を検索し、`QT_VERSION_MAJOR` を設定します。2 番目の呼び出しはそのバージョン用に Core と Gui をロードします。サンプルをそのままビルドするには、Qt 6.9 以降のキットを選択してください。Core は一時ファイル、パス、ロギングクラスを提供します。Gui は `QGuiApplication`、`QPdfWriter`、および `QPainter` を提供します。

```cmake
find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Core Gui)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Core Gui)
```

### Aspose.PDF SDK の追加

サンプルは `AsposePdfSdkDir` をプロジェクトのルートに設定し、`lib/` 配下の 2 つの同梱 Linux x86-64 共有ライブラリへのパスを定義します。いずれかのライブラリが欠如している場合、CMake は設定時に停止します。`AsposePdfSdk` インターフェースターゲットは、実行ファイルがそれにリンクする際に SDK と CodePorting のヘッダーディレクトリおよびライブラリを `SimplePdfIntegration` に渡します。これにより、1 つのターゲットがすべての SDK 設定を保持できます。[CMake のインターフェイスライブラリ](https://cmake.org/cmake/help/latest/command/add_library.html#interface-libraries)

```cmake
add_library(AsposePdfSdk INTERFACE)
target_include_directories(AsposePdfSdk INTERFACE
    "$<BUILD_INTERFACE:${AsposePdfSdkDir}/include>"
    "$<BUILD_INTERFACE:${AsposePdfSdkDir}/include/asposecpplib>"
)
target_link_libraries(AsposePdfSdk INTERFACE
    "${AsposePdfLibrary}"
    "${CodePortingLibrary}"
)

add_executable(SimplePdfIntegration
    main.cpp
)
target_link_libraries(SimplePdfIntegration PRIVATE
    Qt${QT_VERSION_MAJOR}::Core
    Qt${QT_VERSION_MAJOR}::Gui
    AsposePdfSdk
)
```

実行ファイルの`BUILD_RPATH`はプロジェクトの`lib/`ディレクトリを指しています。サンプルをインストールすると、インストール規則により実行ファイルと共有ライブラリがプラットフォームの標準バイナリおよびライブラリディレクトリに配置されます。`INSTALL_RPATH`は実行ファイルに対してインストールされたライブラリを相対的に検索します。

サンプルプロジェクトのルートから、実行ファイルを構成してビルドします。

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. Qt による一時 PDF の作成

`main.cpp`で、`QT_QPA_PLATFORM`を`offscreen`に設定してから`QGuiApplication`を構築します。コンソールアプリはディスプレイなしでQtの描画クラスを初期化し、`main()`で処理ステップを実行し、終了します。

システムの一時ディレクトリに`QTemporaryFile`を開きます。Qtはテンプレート内の`XXXXXX`を一意の値に置き換えます。オープンに失敗した場合、エラーをログに記録し、ステータス`1`で終了します。生成されたファイル名を保存し、ファイルハンドルを閉じて`QPdfWriter`が同じパスを開けるようにします。`QTemporaryFile`オブジェクトはスコープ内に残り、`main()`が戻るときにファイルを削除します。[Qt の QTemporaryFile リファレンス](https://doc.qt.io/qt-6/qtemporaryfile.html)

```cpp
qputenv("QT_QPA_PLATFORM", "offscreen");
QGuiApplication app(argc, argv);

QTemporaryFile temporaryPdf(QDir::temp().filePath("simple-pdf-integration-XXXXXX.pdf"));
temporaryPdf.setAutoRemove(true);
if (!temporaryPdf.open())
{
    qCritical() << "Failed to create temporary PDF file.";
    return 1;
}

const QString temporaryPdfPath = temporaryPdf.fileName();
temporaryPdf.close();
```

一時パスを `QPdfWriter` に渡します。ページサイズを A4、解像度を 300 DPI、文書のタイトルと著者を設定します。ペインタがアクティブであることを確認してから、16 ポイントの Arial でサンプルテキストを描画します。`painter.end()` を呼び出して書き込みを完了し、Aspose.PDF がファイルを開く前に実行します。

```cpp
QPdfWriter writer(temporaryPdfPath);
writer.setPageSize(QPageSize(QPageSize::A4));
writer.setResolution(300);
writer.setAuthor("Aspose User");
writer.setTitle("Demo PDF");

QPainter painter(&writer);
if (!painter.isActive())
{
    qCritical() << "Failed to initialize PDF writer.";
    return 1;
}

painter.setFont(QFont("Arial", 16));
painter.drawText(200, 200, "Generated from a Qt 6 Console App!");
painter.end();
```

## 3. Qt で生成した PDF の PDF/A-3a への変換

現在の作業ディレクトリから両方の出力パスを構築します。`toSystemString()` を使用して Qt パスを SDK の `System::String` 型に変換します。`convertToPdfA3a()` を、一時的な PDF パスと `converted_pdfa_3a.pdf` 用のパスと共に呼び出します。

ヘルパーはソースを Aspose.PDF `Document` として開き、`PdfFormatConversionOptions` 内で `PDF_A_3A` を渡します。`Convert()` が失敗を報告した場合、ヘルパーはエラーをログに記録し、`false` を返し、`main()` はステータス `1` で終了します。変換が成功した後、ヘルパーはアーカイブコピーを保存し、`true` を返します。

```cpp
bool convertToPdfA3a(const System::String &sourcePath,
                     const System::String &outputPath)
{
    auto pdfaDocument = System::MakeObject<Aspose::Pdf::Document>(sourcePath);
    auto pdfaOptions = System::MakeObject<Aspose::Pdf::PdfFormatConversionOptions>(
        Aspose::Pdf::PdfFormat::PDF_A_3A);

    if (!pdfaDocument->Convert(pdfaOptions))
    {
        qCritical() << "PDF/A 3a conversion failed.";
        return false;
    }

    pdfaDocument->Save(outputPath);
    return true;
}
```

## 4. 暗号化したコピーの別ファイルへの保存

アーカイブコピーが保存された後、`main()` は、元の一時的な PDF パスと `encrypted.pdf` のパスを指定して `createEncryptedPdf()` を呼び出します。ヘルパーはソースを新しい `Document` として開き、暗号化設定を適用し、結果を保存します。これにより、PDF/A の検証のためにアーカイブコピーを利用できるように保たれます。

```cpp
void createEncryptedPdf(const System::String &sourcePath,
                        const System::String &outputPath,
                        const System::String &ownerPassword)
{
    auto encryptedDocument = System::MakeObject<Aspose::Pdf::Document>(sourcePath);
    auto forbidAll = Aspose::Pdf::Facades::DocumentPrivilege::get_ForbidAll();
    encryptedDocument->Encrypt(
        System::String(""),
        ownerPassword,
        forbidAll,
        Aspose::Pdf::CryptoAlgorithm::AESx256,
        false);
    encryptedDocument->Save(outputPath);
}
```

The `Encrypt()` 呼び出しは `AESx256` と `ForbidAll` 権限プリセットを使用します。空のユーザーパスワードによりファイルはプロンプトなしで開くことができ、`Demo!123` はサンプルの所有者パスワードです。最後の `false` は `usePdf20` オプションの値です。その後の `Save()` が暗号化されたファイルを書き込みます。

いずれかの処理ステップが標準の C++ 例外をスローした場合、`main()` がそのメッセージを記録し、ステータス `1` を返します。両方の保存が成功したとき、アプリはそれらのパスを出力し、ステータス `0` を返します。

## 5. 実行と結果の確認

サンプルプロジェクトのルートから、書き込み可能な作業ディレクトリで実行ファイルを実行します。

```bash
cd build
./SimplePdfIntegration
```

1. コンソールで両方の出力パスを報告するメッセージを確認してください。PDF/A 変換が失敗した場合、プログラムは暗号化されたコピーを作成する前に終了します。
2. `converted_pdfa_3a.pdf` を開き、Qt が描画したテキストが含まれていることを確認してください。veraPDF で PDF/A-3a への準拠を確認するには、`verapdf --flavour 3a converted_pdfa_3a.pdf` を実行してください。
3. `encrypted.pdf` を開き、暗号化と権限を表示する PDF リーダーでそのセキュリティプロパティを検査してください。

Linux上では、Popplerの`pdfinfo encrypted.pdf`は`algorithm:AES-256`を報告し、印刷、コピー、編集、および注釈が禁止されていることを示します。プログラム終了時に一時的なソースPDFが削除されます。

[Qt での PDF 操作に戻る](/pdf/ja/cpp/work-with-pdf-documents-in-qt/)
