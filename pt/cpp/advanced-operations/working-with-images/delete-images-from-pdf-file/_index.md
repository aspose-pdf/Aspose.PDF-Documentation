---
title: Excluir imagens do PDF em C++
linktitle: Excluir Imagens
type: docs
weight: 20
url: /pt/cpp/delete-images-from-pdf-file/
description: Excluir o primeiro recurso de imagem da primeira página PDF usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Remover um Recurso de Imagem Embutido de um PDF em C++
Abstract: Saiba como excluir um recurso de imagem de uma página PDF com Aspose.PDF for C++. O exemplo remove a primeira imagem da primeira página e salva o documento modificado.
---

Excluir o primeiro recurso de imagem da primeira página PDF usando Aspose.PDF for C++.

## Excluir o primeiro recurso de imagem

O PDF deve conter a página 1 e pelo menos um recurso de imagem nessa página. Este exemplo não itera por todas as páginas ou imagens.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Selecione a página 1 e recuperar seu [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/).
1. Chame [Delete(1)](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) na coleção de imagens.
1. Salve o PDF com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void DeleteImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->Delete(1);
    document->Save(outputFile);
}
```
