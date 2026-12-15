---
title: Licenciamiento y evaluación
linktitle: Licenciamiento y limitaciones
type: docs
weight: 50
url: /es/cpp/licensing/
description: Evalúe Aspose.PDF for C++, comprenda las restricciones de evaluación y aplique una licencia desde un archivo o un flujo.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Aplique una licencia a Aspose.PDF for C++
Abstract: Evalúe la biblioteca con las restricciones de prueba documentadas o aplique una licencia antes de procesar documentos. Los ejemplos muestran cómo cargar una licencia desde una ruta de archivo explícita o desde un flujo legible.
---

Aspose.PDF for C++ puede evaluarse antes de la compra. La documentación de evaluación describe una salida con marca de agua y un límite de cuatro elementos procesados por colección.

Solicite una [licencia temporal](https://purchase.aspose.com/temporary-license/) cuando necesite evaluar sin estas restricciones. Consulte [precios y opciones de compra](https://purchase.aspose.com/pricing/pdf/cpp/) para licencias comerciales.

## Aplicar una licencia desde un archivo

1. Cree un objeto [License](https://reference.aspose.com/pdf/cpp/aspose.pdf/license/).
1. Llame a [SetLicense()](https://reference.aspose.com/pdf/cpp/aspose.pdf/license/setlicense/) con la ruta de la licencia antes de procesar los PDFs.

```cpp
#include <Aspose.PDF.Cpp/License.h>
#include <system/string.h>

void ApplyLicense(System::String licenseFile)
{
    auto license = System::MakeObject<Aspose::Pdf::License>();
    license->SetLicense(licenseFile);
}
```

## Aplicar una licencia desde un flujo

Abra el archivo de licencia como un flujo legible y páselo a SetLicense().

```cpp
#include <Aspose.PDF.Cpp/License.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

void ApplyLicenseFromStream(System::String licenseFile)
{
    auto stream = System::IO::File::OpenRead(licenseFile);
    auto license = System::MakeObject<Aspose::Pdf::License>();
    license->SetLicense(stream);
    stream->Close();
}
```

Utilice una ruta explícita para evitar depender de la búsqueda en el directorio de trabajo. Utilice la misma inicialización tanto para una licencia comprada como para una temporal.
