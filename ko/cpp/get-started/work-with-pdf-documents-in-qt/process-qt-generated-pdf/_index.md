---
title: "Qt에서 생성한 PDF를 C++로 처리하기"
linktitle: "Qt에서 생성한 PDF 처리"
type: docs
weight: 20
url: /ko/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/
description: Qt의 QPdfWriter로 생성된 PDF를 Aspose.PDF for C++로 후처리하여 별도의 PDF/A-3a 및 AES-256 암호화된 사본을 저장합니다.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Qt PDF의 보관 및 암호화 복사본을 생성합니다"
Abstract: "QPdfWriter로 임시 PDF를 기록하고 이를 사용하여 별도의 PDF/A-3a 및 AES-256 암호화 파일을 생성합니다. 보관 형식을 확인하고 암호화된 복사본의 권한을 검사합니다."
---

`pdf-cpp-qt-integration` 샘플은 Qt를 이미 사용 중인 PDF 생성 워크플로우에 후속 처리를 추가하는 방법을 보여줍니다. Qt는 페이지를 `QPainter`로 그려서 임시 PDF를 `QPdfWriter`로 저장합니다. Qt의 쓰기 작업이 완료된 후, Aspose.PDF for C++는 PDF를 파일 경로로 열어 두 개의 복사본을 저장합니다. 하나는 아카이빙을 위해 PDF/A-3a로 변환된 문서이고, 다른 하나는 AES-256으로 암호화된 문서입니다.

## 1. 통합 예제 빌드

