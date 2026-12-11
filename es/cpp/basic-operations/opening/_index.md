---
title: Abrir documento PDF programáticamente
linktitle: Abrir PDF
type: docs
weight: 20
url: /es/cpp/open-pdf-document/
description: Abrir archivos PDF en C++ desde una ruta, flujo o memoria y cargar documentos protegidos con contraseña.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Cargar archivos PDF desde rutas, flujos y memoria en C++
Abstract: Aprenda cómo abrir documentos PDF desde una ruta de archivo, flujo de archivo o memoria con Aspose.PDF for C++. Los ejemplos también cargan archivos protegidos con contraseña y leen el recuento de páginas del documento.
---

## Abrir un PDF desde un archivo

1. Pase la ruta del archivo de entrada al [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. Lea el número de páginas con [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Imprima el recuento de páginas.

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

## Abrir un PDF desde un flujo de archivo

1. Abra un flujo legible con [System::IO::File::OpenRead()](https://reference.aspose.com/pdf/cpp/system.io/file/openread/).
1. Pase el flujo al [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. Lea el número de páginas con [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Imprima el recuento de páginas.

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

## Abrir un PDF desde la memoria

1. Lea la entrada PDF en una matriz de bytes.
1. Cree un [System::IO::MemoryStream](https://reference.aspose.com/pdf/cpp/system.io/memorystream/) a partir de la matriz de bytes.
1. Pase el flujo de memoria al [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. Lea el número de páginas con [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Imprima el recuento de páginas.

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

## Abrir un PDF protegido con contraseña

1. Pase la ruta del archivo de entrada y la contraseña al [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. Lea el número de páginas con [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Imprima el recuento de páginas.
1. Capture [InvalidPasswordException](https://reference.aspose.com/pdf/cpp/aspose.pdf/) si la contraseña es incorrecta.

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
