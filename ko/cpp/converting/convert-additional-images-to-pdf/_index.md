---
title: "GIF, CDR 및 래스터화된 EMF를 C++를 사용해 PDF로 변환"
linktitle: "추가 이미지를 PDF로 변환"
type: docs
weight: 65
url: /ko/cpp/convert-additional-images-to-pdf/
description: "GIF 및 CDR 파일에서 PDF 생성 또는 EMF를 PNG로 래스터화한 후 PDF 페이지에 배치"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++를 사용해 GIF, CDR 및 래스터화된 EMF를 PDF로 내보내기"
Abstract: "GIF를 고정 크기 페이지 사각형 내에 배치하거나, 전용 옵션으로 CDR을 로드하거나, EMF를 PNG 스트림으로 래스터화한 후 PDF를 생성. 해당 예제는 기존 이미지 변환 가이드를 보완합니다."
---

GIF 및 CDR 파일에서 PDF 생성 또는 EMF를 PNG로 래스터화한 후 PDF 페이지에 배치

해당 함수를 실행하기 전 Aspose.PDF for C++ SDK를 구성합니다. 기존 입력 파일과 쓰기 가능한 대상 경로를 전달하고, 필요한 경우 먼저 출력 디렉터리를 생성합니다. 각 함수는 독립적인 예제이며, 해당 옵션은 다른 예제로 전달되지 않습니다.

BMP, JPEG, PNG, 직접 EMF 배치, DICOM, TIFF, CGM 및 SVG에 대해서는 [이미지를 PDF 로 변환](/pdf/ko/cpp/convert-images-format-to-pdf/)를 참조하십시오.

## GIF를 PDF로 변환

GIF를 고정 사각형 (0, 0, 595, 842) 내부의 새로운 PDF 페이지 하나에 배치합니다. 이 예제는 애니메이션 프레임을 반복하지 않습니다.

1. 빈 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 페이지를 추가하세요.
1. 입력 경로와 (0, 0, 595, 842) 범위를 갖는 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/)를 사용하여 [Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/)를 호출하세요.
1. PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertGifToPdf(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	page->AddImage(inputFile, MakeObject<Rectangle>(0, 0, 595, 842));
	document->Save(outputFile);
}
}
```

## CDR을 PDF로 변환

CorelDRAW 파일을 CdrLoadOptions로 로드하고, 결과 문서를 PDF로 저장합니다.

1. [CdrLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/cdrloadoptions/)를 생성하세요.
1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 사용하여 `inputFile`를 로드 옵션과 함께 로드합니다.
1. 결과를 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/CdrLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertCdrToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<CdrLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## PDF를 생성하기 전에 EMF를 래스터화합니다

EMF를 C++ 드로잉 라이브러리를 통해 렌더링한 후, 비트맵을 메모리 내 PNG로 인코딩하고 해당 스트림을 PDF 이미지에 추가합니다. 이 워크플로는 벡터 콘텐츠를 유지하는 대신 소스를 래스터화합니다.

1. System::Drawing::Image::FromFile()을 사용하여 EMF를 로드하고 비트맵을 생성하세요.
1. 비트맵을 MemoryStream에 PNG로 저장한 후, 스트림의 위치를 처음으로 재설정하세요.
1. PDF [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)와 [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/)를 생성하고, Image::set_ImageStream()을 통해 PNG 스트림을 할당한 후, 이미지를 새 페이지에 추가하세요.
1. 이미지 스트림이 여전히 유효한 상태에서 PDF를 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <system/io/memory_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertEmfToPdfRasterized(String inputFile, String outputFile)
	{
		auto emf = System::Drawing::Image::FromFile(inputFile);
		auto bitmap = MakeObject<System::Drawing::Bitmap>(emf);
		auto png = MakeObject<System::IO::MemoryStream>();
		bitmap->Save(png, System::Drawing::Imaging::ImageFormat::get_Png());
		png->set_Position(0);

		auto document = MakeObject<Document>();
		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_ImageStream(png);
		document->get_Pages()->Add()->get_Paragraphs()->Add(image);
		document->Save(outputFile);
	}
}
```

## 관련 변환 가이드

- [PDF 변환](/pdf/ko/cpp/converting/)
