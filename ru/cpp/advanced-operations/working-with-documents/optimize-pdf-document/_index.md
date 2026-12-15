---
title: "Оптимизация документов PDF на C++"
linktitle: "Оптимизация документов PDF"
type: docs
weight: 50
url: /ru/cpp/optimize-pdf/
description: "Оптимизация ресурсов PDF, сжатие изображений, удаление неиспользуемых данных, упрощение интерактивного контента и преобразование страниц в оттенки серого с использованием Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Сжатие изображений PDF и удаление неиспользуемых ресурсов в C++"
Abstract: "Узнайте, как оптимизировать ресурсы PDF, сжимать изображения и удалять неиспользуемые или дублирующие данные с помощью Aspose.PDF for C++. Дополнительные примеры демонстрируют упрощение интерактивного контента и преобразование страниц в оттенки серого; размер выходного файла зависит от исходных данных PDF."
---

Оптимизация ресурсов PDF, сжатие изображений, удаление неиспользуемых данных, упрощение интерактивного контента и преобразование страниц в оттенки серого с использованием Aspose.PDF for C++.

## Отчет о размерах входных и выходных файлов

Примеры, сравнивающие размеры файлов, определяют `PrintOptimizationFileSizes` в своих фрагментах кода. В образцовом репозитории также предоставлен следующий вспомогательный скрипт отдельно. Результаты оптимизации зависят от PDF; выходной файл может иметь тот же размер или быть даже больше.

1. Прочитайте размер входного файла перед изменением PDF.
1. Прочитайте сохранённый размер выходного файла.
1. Выведите оба размера для сравнения.

```cpp
#pragma once

#include <cstdint>
#include <system/console.h>
#include <system/io/file_info.h>
#include <system/string.h>

inline void PrintOptimizationFileSizes(int64_t originalSize, System::String outputFile)
{

    auto output = System::MakeObject<System::IO::FileInfo>(outputFile);
    System::Console::WriteLine(
        u"Original file size: {0}. Reduced file size: {1}",
        originalSize, output->get_Length());
}
```

## Оптимизация для просмотра в вебе

Оптимизация для веба отличается от уменьшения ресурсов и не гарантирует уменьшение размера файла.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите [Optimize()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/optimize/) для упорядочения PDF для веб-доступа.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Выведите размеры входного и выходного файлов с помощью PrintOptimizationFileSizes().

Пример источника: `optimize-document-01.cpp`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;

#include <system/io/file_info.h>
#include <system/console.h>

inline static void PrintOptimizationFileSizes(int64_t originalSize, System::String outputFile)
{

    auto output = System::MakeObject<System::IO::FileInfo>(outputFile);
    System::Console::WriteLine(
        u"Original file size: {0}. Reduced file size: {1}",
        originalSize, output->get_Length());
}


void OptimizePdf(String inputFile, String outputFile)
{
    const auto originalSize = System::MakeObject<System::IO::FileInfo>(inputFile)->get_Length();
    auto document = MakeObject<Document>(inputFile);
    document->Optimize();
    document->Save(outputFile);
    PrintOptimizationFileSizes(originalSize, outputFile);
}
```

## Оптимизация ресурсов с использованием настроек по умолчанию

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Вызовите [OptimizeResources()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/optimizeresources/) с использованием его настроек по умолчанию.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Выведите размеры входных и выходных данных.

```cpp
#include <Aspose.PDF.Cpp/Document.h>

#include <system/io/file_info.h>
#include <system/console.h>


using namespace System;
using namespace Aspose::Pdf;

inline void PrintOptimizationFileSizes(int64_t originalSize, System::String outputFile)
{

    auto output = System::MakeObject<System::IO::FileInfo>(outputFile);
    System::Console::WriteLine(
        u"Original file size: {0}. Reduced file size: {1}",
        originalSize, output->get_Length());
}

