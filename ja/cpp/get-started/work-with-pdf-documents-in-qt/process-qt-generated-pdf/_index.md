---
title: Qt で生成した PDF を C++ で処理する
linktitle: Qtが生成したPDFを処理する
type: docs
weight: 20
url: /ja/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/
description: QtのQPdfWriterによって生成されたPDFをAspose.PDF for C++で後処理し、個別のPDF/A-3aおよびAES-256で暗号化されたコピーを保存します。
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
---

`pdf-cpp-qt-integration` サンプルは、すでに Qt を使用している PDF 生成ワークフローにポストプロセスを追加する方法を示しています。Qt はページを `QPainter` で描画し、`QPdfWriter` を使用して一時的な PDF を書き込みます。Qt による書き込みが完了した後、Aspose.PDF for C++ は PDF をファイルパスで開き、2つのコピーを保存します。1つはアーカイブ用に PDF/A-3a に変換されたもの、もう1つは AES-256 で暗号化されたものです。

## 1. 統合サンプルをビルドする

Qt 6.9 以降（Core、Gui、およびオフスクリーンプラットフォームプラグイン）および[共有ビルドの前提条件](/pdf/ja/cpp/work-with-pdf-documents-in-qt/#before-you-begin)を使用してください。ソースコードは Qt 6.9 で導入された `QPdfWriter::setAuthor()` を呼び出します。[Qt QPdfWriter リファレンス](https://doc.qt.io/qt-6/qpdfwriter.html)

### Qtターゲットを設定する

`CMakeLists.txt` では、CMake 3.16 および C++17 を必須とします。最初の `find_package()` 呼び出しは Qt 6 または Qt 5 を検索し、`QT_VERSION_MAJOR` を設定します。2番目の呼び出しでは、そのバージョンに対応する Core および Gui を読み込みます。 Core は一時ファイル、パス、およびロギングクラスを提供します。Gui は `QGuiApplication`、`QPdfWriter`、および `QPainter` を提供します。指定された通りにサンプルをビルドするには、Qt 6.9 以降のキットを選択してください。

~~~cmake
find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Core Gui)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Core Gui)
~~~

### Aspose.PDF SDK を追加する

