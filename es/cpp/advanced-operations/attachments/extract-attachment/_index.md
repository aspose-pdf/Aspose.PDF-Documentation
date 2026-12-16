---
title: "Extraer archivos adjuntos de un PDF en C++"
linktitle: "Extraer archivos adjuntos de un PDF"
type: docs
weight: 50
url: /es/cpp/extract-attachment/
description: "Aprenda a extraer un archivo incrustado por nombre, consultar sus metadatos y guardar un archivo desde una anotación de archivo adjunto en C++."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Guardar archivos adjuntos de un PDF y leer los metadatos del archivo en C++"
Abstract: "Busque un archivo concreto en la colección de archivos incrustados o guárdelos todos en un directorio. Otro ejemplo muestra cómo extraer el primer archivo adjunto de la página 1."
---

Utilice la colección [EmbeddedFileCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/) para obtener los archivos adjuntos del documento. Si el archivo está adjunto a una página, consulte las anotaciones de esa página.

Indique la ruta del PDF en `inputFile`. Para `outputFile`, elija una ruta con permisos de escritura. Para `outputDir`, elija un directorio existente. Si dos archivos tienen el mismo nombre, el segundo puede sobrescribir el primero.

## Extraer un archivo adjunto por nombre

Este ejemplo guarda el primer adjunto llamado `rfc822.txt` en `outputFile`.

1. Abra `inputFile` con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Itere sobre las especificaciones de archivo devueltas por [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/).
1. Compare [FileSpecification::get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) con `rfc822.txt` para cada entrada.
1. Cuando encuentre la primera coincidencia, cree `outputFile` con [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/) y use [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) para copiar en él el contenido del flujo que devuelve [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/).
1. Llame a [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) en el flujo de salida y salga de la función. Si ningún nombre coincide, lance `std::runtime_error`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <stdexcept>

using namespace System;
using namespace Aspose::Pdf;

void ExtractSingle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& file : document->get_EmbeddedFiles()) {
        if (file->get_Name() == u"rfc822.txt") {
            auto output = System::IO::File::Create(outputFile);
            file->get_Contents()->CopyTo(output);
            output->Close();
            return;
        }
    }
    throw std::runtime_error("Attachment 'rfc822.txt' not found in PDF");
}
```

## Extraer todos los archivos adjuntos y mostrar sus metadatos

El siguiente ejemplo guarda cada archivo incrustado en `outputDir` y muestra sus metadatos en la consola.

1. Abra `inputFile` con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Llame a [get_EmbeddedFiles()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_embeddedfiles/) y procese cada [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) en la colección.
1. Lea el nombre con [get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/). Si está vacío, pruebe [get_UnicodeName()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_unicodename/). Si ambos están vacíos, genere un nombre como `attachment_1.bin`.
1. Muestre el nombre seleccionado junto con la descripción de [get_Description()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_description/) y el tipo MIME de [get_MIMEType()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_mimetype/).
1. Si [get_Params()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_params/) devuelve un objeto [FileParams](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/), muestre la fecha de creación, la fecha de modificación y el tamaño con [get_CreationDate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_creationdate/), [get_ModDate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_moddate/), y [get_Size()](https://reference.aspose.com/pdf/cpp/aspose.pdf/fileparams/get_size/).
1. Utilice [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/) para obtener el nombre sin la ruta del directorio. Si el nombre está en blanco o es `.` o `..`, genere otro. Use [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) para crear la ruta en `outputDir`.
1. Cree el archivo de salida con [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/). Use [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) para copiar en el archivo el contenido del flujo que devuelve [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/). A continuación, llame a [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) en el flujo de salida.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/FileParams.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;

void ExtractAll(String inputFile, String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    int index = 1;
    for (auto& file : document->get_EmbeddedFiles()) {
        auto name = file->get_Name();
        if (String::IsNullOrWhiteSpace(name)) name = file->get_UnicodeName();
        if (String::IsNullOrWhiteSpace(name)) name = String::Format(u"attachment_{0}.bin", index);
        std::cout
            << "Name: " << name << std::endl
            << "Description: " << file->get_Description() << std::endl
            << "Mime Type: " << file->get_MIMEType() << std::endl;
        if (auto params = file->get_Params()) {
            std::cout << "Creation Date: " << params->get_CreationDate()
                << "\nModification Date: " << params->get_ModDate()
                << "\nSize: " << params->get_Size() << std::endl;
        }
        // Keep embedded paths within the selected output directory.
        name = System::IO::Path::GetFileName(name);
        if (name == u"." || name == u".." || String::IsNullOrWhiteSpace(name))
            name = String::Format(u"attachment_{0}.bin", index);
        auto output = System::IO::File::Create(System::IO::Path::Combine(outputDir, name));
        file->get_Contents()->CopyTo(output);
        output->Close();
        ++index;
    }
}
```

