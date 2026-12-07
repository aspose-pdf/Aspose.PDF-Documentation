---
title: Trabajar con los metadatos del archivo PDF en C++
linktitle: PDF Metadatos de archivo
type: docs
weight: 200
url: /es/cpp/pdf-file-metadata/
description: Leer y actualizar la información del documento PDF, registrar prefijos de espacio de nombres XMP y establecer valores XMP usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Obtener y establecer las propiedades del documento PDF y los metadatos XMP en C++
Abstract: Aprenda a leer y actualizar los campos de información de autor, título, palabras clave, fechas y otros campos de información PDF con Aspose.PDF for C++. Los ejemplos también registran un prefijo de espacio de nombres XMP y añaden valores de marca de tiempo y cadena mediante XmpValue.
---

Esta página cubre los cuatro ejemplos proporcionados para leer la información del archivo, registrar un prefijo de espacio de nombres XMP, actualizar propiedades estándar y agregar valores XMP.

Utilice [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/) para campos como autor, título, asunto, palabras clave y fechas. Utilice [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) para propiedades XMP y envuelva los valores de C++ en [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/).

Configure su proyecto para incluir y enlazar Aspose.PDF for C++, proporcione un PDF de entrada y cree directorios de salida antes de ejecutar los ejemplos. Los fragmentos omiten la inclusión de pdf-file-metadata.h específica del proyecto. La función de lectura imprime la información sin guardar un archivo; cada función de escritura acepta su propia ruta de salida.

## Obtener la información del archivo PDF

Lea la información estándar del documento y muestre los valores sin modificar el PDF.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Acceda a su [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/) a través de get_Info().
1. Lea Author, CreationDate, Keywords, ModDate, Subject y Title.
1. Imprima los valores en la consola.

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocumentInfo.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: GetPdfFileInformation(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto docInfo = document->get_Info();

    std::cout << "Author: " << docInfo->get_Author() << std::endl;
    std::cout << "Creation Date: " << docInfo->get_CreationDate().ToString() << std::endl;
    std::cout << "Keywords: " << docInfo->get_Keywords() << std::endl;
    std::cout << "Modify Date: " << docInfo->get_ModDate().ToString() << std::endl;
    std::cout << "Subject: " << docInfo->get_Subject() << std::endl;
    std::cout << "Title: " << docInfo->get_Title() << std::endl;
}
```

## Establecer los metadatos XMP con un prefijo de espacio de nombres

Registre el prefijo xmp para el espacio de nombres Adobe XMP y añada una marca de tiempo de modificación.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Acceda a [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) y llame a [RegisterNamespaceUri()](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) con el prefijo xmp y el URI del espacio de nombres.
1. Obtenga el [DateTimeOffset](https://reference.aspose.com/pdf/cpp/system/datetimeoffset/) actual y formátelo con el formato round-trip o.
1. Envuelve la marca de tiempo formateada en [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) y llama a [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) para xmp:ModifyDate.
1. Guarde el PDF actualizado con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <iostream>
#include <system/date_time_offset.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Metadata.h>
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetPrefixMetadata(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Metadata()->RegisterNamespaceUri(u"xmp", u"http://ns.adobe.com/xap/1.0/");
    document->get_Metadata()->Add(u"xmp:ModifyDate", MakeObject<XmpValue>(DateTimeOffset::get_Now().ToString(u"o")));
    document->Save(outputFile);

    std::cout << "Prefix metadata saved to " << outputFile << std::endl;
}
```

## Establecer la información del archivo PDF

Actualiza los campos de información del documento y guarda un PDF de salida separado.

El ejemplo asigna la hora actual tanto a CreationDate como a ModDate, reemplazando cualquier fecha de creación existente. Adapte esas asignaciones si necesita conservar la fecha original.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y acceda a su [DocumentInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/documentinfo/).
1. Obtenga la hora actual con [DateTime::get_Now()](https://reference.aspose.com/pdf/cpp/system/datetime/).
1. Establezca Author, CreationDate, Keywords, ModDate, Subject y Title.
1. Establezca Productor y Creador.
1. Guarde el PDF con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) e imprimir la ruta de salida.

```cpp
#include <iostream>
#include <system/date_time.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocumentInfo.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetFileInformation(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto docInfo = document->get_Info();
    auto now = DateTime::get_Now();

    docInfo->set_Author(u"Aspose");
    docInfo->set_CreationDate(now);
    docInfo->set_Keywords(u"Aspose.Pdf, DOM, API");
    docInfo->set_ModDate(now);
    docInfo->set_Subject(u"PDF Information");
    docInfo->set_Title(u"Setting PDF Document Information");
    docInfo->set_Producer(u"Custom producer");
    docInfo->set_Creator(u"Custom creator");
    document->Save(outputFile);

    std::cout << "File information saved to " << outputFile << std::endl;
}
```

## Establecer valores de propiedad XMP

Añadir la fecha de creación de muestra, el apodo y la propiedad personalizada a los metadatos del PDF.

El ejemplo conserva el nombre xmp:CustomProperty proporcionado. Trátelo como datos de aplicación de muestra en lugar de una propiedad XMP estándar.

1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Acceda a [Metadata](https://reference.aspose.com/pdf/cpp/aspose.pdf/metadata/) a través de get_Metadata().
1. Envuelva la cadena de ida y vuelta actual [DateTimeOffset](https://reference.aspose.com/pdf/cpp/system/datetimeoffset/) en [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/) y añada xmp:CreateDate.
1. Agregue xmp:Nickname y xmp:CustomProperty usando cadenas [XmpValue](https://reference.aspose.com/pdf/cpp/aspose.pdf/xmpvalue/).
1. Guarde el PDF actualizado con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) e imprime la ruta de salida.

```cpp
#include <iostream>
#include <system/date_time_offset.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Metadata.h>
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>

using namespace System;
using namespace Aspose::Pdf;

void PdfFileMetadataExamples:: SetXmpMetadata(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Metadata()->Add(u"xmp:CreateDate", MakeObject<XmpValue>(DateTimeOffset::get_Now().ToString(u"o")));
    document->get_Metadata()->Add(u"xmp:Nickname", MakeObject<XmpValue>(u"Nickname"));
    document->get_Metadata()->Add(u"xmp:CustomProperty", MakeObject<XmpValue>(u"Custom Value"));
    document->Save(outputFile);

    std::cout << "XMP metadata saved to " << outputFile << std::endl;
}
```
