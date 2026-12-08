---
title: "C++에서 이미지 형식을 PDF로 변환"
linktitle: "이미지를 PDF로 변환"
type: docs
weight: 60
url: /ko/cpp/convert-images-format-to-pdf/
description: "C++에서 Aspose.PDF를 사용해 BMP, JPEG, PNG, EMF, DICOM, TIFF, CGM 및 SVG 이미지를 PDF로 변환"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++에서 래스터 및 벡터 이미지를 PDF로 변환"
Abstract: "Aspose.PDF for C++를 사용해 BMP, JPEG, PNG, EMF, DICOM, TIFF, CGM 및 SVG 이미지를 PDF로 변환하는 방법을 알아보세요. 예제에서는 이미지 배치 또는 형식별 로드 옵션을 사용하며, JPEG의 페이지 크기 조정 및 SVG의 페이지 크기 조정을 통해 페이지 크기를 결정하는 방법을 설명합니다."
---

Aspose.PDF for C++를 사용해 이미지 파일을 PDF 문서로 변환합니다. 이 예제에서는 PDF 페이지에 이미지를 배치하거나 벡터 형식을 전용 옵션으로 로드합니다. 또한 SVG의 페이지 크기 조정 및 JPEG 비트맵에서 도출된 페이지 치수를 다룹니다.

## BMP를 PDF로 변환

新규 PDF 문서의 페이지에 BMP 이미지를 배치합니다.

1. 빈 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고, [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)로 페이지를 추가하세요.
1. [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/)를 생성하고, File 속성을 입력 이미지 경로로 설정하세요.
1. 이미지를 페이지의 [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 컬렉션에 추가하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 출력 파일을 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
//Convert BMP to PDF
void ConvertBMPtoPDF(String path_infile, String path_outfile) {
	// Open document
	auto document = MakeObject<Document>();

	// Add empty page in empty document
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);

	// Add image on a page
	page->get_Paragraphs()->Add(image);

	// Save output document
	document->Save(path_outfile);
}
}
```

## JPEG를 PDF로 변환합니다

신규 PDF 문서의 페이지에 JPEG 이미지를 배치합니다.

1. 빈 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고, [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)로 페이지를 추가하세요.
1. [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/)를 생성하고, 그 파일 속성에 입력 이미지 경로를 설정하세요.
1. 페이지의 [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 컬렉션에 이미지를 추가하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 출력 파일을 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Text;

	void ConvertJPEGtoPDF(String path_infile, String path_outfile)
	{
		// Open document
		auto document = MakeObject<Document>();

		// Add empty page in empty document
		auto page = document->get_Pages()->Add();
		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_File(path_infile);

		// Add image on a page
		page->get_Paragraphs()->Add(image);

		// Save output document
		document->Save(path_outfile);
	}
}
```

## JPEG로부터 PDF 페이지 치수 설정

비트맵을 사용하여 JPEG 치수를 획득하고, PDF 페이지 크기 및 여백을 구성합니다.

소스에서 동일한 이미지 객체를 두 번 추가합니다. 아래에 유지되며, 조용히 수정되지 않습니다. 단일 이미지 배치가 필요할 경우 출력물을 검토하십시오. 비트맵 픽셀 치수는 PDF 페이지 치수에 직접 할당됩니다. 예제에서는 이미지 DPI에서 페이지 크기를 계산하지 않습니다.

1. 빈 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)를 사용하여 페이지를 추가하세요.
1. 이미지 파일을 열고 System::Drawing::Bitmap을 생성하세요.
1. [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/)를 생성하여 페이지의 [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 컬렉션에 추가하세요.
1. 비트맵 치수에서 [PageInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageinfo/)의 높이 및 너비를 설정하세요.
1. 모든 페이지 여백을 0으로 설정하세요.
1. 공급된 소스에 표시된 대로 이미지를段落 컬렉션에 다시 추가하세요.
1. 출력 파일을 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <system/io/file.h>
#include <drawing/bitmap.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>


namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Text;

	void ConvertJPGtoPDF_fitsize(String path_infile, String path_outfile)
	{
		// Open document
		auto document = MakeObject<Document>();

		// Add empty page in empty document
		auto page = document->get_Pages()->Add();
		auto fileStream = System::IO::File::OpenRead(path_infile);
		auto bitMap = MakeObject<System::Drawing::Bitmap>(fileStream);

		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_File(path_infile);

		// Add image on a page
		page->get_Paragraphs()->Add(image);

		// Set page dimensions and margins
		page->get_PageInfo()->set_Height(bitMap->get_Height());
		page->get_PageInfo()->set_Width(bitMap->get_Width());
		page->get_PageInfo()->get_Margin()->set_Bottom(0);
		page->get_PageInfo()->get_Margin()->set_Top(0);
		page->get_PageInfo()->get_Margin()->set_Right(0);
		page->get_PageInfo()->get_Margin()->set_Left(0);
		page->get_Paragraphs()->Add(image);

		// Save output document
		document->Save(path_outfile);
	}
}
```

## PNG를 PDF로 변환합니다

새 PDF 문서의 페이지에 PNG 이미지를 배치합니다.

1. 빈 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)로 페이지를 추가하세요.
1. [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/)를 생성하고 File 속성을 입력 이미지 경로로 설정하세요.
1. 이미지를 페이지의 [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 컬렉션에 추가하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(으)로 출력 파일을 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPNGtoPDF(String path_infile, String path_outfile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);
	page->get_Paragraphs()->Add(image);
	document->Save(path_outfile);
}
}
```