## Extraer un archivo de una anotación de archivo adjunto

Un objeto [FileAttachmentAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/) asocia un archivo con una ubicación en una página PDF. Para recuperar el archivo, consulte las anotaciones de esa página.

Este ejemplo verifica solo la página 1. Para páginas con tipos de anotación mixtos, verifique el tipo de anotación antes de llamar a `ExplicitCast`.

1. Abra `inputFile` con [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Acceda a las páginas con [get_Pages()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_pages/) y seleccione la página 1 con [PageCollection::idx_get(1)](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/idx_get/).
1. Llame a [Page::get_Annotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_annotations/) y recorra la colección [AnnotationCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/annotationcollection/).
1. Use `ExplicitCast` para convertir la anotación al tipo [FileAttachmentAnnotation](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/). Si el resultado es nulo, pase a la siguiente anotación.
1. Llame a [get_File()](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/fileattachmentannotation/get_file/) para obtener el objeto [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/). Extraiga el nombre base de [get_Name()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_name/) con [Path::GetFileName()](https://reference.aspose.com/pdf/cpp/system.io/path/getfilename/).
1. Añada al nombre el prefijo `extracted-` y use [Path::Combine()](https://reference.aspose.com/pdf/cpp/system.io/path/combine/) para construir la ruta en `outputDir`.
1. Cree el archivo de salida con [File::Create()](https://reference.aspose.com/pdf/cpp/system.io/file/create/). Use [CopyTo()](https://reference.aspose.com/pdf/cpp/system.io/stream/copyto/) para copiar en el archivo el contenido del flujo que devuelve [get_Contents()](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/get_contents/). A continuación, llame a [Close()](https://reference.aspose.com/pdf/cpp/system.io/stream/close/) en el flujo de salida.
1. Salga de la función después de guardar el primer archivo. Si el bucle termina sin guardar un archivo, muestre un mensaje.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/FileAttachmentAnnotation.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/path.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void ExtractAnnotation(String inputFile, String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& annotation : document->get_Pages()->idx_get(1)->get_Annotations()) {
        auto attachment = ExplicitCast<FileAttachmentAnnotation>(annotation);
        if (!attachment) continue;
        auto file = attachment->get_File();
        auto name = u"extracted-" + System::IO::Path::GetFileName(file->get_Name());
        auto output = System::IO::File::Create(System::IO::Path::Combine(outputDir, name));
        file->get_Contents()->CopyTo(output);
        output->Close();
        return;
    }
    std::cout << "File attachment annotation not found." << std::endl;
}
```

## Temas relacionados con los archivos adjuntos

- [Trabajar con archivos adjuntos en PDF](/pdf/es/cpp/attachments/)
- [Agregar un archivo adjunto a un PDF](/pdf/es/cpp/add-attachment-to-pdf-document/)
- [Eliminar archivos adjuntos de un PDF](/pdf/es/cpp/removing-attachment-from-an-existing-pdf/)
- [Crear y administrar carteras PDF](/pdf/es/cpp/portfolio/)
