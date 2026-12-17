---
title: "Qt Widgets 앱에서 생성한 PDF 표시"
linktitle: "Qt에서 PDF 표시"
type: docs
weight: 30
url: /ko/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/
description: "Aspose.PDF for C++를 사용하여 CSV 데이터에서 PDF 테이블을 생성한 후, 저장된 PDF를 Qt로 로드하고 표시하기"
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "CSV에서 PDF 표를 만들고 Qt에서 미리 봅니다"
Abstract: "CSV 행을 읽고 반복되는 헤더가 있는 PDF 표를 C++에서 생성합니다. 저장된 파일을 QPdfDocument에 로드하고 QPdfView에 표시합니다."
---

`pdf-cpp-qt-viewer` 샘플은 Aspose.PDF for C++에서 PDF를 Qt로 전달합니다. Aspose.PDF은 CSV 데이터로부터 테이블을 생성하여 PDF로 저장합니다. Qt는 `QPdfDocument`을 사용하여 저장된 파일을 로드한 후 동일한 창에서 사용자가 CSV를 선택한 위치에 `QPdfView`를 통해 표시합니다.

## 1. 뷰어 빌드

Qt 6을 Widgets, Pdf 및 PdfWidgets와 함께 사용하고 [공통 빌드 요구 사항](/pdf/ko/cpp/work-with-pdf-documents-in-qt/#before-you-begin)을 사용하십시오.

### Qt 대상 구성

`CMakeLists.txt`에서는 CMake 3.16과 C++17이 필요합니다. 뷰어가 사용하는 Qt 6 모듈을 찾습니다. Widgets 모듈은 메인 창, 버튼 및 파일 선택기를 제공합니다. Pdf 모듈은 `QPdfDocument`를 제공하며, 이는 저장된 PDF를 로드합니다. PdfWidgets 모듈은 `QPdfView`를 제공하고, 이를 표시합니다.

실행 파일을 만들기 전에 `qt_standard_project_setup()`를 호출합니다. 이는 Qt의 메타 객체 코드에 대한 `AUTOMOC`를 활성화하고, Designer 폼에서 `ui_mainwindow.h`를 생성하기 위해 `AUTOUIC`를 사용합니다. 대상에 애플리케이션 진입점, 윈도우 구현, 헤더 및 폼을 포함합니다. [Qt 프로젝트 설정](https://doc.qt.io/qt-6/qt-standard-project-setup.html)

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

### Aspose.PDF SDK 추가

`include/`를 Aspose.PDF 헤더용으로, 그리고 `include/asposecpplib/`를 CodePorting 런타임 헤더용으로 추가합니다. 실행 파일을 세 개의 Qt 모듈과 두 개의 번들된 Linux x86-64 공유 라이브러리에 링크합니다. 타깃 속성 블록에서 `BUILD_RPATH`는 `${CMAKE_SOURCE_DIR}/lib`를 가리키도록 하여, 빌드 트리에서 실행할 때 실행 파일이 해당 라이브러리를 찾을 수 있게 합니다.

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

샘플 프로젝트 루트에서 실행 파일을 구성하고 빌드합니다.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. 뷰어 창 설정

Qt Designer에서 `mainwindow.ui`를 열어 **Simple PDF Viewer** 창을 확인하십시오. 중앙 위젯은 **Create PDF from CSV...** 버튼(`createPdfFromCsvButton`)을 미리 보기 영역(`pdfViewerContainer`) 위에 배치합니다. 미리 보기는 빈 상태로 시작합니다. 하단의 상태 표시줄은 저장된 파일 경로나 오류를 보고합니다.

`mainwindow.cpp`에서, 생성자는 `QPdfDocument`와 `QPdfView`를 생성한 다음 `ui->setupUi(this)`를 호출하여 폼으로부터 위젯을 만듭니다. 뷰를 미리 보기 컨테이너에 여분의 여백 없이 배치하고, 문서를 연결하며, 페이지 간 스크롤을 활성화하고, 각 페이지를 뷰에 맞춥니다. 마지막 `connect()` 호출은 버튼의 `clicked` 시그널을 `onCreatePdfFromCsvClicked()`에 연결합니다. [Qt QPdfView 참조](https://doc.qt.io/qt-6/qpdfview.html)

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

## 3. CSV 행 로드 및 PDF 표 생성

사용자가 **Create PDF from CSV...**를 클릭하면, `onCreatePdfFromCsvClicked()`가 **Select CSV file** 선택기를 **CSV files** 및 **All files** 필터와 함께 엽니다. 사용자가 취소하면, 핸들러는 파일을 읽거나 쓰기 전에 반환됩니다.

1. `LoadCsvRows()`를 선택된 경로와 함께 호출합니다. 한 번에 한 줄씩 읽으며 가장 긴 행을 추적하고, 짧은 행은 빈 셀로 채웁니다. UTF-8 CSV를 사용하고 한 줄에 하나의 레코드가 있도록 합니다. 파서는 필드 내에서 따옴표로 묶인 쉼표와 이중 따옴표를 처리합니다.
2. CSV를 열 수 없거나 비어 있는 경우, **CSV error**를 표시하고 반환합니다. 샘플의 `showError()` 도우미가 상태 표시줄과 메시지 상자 모두에 세부 정보를 표시합니다.
3. CSV의 디렉터리에서 PDF 경로를 만들기 위해 `QFileInfo`를 사용합니다. `completeBaseName()`는 이름의 점을 보존하므로, `schedule.v2.csv`가 `schedule.v2.pdf`가 됩니다.
4. 구문 분석된 행, 열 수 및 출력 경로를 `CreatePdfWithTable()`에 전달합니다. 생성이나 저장에 실패하면, **PDF creation error**를 표시하고 파일을 로드하기 전에 반환합니다.

```cpp
const QFileInfo csvFileInfo(csvPath);
const QString pdfPath =
    csvFileInfo.absolutePath() + QLatin1Char('/') + csvFileInfo.completeBaseName() + QStringLiteral(".pdf");

if (!CreatePdfWithTable(rows, columnCount, pdfPath, &errorMessage)) {
    showError(tr("PDF creation error"), errorMessage);
    return;
}
```

`CreatePdfWithTable()`에서, 문서를 생성하고 페이지를 추가한 뒤, 파싱된 행들로 테이블을 채웁니다. 샘플은 테두리와 셀 패딩을 적용하고 첫 번째 행을 색칠한 뒤 이후 페이지에서도 반복합니다. 테이블을 페이지의 단락에 추가하고 Aspose.PDF를 통해 문서를 저장합니다.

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

## 4. 저장된 PDF 로드

`CreatePdfWithTable()`가 성공한 후, 클릭 핸들러는 저장된 경로를 `QPdfDocument::load()`에 전달합니다. 연결된 뷰는 문서가 로드되면 문서를 표시하고, 상태 표시줄은 10초 동안 출력 경로를 보여줍니다. 로드가 실패하면 핸들러는 **PDF viewer error**를 표시하고 이미 저장된 PDF의 경로를 보고합니다. [Qt QPdfDocument 참조](https://doc.qt.io/qt-6/qpdfdocument.html)

```cpp
const QPdfDocument::Error loadError = m_pdfDocument->load(pdfPath);
if (loadError != QPdfDocument::Error::None) {
    showError(tr("PDF viewer error"), tr("The PDF was created, but the viewer could not open it."));
    statusBar()->showMessage(tr("Created PDF at %1").arg(pdfPath), 10000);
    return;
}

statusBar()->showMessage(tr("Created and loaded PDF: %1").arg(pdfPath), 10000);
```

## 5. 실행 및 결과 확인

```bash
./build/SimplePdfViewer
```

1. **Create PDF from CSV...**를 클릭하고 `sample_data/schedule.csv`를 선택합니다. 샘플 폴더가 읽기 전용이면 쓰기 가능한 사본을 사용하십시오.
2. `schedule.pdf`가 CSV 옆에 나타나는지, 그리고 테이블이 창에 표시되는지 확인합니다.
3. 여러 페이지에 걸칠 만큼 긴 CSV를 시도해 보세요. 아래로 스크롤하여 첫 번째 행이 테이블 헤더로 반복되는지 확인합니다.

[Qt에서 PDF 작업으로 돌아가기](/pdf/ko/cpp/work-with-pdf-documents-in-qt/)
