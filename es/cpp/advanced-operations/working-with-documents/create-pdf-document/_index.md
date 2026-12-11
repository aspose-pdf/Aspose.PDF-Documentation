---
title: Crear documentos PDF en C++
linktitle: Crear documentos PDF
type: docs
weight: 10
url: /es/cpp/create-pdf-document/
description: Crear documentos PDF a partir de texto y hacer que los PDF escaneados sean buscables con Tesseract OCR usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Crear PDFs de texto y documentos escaneados buscables en C++
Abstract: Aprende cómo crear una página PDF que contenga texto con Aspose.PDF for C++. Utiliza una devolución de llamada hOCR externa de Tesseract para añadir texto buscable a un PDF escaneado, o renderiza páginas a imágenes y combina la salida PDF de Tesseract.
---

Crea documentos PDF a partir de texto y haz que los PDFs escaneados sean buscables con Tesseract OCR usando Aspose.PDF for C++.

Los ejemplos a continuación cubren tres flujos de trabajo: crear un nuevo documento, añadir texto OCR mediante una devolución de llamada hOCR y reconstruir un documento a partir de páginas renderizadas. Cada función acepta una ruta de salida PDF a través de `outputFile`. Los ejemplos de OCR también aceptan un PDF existente mediante `inputFile`.

## Crear un PDF con texto

El siguiente ejemplo crea un PDF de una sola página que contiene **Hello World!**. El parámetro `outputFile` especifica la ruta destino del PDF. Un nuevo `Document` no tiene páginas, así que agrega una página antes de agregar texto.

