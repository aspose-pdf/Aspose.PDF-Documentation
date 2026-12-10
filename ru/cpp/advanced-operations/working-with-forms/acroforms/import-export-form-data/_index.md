---
title: "Импорт и экспорт данных формы PDF на C++"
linktitle: "Импорт и экспорт данных формы"
type: docs
weight: 40
url: /ru/cpp/import-export-form-data/
description: "Экспорт и импорт данных формы PDF в форматах FDF, XFDF и XML с использованием Aspose.PDF for C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Обмен данными AcroForm через FDF, XFDF и XML на C++"
Abstract: "Узнайте, как перемещать данные полей между PDF-файлами и внешними файлами данных с помощью Aspose.PDF for C++. Примеры демонстрируют экспорт трех форматов и импорт соответствующих файлов данных перед сохранением обновленного PDF."
---

## Экспорт данных формы в FDF

1. Создайте фасад [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) для входных данных PDF.
1. Создайте поток вывода, доступный для записи.
1. Вызовите [ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) в [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) с потоком.
1. Закройте поток и фасад.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>

using namespace System;

void ExportDataToFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportFdf(stream);
    stream->Close();
    form->Close();
}
```

## Экспорт данных формы в XFDF

1. Создайте фасад [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) для входных данных PDF.
1. Создайте поток вывода, доступный для записи.
1. Вызовите [ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) в [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) с потоком.
1. Закройте поток и фасад.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExportDataToXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportXfdf(stream);
    stream->Close();
    form->Close();
}
```

## Экспорт данных формы в XML

1. Создайте фасад [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) для входных данных PDF.
1. Создайте поток вывода, доступный для записи.
1. Вызовите [ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) в [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) с потоком.
1. Закройте поток и фасад.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExportDataToXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportXml(stream);
    stream->Close();
    form->Close();
}
```

## Импорт данных формы из FDF

Файл данных разрешается относительно outputFile, а не inputFile.

1. Создайте фасад [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) для входных данных PDF.
1. Откройте StudentInfoFormElectronic.fdf из выходного каталога PDF.
1. Вызовите [ImportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) в [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) с потоком.
1. Сохраните изменённый PDF в outputFile.
1. Закройте входной поток и фасад.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.fdf"));
    form->ImportFdf(stream);
    form->Save(outputFile);
    stream->Close();
    form->Close();
}
```

## Импорт данных формы из XFDF

Файл данных разрешается относительно outputFile, а не inputFile.

1. Создайте фасад [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) для входных данных PDF.
1. Откройте файл StudentInfoFormElectronic.xfdf из выходного каталога PDF.
1. Вызовите [ImportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) в [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) с потоком.
1. Сохраните изменённый PDF в outputFile.
1. Закройте входной поток и фасад.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.xfdf"));
    form->ImportXfdf(stream);
    form->Save(outputFile);
    stream->Close();
    form->Close();
}
```

## Импорт данных формы из XML

В примере XML поток и фасад закрываются после успешного завершения и при возникновении исключения System::Exception исключение повторно выбрасывается.

1. Создайте фасад [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) для входных данных PDF.
1. Откройте StudentInfoFormElectronic.xml из выходного каталога PDF.
1. Вызовите [ImportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) в [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) с потоком.
1. Сохраните изменённый PDF в outputFile.
1. Закройте входной поток и фасад.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.xml"));

    const auto cleanup = [&]() {
        stream->Close();
        form->Close();
    };

    try {
        form->ImportXml(stream);
        form->Save(outputFile);
    }
    catch (const System::Exception&) {
        cleanup();
        throw;
    }

    cleanup();
}
```