void ReduceSizePdf(String inputFile, String outputFile)
{
    const auto originalSize = System::MakeObject<System::IO::FileInfo>(inputFile)->get_Length();
    auto document = MakeObject<Document>(inputFile);
    document->OptimizeResources();
    document->Save(outputFile);
    PrintOptimizationFileSizes(originalSize, outputFile);
}
```

## Сжатие изображений

Сжатие изображений может снизить визуальное качество. Перед выбором параметра качества ознакомьтесь с результатом.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [OptimizationOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.optimization/optimizationoptions/).
1. Включите CompressImages и задайте для ImageQuality значение 50 через [ImageCompressionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.optimization/imagecompressionoptions/).
1. Вызовите [OptimizeResources()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/optimizeresources/) с параметрами.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Выведите размеры входных и выходных данных.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Optimization/OptimizationOptions.h>
#include <Aspose.PDF.Cpp/Optimization/ImageCompressionOptions.h>
#include <system/io/file_info.h>
#include <system/console.h>

using namespace System;
using namespace Aspose::Pdf;

inline static void PrintOptimizationFileSizes(int64_t originalSize, System::String outputFile)
{

    auto output = System::MakeObject<System::IO::FileInfo>(outputFile);
    System::Console::WriteLine(
        u"Original file size: {0}. Reduced file size: {1}",
        originalSize, output->get_Length());
}

void ShrinkingOrCompressingAllImages(String inputFile, String outputFile)
{
    const auto originalSize = System::MakeObject<System::IO::FileInfo>(inputFile)->get_Length();
    auto document = MakeObject<Document>(inputFile);
    auto options = MakeObject<Optimization::OptimizationOptions>();
    options->get_ImageCompressionOptions()->set_CompressImages(true);
    options->get_ImageCompressionOptions()->set_ImageQuality(50);
    document->OptimizeResources(options);
    document->Save(outputFile);
    PrintOptimizationFileSizes(originalSize, outputFile);
}
```

## Удаление неиспользуемых объектов

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [OptimizationOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.optimization/optimizationoptions/) и включите RemoveUnusedObjects.
1. Вызовите [OptimizeResources()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/optimizeresources/) с параметрами.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Выведите размеры входных и выходных данных.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Optimization/OptimizationOptions.h>
#include <system/io/file_info.h>
#include <system/console.h>

using namespace System;
using namespace Aspose::Pdf;

inline static void PrintOptimizationFileSizes(int64_t originalSize, System::String outputFile)
{

    auto output = System::MakeObject<System::IO::FileInfo>(outputFile);
    System::Console::WriteLine(
        u"Original file size: {0}. Reduced file size: {1}",
        originalSize, output->get_Length());
}

void RemovingUnusedObjects(String inputFile, String outputFile)
{
    const auto originalSize = System::MakeObject<System::IO::FileInfo>(inputFile)->get_Length();
    auto document = MakeObject<Document>(inputFile);
    auto options = MakeObject<Optimization::OptimizationOptions>();
    options->set_RemoveUnusedObjects(true);
    document->OptimizeResources(options);
    document->Save(outputFile);
    PrintOptimizationFileSizes(originalSize, outputFile);
}
```

## Удаление неиспользуемых потоков

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [OptimizationOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.optimization/optimizationoptions/) и включите RemoveUnusedStreams.
1. Вызовите [OptimizeResources()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/optimizeresources/) с параметрами.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Выведите размеры входных и выходных данных.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Optimization/OptimizationOptions.h>

#include <system/io/file_info.h>
#include <system/console.h>

using namespace System;
using namespace Aspose::Pdf;

inline static void PrintOptimizationFileSizes(int64_t originalSize, System::String outputFile)
{

    auto output = System::MakeObject<System::IO::FileInfo>(outputFile);
    System::Console::WriteLine(
        u"Original file size: {0}. Reduced file size: {1}",
        originalSize, output->get_Length());
}

void RemovingUnusedStreams(String inputFile, String outputFile)
{
    const auto originalSize = System::MakeObject<System::IO::FileInfo>(inputFile)->get_Length();
    auto document = MakeObject<Document>(inputFile);
    auto options = MakeObject<Optimization::OptimizationOptions>();
    options->set_RemoveUnusedStreams(true);
    document->OptimizeResources(options);
    document->Save(outputFile);
    PrintOptimizationFileSizes(originalSize, outputFile);
}
```

## Связывание дублирующих потоков

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [OptimizationOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.optimization/optimizationoptions/) и включите LinkDuplicateStreams.
1. Вызовите [OptimizeResources()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/optimizeresources/) с параметрами.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Выведите размеры входных и выходных данных.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Optimization/OptimizationOptions.h>
#include <system/io/file_info.h>
#include <system/console.h>

using namespace System;
using namespace Aspose::Pdf;

inline static void PrintOptimizationFileSizes(int64_t originalSize, System::String outputFile)
{

    auto output = System::MakeObject<System::IO::FileInfo>(outputFile);
    System::Console::WriteLine(
        u"Original file size: {0}. Reduced file size: {1}",
        originalSize, output->get_Length());
}

