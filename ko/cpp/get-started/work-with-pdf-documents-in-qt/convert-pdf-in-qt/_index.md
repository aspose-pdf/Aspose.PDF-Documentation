---
title: "Qt Widgets 앱에서 PDF 파일 변환"
linktitle: "Qt에서 PDF 변환"
type: docs
weight: 10
url: /ko/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/
description: "Qt 위젯을 사용하여 변환기 인터페이스를 구성하고, Aspose.PDF for C++을 사용하여 PDF를 DOCX, XLSX 또는 PDF/A-2b로 저장합니다."
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "DOCX, XLSX 및 PDF/A-2b 용 Qt PDF 변환기를 구축합니다"
Abstract: "원본 옆에 변환된 파일을 저장하고 PDF 경로를 검증하는 Qt Widgets 대화 상자를 구축합니다. 출력 결과를 확인하고 PDF/A-2b 변환이 실패하면 변환 로그를 검토하십시오."
---

`pdf-cpp-qt-converter` 예제는 최소한의 결합으로 하나의 애플리케이션에서 Qt와 Aspose.PDF for C++을 사용하는 방법을 보여줍니다. Qt Widgets는 PDF 선택, 출력 형식 지정 및 결과 보고를 위한 데스크톱 인터페이스를 제공합니다. Aspose.PDF는 선택한 PDF를 열어 DOCX, XLSX 또는 PDF/A-2b로 변환한 뒤 소스 파일과 같은 디렉터리에 결과를 저장합니다.

버튼 핸들러는 두 부분을 연결합니다. 이 핸들러는 Qt 컨트롤에서 선택한 경로와 형식을 읽은 후, Aspose.PDF API를 사용하여 문서를 처리합니다.

## 1. 변환기 빌드

