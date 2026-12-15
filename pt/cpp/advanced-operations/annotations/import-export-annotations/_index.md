---
title: Importar e exportar anotações em C++
linktitle: Importar e Exportar Anotações
type: docs
weight: 80
url: /pt/cpp/import-export-annotations/
description: Copiar anotações da primeira página de um PDF de origem para um novo documento PDF usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Transferir Anotações de PDF Entre Documentos em C++
Abstract: Saiba como copiar anotações da primeira página de um PDF existente para um novo documento PDF com Aspose.PDF for C++. O exemplo cria uma página de destino, adiciona cada anotação de origem com AnnotationCollection::Add e salva o resultado.
---

Aspose.PDF for C++ permite transferir anotações entre documentos PDF por meio da coleção Page Annotations. O exemplo a seguir copia anotações da primeira página de um PDF existente para uma página em um novo documento.

## Copiar anotações de um PDF para outro

A função ImportExport aceita o caminho do PDF de origem e o caminho do PDF de saída. Ela cria uma página de destino em branco e copia as anotações de origem usando Add(annot, true). O argumento true solicita que a anotação seja copiada, e não movida.

Este exemplo transfere apenas anotações. O texto, imagens e demais conteúdos da página de origem não são copiados. O PDF de entrada deve conter pelo menos uma página.

1. Abra o PDF de origem com [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). de destino.
1. Adicione um [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) ao documento de destino com [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Obtenha a primeira página de origem através de [PageCollection::idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/idx_get/).
1. Itere pela coleção de páginas de origem [Annotations](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/).
1. Copie cada anotação para a página de destino com [AnnotationCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/add/),, passando true como o argumento isCopy.
1. Salve o PDF de destino com [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;
using namespace Aspose::Pdf::Text;

namespace WorkingWithAnnotationsExamples::ImportExport {

    void ImportExport(System::String inputFile, System::String outputFile)
    {
        auto sourceDocument = MakeObject<Document>(inputFile);
        auto destinationDocument = MakeObject<Document>();
        auto page = destinationDocument->get_Pages()->Add();
        for (auto& annot : sourceDocument->get_Pages()->idx_get(1)->get_Annotations()) {
            page->get_Annotations()->Add(annot, true);
        }
        destinationDocument->Save(outputFile);
    }

} // namespace WorkingWithAnnotations::ImportExport
```
