---
title: Trabalhar com camadas PDF em C++
linktitle: Trabalhar com camadas PDF
type: docs
weight: 70
url: /pt/cpp/working-with-layers/
description: Inspeccionar o exemplo fornecido de criação de camadas e bloquear, exportar, achatá-las ou fundi-las na primeira página PDF com Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Bloquear, Exportar, Achatá-las e Fundi-las Camadas PDF em C++
Abstract: Aprenda a inspeccionar e gerenciar camadas na primeira página PDF com Aspose.PDF for C++. Os exemplos demonstram bloqueio, exportação, achatamento e fusão de camadas, além de um exemplo de criação de camadas.
---

Inspeccionar o exemplo fornecido de criação de camadas e bloquear, exportar, achatá-las ou fundi-las na primeira página PDF com Aspose.PDF for C++.

## Bloquear a primeira camada

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Verifique se a página 1 e suas camadas existem.
1. Selecione o primeiro [Layer](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/) no índice 0 e chamar [Lock()](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/).
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Layers/Layer.h>

using namespace System;
using namespace Aspose::Pdf;

void LockLayer(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    if (document->get_Pages()->get_Count() == 0) {
        Console::WriteLine(u"No pages found in the document.");
        return;
    }
    auto page = document->get_Pages()->idx_get(1);
    auto layers = page->get_Layers();
    if (layers == nullptr || layers->get_Count() == 0) {
        Console::WriteLine(u"No layers found in the document.");
        return;
    }

    layers->idx_get(0)->Lock();
    document->Save(outputFile);
    Console::WriteLine(u"Layer locked successfully. File saved at {0}", outputFile);
}
```

## Exportar camadas para arquivos separados

Apenas as camadas da primeira página são exportadas. Quando nenhuma extensão é fornecida, o exemplo usa .pdf.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Verifique se a página 1 e suas camadas existem.
1. Construa nomes de saída numerados a partir do caminho de saída fornecido.
1. Chame [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/) em cada [Layer](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/) usando seu nome de arquivo de saída.

```cpp
#include <system/console.h>

#include <system/io/path.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Layers/Layer.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractLayers(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    if (document->get_Pages()->get_Count() == 0) {
        Console::WriteLine(u"No layers found in the document.");
        return;
    }
    auto page = document->get_Pages()->idx_get(1);
    auto layers = page->get_Layers();
    if (layers == nullptr || layers->get_Count() == 0) {
        Console::WriteLine(u"No layers found in the document.");
        return;
    }

    const auto directory = System::IO::Path::GetDirectoryName(outputFile);
    const auto root = System::IO::Path::GetFileNameWithoutExtension(outputFile);
    auto extension = System::IO::Path::GetExtension(outputFile);
    if (extension.IsEmpty()) {
        extension = u".pdf";
    }
    int index = 1;
    for (auto layer : layers) {
        auto layerOutputFile = System::IO::Path::Combine(directory,
            String::Format(u"{0}{1}{2}", root, index, extension));
        layer->Save(layerOutputFile);
        Console::WriteLine(u"Layer {0} saved to {1}", index++, layerOutputFile);
    }
}
```

## Exportar a primeira camada para um fluxo

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Verifique se a página 1 e suas camadas existem.
1. Crie um fluxo de arquivo gravável.
1. Chame [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/) no primeiro [Layer](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/) com o fluxo.
1. Feche o fluxo.

```cpp
#include <system/console.h>
#include <system/collections/list.h>
#include <system/io/file_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Layers/Layer.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractLayersStream(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    if (document->get_Pages()->get_Count() == 0) {
        Console::WriteLine(u"No layers found in the document.");
        return;
    }
    auto page = document->get_Pages()->idx_get(1);
    auto layers = page->get_Layers();
    if (layers == nullptr || layers->get_Count() == 0) {
        Console::WriteLine(u"No layers found in the document.");
        return;
    }

    auto stream = MakeObject<System::IO::FileStream>(
        outputFile, System::IO::FileMode::Create, System::IO::FileAccess::Write);
    layers->idx_get(0)->Save(stream);
    stream->Close();
    Console::WriteLine(u"Layer extracted to stream: {0}", outputFile);
}
```

## Achatamento das camadas na primeira página

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Verifique se a página 1 e suas camadas existem.
1. Copie a coleção de camadas para um array.
1. Chame [Flatten(true)](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/) em cada [Layer](https://reference.aspose.com/pdf/cpp/aspose.pdf/layer/) no snapshot.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>
#include <system/collections/list.h>
#include <system/array.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Layers/Layer.h>

using namespace System;
using namespace Aspose::Pdf;

void FlattenLayers(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    if (document->get_Pages()->get_Count() == 0) {
        Console::WriteLine(u"No layers found in the document.");
        return;
    }
    auto page = document->get_Pages()->idx_get(1);
    auto layers = page->get_Layers();
    if (layers == nullptr || layers->get_Count() == 0) {
        Console::WriteLine(u"No layers found in the document.");
        return;
    }

    // Copy the layer list because flattening can change the page's layers.
    auto snapshot = layers->ToArray();
    for (auto layer : snapshot) {
        layer->Flatten(true);
    }
    document->Save(outputFile);
    Console::WriteLine(u"Layers flattened successfully. File saved at {0}", outputFile);
}
```

## Mesclar camadas na primeira página

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Verifique se a página 1 e suas camadas existem.
1. Chame [MergeLayers()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) no [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) com o nome LayerNew.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>
#include <system/collections/list.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Layers/Layer.h>

using namespace System;
using namespace Aspose::Pdf;

void MergeLayers(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    if (document->get_Pages()->get_Count() == 0) {
        Console::WriteLine(u"No layers found in the document.");
        return;
    }
    auto page = document->get_Pages()->idx_get(1);
    auto layers = page->get_Layers();
    if (layers == nullptr || layers->get_Count() == 0) {
        Console::WriteLine(u"No layers found in the document.");
        return;
    }

    page->MergeLayers(u"LayerNew");
    document->Save(outputFile);
    Console::WriteLine(u"Layers merged successfully. File saved at {0}", outputFile);
}
```