Qt 6.9 이상을 Core, Gui, 그리고 offscreen 플랫폼 플러그인과 함께 사용하고, [공통 빌드 요구 사항](/pdf/ko/cpp/work-with-pdf-documents-in-qt/#before-you-begin)을 확인하십시오. 소스는 `QPdfWriter::setAuthor()`를 호출하며, 이는 Qt가 6.9에서 도입한 기능입니다. [Qt QPdfWriter 참조](https://doc.qt.io/qt-6/qpdfwriter.html)

### Qt 대상 구성

`CMakeLists.txt`에서는 CMake 3.16과 C++17이 필요합니다. 첫 번째 `find_package()` 호출은 Qt 6 또는 Qt 5를 검색하고 `QT_VERSION_MAJOR`을 설정합니다. 두 번째는 해당 버전을 위해 Core와 Gui를 로드합니다. 샘플을 작성된 대로 빌드하려면 Qt 6.9 이상 키트를 선택하십시오. Core는 임시 파일, 경로 및 로깅 클래스를 제공합니다. Gui는 `QGuiApplication`, `QPdfWriter`, 및 `QPainter`을 제공합니다.

```cmake
find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Core Gui)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Core Gui)
```

### Aspose.PDF SDK 추가

샘플은 `AsposePdfSdkDir`를 프로젝트 루트로 지정하고 `lib/` 아래에 있는 두 개의 번들된 Linux x86-64 공유 라이브러리 경로를 정의합니다. 라이브러리 중 하나가 없으면 CMake는 구성 단계에서 중지합니다. `AsposePdfSdk` 인터페이스 타깃은 실행 파일이 이를 링크할 때 SDK와 CodePorting 헤더 디렉터리 및 라이브러리를 `SimplePdfIntegration`에 전달합니다. 이를 통해 하나의 타깃이 모든 SDK 설정을 담을 수 있습니다. [CMake 인터페이스 라이브러리](https://cmake.org/cmake/help/latest/command/add_library.html#interface-libraries)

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

실행 파일의 `BUILD_RPATH`은 프로젝트의 `lib/` 디렉터리를 가리킵니다. 샘플을 설치하면 설치 규칙이 실행 파일과 공유 라이브러리를 플랫폼의 표준 바이너리 및 라이브러리 디렉터리에 배치합니다. `INSTALL_RPATH`은 실행 파일을 기준으로 설치된 라이브러리를 찾습니다.

샘플 프로젝트 루트에서 실행 파일을 구성하고 빌드합니다.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. Qt로 임시 PDF 작성

`main.cpp`에서, `QT_QPA_PLATFORM`을 `offscreen`로 설정한 후 `QGuiApplication`를 생성합니다. 콘솔 앱은 디스플레이 없이 Qt의 페인팅 클래스를 초기화하고, `main()`에서 처리 단계를 실행한 뒤 종료합니다.

시스템 임시 디렉터리에서 `QTemporaryFile`를 엽니다. Qt는 템플릿의 `XXXXXX`를 고유한 값으로 교체합니다. 열기에 실패하면 오류를 기록하고 상태 `1`로 종료합니다. 생성된 파일 이름을 저장하고 파일 핸들을 닫아 `QPdfWriter`가 동일한 경로를 열 수 있도록 합니다. `QTemporaryFile` 객체는 `main()`가 반환될 때 파일을 삭제하도록 범위 내에 유지됩니다. [Qt QTemporaryFile 참조](https://doc.qt.io/qt-6/qtemporaryfile.html)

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

임시 경로를 `QPdfWriter`에 전달하십시오. 페이지 크기를 A4로, 해상도를 300 DPI로 설정하고 문서 제목과 저자를 지정하십시오. 16포인트 Arial로 샘플 텍스트를 그리기 전에 페인터가 활성 상태인지 확인하십시오. `painter.end()`를 호출하여 Aspose.PDF가 파일을 열기 전에 작성을 마칩니다.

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

## 3. Qt에서 생성한 PDF를 PDF/A-3a로 변환

현재 작업 디렉터리에서 두 출력 경로를 빌드하십시오. `toSystemString()`을 사용하여 Qt 경로를 SDK의 `System::String` 타입으로 변환합니다. 임시 PDF 경로와 `converted_pdfa_3a.pdf` 경로를 사용하여 `convertToPdfA3a()`를 호출하십시오.

헬퍼는 소스를 Aspose.PDF `Document`로 열고 `PdfFormatConversionOptions`에 `PDF_A_3A`를 전달합니다. `Convert()`가 실패를 보고하면, 헬퍼는 오류를 로그에 기록하고 `false`를 반환하며, `main()`는 상태 `1`와 함께 종료됩니다. 변환에 성공한 후, 헬퍼는 보관 사본을 저장하고 `true`를 반환합니다.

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

## 4. 암호화된 복사본 별도 저장

보관 사본이 저장된 후, `main()` 은(는) 원본 임시 PDF 경로와 `encrypted.pdf` 경로를 사용하여 `createEncryptedPdf()` 를 호출합니다. 헬퍼는 소스를 새로운 `Document` 로 열고, 암호화 설정을 적용한 뒤 결과를 저장합니다. 이렇게 하면 보관 사본이 PDF/A 검증에 사용할 수 있게 됩니다.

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

`Encrypt()` 호출은 `AESx256`와 `ForbidAll` 권한 프리셋을 사용합니다. 빈 사용자 비밀번호는 파일을 프롬프트 없이 열 수 있게 하며, `Demo!123`는 샘플의 소유자 비밀번호입니다. 최종 `false`는 `usePdf20` 옵션의 값입니다. 그 다음 `Save()`은 암호화된 파일을 씁니다.

처리 단계 중 하나라도 표준 C++ 예외를 발생시키면, `main()`가 해당 메시지를 기록하고 상태 `1`를 반환합니다. 두 저장이 모두 성공하면, 앱은 경로들을 출력하고 상태 `0`를 반환합니다.

## 5. 실행 및 결과 확인

샘플 프로젝트 루트에서, 쓰기 가능한 작업 디렉터리에서 실행 파일을 실행합니다.

```bash
cd build
./SimplePdfIntegration
```

1. 콘솔에서 두 출력 경로를 보고하는 메시지를 확인하십시오. PDF/A 변환이 실패하면, 프로그램은 암호화된 복사본을 만들기 전에 종료됩니다.
2. `converted_pdfa_3a.pdf`를 열어 Qt가 그린 텍스트가 포함되어 있는지 확인하십시오. veraPDF로 파일이 PDF/A-3a 표준을 준수하는지 확인하려면, `verapdf --flavour 3a converted_pdfa_3a.pdf`를 실행하십시오.
3. `encrypted.pdf`를 열어 암호화 및 권한을 표시하는 PDF 리더에서 보안 속성을 검사하십시오.

Linux에서 Poppler의 `pdfinfo encrypted.pdf`는 `algorithm:AES-256`을 보고하고 인쇄, 복사, 편집 및 주석을 허용되지 않음으로 표시합니다. 임시 소스 PDF는 프로그램이 종료될 때 제거됩니다.

[Qt에서 PDF 작업으로 돌아가기](/pdf/ko/cpp/work-with-pdf-documents-in-qt/)
