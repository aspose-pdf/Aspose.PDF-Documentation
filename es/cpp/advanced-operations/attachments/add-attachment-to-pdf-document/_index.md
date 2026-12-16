---
title: "Agregar un archivo adjunto a un PDF en C++"
linktitle: "Agregar un archivo adjunto a un PDF"
type: docs
weight: 10
url: /es/cpp/add-attachment-to-pdf-document/
description: "Incruste un documento de Word en un PDF existente con Aspose.PDF for C++ y utilice el nombre del archivo como clave de la colección."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Adjuntar un documento de Word a un PDF en C++"
Abstract: "Cree una especificación de archivo con una ruta y una descripción. Agréguela a la colección de archivos incrustados y guarde el PDF actualizado."
---

Para adjuntar un archivo a un PDF, agréguelo a la colección de archivos incrustados del documento. Indique la ruta del PDF original en `inputFile` y la del nuevo PDF en `outputFile`.

El siguiente ejemplo adjunta `sample_word.docx` a un PDF existente. Coloque el documento de Word en el mismo directorio que el PDF de entrada.

1. Abra `inputFile` con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Utilice [Path::GetDirectoryName()](https://reference.aspose.com/pdf/cpp/system.io/path/getdirectoryname/) para encontrar el directorio del PDF de entrada. Añada `sample_word.docx` con [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/).
1. Cree un objeto [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) con la ruta del documento de Word y una descripción.
1. Recupere la colección [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) con [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/). Llame a [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) con el nombre devuelto por [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/) como clave y la especificación del archivo como valor.
1. Guarde el PDF actualizado en `outputFile` con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void Add(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto attachment = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_word.docx");
    auto file = MakeObject<FileSpecification>(attachment, u"Sample text file");
    document->get_EmbeddedFiles()->Add(System::IO::Path::GetFileName(attachment), file);
    document->Save(outputFile);
}
```

## Temas relacionados con los archivos adjuntos

- [Trabajar con archivos adjuntos en PDF](/pdf/es/cpp/attachments/)
- [Extraer archivos adjuntos de un PDF](/pdf/es/cpp/extract-attachment/)
- [Eliminar archivos adjuntos de un PDF](/pdf/es/cpp/removing-attachment-from-an-existing-pdf/)
- [Crear y administrar carteras PDF](/pdf/es/cpp/portfolio/)
