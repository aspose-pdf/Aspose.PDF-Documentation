---
title: "Открытие PDF-документа программно"
linktitle: "Открытие PDF"
type: docs
weight: 20
url: /ru/cpp/open-pdf-document/
description: "Открыть PDF-файлы на C++ из пути, потока или памяти и загрузить защищенные паролем документы."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Загрузить PDF-файлы из путей, потоков и памяти на C++"
Abstract: "Изучите, как открыть PDF-документы из пути к файлу, потока файла или памяти с помощью Aspose.PDF for C++. Примеры также загружают файлы с паролем и читают количество страниц документа."
---

## Открытие PDF из файла

1. Передайте путь к входному файлу в [Конструктор документа](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. Прочитайте количество страниц с помощью [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Выведите количество страниц.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Exceptions/InvalidPasswordException.h>

using namespace System;

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void OpenDocument(String path_infile)
{
    auto document = MakeObject<Document>(path_infile);
    int countPages = document->get_Pages()->get_Count();
    std::cout << "Number of Pages :" << countPages << std::endl;
}
```

## Открытие PDF из потока файла

1. Откройте читаемый поток с помощью [System::IO::File::OpenRead()](https://reference.aspose.com/pdf/cpp/system.io/file/openread/).
1. Передайте поток в [Конструктор документа](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. Прочитайте количество страниц с помощью [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Выведите количество страниц.

```cpp
#include <system/io/file.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Exceptions/InvalidPasswordException.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

//Open existing PDF document from stream
void OpenDocumentStream(String path_infile)
{
    auto document = MakeObject<Document>(System::IO::File::OpenRead(path_infile));
    int countPages = document->get_Pages()->get_Count();
    std::cout << "Number of Pages :" << countPages << std::endl;
}
```

## Открытие PDF из памяти

1. Прочитайте входной PDF в массив байтов.
1. Создайте [System::IO::MemoryStream](https://reference.aspose.com/pdf/cpp/system.io/memorystream/) из байтового массива.
1. Передайте поток в памяти в [Конструктор документа](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. Прочитайте количество страниц с помощью [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Выведите количество страниц.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void OpenDocumentMemory(String path_infile)
{
    auto bytes = System::IO::File::ReadAllBytes(path_infile);
    auto document = MakeObject<Document>(MakeObject<System::IO::MemoryStream>(bytes));

    int countPages = document->get_Pages()->get_Count();
    std::cout << "Pages " << countPages << std::endl;
}
```

## Открытие PDF, защищённого паролем

1. Передайте путь к входному файлу и пароль в [Конструктор документа](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. Прочитайте количество страниц с помощью [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Выведите количество страниц.
1. Перехватить [InvalidPasswordException](https://reference.aspose.com/pdf/cpp/aspose.pdf/) в случае неверного пароля.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Exceptions/InvalidPasswordException.h>

using namespace System;

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

// Open encrypted PDF document
void OpenDocumentWithPassword(String path_infile)
{
	const String OWNER_PASSWORD (u"ownerpassword");

    auto document = MakeObject<Document>(path_infile, OWNER_PASSWORD);
    int countPages = document->get_Pages()->get_Count();

    std::cout << "Pages " << countPages << std::endl;

}
```
