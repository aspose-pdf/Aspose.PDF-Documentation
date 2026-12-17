---
title: "生成した PDF を Qt Widgets アプリケーションで表示する"
linktitle: "QtでPDFを表示する"
type: docs
weight: 30
url: /ja/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/
description: "Aspose.PDF for C++を使用してCSVデータからPDFテーブルを作成し、保存されたPDFをQtで読み込んで表示する"
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
---

`pdf-cpp-qt-viewer`のサンプルでは、PDFをAspose.PDF for C++からQtに渡します。Aspose.PDFはCSVデータからテーブルを作成し、PDFとして保存します。Qtは保存されたファイルを`QPdfDocument`で読み込み、ユーザーがCSVを選択した同じウィンドウ内で`QPdfView`を使用して表示します。

## 1. ビューアーをビルドする

Qt 6をWidgets、Pdf、PdfWidgetsおよび[共通のビルド要件](/pdf/ja/cpp/work-with-pdf-documents-in-qt/#before-you-begin)と共に使用します。

### Qtターゲットの設定

`CMakeLists.txt`において、CMake 3.16およびC++17を必須とします。ビューアーが使用するQt 6モジュールを検出します。Widgetsモジュールは、メインウィンドウ、ボタン、ファイルピッカーを提供します。Pdfモジュールは、保存されたPDFを読み込むための`QPdfDocument`を提供します。PdfWidgetsモジュールは、それを表示するための`QPdfView`を提供します。

実行可能ファイルを作成する前に`qt_standard_project_setup()`を呼び出します。これにより、Qtのメタオブジェクトコード用に`AUTOMOC`が有効になり、Designerフォームから`ui_mainwindow.h`を生成するための`AUTOUIC`が実行されます。ターゲットには、アプリケーションのエントリーポイント、ウィンドウ実装、ヘッダー、フォームを含めます。[Qt project setup reference](https://doc.qt.io/qt-6/qt-standard-project-setup.html)

~~~cmake
find_package(Qt6 REQUIRED COMPONENTS Widgets Pdf PdfWidgets)

qt_standard_project_setup()

qt_add_executable(SimplePdfViewer
    main.cpp
    mainwindow.cpp
    mainwindow.h
    mainwindow.ui
)
~~~

### Aspose.PDF SDK を追加する

Aspose.PDF ヘッダーには `include/` を、CodePorting ランタイムヘッダーには `include/asposecpplib/` を追加します。実行可能ファイルを3つの Qt モジュールおよびバンドルされた Linux x86-64 共有ライブラリの両方にリンクします。ターゲットプロパティブロック内で、`BUILD_RPATH` は `${CMAKE_SOURCE_DIR}/lib` を指しており、ビルドツリーから実行可能ファイルを実行する際に、そのライブラリを見つけることができます。

~~~cmake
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
~~~

サンプルプロジェクトのルートから、実行可能ファイルを設定してビルドします。

~~~bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
~~~

## 2. ビューアーウィンドウの設定

Qt Designerで`mainwindow.ui`を開いて**Simple PDF Viewer**ウィンドウを確認してください。中央のウイジェットは、プレビューエリア（`pdfViewerContainer`）の上に**Create PDF from CSV...**ボタン（`createPdfFromCsvButton`）を重ねて配置します。プレビューは空白の状態で開始されます。画面下部のステータスバーには、保存されたファイルのパスまたはエラーの情報が表示されます。

`mainwindow.cpp`において、コンストラクタは`QPdfDocument`と`QPdfView`を作成した後、`ui->setupUi(this)`を呼び出してフォームからウィジェットを作成します。その後、ビューをプレビュー コンテナに余白を設けずに配置し、ドキュメントをアタッチし、ページ間のスクロールを有効化し、各ページをビューに合わせます。最後の`connect()`呼び出しにより、ボタンの`clicked`シグナルが`onCreatePdfFromCsvClicked()`に接続されます。[Qt QPdfView reference](https://doc.qt.io/qt-6/qpdfview.html)

~~~cpp
auto *viewerLayout = new QVBoxLayout(ui->pdfViewerContainer);
viewerLayout->setContentsMargins(0, 0, 0, 0);
viewerLayout->addWidget(m_pdfView);

m_pdfView->setDocument(m_pdfDocument);
m_pdfView->setPageMode(QPdfView::PageMode::MultiPage);
m_pdfView->setZoomMode(QPdfView::ZoomMode::FitInView);

connect(ui->createPdfFromCsvButton, &QPushButton::clicked,
        this, &MainWindow::onCreatePdfFromCsvClicked);
~~~

## 3. CSV の行を読み込んで PDF の表を作成する

ユーザーが**Create PDF from CSV...**をクリックすると、`onCreatePdfFromCsvClicked()`は、**Select CSV file** と **CSV files** のフィルターを備えた **All files** ダイアログを開きます。ユーザーがキャンセルした場合、ハンドラはファイルの読み込みや書き込みを行う前に処理を終了します。

1. 選択されたパスで`LoadCsvRows()`を呼び出します。この関数は1行ずつ読み込み、最も長い行を追跡し、短い行を空のセルでパディングします。UTF-8形式のCSVを使用し、1行につき1レコードとします。パーサーは、フィールド内の引用符付きのコンマや、フィールド内に二重になった引用符を処理できます。
2. CSVファイルを開けない場合や空の場合、**CSV error**を表示して終了します。このサンプルの`showError()`ヘルパーは、ステータスバーとメッセージボックスの両方に詳細情報を表示します。
3. `QFileInfo`を使用して、CSVのディレクトリ内にPDFのパスを構築します。`completeBaseName()`は名前のドットを保持するため、`schedule.v2.csv`は`schedule.v2.pdf`になります。
4. 解析された行、列数、および出力パスを`CreatePdfWithTable()`に渡します。生成または保存に失敗した場合は、**PDF creation error**を表示し、ファイルの読み込みを試みる前に終了します。

~~~cpp
const QFileInfo csvFileInfo(csvPath);
const QString pdfPath =
    csvFileInfo.absolutePath() + QLatin1Char('/') + csvFileInfo.completeBaseName() + QStringLiteral(".pdf");

if (!CreatePdfWithTable(rows, columnCount, pdfPath, &errorMessage)) {
    showError(tr("PDF creation error"), errorMessage);
    return;
}
~~~

`CreatePdfWithTable()`では、ドキュメントを作成し、ページを追加した後、解析された行からテーブルを生成します。サンプルでは、ボーダーとセルのパディングを適用し、最初の行を塗りつぶして以降のページにも繰り返し表示します。その後、そのテーブルをページの段落に追加し、Aspose.PDFを介してドキュメントを保存します。

~~~cpp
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
~~~

## 4. 保存した PDF を読み込む

`CreatePdfWithTable()`が成功した後、クリックハンドラーは保存されたパスを`QPdfDocument::load()`に渡します。アタッチされたビューはドキュメントの読み込み完了次第表示され、ステータスバーには出力パスが10秒間表示されます。読み込みに失敗した場合、ハンドラーは**PDF viewer error**を表示し、すでに保存されたPDFのパスを報告します。[Qt QPdfDocument reference](https://doc.qt.io/qt-6/qpdfdocument.html)

~~~cpp
const QPdfDocument::Error loadError = m_pdfDocument->load(pdfPath);
if (loadError != QPdfDocument::Error::None) {
    showError(tr("PDF viewer error"), tr("The PDF was created, but the viewer could not open it."));
    statusBar()->showMessage(tr("Created PDF at %1").arg(pdfPath), 10000);
    return;
}

statusBar()->showMessage(tr("Created and loaded PDF: %1").arg(pdfPath), 10000);
~~~

## 5. 実行して結果を確認

~~~bash
./build/SimplePdfViewer
~~~

1. **Create PDF from CSV...**をクリックし、`sample_data/schedule.csv`を選択します。サンプルフォルダが読み取り専用の場合、書き込み可能なコピーを使用してください。
2. `schedule.pdf`がCSVの隣に表示され、ウィンドウ内でテーブルが表示されることを確認してください。
3. 複数のページにまたがる十分な長さのCSVを試してください。スクロールダウンし、最初の行がテーブルのヘッダーとして繰り返されることを確認してください。

[Qt での PDF 操作に戻る](/pdf/ja/cpp/work-with-pdf-documents-in-qt/)
