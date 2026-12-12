---
title: "C++를 사용하여 PDF를 이미지로 변환"
linktitle: "PDF를 이미지로 변환"
type: docs
weight: 40
url: /ko/cpp/convert-pdf-to-images/
description: "PDF 페이지를 BMP, GIF, JPEG, PNG 또는 멀티페이지 TIFF로 렌더링하고 SVG 파일을 내보내기"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++를 사용하여 PDF를 이미지로 내보내기"
Abstract: "PDF의 각 페이지를 300 DPI로 번호가 매겨진 래스터 이미지 파일로 렌더링하거나 단일 멀티페이지 TIFF를 생성합니다. 추가 예제에서는 PNG 폰트 대체 설정과 ZIP 압축 없이 SVG 내보내기를 구성합니다."
---

PDF 페이지를 BMP, GIF, JPEG, PNG 또는 멀티페이지 TIFF로 렌더링하고 SVG 파일을 내보내기

이 함수들을 실행하기 전에 Aspose.PDF for C++ SDK를 구성합니다. 기존 입력 파일과 쓰기 가능한 대상 경로를 전달하고, 필요한 경우 먼저 출력 디렉터리를 생성합니다. 각 함수는 독립적인 예제이며, 그 옵션은 다른 예제로 전달되지 않습니다.

## 모든 PDF 페이지를 BMP로 렌더링

BmpDevice를 사용하여 모든 페이지를 300 DPI로 렌더링합니다. 각 파일 이름은 outputFile 뒤에 1부터 시작하는 페이지 번호와 .bmp를 추가합니다. 전체 이미지 파일 이름 대신 output/page-와 같은 접두사를 전달합니다.

