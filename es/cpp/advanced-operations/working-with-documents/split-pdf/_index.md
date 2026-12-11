---
title: Dividir documentos PDF en C++
linktitle: Dividir documentos PDF
type: docs
weight: 60
url: /es/cpp/split-pdf-document/
description: Dividir documentos PDF en páginas individuales, partes equilibradas, rangos de páginas, grupos personalizados o páginas impares y pares con Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Separar páginas PDF en rangos y grupos personalizados en C++
Abstract: Aprenda cómo dividir documentos PDF en páginas individuales, partes equilibradas o rangos seleccionados con Aspose.PDF for C++. Los ejemplos también crean grupos de páginas personalizados y separan las páginas impares y pares.
---

Divida los documentos PDF en páginas individuales, partes equilibradas, rangos de páginas, grupos personalizados o páginas pares e impares con Aspose.PDF for C++.

## Dividir en páginas individuales

1. Cree el directorio de salida.
1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Iterar a través de los números de página basados en uno.
1. Cree una salida [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) para cada página y copiarla con [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Guarde cada parte con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) como Page_N.pdf.

```cpp
#include <system/io/path.h>
#include <filesystem>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocuments(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    for (int pageNumber = 1; pageNumber <= totalPages; ++pageNumber) {
        auto part = MakeObject<Document>();
        part->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
        part->Save(System::IO::Path::Combine(outputDir, String::Format(u"Page_{0}.pdf", pageNumber)));
    }
}
```

## Dividir en dos partes

1. Cree el directorio de salida.
1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Calcule el punto medio, asignando la página extra a la primera parte en caso de un número impar de páginas.
1. Copie cada rango no vacío en un nuevo [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) usando [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Guarde cada parte con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/path.h>
#include <filesystem>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsIntoTwoParts(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    const int midPoint = totalPages / 2 + totalPages % 2;
    for (int partIndex = 1; partIndex <= 2; ++partIndex) {
        auto part = MakeObject<Document>();
        const int startPage = partIndex == 1 ? 1 : midPoint + 1;
        const int endPage = partIndex == 1 ? midPoint : totalPages;
        if (startPage > endPage) {
            continue;
        }
        for (int pageNumber = startPage; pageNumber <= endPage; ++pageNumber) {
            part->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
        }
        part->Save(System::IO::Path::Combine(outputDir, String::Format(u"Part_{0}.pdf", partIndex)));
    }
}
```

## Dividir cada N páginas

1. Requerir un valor positivo de pagesPerPart y crear el directorio de salida.
1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Calcule cada rango consecutivo de como máximo N páginas.
1. Copie cada rango en un nuevo [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) usando [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Guarde cada parte con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/path.h>
#include <filesystem>
#include <system/math.h>
#include <system/exceptions.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsEveryNPages(String inputFile, String outputDir, int pagesPerPart)
{
    if (pagesPerPart <= 0) {
        throw ArgumentOutOfRangeException(u"pagesPerPart", u"Pages per part must be positive.");
    }
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    int partIndex = 1;
    for (int startPage = 1; startPage <= totalPages;) {
        const int count = Math::Min(pagesPerPart, totalPages - startPage + 1);
        const int endPage = startPage + count - 1;
        auto part = MakeObject<Document>();
        for (int pageNumber = startPage; pageNumber <= endPage; ++pageNumber) {
            part->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
        }
        part->Save(System::IO::Path::Combine(outputDir,
            String::Format(u"Every_{0}_Part_{1}.pdf", pagesPerPart, partIndex++)));
        if (endPage == totalPages) {
            break;
        }
        startPage = endPage + 1;
    }
}
```

## Dividir por rangos de páginas

