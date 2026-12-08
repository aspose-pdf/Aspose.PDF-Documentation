---
title: "Лицензирование и оценка"
linktitle: "Лицензирование и ограничения"
type: docs
weight: 50
url: /ru/cpp/licensing/
description: "Оцените Aspose.PDF for C++, понимайте ограничения оценки, и примените лицензию из файла или потока."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Примените лицензию к Aspose.PDF for C++"
Abstract: "Оцените библиотеку с документированными ограничениями пробной версии или примените лицензию перед обработкой документов. Примеры показывают, как загрузить лицензию из явного пути к файлу или читаемого потока."
---

Aspose.PDF for C++ можно оценить перед покупкой. Документация по оценке описывает водяные знаки в выходных данных и ограничение в четыре обработанных элемента на коллекцию.

Запросите [временная лицензия](https://purchase.aspose.com/temporary-license/), когда вам нужно оценить без этих ограничений. Подробнее см. в [цены и варианты покупки](https://purchase.aspose.com/pricing/pdf/cpp/) для коммерческой лицензии.

## Применение лицензии из файла

1. Создайте [License](https://reference.aspose.com/pdf/cpp/aspose.pdf/license/) объект.
1. Вызовите [SetLicense()](https://reference.aspose.com/pdf/cpp/aspose.pdf/license/setlicense/) с путем лицензии перед обработкой PDF-файлов.

```cpp
#include <Aspose.PDF.Cpp/License.h>
#include <system/string.h>

void ApplyLicense(System::String licenseFile)
{
    auto license = System::MakeObject<Aspose::Pdf::License>();
    license->SetLicense(licenseFile);
}
```

## Применение лицензии из потока

Откройте лицензионный файл как поток для чтения и передайте его в SetLicense().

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

Используйте явный путь, чтобы избежать зависимости от поиска в рабочей директории. Используйте ту же инициализацию для покупной или временной лицензии.
