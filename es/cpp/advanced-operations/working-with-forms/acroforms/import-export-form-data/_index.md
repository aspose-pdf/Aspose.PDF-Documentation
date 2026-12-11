---
title: Importar y exportar datos de formulario PDF en C++
linktitle: Importar y Exportar Datos de Formulario
type: docs
weight: 40
url: /es/cpp/import-export-form-data/
description: Exportar e importar datos de formulario PDF en los formatos FDF, XFDF y XML usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Intercambiar datos de AcroForm a través de FDF, XFDF y XML en C++
Abstract: Aprenda cómo mover los datos de los campos entre PDFs y archivos de datos externos con Aspose.PDF for C++. Los ejemplos exportan tres formatos e importan los archivos de datos coincidentes antes de guardar el PDF actualizado.
---

## Exportar datos del formulario a FDF

1. Cree una [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) fachada para la entrada PDF.
1. Cree un flujo de salida escribible.
1. Llame a [ExportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) sobre [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) con el flujo.
1. Cierre el flujo y la fachada.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>

using namespace System;

void ExportDataToFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportFdf(stream);
    stream->Close();
    form->Close();
}
```

## Exportar datos del formulario a XFDF

1. Cree una [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) fachada para la entrada PDF.
1. Cree un flujo de salida escribible.
1. Llame a [ExportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) en [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) con el flujo.
1. Cierre el flujo y la fachada.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExportDataToXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportXfdf(stream);
    stream->Close();
    form->Close();
}
```

## Exportar datos del formulario a XML

1. Cree una fachada [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) para la entrada PDF.
1. Cree un flujo de salida escribible.
1. Llame [ExportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) en [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) con el flujo.
1. Cierre el flujo y la fachada.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ExportDataToXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::Create(outputFile);
    form->ExportXml(stream);
    stream->Close();
    form->Close();
}
```

## Importar datos de formulario desde FDF

El archivo de datos se resuelve de forma relativa a outputFile, no a inputFile.

1. Cree una [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) fachada para la entrada PDF.
1. Abra StudentInfoFormElectronic.fdf desde el directorio de salida PDF.
1. Llame [ImportFdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) en [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) con el flujo.
1. Guarde el PDF modificado en outputFile.
1. Cierre el flujo de entrada y la fachada.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromFdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.fdf"));
    form->ImportFdf(stream);
    form->Save(outputFile);
    stream->Close();
    form->Close();
}
```

## Importar datos de formulario desde XFDF

El archivo de datos se resuelve de forma relativa a outputFile, no a inputFile.

1. Cree un [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) fachada para la entrada PDF.
1. Abra StudentInfoFormElectronic.xfdf desde el directorio de salida PDF.
1. Llame a [ImportXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) en [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) con el flujo.
1. Guarde el PDF modificado en outputFile.
1. Cierre el flujo de entrada y la fachada.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromXfdf(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.xfdf"));
    form->ImportXfdf(stream);
    form->Save(outputFile);
    stream->Close();
    form->Close();
}
```

## Importar datos del formulario desde XML

El ejemplo XML cierra el flujo y la fachada después del éxito y cuando se captura una System::Exception, entonces vuelve a lanzar la excepción.

1. Cree una [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) fachada para la entrada PDF.
1. Abra StudentInfoFormElectronic.xml desde el directorio de salida PDF.
1. Llame [ImportXml()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) en [Aspose::Pdf::Facades::Form](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/form/) con el flujo.
1. Guarde el PDF modificado en outputFile.
1. Cierre el flujo de entrada y la fachada.

```cpp
#include <Aspose.PDF.Cpp/Facades/Form.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;

void ImportDataFromXml(String inputFile, String outputFile)
{
    auto form = MakeObject<Aspose::Pdf::Facades::Form>(inputFile);
    auto stream = System::IO::File::OpenRead(System::IO::Path::Combine(
        System::IO::Path::GetDirectoryName(outputFile), u"StudentInfoFormElectronic.xml"));

    const auto cleanup = [&]() {
        stream->Close();
        form->Close();
    };

    try {
        form->ImportXml(stream);
        form->Save(outputFile);
    }
    catch (const System::Exception&) {
        cleanup();
        throw;
    }

    cleanup();
}
```