1. Cree el directorio de salida.
1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Utilice los rangos proporcionados 1\u20133, 4\u20136 y 7 hasta la última página.
1. Recorta los extremos del rango al número de páginas y omite los rangos vacíos.
1. Copie cada rango usando [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) y guárdelo con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/path.h>
#include <filesystem>
#include <system/math.h>
#include <array>
#include <utility>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsByPageRanges(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    const std::array<std::pair<int, int>, 3> ranges = {{{1, 3}, {4, 6}, {7, totalPages}}};
    for (std::size_t index = 0; index < ranges.size(); ++index) {
        const int startPage = ranges[index].first;
        const int endPage = Math::Min(ranges[index].second, totalPages);
        if (startPage > endPage) {
            continue;
        }
        auto part = MakeObject<Document>();
        for (int pageNumber = startPage; pageNumber <= endPage; ++pageNumber) {
            part->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
        }
        part->Save(System::IO::Path::Combine(outputDir,
            String::Format(u"Range_{0}_{1}_to_{2}.pdf", static_cast<int>(index + 1), startPage, endPage)));
    }
}
```

## Separe la primera página

1. Cree el directorio de salida.
1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Regresar cuando no haya páginas.
1. Copie la página 1 en un nuevo [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y guardarlo con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Copie páginas 2 hasta el final usando [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) y guardarlas cuando estén presentes.

```cpp
#include <system/io/path.h>
#include <filesystem>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsFirstPageAndRest(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    if (totalPages == 0) {
        return;
    }
    auto firstPage = MakeObject<Document>();
    firstPage->get_Pages()->CopyPage(document->get_Pages()->idx_get(1));
    firstPage->Save(System::IO::Path::Combine(outputDir, u"First_Page.pdf"));
    if (totalPages == 1) {
        return;
    }
    auto remainingPages = MakeObject<Document>();
    for (int pageNumber = 2; pageNumber <= totalPages; ++pageNumber) {
        remainingPages->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
    }
    remainingPages->Save(System::IO::Path::Combine(outputDir, u"Remaining_Pages.pdf"));
}
```

## Separar la última página

1. Cree el directorio de salida.
1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Regresar cuando no haya páginas.
1. Copie la última página en un nuevo [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y guárdelo con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Elimine la última página del original [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) y guarda las páginas anteriores cuando estén presentes.

```cpp
#include <system/io/path.h>
#include <filesystem>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsLastPageAndRest(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    if (totalPages == 0) {
        return;
    }
    auto lastPage = MakeObject<Document>();
    lastPage->get_Pages()->CopyPage(document->get_Pages()->idx_get(totalPages));
    lastPage->Save(System::IO::Path::Combine(outputDir, u"Last_Page.pdf"));
    if (totalPages == 1) {
        return;
    }
    document->get_Pages()->Delete(totalPages);
    document->Save(System::IO::Path::Combine(outputDir, u"Previous_Pages.pdf"));
}
```

## Dividir en tres partes equilibradas

1. Cree el directorio de salida.
1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Utilice hasta tres partes no vacías.
1. Distribuya las páginas restantes entre las primeras partes.
1. Copie cada rango consecutivo usando [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) y guárdelo con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/path.h>
#include <filesystem>
#include <system/math.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsIntoThreeParts(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    if (totalPages == 0) {
        return;
    }
    const int partCount = Math::Min(3, totalPages);
    int startPage = 1;
    for (int partIndex = 0; partIndex < partCount; ++partIndex) {
        const int partSize = totalPages / partCount + (partIndex < totalPages % partCount ? 1 : 0);
        if (startPage > totalPages) {
            break;
        }
        const int endPage = startPage + Math::Min(partSize, totalPages - startPage + 1) - 1;
        auto part = MakeObject<Document>();
        for (int pageNumber = startPage; pageNumber <= endPage; ++pageNumber) {
            part->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
        }
        part->Save(System::IO::Path::Combine(outputDir,
            String::Format(u"Three_Parts_{0}.pdf", partIndex + 1)));
        if (endPage == totalPages) { break; }
        startPage = endPage + 1;
    }
}
```

## Dividir en grupos de páginas personalizadas

Se omiten las páginas fuera de estos grupos. Ajusta los grupos para tu entrada.

1. Cree el directorio de salida.
1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Utilice los grupos proporcionados {1, 2, 5} y {3, 4, 6, 7}.
1. Copie solo los números de página válidos usando [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Guarde cada grupo no vacío con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/path.h>
#include <filesystem>
#include <vector>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsCustomPageGroups(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    const std::vector<std::vector<int>> groups = {{1, 2, 5}, {3, 4, 6, 7}};
    int groupIndex = 1;
    for (const auto& group : groups) {
        auto part = MakeObject<Document>();
        for (int pageNumber : group) {
            if (pageNumber >= 1 && pageNumber <= totalPages) {
                part->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
            }
        }
        if (part->get_Pages()->get_Count() > 0) {
            part->Save(System::IO::Path::Combine(outputDir,
                String::Format(u"Custom_Group_{0}.pdf", groupIndex)));
        }
        ++groupIndex;
    }
}
```

## Dividir con nombres de archivo rellenados

1. Cree el directorio de salida.
1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Copie cada página en un nuevo [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) usando [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Guarde cada página con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) utilizando un ancho mínimo de tres dígitos, como Page_001.pdf.

```cpp
#include <system/io/path.h>
#include <filesystem>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsWithStableFilenames(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    for (int pageNumber = 1; pageNumber <= totalPages; ++pageNumber) {
        auto part = MakeObject<Document>();
        part->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
        part->Save(System::IO::Path::Combine(outputDir, String::Format(u"Page_{0:D3}.pdf", pageNumber)));
    }
}
```

## Dividir páginas impares y pares

1. Cree el directorio de salida.
1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Copie las páginas impares en un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) con [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Copie las páginas pares a otro documento.
1. Guarde cada resultado no vacío con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/path.h>
#include <filesystem>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsOddEvenPages(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    auto oddPages = MakeObject<Document>();
    for (int pageNumber = 1; pageNumber <= totalPages; pageNumber += 2) {
        oddPages->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
    }
    if (oddPages->get_Pages()->get_Count() > 0) {
        oddPages->Save(System::IO::Path::Combine(outputDir, u"Odd_Pages.pdf"));
    }

    auto evenPages = MakeObject<Document>();
    for (int pageNumber = 2; pageNumber <= totalPages; pageNumber += 2) {
        evenPages->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
    }
    if (evenPages->get_Pages()->get_Count() > 0) {
        evenPages->Save(System::IO::Path::Combine(outputDir, u"Even_Pages.pdf"));
    }
}
```
