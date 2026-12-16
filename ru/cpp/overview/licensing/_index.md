---
title: "Лицензирование и оценка"
linktitle: "Лицензирование и ограничения"
type: docs
weight: 50
url: /ru/cpp/licensing/
description: "Оцените Aspose.PDF for C++, понимайте ограничения оценки, и примените лицензию из файла или потока."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Примените лицензию к Aspose.PDF for C++"
Abstract: "Оцените библиотеку с задокументированными ограничениями пробной версии или примените лицензию перед обработкой документов. В примерах показано, как загрузить лицензию из явного пути к файлу или из потока, доступного для чтения."
---

Aspose.PDF for C++ можно оценить до покупки. Документация по оценке описывает водяные знаки на выходе и ограничение в четыре обрабатываемых элемента на коллекцию.

Запросите [временная лицензия](https://purchase.aspose.com/temporary-license/), если необходимо провести оценку без этих ограничений. Сведения о коммерческом лицензировании см. в [цены и варианты покупки](https://purchase.aspose.com/pricing/pdf/cpp/).

## Применение лицензии из файла

1. Создайте объект [License](https://reference.aspose.com/pdf/cpp/aspose.pdf/license/).
1. Вызовите [SetLicense()](https://reference.aspose.com/pdf/cpp/aspose.pdf/license/setlicense/) с путем к лицензии до обработки PDF-файлов.

```cpp
#include <Aspose.PDF.Cpp/License.h>
#include <system/string.h>

void ApplyLicense(System::String licenseFile)
{
    auto license = System::MakeObject<Aspose::Pdf::License>();
    license->SetLicense(licenseFile);
}
```

## Применение лицензии из потока данных

Открытие файла лицензии в виде потока, доступного для чтения, и передача его в функцию SetLicense().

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

Используйте явный путь, чтобы не полагаться на поиск в рабочей директории. Используйте ту же инициализацию как для купленной, так и для временной лицензии.
