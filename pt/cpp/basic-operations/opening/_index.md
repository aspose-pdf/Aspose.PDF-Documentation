---
title: Abrir documento PDF programaticamente
linktitle: Abrir PDF
type: docs
weight: 20
url: /pt/cpp/open-pdf-document/
description: Abrir arquivos PDF em C++ a partir de um caminho, fluxo ou memória e carregar documentos protegidos por senha.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Carregar Arquivos PDF a partir de Caminhos, Fluxos e Memória em C++
Abstract: Aprenda como abrir documentos PDF a partir de um caminho de arquivo, fluxo de arquivo ou memória com Aspose.PDF for C++. Os exemplos também carregam arquivos protegidos por senha e lêem a contagem de páginas do documento.
---

## Abrir um PDF a partir de um arquivo

1. Passe o caminho do arquivo de entrada para o [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. Leia o número de páginas com o [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Imprima a contagem de páginas.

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

## Abrir um PDF a partir de um fluxo de arquivo

1. Abra um fluxo legível com o [System::IO::File::OpenRead()](https://reference.aspose.com/pdf/cpp/system.io/file/openread/).
1. Passe o fluxo para o [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. Leia o número de páginas com [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Imprima a contagem de páginas.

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

## Abrir um PDF da memória

1. Leia o PDF de entrada em um array de bytes.
1. Crie um [System::IO::MemoryStream](https://reference.aspose.com/pdf/cpp/system.io/memorystream/) a partir do array de bytes.
1. Passe o fluxo de memória para o [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. Leia o número de páginas com [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Imprima a contagem de páginas.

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

## Abrir um PDF protegido por senha

1. Passe o caminho do arquivo de entrada e a senha para o [Document constructor](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/document/).
1. Leia o número de páginas com [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Imprima a contagem de páginas.
1. Capturar [InvalidPasswordException](https://reference.aspose.com/pdf/cpp/aspose.pdf/) se a senha estiver incorreta.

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