void LinkingDuplicateStreams(String inputFile, String outputFile)
{
    const auto originalSize = System::MakeObject<System::IO::FileInfo>(inputFile)->get_Length();
    auto document = MakeObject<Document>(inputFile);
    auto options = MakeObject<Optimization::OptimizationOptions>();
    options->set_LinkDuplicateStreams(true);
    document->OptimizeResources(options);
    document->Save(outputFile);
    PrintOptimizationFileSizes(originalSize, outputFile);
}
```

## Удаление встраивания шрифтов

Удаление встроенных шрифтов делает отображение зависимым от шрифтов, доступных пользователю, и может повлиять на внешний вид.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [OptimizationOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.optimization/optimizationoptions/) и включите UnembedFonts.
1. Вызовите [OptimizeResources()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/optimizeresources/) с параметрами.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Выведите размеры входных и выходных данных.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Optimization/OptimizationOptions.h>

#include <system/io/file_info.h>
#include <system/console.h>

using namespace System;
using namespace Aspose::Pdf;

inline static void PrintOptimizationFileSizes(int64_t originalSize, System::String outputFile)
{

    auto output = System::MakeObject<System::IO::FileInfo>(outputFile);
    System::Console::WriteLine(
        u"Original file size: {0}. Reduced file size: {1}",
        originalSize, output->get_Length());
}

void UnembedFonts(String inputFile, String outputFile)
{
    const auto originalSize = System::MakeObject<System::IO::FileInfo>(inputFile)->get_Length();
    auto document = MakeObject<Document>(inputFile);
    auto options = MakeObject<Optimization::OptimizationOptions>();
    options->set_UnembedFonts(true);
    document->OptimizeResources(options);
    document->Save(outputFile);
    PrintOptimizationFileSizes(originalSize, outputFile);
}
```

## Упрощение аннотаций

Обратный порядок обхода учитывает удаление аннотаций в процессе упрощения.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Выполните итерацию по каждой [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Выполните обход аннотаций в обратном порядке и вызовите [Flatten()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotation/) для каждой из них.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>

#include <system/io/file_info.h>
#include <system/console.h>

using namespace System;
using namespace Aspose::Pdf;

inline static void PrintOptimizationFileSizes(int64_t originalSize, System::String outputFile)
{

    auto output = System::MakeObject<System::IO::FileInfo>(outputFile);
    System::Console::WriteLine(
        u"Original file size: {0}. Reduced file size: {1}",
        originalSize, output->get_Length());
}

void FlattenAnnotations(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto page : document->get_Pages()) {
        auto annotations = page->get_Annotations();
        // Flatten removes annotations, so visit the collection in reverse.
        for (int index = annotations->get_Count(); index >= 1; --index) {
            annotations->idx_get(index)->Flatten();
        }
    }
    document->Save(outputFile);
}
```

## Плоские поля формы

Плоские поля больше не обеспечивают интерактивный ввод в форму.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Получите форму документа и сделайте снимок его полей.
1. Вызовите [Flatten()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/field/) для каждого поля из снимка.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Выведите размеры входных и выходных данных.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;

#include <system/io/file_info.h>
#include <system/console.h>

inline static void PrintOptimizationFileSizes(int64_t originalSize, System::String outputFile)
{

    auto output = System::MakeObject<System::IO::FileInfo>(outputFile);
    System::Console::WriteLine(
        u"Original file size: {0}. Reduced file size: {1}",
        originalSize, output->get_Length());
}

void FlattenForms(String inputFile, String outputFile)
{
    const auto originalSize = System::MakeObject<System::IO::FileInfo>(inputFile)->get_Length();
    auto document = MakeObject<Document>(inputFile);
    auto form = document->get_Form();
    if (form != nullptr) {
        // Snapshot the fields before Flatten changes the form collection.
        auto fields = form->get_Fields();
        for (auto& field : fields) {
            field->Flatten();
        }
    }
    document->Save(outputFile);
    PrintOptimizationFileSizes(originalSize, outputFile);
}
```

## Преобразование страниц в оттенки серого

Преобразование в оттенки серого изменяет цвета страниц; сокращение объема файла зависит от входных данных.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Выполните итерацию по каждому [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) и вызовите [MakeGrayscale()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfFromRgbColorspaceToGrayscale(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& page : document->get_Pages()) {
        page->MakeGrayscale();
    }
    document->Save(outputFile);
}
```

## Использование кодирования изображений Flate

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [OptimizationOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.optimization/optimizationoptions/).
1. Установите свойство [ImageCompressionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.optimization/imagecompressionoptions/) Encoding в значение ImageEncoding::Flate.
1. Вызовите [OptimizeResources()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/optimizeresources/) с параметрами.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Optimization/OptimizationOptions.h>
#include <Aspose.PDF.Cpp/Optimization/ImageCompressionOptions.h>
#include <Aspose.PDF.Cpp/Optimization/ImageEncoding.h>

using namespace System;
using namespace Aspose::Pdf;

void UsingFlatedecodeCompression(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto options = MakeObject<Optimization::OptimizationOptions>();
    options->get_ImageCompressionOptions()->set_Encoding(Optimization::ImageEncoding::Flate);
    document->OptimizeResources(options);
    document->Save(outputFile);
}
```
