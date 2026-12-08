---
title: "라이선스 및 평가"
linktitle: "라이선스 및 제한사항"
type: docs
weight: 50
url: /ko/cpp/licensing/
description: "Aspose.PDF for C++ 평가, 평가 제한사항 이해 및 파일 또는 스트림에서 라이선스 적용"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Aspose.PDF for C++에 라이선스 적용"
Abstract: "문서 처리 전에 문서화된 평가 제한사항으로 라이브러리를 평가하거나 라이선스를 적용합니다. 예제에서는 명시적인 파일 경로 또는 읽을 수 있는 스트림에서 라이선스를 로드하는 방법을 보여줍니다."
---

Aspose.PDF for C++는 구매 전에 평가할 수 있습니다. 평가 문서에는 워터마크가 적용된 출력물 및 컬렉션당 처리 항목 수가 4개로 제한됨이 설명되어 있습니다.

이러한 제한 없이 평가를 수행해야 할 경우 [임시 라이선스](https://purchase.aspose.com/temporary-license/)를 요청하세요. 상용 라이선스에 대해서는 [가격 및 구매 옵션](https://purchase.aspose.com/pricing/pdf/cpp/)를 참조하세요.

## 파일에서 라이선스 적용

1. [License](https://reference.aspose.com/pdf/cpp/aspose.pdf/license/) 객체 생성
1. PDF 처리 전에 라이선스 경로를 사용하여 [SetLicense()](https://reference.aspose.com/pdf/cpp/aspose.pdf/license/setlicense/) 호출

```cpp
#include <Aspose.PDF.Cpp/License.h>
#include <system/string.h>

void ApplyLicense(System::String licenseFile)
{
    auto license = System::MakeObject<Aspose::Pdf::License>();
    license->SetLicense(licenseFile);
}
```

## 스트림에서 라이선스 적용

라이선스 파일을 읽기 가능한 스트림으로 열고 SetLicense()에 전달

```cpp
#include <Aspose.PDF.Cpp/License.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

void ApplyLicenseFromStream(System::String licenseFile)
{
    auto stream = System::IO::File::OpenRead(licenseFile);
    auto license = System::MakeObject<Aspose::Pdf::License>();
    license->SetLicense(stream);
    stream->Close();
}
```

작업 디렉터리 탐색에 의존하지 않도록 명시적 경로 사용. 구매용 또는 임시 라이선스 모두 동일한 초기화 방식 사용
