---
title: "C++에서 PDF 문서 만들기"
linktitle: "PDF 문서 만들기"
type: docs
weight: 10
url: /ko/cpp/create-pdf-document/
description: "Aspose.PDF for C++를 사용해 텍스트에서 PDF 문서를 만들고, Tesseract OCR로 스캔한 PDF를 검색 가능하게 만듭니다."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 텍스트 PDF 및 검색 가능한 스캔 문서 만들기"
Abstract: "Aspose.PDF for C++를 사용해 텍스트가 포함된 PDF 페이지를 만드는 방법을 설명합니다. 외부 Tesseract hOCR 콜백으로 스캔한 PDF에 검색 가능한 텍스트를 추가하거나, 페이지를 이미지로 렌더링한 뒤 Tesseract의 PDF 출력을 결합할 수 있습니다."
---

Aspose.PDF for C++를 사용해 텍스트에서 PDF 문서를 만들고, Tesseract OCR로 스캔한 PDF를 검색 가능하게 만듭니다.

다음 예제는 새 문서 만들기, hOCR 콜백을 통해 OCR 텍스트 추가하기, 렌더링한 페이지에서 문서 재구성하기를 다룹니다. 각 함수는 `outputFile`로 출력 PDF 경로를 받습니다. OCR 예제는 `inputFile`로 기존 PDF도 받습니다.

## 텍스트가 포함된 PDF 생성하기

