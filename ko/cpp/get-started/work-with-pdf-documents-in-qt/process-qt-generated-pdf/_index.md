---
title: C++에서 Qt로 생성된 PDF 처리
linktitle: Qt로 생성된 PDF 처리
type: docs
weight: 20
url: /ko/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/
description: Qt의 QPdfWriter로 생성된 PDF를 Aspose.PDF for C++로 후처리하여 별도의 PDF/A-3a 및 AES-256 암호화된 사본을 저장합니다.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
---

`pdf-cpp-qt-integration` 샘플은 Qt를 이미 사용 중인 PDF 생성 워크플로우에 후속 처리를 추가하는 방법을 보여줍니다. Qt는 페이지를 `QPainter`로 그려서 임시 PDF를 `QPdfWriter`로 저장합니다. Qt의 쓰기 작업이 완료된 후, Aspose.PDF for C++는 PDF를 파일 경로로 열어 두 개의 복사본을 저장합니다. 하나는 아카이빙을 위해 PDF/A-3a로 변환된 문서이고, 다른 하나는 AES-256으로 암호화된 문서입니다.

## 1. 통합 샘플 구축

Core, Gui 및 오프스크린 플랫폼 플러그인을 포함한 Qt 6.9 이상 버전과 [공유 빌드 사전 요구 사항](/pdf/ko/cpp/work-with-pdf-documents-in-qt/#before-you-begin)을 사용하세요. 소스 코드는 Qt 6.9에서 도입된 `QPdfWriter::setAuthor()`를 호출합니다. [Qt QPdfWriter 참조](https://doc.qt.io/qt-6/qpdfwriter.html)

### Qt 대상 구성

`CMakeLists.txt`에서 CMake 3.16 및 C++17을 요구합니다. 첫 번째 `find_package()` 호출은 Qt 6 또는 Qt 5를 검색하고 `QT_VERSION_MAJOR`를 설정합니다. 두 번째 호출은 해당 버전에 대해 Core 및 Gui를 로드합니다. 샘플을 그대로 빌드하려면 Qt 6.9 이상 버전의 키트를 선택하세요. Core는 임시 파일, 경로 및 로깅 클래스를 제공하며, Gui는 `QGuiApplication`, `QPdfWriter` 및 `QPainter`를 제공합니다.

~~~cmake
find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Core Gui)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Core Gui)
~~~

### Aspose.PDF SDK 추가