1. PDF을 열고 Pages 컬렉션을 가져오세요.
1. [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300)을 사용하여 이미지 장치를 생성하세요.
1. 1페이지부터 총 페이지 수까지 반복하며 각 번호가 붙은 출력 파일에 대해 개별 FileStream을 생성하세요.
1. 현재 페이지에 대해 장치의 Process() 메서드를 호출한 후 출력 스트림을 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/BmpDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToBmp(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<BmpDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.bmp", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## 모든 PDF 페이지를 GIF로 렌더링

GifDevice를 사용하여 모든 페이지를 300 DPI로 렌더링합니다. 각 파일 이름은 outputFile 뒤에 1부터 시작하는 페이지 번호와 .gif를 추가합니다. 전체 이미지 파일 이름 대신 output/page-와 같은 접두사를 전달합니다.

1. PDF를 열고 해당 페이지 컬렉션을 가져오세요.
1. [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300)을 사용하여 이미지 장치를 생성하세요.
1. 1페이지부터 총 페이지 수까지 반복하면서 각 번호가 붙은 출력 파일마다 별도의 FileStream을 생성하세요.
1. 현재 페이지에 대해 디바이스의 Process() 메서드를 호출한 후, 출력 스트림을 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/GifDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToGif(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<GifDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.gif", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## 모든 PDF 페이지를 JPEG로 렌더링합니다

JpegDevice를 사용하여 모든 페이지를 300 DPI로 렌더링합니다. 각 파일 이름은 outputFile에 1부터 시작하는 페이지 번호와 .jpeg를 붙여 생성되며, 전체 이미지 파일 이름 대신 output/page-와 같은 접두어를 전달합니다.

1. PDF 파일을 열고 Pages 컬렉션을 가져오세요.
1. 이미지 디바이스를 [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300)으로 생성하세요.
1. 1페이지부터 총 페이지 수까지 반복하면서, 각 numbered 출력 파일에 대해 개별 FileStream을 생성하세요.
1. 현재 페이지에 대해 디바이스의 Process() 메서드를 호출한 후, 출력 스트림을 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/JpegDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToJpeg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<JpegDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.jpeg", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## 모든 PDF 페이지를 PNG로 렌더링

PngDevice를 사용하여 모든 페이지를 300 DPI로 렌더링합니다. 각 파일 이름은 outputFile 뒤에 1부터 시작하는 페이지 번호와 .png를 추가하여 생성되며, output/page-와 같은 접두사를 전달해야 하며 전체 이미지 파일 이름은 전달하지 않습니다.

1. PDF을 열고 해당 Pages 컬렉션을 가져오세요.
1. [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300)을 사용하여 이미지 디바이스를 생성하세요.
1. 1페이지부터 총 페이지 수까지 반복하면서 각 번호가 붙은 출력 파일에 대해 별도의 FileStream을 생성하세요.
1. 현재 페이지에 대해 디바이스의 Process() 메서드를 호출한 후, 출력 스트림을 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToPng(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<PngDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.png", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## 대체 폰트를 사용하여 PNG 렌더링

RenderingOptions::DefaultFontName을 Arial로 설정한 후 모든 페이지를 300 DPI로 렌더링합니다. Arial이 사용 가능함을 확인하세요. 출력 파일 이름은 outputFile 뒤에 페이지 번호와 .png를 추가하여 생성됩니다.

1. PDF를 열고 [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300)를 사용하여 [PngDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/pngdevice/)를 생성하세요.
1. [RenderingOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/renderingoptions/)를 생성하고, DefaultFontName을 Arial로 설정한 후, 옵션을 장치에 할당합니다.
1. 모든 페이지를 반복하면서 각 페이지를 번호가 매겨진 PNG 스트림으로 처리한 후 스트림을 닫으세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>
#include <Aspose.PDF.Cpp/RenderingOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToPngWithDefaultFont(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<PngDevice>(MakeObject<Resolution>(300));
		auto renderingOptions = MakeObject<RenderingOptions>();
		renderingOptions->set_DefaultFontName(u"Arial");
		device->set_RenderingOptions(renderingOptions);
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.png", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## PDF을 SVG로 내보내기

CompressOutputToZipArchive를 비활성화하고 TreatTargetFileNameAsDirectory를 true로 설정합니다. outputFile 매개변수로 대상 디렉터리를 전달합니다. 이 예제는 ZIP 아카이브가 아닌 SVG 출력을 작성합니다.

1. 입력 PDF를 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)로 여세요.
1. [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/)를 생성하세요.
1. [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/)에서 `CompressOutputToZipArchive`를 `false`로 설정하세요.
1. [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/)에서 `TreatTargetFileNameAsDirectory`를 `true`로 설정하세요.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하며, 출력 경로 및 옵션을 전달하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SvgSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToSvg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<SvgSaveOptions>();
		options->CompressOutputToZipArchive = false;
		options->TreatTargetFileNameAsDirectory = true;
		document->Save(outputFile, options);
	}
}
```

## 모든 페이지를 하나의 TIFF로 렌더링

문서의 1페이지부터 총 페이지 수까지를 단일 TIFF로 300 DPI로 렌더링합니다. LZW 압축, 기본 색상 깊이 및 SkipBlankPages=false를 사용하여 공백 페이지를 유지합니다.

1. PDF를 열고 [TiffSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffsettings/)를 생성하세요.
1. 압축을 LZW로, 깊이를 기본으로, SkipBlankPages를 false로 설정하세요.
1. [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300) 및 설정을 사용하여 [TiffDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffdevice/)를 생성하세요.
1. 문서를 1페이지부터 총 페이지 수까지 하나의 출력 스트림으로 처리한 후 닫습니다.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/TiffDevice.h>
#include <Aspose.PDF.Cpp/Devices/TiffSettings.h>
#include <Aspose.PDF.Cpp/Devices/CompressionType.h>
#include <Aspose.PDF.Cpp/Devices/ColorDepth.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Devices;

void ConvertPdfToTiff(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto settings = MakeObject<TiffSettings>();
	settings->set_Compression(CompressionType::LZW);
	settings->set_Depth(ColorDepth::Default);
	settings->set_SkipBlankPages(false);
	auto device = MakeObject<TiffDevice>(MakeObject<Resolution>(300), settings);
	auto output = MakeObject<System::IO::FileStream>(outputFile, System::IO::FileMode::Create);
	device->Process(document, 1, document->get_Pages()->get_Count(), output);
	output->Close();
}
}
```

## 관련 변환 가이드

- [PDF 변환](/pdf/ko/cpp/converting/)
