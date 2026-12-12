---
title: Ouvrir un document PDF par programmation
linktitle: Ouvrir un PDF
type: docs
weight: 20
url: /fr/cpp/open-pdf-document/
description: Ouvrir des fichiers PDF en C++ à partir d’un chemin, d’un flux ou de la mémoire, et charger des documents protégés par mot de passe.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Charger des fichiers PDF à partir de chemins, de flux et de la mémoire en C++
Abstract: Découvrez comment ouvrir des documents PDF à partir d’un chemin de fichier, d’un flux de fichier ou de la mémoire avec Aspose.PDF for C++. Les exemples chargent également des fichiers protégés par mot de passe et lisent le nombre de pages du document.
---

## Ouvrir un PDF à partir d’un fichier

1. Passez le chemin du fichier d'entrée à la [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. Lisez le nombre de pages avec [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Affichez le nombre de pages.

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

## Ouvrir un PDF à partir d'un flux de fichiers

1. Ouvrez un flux lisible avec [System::IO::File::OpenRead()](https://reference.aspose.com/pdf/cpp/system.io/file/openread/).
1. Passez le flux à la [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. Lisez le nombre de pages avec [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Affichez le nombre de pages.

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

## Ouvrir un PDF à partir de la mémoire

1. Lisez l’PDF d’entrée dans un tableau d’octets.
1. Créez un [System::IO::MemoryStream](https://reference.aspose.com/pdf/cpp/system.io/memorystream/) à partir du tableau d’octets.
1. Passez le flux mémoire à [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. Lisez le nombre de pages avec [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Affichez le nombre de pages.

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

## Ouvrir un PDF protégé par mot de passe

1. Passez le chemin du fichier d’entrée et le mot de passe à [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. Lisez le nombre de pages avec [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Affichez le nombre de pages.
1. Intercepter [InvalidPasswordException](https://reference.aspose.com/pdf/cpp/aspose.pdf/) si le mot de passe est incorrect.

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
