---
title: "Eliminar archivos adjuntos de un PDF en C++"
linktitle: "Eliminar archivos adjuntos de un PDF"
type: docs
weight: 30
url: /es/cpp/removing-attachment-from-an-existing-pdf/
description: "Eliminar un archivo incrustado por su clave de colección o eliminar todos los archivos incrustados de un PDF con Aspose.PDF for C++."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Eliminar uno o todos los archivos incrustados de un PDF en C++"
Abstract: "Utilice DeleteByKey para eliminar una entrada de la colección de archivos incrustados. Para vaciar la colección, llame a Delete sin argumentos y guarde el PDF resultante."
---

Para conservar el PDF original, indique su ruta en `inputFile` y una ruta distinta en `outputFile`.

## Eliminar un archivo adjunto por clave

Utilice la clave proporcionada cuando se agregó el archivo. Puede diferir del nombre de archivo devuelto por [FileSpecification::get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/).

1. Abra `inputFile` con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Llame a [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) para acceder a la colección [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) del documento.
1. Pase `rfc822.txt` a [DeleteByKey()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/deletebykey/) para eliminar la entrada con esa clave.
1. Guarde el PDF actualizado a `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>

void RemoveSingle(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_EmbeddedFiles()->DeleteByKey(u"rfc822.txt");
    document->Save(outputFile);
}
```

## Eliminar todos los archivos incrustados

1. Abra `inputFile` con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Llame a [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) para acceder a la colección [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) del documento.
1. Llame a [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/delete/) sin argumentos para eliminar cada entrada de la colección.
1. Guarde el PDF actualizado en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>

void RemoveAll(System::String inputFile, System::String outputFile)
{
    auto document = System::MakeObject<Aspose::Pdf::Document>(inputFile);
    document->get_EmbeddedFiles()->Delete();
    document->Save(outputFile);
}
```

## Temas relacionados con los archivos adjuntos

- [Trabajar con archivos adjuntos en PDF](/pdf/es/cpp/attachments/)
- [Agregar un archivo adjunto a un PDF](/pdf/es/cpp/add-attachment-to-pdf-document/)
- [Extraer archivos adjuntos de un PDF](/pdf/es/cpp/extract-attachment/)
- [Crear y administrar carteras PDF](/pdf/es/cpp/portfolio/)
