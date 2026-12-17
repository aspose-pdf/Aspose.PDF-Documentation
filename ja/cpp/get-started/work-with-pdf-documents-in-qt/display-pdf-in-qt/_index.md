---
title: "Qt Widgets アプリで生成した PDF を表示する"
linktitle: "Qt での PDF 表示"
type: docs
weight: 30
url: /ja/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/
description: "Aspose.PDF for C++を使用してCSVデータからPDFテーブルを作成し、保存されたPDFをQtで読み込んで表示する"
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "CSV から PDF テーブルを作成し、Qt でプレビューする"
Abstract: "CSV 行を読み取り、C++ で繰り返しヘッダーを持つ PDF テーブルを生成する。保存されたファイルを QPdfDocument にロードし、QPdfView に表示する。"
---

`pdf-cpp-qt-viewer`のサンプルでは、PDFをAspose.PDF for C++からQtに渡します。Aspose.PDFはCSVデータからテーブルを作成し、PDFとして保存します。Qtは保存されたファイルを`QPdfDocument`で読み込み、ユーザーがCSVを選択した同じウィンドウ内で`QPdfView`を使用して表示します。

## 1. ビューアーのビルド

Qt 6 を Widgets、Pdf、PdfWidgets と共に使用し、[共通のビルド要件](/pdf/ja/cpp/work-with-pdf-documents-in-qt/#before-you-begin) を確認してください。

### Qt ターゲットの設定

`CMakeLists.txt` では、CMake 3.16 と C++17 が必要です。ビューアで使用される Qt 6 モジュールを探します。Widgets はメインウィンドウ、ボタン、ファイルピッカーを提供します。Pdf は `QPdfDocument` を提供し、保存された PDF を読み込みます。PdfWidgets は `QPdfView` を提供し、それを表示します。

実行ファイルを作成する前に `qt_standard_project_setup()` を呼び出します。これにより Qt のメタオブジェクトコード用に `AUTOMOC` が有効になり、`AUTOUIC` が Designer フォームから `ui_mainwindow.h` を生成できるようになります。ターゲットにアプリケーションのエントリーポイント、ウィンドウ実装、ヘッダー、フォームを含めます。[Qt プロジェクトの設定](https://doc.qt.io/qt-6/qt-standard-project-setup.html)

```cmake
find_package(Qt6 REQUIRED COMPONENTS Widgets Pdf PdfWidgets)

qt_standard_project_setup()

qt_add_executable(SimplePdfViewer
    main.cpp
    mainwindow.cpp
    mainwindow.h
    mainwindow.ui
)
```

### Aspose.PDF SDK の追加

`include/` を追加して Aspose.PDF ヘッダー用に、`include/asposecpplib/` を追加して CodePorting ランタイムヘッダー用にします。実行ファイルを 3 つの Qt モジュールと、バンドルされた Linux x86-64 共有ライブラリの両方にリンクします。ターゲットプロパティブロックでは、`BUILD_RPATH` が `${CMAKE_SOURCE_DIR}/lib` を指すように設定し、ビルドツリーから実行する際に実行ファイルがそれらのライブラリを見つけられるようにします。

```cmake
target_include_directories(SimplePdfViewer PRIVATE
    ${CMAKE_SOURCE_DIR}/include
    ${CMAKE_SOURCE_DIR}/include/asposecpplib
)

target_link_libraries(SimplePdfViewer PRIVATE
    Qt${QT_VERSION_MAJOR}::Widgets
    Qt${QT_VERSION_MAJOR}::Pdf
    Qt${QT_VERSION_MAJOR}::PdfWidgets
    ${CMAKE_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so
    ${CMAKE_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so
)
```

サンプルプロジェクトのルートから、実行ファイルを構成してビルドします。

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. ビューアーウィンドウの設定

Qt Designerで`mainwindow.ui`を開き、**Simple PDF Viewer**ウィンドウを確認してください。中心ウィジェットは**Create PDF from CSV...**ボタン（`createPdfFromCsvButton`）をプレビュー領域（`pdfViewerContainer`）の上に配置します。プレビューは空白から開始します。下部のステータスバーは保存されたファイルパスまたはエラーを報告します。

`mainwindow.cpp`内では、コンストラクタが`QPdfDocument`と`QPdfView`を作成し、次に`ui->setupUi(this)`を呼び出してフォームからウィジェットを作成します。ビューをプレビューコンテナに余分な余白なしで配置し、ドキュメントを添付し、ページ間のスクロールを有効にし、各ページをビューにフィットさせます。最後の`connect()`呼び出しは、ボタンの`clicked`シグナルを`onCreatePdfFromCsvClicked()`に接続します。[Qt の QPdfView リファレンス](https://doc.qt.io/qt-6/qpdfview.html)

```cpp
auto *viewerLayout = new QVBoxLayout(ui->pdfViewerContainer);
viewerLayout->setContentsMargins(0, 0, 0, 0);
viewerLayout->addWidget(m_pdfView);

m_pdfView->setDocument(m_pdfDocument);
m_pdfView->setPageMode(QPdfView::PageMode::MultiPage);
m_pdfView->setZoomMode(QPdfView::ZoomMode::FitInView);

connect(ui->createPdfFromCsvButton, &QPushButton::clicked,
        this, &MainWindow::onCreatePdfFromCsvClicked);
```

## 3. CSV 行の読み込みと PDF 表の作成

ユーザーが **Create PDF from CSV...** をクリックすると、`onCreatePdfFromCsvClicked()` が **Select CSV file** ピッカーを **CSV files** と **All files** フィルター付きで開きます。ユーザーがキャンセルした場合、ハンドラはファイルの読み書きを行う前に戻ります。

1. `LoadCsvRows()` を選択したパスで呼び出します。それは1行ずつ読み取り、最長行を追跡し、短い行は空のセルでパディングします。UTF-8 の CSV を使用し、1レコードを1行とします。パーサーはフィールド内の引用されたカンマと二重引用符を処理します。
2. CSV を開けない、または空の場合、**CSV error** を表示して戻ります。サンプルの `showError()` ヘルパーはステータスバーとメッセージボックスの両方に詳細を表示します。
3. CSV のディレクトリ内で PDF パスを構築するために `QFileInfo` を使用します。`completeBaseName()` は名前のドットを保持するため、`schedule.v2.csv` は `schedule.v2.pdf` になります。
4. 解析された行、列数、出力パスを `CreatePdfWithTable()` に渡します。生成または保存に失敗した場合、**PDF creation error** を表示し、ファイルの読み込みを試みる前に戻ります。

```cpp
const QFileInfo csvFileInfo(csvPath);
const QString pdfPath =
    csvFileInfo.absolutePath() + QLatin1Char('/') + csvFileInfo.completeBaseName() + QStringLiteral(".pdf");

if (!CreatePdfWithTable(rows, columnCount, pdfPath, &errorMessage)) {
    showError(tr("PDF creation error"), errorMessage);
    return;
}
```

`CreatePdfWithTable()` では、ドキュメントを作成し、ページを追加し、解析された行からテーブルを埋め込みます。サンプルは罫線とセルのパディングを適用し、最初の行に色付けを行い、以降のページでも繰り返します。テーブルをページの段落に追加し、Aspose.PDF を通じてドキュメントを保存します。

```cpp
auto document = System::MakeObject<Aspose::Pdf::Document>();
auto page = document->get_Pages()->Add();
auto table = System::MakeObject<Aspose::Pdf::Table>();

table->set_ColumnAdjustment(Aspose::Pdf::ColumnAdjustment::AutoFitToWindow);
table->set_Border(System::MakeObject<Aspose::Pdf::BorderInfo>(
    Aspose::Pdf::BorderSide::All, 0.5f, Aspose::Pdf::Color::get_Gray()));
table->set_DefaultCellBorder(System::MakeObject<Aspose::Pdf::BorderInfo>(
    Aspose::Pdf::BorderSide::All, 0.5f, Aspose::Pdf::Color::get_LightGray()));
table->set_DefaultCellPadding(System::MakeObject<Aspose::Pdf::MarginInfo>(4.0, 4.0, 4.0, 4.0));
table->set_RepeatingRowsCount(1);

for (std::size_t rowIndex = 0; rowIndex < rows.size(); ++rowIndex) {
    const QStringList &rowValues = rows[rowIndex];
    auto row = table->get_Rows()->Add();

    if (rowIndex == 0) {
        row->set_BackgroundColor(Aspose::Pdf::Color::get_LightGray());
    }

    for (int columnIndex = 0; columnIndex < columnCount; ++columnIndex) {
        row->get_Cells()->Add(ToSystemString(rowValues.at(columnIndex)));
    }
}

page->get_Paragraphs()->Add(table);
document->Save(ToSystemString(pdfPath));
```

## 4. 保存した PDF の読み込み

`CreatePdfWithTable()` が成功した後、クリックハンドラは保存されたパスを `QPdfDocument::load()` に渡します。添付されたビューは、ドキュメントがロードされると表示し、ステータスバーは出力パスを10秒間表示します。ロードに失敗した場合、ハンドラは **PDF viewer error** を表示し、すでに保存されていた PDF のパスを報告します。[Qt の QPdfDocument リファレンス](https://doc.qt.io/qt-6/qpdfdocument.html)

```cpp
const QPdfDocument::Error loadError = m_pdfDocument->load(pdfPath);
if (loadError != QPdfDocument::Error::None) {
    showError(tr("PDF viewer error"), tr("The PDF was created, but the viewer could not open it."));
    statusBar()->showMessage(tr("Created PDF at %1").arg(pdfPath), 10000);
    return;
}

statusBar()->showMessage(tr("Created and loaded PDF: %1").arg(pdfPath), 10000);
```

## 5. 実行と結果の確認

```bash
./build/SimplePdfViewer
```

1. **Create PDF from CSV...** をクリックし、`sample_data/schedule.csv` を選択します。サンプルフォルダが読み取り専用の場合は、書き込み可能なコピーを使用してください。
2. `schedule.pdf` が CSV の横に表示され、テーブルがウィンドウ内に見えることを確認してください。
3. 複数ページにまたがるほど長い CSV を試してください。スクロールダウンし、最初の行がテーブルヘッダーとして繰り返されていることを確認します。

[Qt での PDF 操作に戻る](/pdf/ja/cpp/work-with-pdf-documents-in-qt/)
