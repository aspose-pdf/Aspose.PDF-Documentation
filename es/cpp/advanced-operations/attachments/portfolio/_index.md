---
title: "Crear y administrar carteras PDF en C++"
linktitle: "Crear y administrar carteras PDF"
type: docs
weight: 20
url: /es/cpp/portfolio/
description: "Cree una cartera PDF con archivos de Excel, Word y PNG o elimine todos los archivos de una cartera existente en C++."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Agrupar archivos en una cartera PDF con C++"
Abstract: "Cree una colección y agregue una especificación con una descripción para cada archivo de origen. El segundo ejemplo muestra cómo eliminar todos los archivos de una cartera y guardar el resultado."
---

Una cartera PDF agrupa archivos relacionados en un solo PDF mientras preserva sus formatos originales. Use [Aspose.PDF for C++](https://reference.aspose.com/pdf/cpp/) para crear una cartera o eliminar su contenido.

## Crear una cartera PDF

Coloque `sample_excel.xlsx`, `sample_word.docx` y `sample_image.png` en `inputDir` antes de ejecutar este ejemplo.

1. Cree un objeto [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vacío.
1. Cree un objeto [Collection](https://reference.aspose.com/pdf/cpp/aspose.pdf/collection/) y asígnelo al documento con [set_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/set_collection/).
1. Para cada nombre de archivo, utilice [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) para construir la ruta en `inputDir` y cree un objeto [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) a partir de esa ruta.
1. Establezca la descripción correspondiente con [set_Description()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/set_description/).
1. Recupere la cartera con [get_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_collection/) y llame a [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) para agregar la especificación del archivo.
1. Después de agregar los tres archivos, guarde la cartera en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Collection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void CreatePortfolio(String inputDir, String outputFile)
{
    auto document = MakeObject<Document>();
    document->set_Collection(MakeObject<Collection>());
    const char16_t* names[] = {u"sample_excel.xlsx", u"sample_word.docx", u"sample_image.png"};
    const char16_t* descriptions[] = {u"Excel File", u"Word File", u"Image File"};
    for (int index = 0; index < 3; ++index) {
        auto file = MakeObject<FileSpecification>(System::IO::Path::Combine(inputDir, names[index]));
        file->set_Description(descriptions[index]);
        document->get_Collection()->Add(file);
    }
    document->Save(outputFile);
}
```

## Eliminar todos los archivos de una cartera PDF

Utilice la cartera creada en el ejemplo anterior o pase otra cartera PDF como `inputFile`.

1. Abra la cartera con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Llame a [get_Collection()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_collection/) para recuperar la colección [Collection](https://reference.aspose.com/pdf/cpp/aspose.pdf/collection/) de la cartera.
1. Llame a [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/delete/) sin argumentos para eliminar todos los archivos de la cartera.
1. Guarde el PDF actualizado en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Collection.h>

void RemovePortfolioFiles(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_Collection()->Delete();
    document->Save(outputFile);
}
```

## Temas relacionados con los archivos adjuntos

- [Trabajar con archivos adjuntos en PDF](/pdf/es/cpp/attachments/)
- [Agregar un archivo adjunto a un PDF](/pdf/es/cpp/add-attachment-to-pdf-document/)
- [Extraer archivos adjuntos de un PDF](/pdf/es/cpp/extract-attachment/)
- [Eliminar archivos adjuntos de un PDF](/pdf/es/cpp/removing-attachment-from-an-existing-pdf/)