1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Agregue una página mediante [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Agregue un [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) que contiene Hello World! a los párrafos de la página.
1. Guarde el resultado con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateNewDocument(String outputFile) {
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Hello World!"));
    document->Save(outputFile);
}
```

## Crear un PDF buscable con una devolución de llamada hOCR

Instala Tesseract y los datos de idioma requeridos por separado. La devolución de llamada invoca un ejecutable OCR externo; Aspose.PDF consume su salida hOCR para añadir texto buscable al PDF escaneado. hOCR contiene el texto reconocido y su posición dentro de la imagen.

Establece `tesseractExecutable` al ejecutable instalado y `language` a un código de idioma instalado, como `eng`. Establece `tessdata` en tu directorio de datos de idioma. El ejemplo pasa esta ruta a Tesseract a través de `TESSDATA_PREFIX`

La función `CreateSearchablePdf` abre el PDF escaneado y pasa una devolución de llamada `Document::CallBackGetHocr` a `Convert(callback, true)`. La devolución de llamada escribe cada imagen suministrada en un mapa de bits temporal y espera a que Tesseract termine. Su objeto de limpieza elimina el mapa de bits y el archivo hOCR cuando la devolución de llamada regresa o ocurre una excepción.

1. Proporcione la ruta del ejecutable de Tesseract y un código de idioma OCR instalado.
1. Cree una devolución de llamada `Document::CallBackGetHocr` que guarde cada imagen como un mapa de bits temporal.
1. Ejecute Tesseract para generar hOCR y verifique su código de salida.
1. Lea la salida hOCR y elimina los archivos temporales.
1. Abra la entrada PDF como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Llame a [Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) con la devolución de llamada y verifica el resultado devuelto.
1. Guarde el resultado con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <filesystem>
#include <functional>
#include <system/diagnostics/process.h>
#include <system/diagnostics/process_start_info.h>
#include <system/diagnostics/process_window_style.h>
#include <system/console.h>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/path.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateSearchablePdf(String inputFile, String outputFile)
{
	String tesseractExecutable ( u"C:\\Program Files\\Tesseract-OCR\\tesseract.exe");
	String language ( u"eng");

    Document::CallBackGetHocr callback(
        std::function<String(const SharedPtr<System::Drawing::Image>&)>(
        [tesseractExecutable, language](const SharedPtr<System::Drawing::Image>& image) {
            const auto tempFile = System::IO::Path::GetTempFileNameSafe();
            struct TemporaryFiles {
                String path;
                ~TemporaryFiles() {
                    std::error_code error;
                    std::filesystem::remove(std::filesystem::path(path.ToWCS()), error);
                    std::filesystem::remove(std::filesystem::path((path + u".hocr").ToWCS()), error);
                }
            } cleanup{tempFile};
            auto bitmap = MakeObject<System::Drawing::Bitmap>(image);
            bitmap->Save(tempFile, System::Drawing::Imaging::ImageFormat::get_Bmp());
            const auto arguments = String::Format(u"\"{0}\" \"{0}\" -l \"{1}\" hocr", tempFile, language);
            auto info = MakeObject<Diagnostics::ProcessStartInfo>(tesseractExecutable, arguments);
			const String tessdata(u"C:\\Program Files\\Tesseract-OCR\\tessdata");
			info->get_EnvironmentVariables()->Add(u"TESSDATA_PREFIX", tessdata);
            info->set_UseShellExecute(false);
            info->set_CreateNoWindow(false);
            info->set_WindowStyle(Diagnostics::ProcessWindowStyle::Normal);
            auto process = Diagnostics::Process::Start(info);
            if (process == nullptr) {
                throw InvalidOperationException(u"Could not start Tesseract.");
            }
            process->WaitForExit();
            if (process->get_ExitCode() != 0) {
                throw InvalidOperationException(u"Tesseract failed to generate hOCR.");
            }
            return System::IO::File::ReadAllText(tempFile + u".hocr");
        }));
    auto document = MakeObject<Document>(inputFile);
    if (!document->Convert(callback, true)) {
        throw InvalidOperationException(u"Searchable PDF conversion failed.");
    }
    document->Save(outputFile);
}
```

## Crear un PDF buscable a partir de páginas renderizadas

El ejemplo `CreateSearchablePdf2` utiliza la salida PDF de Tesseract en lugar de una devolución de llamada hOCR. Renderiza cada página de origen como una imagen PNG a 600 DPI, ejecuta Tesseract para crear un PDF buscable para esa imagen y fusiona los PDF generados en orden de página. La salida se reconstruye a partir de imágenes renderizadas, por lo que los elementos interactivos existentes y la estructura del documento no se conservan en este flujo de trabajo.

Instale Tesseract y los datos de idioma requeridos antes de ejecutar el ejemplo. Actualice `tesseractExecutable`, `language` y `tessdata` para su instalación. El directorio de salida ya debe existir y ser escribible. Este ejemplo reutiliza `page.png` y `page.pdf` en ese directorio; use un directorio dedicado sin archivos con esos nombres y evite ejecuciones superpuestas. Los archivos temporales se eliminan después de cada fusión exitosa, pero pueden permanecer si el procesamiento falla.

1. Abra el PDF de entrada como un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Cree un `PngDevice` con una resolución de 600 DPI.
1. Establezca las rutas de los archivos temporales en el directorio de salida.
1. Cree un documento vacío para el resultado combinado.
1. Renderice cada página al archivo PNG temporal y cierre el flujo de salida.
1. Ejecute Tesseract con la opción de salida `pdf` y verifique su código de salida.
1. Fusiona la página generada PDF en el documento resultante.
1. Elimine la imagen temporal y la página PDF.
1. Guarde el PDF combinado y buscable en `outputFile`.

```cpp
#include <filesystem>
#include <functional>
#include <system/diagnostics/process.h>
#include <system/diagnostics/process_start_info.h>
#include <system/diagnostics/process_window_style.h>
#include <system/console.h>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/path.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateSearchablePdf2(String inputFile, String outputFile)
{
	String tesseractExecutable ( u"C:\\Program Files\\Tesseract-OCR\\tesseract.exe");
	String language (u"eng");
	String tessdata(u"C:\\Program Files\\Tesseract-OCR\\tessdata");

	auto document = MakeObject<Document>(inputFile);
	auto pngDevice = MakeObject<Aspose::Pdf::Devices::PngDevice>(MakeObject<Aspose::Pdf::Devices::Resolution>(600));
	String outputDirectory = System::IO::Path::GetDirectoryName(outputFile);
    String tempImage = System::IO::Path::Combine(outputDirectory, u"page.png");
    String tempDoc = System::IO::Path::Combine(outputDirectory, u"page");
    String tempPdf = System::IO::Path::Combine(outputDirectory, u"page.pdf");
    String tempLog = System::IO::Path::Combine(outputDirectory, u"page.log");

	auto resultDocument = MakeObject<Document>();
	const auto arguments = String::Format(u"\"{0}\" \"{1}\" -l {2} --tessdata-dir \"{3}\" pdf", tempImage, tempDoc, language, tessdata);
	System::Console::WriteLine(u"Running Tesseract with arguments: " + arguments);
	for (const auto& page : document->get_Pages())
	{
		auto stream = System::IO::File::OpenWrite(tempImage);
		pngDevice->Process(page, stream);
		stream->Close();

		auto info = MakeObject<Diagnostics::ProcessStartInfo>(tesseractExecutable, arguments);
		info->set_UseShellExecute(false);
		info->set_CreateNoWindow(true);
		info->set_WindowStyle(Diagnostics::ProcessWindowStyle::Normal);
		auto process = Diagnostics::Process::Start(info);
		if (process == nullptr) {
		    throw InvalidOperationException(u"Could not start Tesseract.");
		}
		process->WaitForExit();
		if (process->get_ExitCode() != 0) {
		    throw InvalidOperationException(u"Tesseract failed to generate hOCR.");
		}

		resultDocument->Merge(MakeArray<String>({ tempPdf }));

		System::IO::File::Delete(tempImage);
		System::IO::File::Delete(tempPdf);
	}

	resultDocument->Save(outputFile);
}
```
