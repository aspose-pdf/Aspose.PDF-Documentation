---
title: Gestionar metadatos XMP de PDF en C++
linktitle: Clase PdfXmpMetadata
type: docs
weight: 130
url: /es/cpp/pdfxmpmetadata-class/
description: Agregar, actualizar, eliminar y leer propiedades XMP, y registrar un espacio de nombres de metadatos personalizado mediante Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Leer y personalizar propiedades XMP de PDF en C++
Abstract: Utilice PdfXmpMetadata para escribir propiedades XMP estándar y personalizadas, y registrar un espacio de nombres. Un ejemplo complementario lee las propiedades esperadas y escribe un informe de texto.
---

Utilice [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/) para agregar, actualizar, eliminar y leer propiedades XMP, y registrar un espacio de nombres de metadatos personalizado.

El ejemplo de lectura espera las claves estándar y personalizadas escritas por AddXmpMetadata. Su outputFile es un informe de texto en lugar de un PDF modificado.

Los fragmentos son funciones de ejemplo independientes con sus inclusiones de SDK y espacios de nombres de ejemplo. Configure el SDK de Aspose.PDF for C++,
proporcione los recursos de entrada a los que hace referencia el ejemplo, y elija rutas de salida escribibles. Los ejemplos mantienen los nombres de campo de origen, los índices de página, las coordenadas y las opciones.

## Flujos de trabajo de PdfXmpMetadata

- [Agregar metadatos XMP](#add-xmp-metadata)
- [Obtener metadatos XMP](#get-xmp-metadata)

## Agregar metadatos XMP {#add-xmp-metadata}

Establecer marcas de tiempo estándar y herramienta de creación, eliminar ModifyDate y registrar y actualizar una propiedad personalizada.

1. Cree [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/).
1. Enlazar la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Añada la propiedad XMP con [PdfXmpMetadata::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/add/).
1. Elimine la propiedad XMP con [PdfXmpMetadata::Remove()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/remove/).
1. Registrar el espacio de nombres personalizado con [PdfXmpMetadata::RegisterNamespaceURI()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/registernamespaceuri/).
1. Actualizar el valor de metadatos con [PdfXmpMetadata::idx_set()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/idx_set/).
1. Guarde el PDF resultante con [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>
#include <Aspose.PDF.Cpp/Facades/DefaultMetadataProperties.h>
#include <Aspose.PDF.Cpp/Facades/PdfXmpMetadata.h>
#include <system/date_time_offset.h>
#include <system/string.h>

namespace Facades::Examples::PDF_XmpMetaData
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void AddXmpMetadata(String inputFile, String outputFile)
	{
		auto xmp = MakeObject<PdfXmpMetadata>();
		xmp->BindPdf(inputFile);
		auto timestamp = MakeObject<XmpValue>(DateTimeOffset::get_UtcNow().ToString(u"o"));
		xmp->Add(DefaultMetadataProperties::CreateDate, timestamp);
		xmp->Add(DefaultMetadataProperties::MetadataDate, timestamp);
		xmp->Add(DefaultMetadataProperties::CreatorTool, MakeObject<XmpValue>(u"Creator tool name"));
		xmp->Remove(DefaultMetadataProperties::ModifyDate);
		xmp->RegisterNamespaceURI(u"customNamespace", u"http://www.customNameSpaces.com/ns/");
		xmp->Add(u"customNamespace:UserPropertyName", MakeObject<XmpValue>(u"UserPropertyValue"));
		xmp->idx_set(u"customNamespace:UserPropertyName", MakeObject<XmpValue>(u"UserPropertyValue2"));
		xmp->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_XmpMetaData
```

## Obtener metadatos XMP {#get-xmp-metadata}

Leer las claves XMP estándar y personalizadas esperadas, imprimirlas y generar un informe de texto.

1. Cree [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Lea el valor de metadatos con [PdfXmpMetadata::idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/idx_get/).
1. Escriba los valores recopilados en el archivo de texto de salida.

```cpp
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>
#include <Aspose.PDF.Cpp/Facades/DefaultMetadataProperties.h>
#include <Aspose.PDF.Cpp/Facades/PdfXmpMetadata.h>
#include <iostream>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_XmpMetaData
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetXmpMetadata(String inputFile, String outputFile)
{
    auto xmp = MakeObject<PdfXmpMetadata>();
    xmp->BindPdf(inputFile);
    String report;
    for (auto key : {DefaultMetadataProperties::CreateDate, DefaultMetadataProperties::MetadataDate,
                     DefaultMetadataProperties::CreatorTool})
        report += xmp->idx_get(key)->ToString() + u"\n";
    report += xmp->idx_get(u"customNamespace:UserPropertyName")->ToString() + u"\n";
    std::cout << report << std::endl;
    System::IO::File::WriteAllText(outputFile, report);
}
} // namespace Facades::Examples::PDF_XmpMetaData
```