Qt 5 또는 Qt 6의 Widgets 모듈과 [공통 빌드 요구 사항](/pdf/ko/cpp/work-with-pdf-documents-in-qt/#before-you-begin)을 사용하십시오.

### Qt 대상 구성

`CMakeLists.txt`에서 CMake 3.16 및 C++17을 요구합니다. `CMAKE_AUTOUIC`를 활성화하면 CMake가 `dialog.ui`에서 `ui_dialog.h`을 생성하고, `CMAKE_AUTOMOC`를 활성화하면 `dialog.h`의 `Q_OBJECT` 선언에 대한 메타 객체 코드를 생성합니다. 샘플은 또한 Qt 리소스 파일을 위해 `CMAKE_AUTORCC`를 활성화합니다. [CMake와 Qt 통합](https://cmake.org/cmake/help/v3.28/manual/cmake-qt.7.html)

첫 번째 `find_package()` 호출은 Qt 6 또는 Qt 5를 선택하고 `QT_VERSION_MAJOR`를 설정합니다. 두 번째 호출은 해당 버전을 위해 Widgets를 로드합니다. `main.cpp`, `dialog.cpp`, `dialog.h` 및 `dialog.ui`에서 `SimplePdfConverter`를 빌드한 다음 이를 `Qt${QT_VERSION_MAJOR}::Widgets`에 링크합니다. 데스크톱 Linux에서는 샘플이 Qt 6에 대해 `qt_add_executable()`를, Qt 5에 대해 `add_executable()`를 사용합니다. Qt 6의 경우, `MANUAL_FINALIZATION`는 파일 끝에서 `qt_finalize_executable()` 호출이 있을 때까지 최종화를 연기합니다. [Qt 대상 생성 및 마무리](https://doc.qt.io/qt-6/qt-add-executable.html)

### Aspose.PDF SDK 추가

대상을 만든 후, 헤더 및 라이브러리 경로를 샘플 프로젝트 디렉터리를 기준으로 설정합니다. 번들된 Linux x86-64 SDK에는 두 개의 공유 라이브러리가 포함되어 있습니다. Aspose.PDF 라이브러리와 CodePorting 런타임을 링크하고, `<Aspose.PDF.Cpp/Document.h>` 및 `<system/exception.h>`와 같은 인클루드가 해결되도록 두 헤더 디렉터리를 추가합니다.

```cmake
set(ASPOSE_PDF_INCLUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/include")
set(ASPOSE_PDF_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so")
set(ASPOSE_PDF_TRANSLATOR_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so")
```

샘플은 구성 시 `Document.h`와 두 라이브러리를 확인하고, 누락된 파일 또는 디렉터리 이름을 명시한 오류와 함께 중단합니다. 그 다음 인클루드 경로를 추가하고, 라이브러리를 링크하며, 빌드 트리의 실행 파일이 런타임에 번들된 라이브러리를 찾을 수 있도록 `BUILD_RPATH`를 샘플의 `lib/` 디렉터리로 설정합니다.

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

샘플 프로젝트 루트에서 셸을 열고 빌드를 실행합니다.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. 변환기 대화 상자 설정

`main.cpp`에서, `QApplication`를 만들고, `Dialog`를 표시한 다음 이벤트 루프를 시작합니다. Qt Designer에서 `dialog.ui`을 열어 **Simple PDF Converter** 창을 확인합니다. 읽기 전용 상태 필드는 상단에 위치하고, 편집 가능한 **Path** 필드는 그 아래에 있습니다. **Browse**은 오른쪽의 경로 필드 아래에 있습니다. 세 개의 형식 선택은 왼쪽에 쌓여 있으며, 그 아래에 **Convert**가 있습니다.

| 제어 | Qt Designer 객체 이름 | 목적 |
| --- | --- | --- |
| 읽기 전용 상태 필드 | `lineEdit_2` | 입력이 준비되었는지, 저장된 경로인지, 혹은 오류인지를 표시합니다. |
| **Path** 필드 | `lineEdit` | 타이핑한 경로나 **Browse**를 통해 선택된 경로를 허용합니다. |
| **Browse** 버튼 | `pushButton` | PDF 파일 선택기를 엽니다. |
| **to DOCX**, **to XLSX**, **to PDF/A** | `radioButton`, `radioButton_2`, `radioButton_3` | 출력 형식을 선택합니다. 창이 열릴 때 DOCX가 선택됩니다. |
| **Convert** 버튼 | `pushButton_2` | 변환을 시작합니다. 버튼은 시작 시 비활성화됩니다. |

생성자는 `ui->setupUi(this)`를 호출하여 위젯을 생성합니다. Qt는 각 버튼의 `clicked` 시그널을 `on_<object_name>_<signal_name>()`를 사용하여 `dialog.h`에 있는 해당 private 슬롯에 자동으로 연결합니다. Qt Designer에서 버튼 이름을 바꾸면 객체와 슬롯 이름을 동일하게 유지하세요. [Qt 자동 슬롯 연결](https://doc.qt.io/qt-6/qmetaobject.html#connectSlotsByName)

### Browse 클릭 처리

`on_pushButton_clicked()`은(는) 사용자 홈 디렉터리에서 **Select a PDF file**를 `*.pdf` 필터와 함께 엽니다. 사용자가 파일을 선택하면 핸들러가 해당 경로를 `lineEdit`에 복사합니다. 취소하면 빈 경로가 반환되어 기존 필드 값이 유지됩니다.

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

사용자가 경로를 직접 입력하든 **Browse**를 통해 선택하든, 필드가 변경되면 해당 `textChanged` 시그널을 통해 `validateInputFile()`가 트리거됩니다. 검증은 경로의 앞뒤 공백을 제거하고, 파일이 존재하는지 확인하며, 대소문자를 구분하지 않고 `pdf`와 접미사를 비교합니다. 대화상자는 상태를 업데이트하고 이러한 검사가 통과된 후에만 **Convert**를 활성화합니다.

## 3. 선택한 PDF 변환 및 저장

### 입력 검증 및 출력 경로 선택

1. `Dialog::on_pushButton_2_clicked()`에서, 현재 경로를 다시 읽고 트리밍합니다. 빈 경로, 누락된 파일, 또는 `.pdf`와 다른 접미사가 있는지 확인합니다. 이는 대화 상자가 **Convert**를 활성화한 후 파일이 이동된 경우와 같은 변경 사항을 포착합니다. 실패 시, 이유를 `lineEdit_2`에 기록하고 반환합니다.
2. 선택된 라디오 버튼을 읽고 확장자 `docx`, `xlsx`, 또는 `pdf` 중 하나를 선택합니다. 옵션이 선택되지 않은 경우 오류를 표시하고 반환합니다.
3. `QFileInfo::completeBaseName()`와 소스 디렉터리를 사용하여 `<base>_convert.<extension>`를 구축합니다. 예를 들어, `report.v2.pdf`에 대해 **to PDF/A**를 선택하면 입력 옆에 `report.v2_convert.pdf`가 생성됩니다.

```cpp
const QString outputPath = sourceInfo.dir().filePath(
    QStringLiteral("%1_convert.%2").arg(sourceInfo.completeBaseName(), outputExtension));
```

### 선택한 변환 실행

Qt 핸들러가 입력 경로, 출력 경로 및 형식을 받으면, `try` 블록 내부에 Aspose.PDF `Document`을 로드합니다. `toSystemString()` 헬퍼는 UTF-8을 사용하여 Qt 경로를 Aspose 문자열로 변환합니다. DOCX 또는 XLSX의 경우, 해당 저장 옵션을 `Document::Save()`에 전달합니다. PDF/A-2b의 경우, 저장하기 전에 `Document::Convert()`을 호출합니다.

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

PDF/A에 대해, `ConvertErrorAction::Delete`은(는) SDK가 변환할 수 없는 콘텐츠를 제거하도록 허용합니다. 변환 로그는 `<output>.log.xml`에 기록됩니다. `Convert()`가 `false`를 반환하면, 핸들러는 로그 경로를 표시하고 PDF를 저장하기 전에 반환합니다.

로드, 변환 또는 저장 중에 Aspose.PDF 또는 표준 C++ 예외가 발생하면, 핸들러는 상태 필드에 예외 메시지를 표시하고 반환합니다. 저장에 성공하면, `Success:`와(과) 출력 경로를 표시합니다.

## 4. 실행 및 결과 확인

```bash
./build/SimplePdfConverter
```

1. **Browse**를 클릭하고, 쓰기 가능한 디렉터리(예: `report.pdf`)에서 PDF를 선택하십시오.
2. **to DOCX**을 선택한 다음 **Convert**를 클릭하십시오. 상태 필드를 확인하고 `report_convert.docx`를 열십시오.
3. **to XLSX**와 **to PDF/A**을 사용해 반복하십시오. `report_convert.xlsx`, `report_convert.pdf` 및 PDF/A 변환 로그 `report_convert.pdf.log.xml`를 확인하십시오.

[Qt에서 PDF 작업으로 돌아가기](/pdf/ko/cpp/work-with-pdf-documents-in-qt/)