サンプルポイント `AsposePdfSdkDir` はプロジェクトのルートを指し、`lib/` 配下の2つのバンドルされた Linux x86-64 共有ライブラリへのパスを定義します。いずれかのライブラリが missing の場合、CMake は設定時に停止します。`AsposePdfSdk` インターフェースターゲットは、実行可能ファイルがリンクする際に、SDK および CodePorting のヘッダーディレクトリとライブラリを `SimplePdfIntegration` に渡します。これにより、1つのターゲットで SDK のすべての設定を引き継ぐことができます。[CMake インターフェースライブラリ](https://cmake.org/cmake/help/latest/command/add_library.html#interface-libraries)

~~~cmake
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
~~~

実行可能ファイルの `BUILD_RPATH` は、プロジェクトの `lib/` ディレクトリを指します。サンプルをインストールした場合、インストールルールにより、実行可能ファイルおよび共有ライブラリがプラットフォームの標準バイナリおよびライブラリディレクトリに配置されます。`INSTALL_RPATH` は、実行可能ファイルに対して相対的な位置でインストールされたライブラリを検出します。

サンプルプロジェクトのルートから、実行可能ファイルを設定し、ビルドします。

~~~bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
~~~

## 2. Qt を使用して一時的な PDF を作成する

`main.cpp` において、`QGuiApplication` を構築する前に `QT_QPA_PLATFORM` を `offscreen` に設定してください。コンソールアプリケーションは、ディスプレイなしで Qt の描画クラスを初期化し、`main()` 内で処理ステップを実行した後、終了します。

システムの一時ディレクトリに`QTemporaryFile`を開きます。Qtは、テンプレート内の`XXXXXX`を一意の値で置き換えます。開くことに失敗した場合は、エラーを記録し、ステータス`1`で終了します。生成されたファイル名を保存し、ファイルハンドルを閉じて、`QPdfWriter`が同じパスを開けるようにします。`QTemporaryFile`オブジェクトは`main()`が返されたときにファイルを削除できるようスコープ内に保持されます。[Qt QTemporaryFileリファレンス](https://doc.qt.io/qt-6/qtemporaryfile.html)

~~~cpp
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
~~~

`QPdfWriter` に一時パスを渡します。ページサイズを A4、解像度を 300 DPI、文書のタイトルと著者を設定します。サンプルテキストを 16 ポイントの Arial で描画する前に、ペインタがアクティブであることを確認します。Aspose.PDF がファイルを開く前に、`painter.end()` を呼び出して書き込みを終了します。

~~~cpp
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
~~~

## 3. Qt PDF を PDF/A-3a に変換する

一時的なPDFは、後の2つの後処理ステップの入力となります。出力パスはいずれも、カレントワーキングディレクトリから構築します。`toSystemString()`を使用してQtパスをSDKの`System::String`型に変換した後、`convertToPdfA3a()`を呼び出し、一時的なPDFパスと`converted_pdfa_3a.pdf`のパスを引数として渡します。

ヘルパーは、ソースを Aspose.PDF `Document` として開き、`PDF_A_3A` を `PdfFormatConversionOptions` に渡します。`Convert()` が失敗を報告した場合、ヘルパーはエラーをログに記録し `false` を返し、`main()` はステータス `1` で終了します。変換が成功した後、ヘルパーはアーカイブ用コピーを保存し `true` を返します。

~~~cpp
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
~~~

## 4. 別の暗号化されたコピーを保存する

アーカイブコピーが保存された後、`main()` は元の一時 PDF のパスおよび `encrypted.pdf` のパスを `createEncryptedPdf()` に渡します。このヘルパーは、ソースを新規の `Document` として開き、暗号化設定を適用した上で結果を保存します。これにより、アーカイブコピーが PDF/A の検証に利用可能な状態で残ります。

~~~cpp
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
~~~

`Encrypt()` 呼び出しでは、`AESx256` および `ForbidAll` 権限プリセットを使用します。空のユーザー パスワードにより、プロンプトを表示せずにファイルを開くことができます。また、`Demo!123` はサンプルの所有者パスワードです。最後の `false` は、`usePdf20` オプションの値です。その後の `Save()` は、暗号化されたファイルを書き込みます。

いずれかの処理ステップで標準のC++例外がスローされた場合、`main()` はそのメッセージをログ出力し、ステータス `1` を返します。両方の保存が成功した場合、アプリケーションはそのパスを出力し、ステータス `0` を返します。

## 5. 実行して結果を確認する

サンプルプロジェクトのルートから、書き込み可能な作業ディレクトリで実行可能ファイルを実行します。

~~~bash
cd build
./SimplePdfIntegration
~~~

1. コンソールを確認して、両方の出力パスを報告するメッセージを確認してください。PDF/A の変換が失敗した場合、プログラムは暗号化されたコピーを作成する前に終了します。
2. `converted_pdfa_3a.pdf` を開き、Qt によって描画されたテキストが含まれていることを確認してください。PDF/A-3a が veraPDF に準拠していることを確認するには、`verapdf --flavour 3a converted_pdfa_3a.pdf` を実行してください。
3. `encrypted.pdf` を開き、PDF リーダーでそのセキュリティプロパティ（暗号化と権限）を検証します。

Linux環境では、Popplerの`pdfinfo encrypted.pdf`は`algorithm:AES-256`を報告し、印刷・コピー・編集および注釈が禁止されていることを示します。一時的なソースPDFは、プログラム終了時に削除されます。

[Qt で PDF ドキュメントを操作する ](/pdf/ja/cpp/work-with-pdf-documents-in-qt/)へ戻る