다음 예제는 **Hello World!**가 포함된 한 페이지짜리 PDF를 만듭니다. `outputFile` 매개 변수는 출력 PDF 경로를 지정합니다. 새 `Document`에는 페이지가 없으므로 텍스트를 넣기 전에 페이지를 추가하세요.

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하세요.
1. [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)를 통해 페이지를 추가하세요.
1. 페이지의 단락 컬렉션에 Hello World!를 포함하는 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)를 추가하세요.
1. 결과를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateNewDocument(String outputFile) {
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Hello World!"));
    document->Save(outputFile);
}
```

## hOCR 콜백으로 검색 가능한 PDF 만들기

Tesseract와 필요한 언어 데이터를 별도로 설치하세요. 콜백은 외부 OCR 실행 파일을 호출합니다. Aspose.PDF는 이 실행 파일의 hOCR 출력을 사용해 스캔한 PDF에 검색 가능한 텍스트를 추가합니다. hOCR에는 인식된 텍스트와 이미지 내 위치가 포함됩니다.

`tesseractExecutable`를 설치된 실행 파일로 설정하고, `language`를 설치된 언어 코드(예: `eng`)로 설정합니다. `tessdata`를 언어 데이터 디렉터리로 설정합니다. 예제는 이 경로를 `TESSDATA_PREFIX`를 통해 Tesseract에 전달합니다.

`CreateSearchablePdf` 함수는 스캔된 PDF를 열고, `Convert(callback, true)`에 `Document::CallBackGetHocr` 콜백을 전달합니다. 이 콜백은 제공된 각 이미지를 임시 비트맵에 기록한 후 Tesseract 처리가 완료될 때까지 대기합니다. 이 콜백의 정리 객체는 콜백이 반환되거나 예외가 발생할 경우 비트맵 및 hOCR 파일을 제거합니다.

1. Tesseract 실행 파일 경로 및 설치된 OCR 언어 코드를 지정하세요.
1. `Document::CallBackGetHocr` 콜백을 생성하여 각 이미지를 임시 비트맵으로 저장하세요.
1. Tesseract를 실행하여 hOCR을 생성하고 종료 코드를 확인하세요.
1. hOCR 출력을 읽고 임시 파일을 정리합니다.
1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 콜백을 사용해 [Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/)를 호출하고 반환된 결과를 확인하세요.
1. 결과를 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 저장하세요.

```cpp
#include <filesystem>
#include <functional>
#include <system/diagnostics/process.h>
#include <system/diagnostics/process_start_info.h>
#include <system/diagnostics/process_window_style.h>
#include <system/console.h>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/path.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateSearchablePdf(String inputFile, String outputFile)
{
	String tesseractExecutable ( u"C:\\Program Files\\Tesseract-OCR\\tesseract.exe");
	String language ( u"eng");

    Document::CallBackGetHocr callback(
        std::function<String(const SharedPtr<System::Drawing::Image>&)>(
        [tesseractExecutable, language](const SharedPtr<System::Drawing::Image>& image) {
            const auto tempFile = System::IO::Path::GetTempFileNameSafe();
            struct TemporaryFiles {
                String path;
                ~TemporaryFiles() {
                    std::error_code error;
                    std::filesystem::remove(std::filesystem::path(path.ToWCS()), error);
                    std::filesystem::remove(std::filesystem::path((path + u".hocr").ToWCS()), error);
                }
            } cleanup{tempFile};
            auto bitmap = MakeObject<System::Drawing::Bitmap>(image);
            bitmap->Save(tempFile, System::Drawing::Imaging::ImageFormat::get_Bmp());
            const auto arguments = String::Format(u"\"{0}\" \"{0}\" -l \"{1}\" hocr", tempFile, language);
            auto info = MakeObject<Diagnostics::ProcessStartInfo>(tesseractExecutable, arguments);
			const String tessdata(u"C:\\Program Files\\Tesseract-OCR\\tessdata");
			info->get_EnvironmentVariables()->Add(u"TESSDATA_PREFIX", tessdata);
            info->set_UseShellExecute(false);
            info->set_CreateNoWindow(false);
            info->set_WindowStyle(Diagnostics::ProcessWindowStyle::Normal);
            auto process = Diagnostics::Process::Start(info);
            if (process == nullptr) {
                throw InvalidOperationException(u"Could not start Tesseract.");
            }
            process->WaitForExit();
            if (process->get_ExitCode() != 0) {
                throw InvalidOperationException(u"Tesseract failed to generate hOCR.");
            }
            return System::IO::File::ReadAllText(tempFile + u".hocr");
        }));
    auto document = MakeObject<Document>(inputFile);
    if (!document->Convert(callback, true)) {
        throw InvalidOperationException(u"Searchable PDF conversion failed.");
    }
    document->Save(outputFile);
}
```

## 렌더링된 페이지에서 검색 가능한 PDF를 생성합니다

`CreateSearchablePdf2` 예제는 Tesseract의 PDF 출력 결과를 hOCR 콜백 대신 사용합니다. 각 입력 페이지를 600 DPI 해상도로 PNG 이미지로 렌더링한 후, Tesseract를 실행하여 해당 이미지의 검색 가능 PDF를 생성하고, 생성된 PDF를 페이지 순서로 병합합니다. 출력물은 렌더링된 이미지로부터 재구성되므로, 이 워크플로우에서는 기존의 대화형 요소 및 문서 구조가 유지되지 않습니다.

예제를 실행하기 전에 Tesseract와 필요한 언어 데이터를 설치해야 합니다. 설치 환경에 맞게 `tesseractExecutable`, `language`, `tessdata`를 업데이트하세요. 출력 디렉터리는 사전에 존재하며 쓰기 가능해야 합니다. 이 예제는 해당 디렉터리 내의 `page.png` 및 `page.pdf`를 재사용하므로, 해당 이름의 파일이 없는 전용 디렉터리를 사용하고, 병렬 실행을 피해야 합니다. 임시 파일은 성공적인 병합 후 삭제되지만, 처리가 실패한 경우 잔여 파일이 남아 있을 수 있습니다.

1. 입력 파일 PDF을(를) [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. 해상도 600 DPI로 `PngDevice`를 생성하세요.
1. 출력 디렉터리 내에 임시 파일 경로를 설정하세요.
1. 병합 결과를 저장할 빈 문서를 생성하세요.
1. 각 페이지를 임시 PNG 파일로 렌더링한 후 출력 스트림을 닫으세요.
1. Tesseract를 `pdf` 출력 옵션과 함께 실행하고, 종료 코드를 확인하세요.
1. 생성된 페이지 PDF를 결과 문서에 병합합니다.
1. 임시 이미지 및 페이지 PDF를 삭제하세요.
1. 결합된 검색 가능 파일 PDF를 `outputFile`로 저장하세요.

```cpp
#include <filesystem>
#include <functional>
#include <system/diagnostics/process.h>
#include <system/diagnostics/process_start_info.h>
#include <system/diagnostics/process_window_style.h>
#include <system/console.h>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/path.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateSearchablePdf2(String inputFile, String outputFile)
{
	String tesseractExecutable ( u"C:\\Program Files\\Tesseract-OCR\\tesseract.exe");
	String language (u"eng");
	String tessdata(u"C:\\Program Files\\Tesseract-OCR\\tessdata");

	auto document = MakeObject<Document>(inputFile);
	auto pngDevice = MakeObject<Aspose::Pdf::Devices::PngDevice>(MakeObject<Aspose::Pdf::Devices::Resolution>(600));
	String outputDirectory = System::IO::Path::GetDirectoryName(outputFile);
    String tempImage = System::IO::Path::Combine(outputDirectory, u"page.png");
    String tempDoc = System::IO::Path::Combine(outputDirectory, u"page");
    String tempPdf = System::IO::Path::Combine(outputDirectory, u"page.pdf");
    String tempLog = System::IO::Path::Combine(outputDirectory, u"page.log");

	auto resultDocument = MakeObject<Document>();
	const auto arguments = String::Format(u"\"{0}\" \"{1}\" -l {2} --tessdata-dir \"{3}\" pdf", tempImage, tempDoc, language, tessdata);
	System::Console::WriteLine(u"Running Tesseract with arguments: " + arguments);
	for (const auto& page : document->get_Pages())
	{
		auto stream = System::IO::File::OpenWrite(tempImage);
		pngDevice->Process(page, stream);
		stream->Close();

		auto info = MakeObject<Diagnostics::ProcessStartInfo>(tesseractExecutable, arguments);
		info->set_UseShellExecute(false);
		info->set_CreateNoWindow(true);
		info->set_WindowStyle(Diagnostics::ProcessWindowStyle::Normal);
		auto process = Diagnostics::Process::Start(info);
		if (process == nullptr) {
		    throw InvalidOperationException(u"Could not start Tesseract.");
		}
		process->WaitForExit();
		if (process->get_ExitCode() != 0) {
		    throw InvalidOperationException(u"Tesseract failed to generate hOCR.");
		}

		resultDocument->Merge(MakeArray<String>({ tempPdf }));

		System::IO::File::Delete(tempImage);
		System::IO::File::Delete(tempPdf);
	}

	resultDocument->Save(outputFile);
}
```