샘플 포인트는 `AsposePdfSdkDir`를 프로젝트 루트로 지정하고, `lib/` 아래에 포함된 두 개의 Linux x86-64 공유 라이브러리에 대한 경로를 정의합니다. 두 라이브러리 중 하나라도 누락된 경우, CMake은 설정 단계에서 중단됩니다. `AsposePdfSdk` 인터페이스 타겟은 실행 파일이 이 타겟에 링크될 때 SDK 및 CodePorting 헤더 디렉터리와 라이브러리를 `SimplePdfIntegration`에 전달합니다. 이를 통해 하나의 타겟이 모든 SDK 설정을 포함할 수 있습니다. [CMake 인터페이스 라이브러리](https://cmake.org/cmake/help/latest/command/add_library.html#interface-libraries)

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

실행 파일의 `BUILD_RPATH`은 프로젝트의 `lib/` 디렉터리를 가리킵니다. 샘플을 설치하면, 설치 규칙에 따라 실행 파일과 공유 라이브러리가 플랫폼의 표준 이진 파일 및 라이브러리 디렉터리에 배치됩니다. `INSTALL_RPATH`은 실행 파일을 기준으로 설치된 라이브러리의 위치를 찾습니다.

샘플 프로젝트 루트에서 실행 파일을 구성하고 빌드합니다.

~~~bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
~~~

## 2. Qt로 임시 PDF 작성

`main.cpp`에서 `QGuiApplication`를 생성하기 전에 `QT_QPA_PLATFORM`를 `offscreen`(으)로 설정합니다. 콘솔 애플리케이션은 디스플레이 없이 Qt의 페인팅 클래스를 초기화하고, `main()`에서 처리 단계를 실행한 후 종료합니다.

시스템 임시 디렉터리에 `QTemporaryFile`을(를) 엽니다. Qt는 템플릿 내의 `XXXXXX`을(를) 고유한 값으로 바꿉니다. 열기 실패 시 오류를 기록하고 상태 `1`(으)로 종료합니다. 생성된 파일 이름을 저장하고 파일 핸들을 닫아 `QPdfWriter`이(가) 동일한 경로를 열 수 있도록 합니다. `QTemporaryFile` 객체는 `main()`이(가) 반환될 때 파일을 제거하기 위해 범위 내에 유지됩니다. [Qt QTemporaryFile 참조](https://doc.qt.io/qt-6/qtemporaryfile.html)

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

`QPdfWriter`에 임시 경로를 전달합니다. 페이지 크기를 A4로 설정하고, 해상도를 300 DPI로, 문서 제목과 저자를 지정합니다. 샘플 텍스트를 16ポイント Arial 글꼴로 그리기 전에 페인터가 활성화되어 있는지 확인합니다. Aspose.PDF가 파일을 열기 전에 `painter.end()`를 호출하여 작성을 마무리합니다.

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

## 3. Qt PDF를 PDF/A-3a로 변환

temporary PDF은 후처리 단계 두 개의 입력으로 사용됩니다. 현재 작업 디렉터리에서 두 개의 출력 경로를 빌드합니다. Qt 경로를 SDK의 `System::String` 유형으로 변환하려면 `toSystemString()`를 사용하고, 임시 PDF 경로와 `converted_pdfa_3a.pdf`의 경로를 인자로 `convertToPdfA3a()`를 호출합니다.

해당 헬퍼는 원본을 Aspose.PDF `Document`로 열고 `PDF_A_3A`을(를) `PdfFormatConversionOptions`에 전달합니다. `Convert()`가 실패를 보고하면, 헬퍼는 오류를 로그에 기록하고 `false`를 반환하며, `main()`은(는) 상태 `1`와 함께 종료됩니다. 성공적인 변환 후, 헬퍼는 아카이브 복사본을 저장하고 `true`를 반환합니다.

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

## 4. 별도로 암호화된 사본 저장

보관용 사본이 저장된 후, `main()`는 원본 임시 PDF 경로와 `encrypted.pdf` 경로를 `createEncryptedPdf()`에 전달합니다. 이 헬퍼는 원본을 새로 열어 `Document`로 로드한 후, 암호화 설정을 적용하고 결과를 저장합니다. 이를 통해 보관용 사본이 PDF/A 검증을 위해 계속 사용 가능하도록 유지됩니다.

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

`Encrypt()` 호출은 `AESx256` 및 `ForbidAll` 권한 프리셋을 사용합니다. 빈 사용자 비밀번호는 파일이 프롬프트 없이 열리도록 허용하며, `Demo!123`는 샘플의 소유자 비밀번호입니다. 최종 `false`는 `usePdf20` 옵션의 값입니다. 후속 `Save()`는 암호화된 파일을 작성합니다.

두 처리 단계 중 하나가 표준 C++ 예외를 발생시키면, `main()`은 그 메시지를 기록하고 상태 `1`를 반환합니다. 두 저장 작업이 모두 성공하면, 애플리케이션은 해당 경로를 출력하고 상태 `0`를 반환합니다.

## 5. 실행 및 결과 확인

샘플 프로젝트 루트에서, 쓰기 가능한 작업 디렉터리에서 실행 파일을 실행합니다.

~~~bash
cd build
./SimplePdfIntegration
~~~

1. 콘솔에서 두 출력 경로를 보고하는 메시지를 확인하세요. PDF/A 변환이 실패할 경우, 프로그램은 암호화된 사본을 생성하기 전에 종료됩니다.
2. `converted_pdfa_3a.pdf`을 열고 Qt에 의해 그려진 텍스트가 포함되어 있는지 확인합니다. veraPDF로 PDF/A-3a 규격 준수 여부를 확인하려면 `verapdf --flavour 3a converted_pdfa_3a.pdf`를 실행합니다.
3. `encrypted.pdf`를 열고, 암호화 및 권한을 표시하는 PDF 리더에서 보안 속성을 검사합니다.

리눅스에서 Poppler의 `pdfinfo encrypted.pdf`는 `algorithm:AES-256`을 보고하며, 인쇄, 복사, 편집 및 주석 작성을 허용되지 않음으로 표시합니다. 임시 소스 PDF는 프로그램 종료 시 제거됩니다.

[Qt에서 PDF 문서 작업으로 돌아가기](/pdf/ko/cpp/work-with-pdf-documents-in-qt/)
