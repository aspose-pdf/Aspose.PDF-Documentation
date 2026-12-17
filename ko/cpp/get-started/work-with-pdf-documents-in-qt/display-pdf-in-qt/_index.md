---
title: "생성된 PDF를 Qt Widgets 앱에서 표시하기"
linktitle: "Qt에서 PDF 표시하기"
type: docs
weight: 30
url: /ko/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/
description: "Aspose.PDF for C++를 사용하여 CSV 데이터에서 PDF 테이블을 생성한 후, 저장된 PDF를 Qt로 로드하고 표시하기"
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
---

`pdf-cpp-qt-viewer` 샘플은 Aspose.PDF for C++에서 PDF를 Qt로 전달합니다. Aspose.PDF은 CSV 데이터로부터 테이블을 생성하여 PDF로 저장합니다. Qt는 `QPdfDocument`을 사용하여 저장된 파일을 로드한 후 동일한 창에서 사용자가 CSV를 선택한 위치에 `QPdfView`를 통해 표시합니다.

## 1. 뷰어 빌드하기

Qt 6의 Widgets, Pdf, PdfWidgets 및 [공통 빌드 요구 사항](/pdf/ko/cpp/work-with-pdf-documents-in-qt/#before-you-begin)을 사용합니다.

### Qt 대상 설정

`CMakeLists.txt`에서 CMake 3.16 및 C++17을 요구합니다. 뷰어에서 사용하는 Qt 6 모듈을 찾습니다. Widgets는 메인 창, 버튼 및 파일 선택기를 제공합니다. Pdf는 저장된 PDF를 로드하는 `QPdfDocument`를 제공합니다. PdfWidgets는 이를 표시하는 `QPdfView`을 제공합니다.

실행 파일 생성 전에 `qt_standard_project_setup()`를 호출합니다. 이는 Qt의 메타 객체 코드를 위한 `AUTOMOC` 및 디자이너 폼에서 `ui_mainwindow.h`을 생성하기 위한 `AUTOUIC`을 활성화합니다. 대상에 애플리케이션 엔트리 포인트, 창 구현, 헤더 및 폼을 포함합니다. [Qt project setup reference](https://doc.qt.io/qt-6/qt-standard-project-setup.html)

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

### Aspose.PDF SDK 추가

Aspose.PDF 헤더에 대해 `include/`을, CodePorting 런타임 헤더에 대해 `include/asposecpplib/`을 추가합니다. 실행 파일을 세 개의 Qt 모듈과 봉인된 Linux x86-64 공유 라이브러리 두 개에 링크합니다. 대상 속성 블록에서 `BUILD_RPATH`은 `${CMAKE_SOURCE_DIR}/lib`를 가리키므로, 빌드 트리에서 실행 파일을 실행할 때 해당 라이브러리를 찾을 수 있습니다.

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

샘플 프로젝트 루트에서 실행 파일을 구성하고 빌드합니다.

~~~bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
~~~

## 2. 뷰어 윈도우 설정

Qt Designer에서 `mainwindow.ui`을(를) 열어 **Simple PDF Viewer** 윈도우를 확인하세요. 중앙 위젯은 프리뷰 영역(`pdfViewerContainer`) 위에 **Create PDF from CSV...** 버튼(`createPdfFromCsvButton`)을 쌓아 올립니다. 프리뷰는 초기 상태가 비어 있습니다. 하단 상태 표시줄에는 저장된 파일 경로 또는 오류 메시지를 표시합니다.

`mainwindow.cpp`에서 생성자는 `QPdfDocument`과 `QPdfView`를 생성한 후, 양식에서 위젯을 생성하기 위해 `ui->setupUi(this)`를 호출합니다. 뷰를 프리뷰 컨테이너에 여유 마진 없이 배치하고, 문서를 연결하며, 페이지 간 스크롤을 활성화하고, 각 페이지를 뷰에 맞춥니다. 마지막으로 `connect()` 호출은 버튼의 `clicked` 시그널을 `onCreatePdfFromCsvClicked()`에 연결합니다. [Qt QPdfView reference](https://doc.qt.io/qt-6/qpdfview.html)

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

## 3. CSV 행 로드 및 PDF 표 생성

사용자가 **Create PDF from CSV...**을 클릭하면, `onCreatePdfFromCsvClicked()`이 **Select CSV file** 피커를 **CSV files** 및 **All files** 필터와 함께 엽니다. 사용자가 취소하면, 핸들러는 파일을 읽거나 쓰기 전에 반환합니다.

1. 선택된 경로로 `LoadCsvRows()`를 호출합니다. 이는 한 줄씩 읽으며, 가장 긴 행을 추적하고 짧은 행을 빈 셀로 패딩합니다. UTF-8 인코딩의 CSV 파일을 사용하며, 각 레코드는 한 줄씩 기록됩니다. 파서는 필드 내부의 따옴표로 둘러싸인 쉼표와 이중 따옴표를 처리합니다.
2. CSV 파일을 열 수 없거나 내용이 비어 있는 경우, **CSV error**를 표시하고 반환합니다. 이 샘플의 `showError()` 도우미 함수는 세부 정보를 상태 표시줄과 메시지 상자 모두에 표시합니다.
3. `QFileInfo`을 사용하여 CSV 디렉토리 내의 PDF 경로를 생성합니다. `completeBaseName()`는 이름 내의 점(.)을 그대로 유지하므로, `schedule.v2.csv`은 `schedule.v2.pdf`이 됩니다.
4. 구문 분석된 행, 열 수 및 출력 경로를 `CreatePdfWithTable()`에 전달합니다. 생성 또는 저장에 실패하면 **PDF creation error**을 표시하고 파일을 로드하려고 시도하기 전에 반환합니다.

~~~cpp
const QFileInfo csvFileInfo(csvPath);
const QString pdfPath =
    csvFileInfo.absolutePath() + QLatin1Char('/') + csvFileInfo.completeBaseName() + QStringLiteral(".pdf");

if (!CreatePdfWithTable(rows, columnCount, pdfPath, &errorMessage)) {
    showError(tr("PDF creation error"), errorMessage);
    return;
}
~~~

`CreatePdfWithTable()`에서 문서를 생성하고 페이지를 추가한 후 구문 분석된 행으로 테이블을 채웁니다. 예제는 테이블에 테두리와 셀 패딩을 적용한 후 첫 번째 행을 채색하고 후속 페이지에서도 반복하여 표시합니다. 그리고 테이블을 페이지의 단락에 추가하고 Aspose.PDF를 통해 문서를 저장합니다.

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

## 4. 저장된 PDF 로드

`CreatePdfWithTable()`이 성공한 후, 클릭 핸들러는 저장된 경로를 `QPdfDocument::load()`에 전달합니다. 연결된 뷰는 문서가 로드되면 이를 표시하며, 상태 표시줄에는 10초 동안 출력 경로가 표시됩니다. 로드가 실패할 경우, 핸들러는 **PDF viewer error**을 표시하고 이미 저장된 PDF의 경로를 보고합니다. [Qt QPdfDocument reference](https://doc.qt.io/qt-6/qpdfdocument.html)

~~~cpp
const QPdfDocument::Error loadError = m_pdfDocument->load(pdfPath);
if (loadError != QPdfDocument::Error::None) {
    showError(tr("PDF viewer error"), tr("The PDF was created, but the viewer could not open it."));
    statusBar()->showMessage(tr("Created PDF at %1").arg(pdfPath), 10000);
    return;
}

statusBar()->showMessage(tr("Created and loaded PDF: %1").arg(pdfPath), 10000);
~~~

## 5. 실행 및 결과 확인

~~~bash
./build/SimplePdfViewer
~~~

1. **Create PDF from CSV...**을 클릭한 후 `sample_data/schedule.csv`를 선택합니다. 샘플 폴더가 읽기 전용인 경우, 쓰기 가능한 복사본을 사용하세요.
2. CSV 옆에 `schedule.pdf`이 나타나며, 창 내에서 테이블이 표시되는지 확인합니다.
3. 여러 페이지에 걸쳐 확장될 수 있을 만큼 충분히 긴 CSV를 시도합니다. 아래로 스크롤하여 테이블 헤더로 첫 번째 행이 반복되는지 확인합니다.

[Qt에서 PDF 작업으로 돌아가기](/pdf/ko/cpp/work-with-pdf-documents-in-qt/)
