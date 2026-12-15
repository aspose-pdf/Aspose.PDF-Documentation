---
title: Substituir imagens em PDF em C++
linktitle: Substituir Imagens
type: docs
weight: 40
url: /pt/cpp/replace-image-in-existing-pdf-file/
description: Substituir um recurso de imagem ou o primeiro posicionamento de imagem detectado na primeira página PDF usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Atualizar Recursos e Posicionamentos de Imagem PDF em C++
Abstract: Aprenda como substituir o primeiro recurso de imagem ou o primeiro posicionamento de imagem detectado em uma página PDF usando Aspose.PDF for C++. Ambos os exemplos carregam um JPEG de substituição do diretório de entrada PDF e salvam o documento atualizado.
---

Substituir um recurso de imagem ou o primeiro posicionamento de imagem detectado na primeira página PDF usando Aspose.PDF for C++.

## Substituir um recurso de imagem

A entrada deve conter um recurso de imagem no índice 1 na página 1. A substituição de um recurso pode afetar todos os posicionamentos que utilizam esse recurso.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Abra sample_new.jpg a partir do diretório de entrada PDF.
1. Selecione a primeira página [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) e chamar [Replace(1, stream)](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/).
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Feche o fluxo de imagem substituta.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void ReplaceImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto stream = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_new.jpg"));
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->Replace(1, stream);
    document->Save(outputFile);
    stream->Close();
}
```

## Substituir o primeiro posicionamento de imagem detectado

Caso nenhum posicionamento seja encontrado, o PDF é salvo sem substituição. A amostra abre o arquivo de substituição antes de verificar os posicionamentos.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Abra sample_new.jpg a partir do diretório de entrada PDF.
1. Visite a página 1 com [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Se uma colocação existir, chame [Replace()](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) no primeiro [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) com o fluxo.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Feche o fluxo de imagem substituta.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;


void ReplaceWithAbsorber(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto stream = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_new.jpg"));
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    document->get_Pages()->idx_get(1)->Accept(absorber);
    if (absorber->get_ImagePlacements()->get_Count() > 0)
        absorber->get_ImagePlacements()->idx_get(1)->Replace(stream);
    document->Save(outputFile);
    stream->Close();
}
```