## EMF를 PDF(으)로 변환합니다

EMF 이미지를 새 PDF 문서의 페이지에 배치합니다.

1. 빈 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)로 페이지를 추가하세요.
1. [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/)를 생성하고 해당 파일 속성을 입력 이미지 경로로 설정하세요.
1. 이미지를 페이지의 [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 컬렉션에 추가하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 출력 파일을 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertEMFtoPDF(String path_infile, String path_outfile)
{
	// Open document
	auto document = MakeObject<Document>();

	// Add empty page in empty document
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);

	// Add image on a page
	page->get_Paragraphs()->Add(image);

	// Save output document
	document->Save(path_outfile);
}
}
```

## DICOM을 PDF로 변환 {#convert-dicom-to-pdf}

DICOM 이미지를 새 PDF 문서의 페이지에 배치합니다.

1. 빈 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)로 페이지를 추가하세요.
1. [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/)를 생성하고, 그 File 속성을 DICOM 경로로 설정하세요.
1. FileType을 ImageFileType::Dicom으로 설정하세요.
1. 이미지를 페이지의 [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 컬렉션에 추가하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 출력 파일을 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;

namespace ConvertingExamples{void ConvertDICOMtoPDF(String path_infile, String path_outfile)
{
	// Instantiate Document Object
	auto document = MakeObject<Document>();

	// Add a page to pages collection of document
	auto page = document->get_Pages()->Add();

	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);
	image->set_FileType(Aspose::Pdf::ImageFileType::Dicom);

	page->get_Paragraphs()->Add(image);

	// Save output as PDF format
	document->Save(path_outfile);
}
}
```

## 스트림을 통해 TIFF를 PDF로 변환합니다

TIFF 비트맵을 로드하고, 그 이미지 데이터를 메모리 스트림을 통해 PDF 이미지로 전달합니다.

이 예제는 하나의 PDF 페이지를 생성하며, TIFF 프레임을 반복하지 않습니다. 이는 멀티페이지 TIFF의 모든 프레임을 내보내는 예제가 아닙니다.

1. 빈 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성하고 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)를 사용하여 페이지를 추가하세요.
1. 입력 TIFF를 읽기 가능한 스트림으로 열고 System::Drawing::Bitmap을 생성하세요.
1. [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/)와 System::IO::MemoryStream을 생성하세요.
1. TIFF 인코딩을 사용하여 비트맵을 메모리 스트림에 저장하세요.
1. 이미지의 ImageStream을 설정하고 이를 페이지의 [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 컬렉션에 추가하세요.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 출력 파일을 저장하세요.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertTIFFtoPDF(String path_infile, String path_outfile)
	{
		auto document = MakeObject<Document>();
		auto page = document->get_Pages()->Add();

		auto fileStream = System::IO::File::OpenRead(path_infile);
		auto pdfImage = MakeObject<Aspose::Pdf::Image>();
		auto bitmap = MakeObject<System::Drawing::Bitmap>(fileStream);
		auto imgStream = MakeObject<System::IO::MemoryStream>();
		auto imageStream = System::ExplicitCast<System::IO::Stream>(imgStream);
		bitmap->Save(imageStream, System::Drawing::Imaging::ImageFormat::get_Tiff());
		pdfImage->set_ImageStream(imageStream);
		page->get_Paragraphs()->Add(pdfImage);
		document->Save(path_outfile);
	}
}
```

## CGM을 PDF로 변환

CGM 소스를 형식별 옵션으로 로드한 후 PDF로 저장합니다.

1. [CgmLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/cgmloadoptions/)를 생성하세요.
1. 입력 파일 경로 및 로드 옵션을 사용하여 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성합니다.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)를 사용하여 출력 파일을 저장하세요.

```cpp
#include <system/console.h>
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/CgmLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertCGMtoPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<CgmLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## SVG를 PDF(으)로 변환 {#convert-svg-to-pdf}

SVG 소스를 형식별 옵션과 함께 로드하여 PDF(으)로 저장합니다.

1. [SvgLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgloadoptions/) 생성.
1. 입력 파일 경로 및 로드 옵션을 사용하여 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성합니다.
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)(을) 사용하여 출력 파일을 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>

#include <Aspose.PDF.Cpp/SvgLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertSVGtoPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<SvgLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## 페이지 크기 조정을 적용한 SVG 변환

자동 페이지 크기 조정을 활성화하고 제공된 예제에서 사용되는 SVG 변환 엔진을 선택합니다.

1. [SvgLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgloadoptions/) 생성.
1. AdjustPageSize를 true로 설정하세요.
1. ConversionEngine을 SvgLoadOptions::ConversionEngines::NewEngine로 설정하세요.
1. SVG 경로 및 옵션을 사용하여 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)를 생성합니다.
1. 출력 파일을 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)로 저장하세요.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SvgLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;

namespace ConvertingExamples{void ConvertSVGtoPDF_Advanced(String path_infile, String path_outfile)
{
	auto options = MakeObject<SvgLoadOptions>();
	options->set_AdjustPageSize(true);
	options->ConversionEngine = SvgLoadOptions::ConversionEngines::NewEngine;
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```
