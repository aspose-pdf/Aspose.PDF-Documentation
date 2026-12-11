---
title: Convertir otros formatos de archivo a PDF en C++
linktitle: Convertir otros formatos de archivo a PDF
type: docs
weight: 80
url: /es/cpp/convert-other-files-to-pdf/
description: Convertir texto, LaTeX, Markdown, PostScript, XPS, y XML con hojas de estilo XSL-FO a PDF usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Generar PDFs a partir de Texto, LaTeX, Markdown y XPS en C++
Abstract: Aprende a crear PDFs a partir de texto plano o preformateado, LaTeX, Markdown, PostScript, XPS, y XML con Aspose.PDF for C++. Los ejemplos cubren saltos de página, carpetas de fuentes PostScript personalizadas y la conversión de XML con una hoja de estilo XSL-FO.
---

Crear documentos PDF a partir de texto, marcado y formatos de descripción de página con Aspose.PDF for C++. Utilice opciones de carga específicas de formato para LaTeX, Markdown, PostScript, XPS y XML con una hoja de estilo XSL-FO, o genere párrafos PDF a partir de archivos de texto.

## Convertir texto plano a PDF

Lee un archivo de texto completo y coloca su contenido en un fragmento de texto PDF.

1. Lea el archivo de entrada con System::IO::File::ReadAllText().
1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vacío y agrega una página con [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Cree un [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) que contenga el texto.
1. Añada el fragmento a la colección [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) de la página.
1. Guarde el archivo de salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertTextToPDF(String path_infile, String path_outfile)
{
	String content = System::IO::File::ReadAllText(path_infile);
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	auto text = MakeObject<TextFragment>(content);
	auto paragraphs = page->get_Paragraphs();
	paragraphs->Add(text);
	document->Save(path_outfile);
}
}
```

## Convertir texto preformateado con saltos de página

Procesar un archivo de texto línea por línea usando una fuente monoespaciada y marcadores de salto de página explícitos.

Asegúrese de que Courier New esté disponible. Una línea que comienza con un salto de formulario se trata como un marcador de salto de página; cualquier otro texto en esa línea no se agrega. En tal marcador, el procesamiento se detiene si el recuento de páginas ya es mayor que 3.

1. Lea el archivo de entrada con System::IO::File::ReadAllLines().
1. Cree un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) vacío y agrega una página con [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Establezca los márgenes izquierdo y derecho y configurar una fuente Courier New de 12 puntos a través de [PageInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageinfo/).
1. Iterar a través de las líneas y comprobar si hay un carácter de salto de página al principio.
1. Agregue una página y volver a aplicar el formato cuando se encuentre un marcador de salto de página, sujeto a la protección de recuento de páginas del origen.
1. Para otras líneas, agrega un [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) a la página.
1. Guarde el archivo de salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertTextPreformattedToPdf(String path_infile, String path_outfile)
{
	// Read the text file as array of string
	auto lines = System::IO::File::ReadAllLines(path_infile);

	// Instantiate a Document object by calling its empty constructor
	auto document = MakeObject<Document>();

	// Add a new page in Pages collection of Document
	auto page = document->get_Pages()->Add();

	// Set left and right margins for better presentation
	page->get_PageInfo()->get_Margin()->set_Left(20);
	page->get_PageInfo()->get_Margin()->set_Right(10);
	page->get_PageInfo()->get_DefaultTextState()->set_Font(FontRepository::FindFont(u"Courier New"));
	page->get_PageInfo()->get_DefaultTextState()->set_FontSize(12);

	for (int index = 0; index < lines->get_Length(); index++)
	{
		// check if line contains "form feed" character
		// see https://en.wikipedia.org/wiki/Page_break
		auto line = lines->idx_get(index);
		if (line.StartsWith(u"\x0c"))
		{
			if (document->get_Pages()->get_Count() > 3) break;
			page = document->get_Pages()->Add();
			// Set left and right margins for better presentation
			page->get_PageInfo()->get_Margin()->set_Left(20);
			page->get_PageInfo()->get_Margin()->set_Right(10);
			page->get_PageInfo()->get_DefaultTextState()->set_Font(FontRepository::FindFont(u"Courier New"));
			page->get_PageInfo()->get_DefaultTextState()->set_FontSize(12);
		}
		else
		{
			// Create an instance of TextFragment and
			// pass the line to its constructor as argument
			auto text = MakeObject<TextFragment>(line);

			// Add a new text paragraph in paragraphs collection and pass the TextFragment object
			page->get_Paragraphs()->Add(text);
		}
	}

	// Save resultant PDF file
	document->Save(path_outfile);
}
}
```

## Convertir LaTeX a PDF

Cargue el código fuente de LaTeX con opciones específicas de formato y guárdelo como PDF.

1. Cree [TeXLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/texloadoptions/).
1. Construye un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) con la ruta del archivo de entrada y las opciones de carga.
1. Guarde el archivo de salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/TeXLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertLaTeXtoPDF(String path_infile, String path_outfile)
	{
		auto options = MakeObject<TeXLoadOptions>();
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```

## Convertir Markdown a PDF

Cargar la fuente Markdown con opciones específicas de formato y guardarla como PDF.

1. Cree [MdLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/mdloadoptions/).
1. Construya un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) con la ruta del archivo de entrada y las opciones de carga.
1. Guarde el archivo de salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/MdLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ConvertMarkdownToPDF(String path_infile, String path_outfile)
{
    auto options = MakeObject<MdLoadOptions>();
    auto document = MakeObject<Document>(path_infile, options);
    document->Save(path_outfile);
}
```

## Convertir PostScript a PDF

Cargue la fuente PostScript con opciones específicas de formato y guárdela como PDF.

1. Cree [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/).
1. Construye un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) con la ruta del archivo de entrada y las opciones de carga.
1. Guarde el archivo de salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPostscriptToPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<PsLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## Convertir PostScript con carpetas de fuentes personalizadas

Proporcione carpetas de búsqueda de fuentes al cargar un archivo PostScript.

Reemplace las rutas de carpetas de Windows de muestra con directorios disponibles en su sistema. El nombre del archivo fuente y la función conservan el error ortográfico "avdanced" del ejemplo proporcionado.

1. Cree [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/).
1. Cree una matriz que contenga las rutas de las carpetas de fuentes.
1. Asigne el array a FontsFolders.
1. Construye un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) a partir de la ruta de entrada y las opciones.
1. Guarde el archivo de salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPostscriptToPDFAvdanced(String path_infile, String path_outfile)
{
	auto options = MakeObject<PsLoadOptions>();
	auto folders = MakeArray<String>({ String(u"E:\\Samples\\Conversion\\Fonts"), String(u"C:\\tmp\\") });

	options->set_FontsFolders(folders);

	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## Convertir XPS a PDF

Cargue la fuente XPS con opciones específicas del formato y guárdela como PDF.

1. Cree [XpsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpsloadoptions/).
1. Construye un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) con la ruta del archivo de entrada y las opciones de carga.
1. Guarde el archivo de salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XpsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertXPStoPDF(String path_infile, String path_outfile)
	{
		auto options = MakeObject<XpsLoadOptions>();
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```

## Convertir XML con una hoja de estilo XSL-FO {#convert-xml-with-an-xsl-fo-stylesheet}

Cargar XML con una hoja de estilo XSLT complementaria a través de XslFoLoadOptions.

Proporcione tanto el XML como su archivo XSLT correspondiente. La sustitución de rutas espera .xml en minúsculas; los errores de análisis están configurados para lanzar una excepción inmediatamente.

1. Derive la ruta de la hoja de estilos sustituyendo .xml en la ruta de entrada por .xslt.
1. Cree [XslFoLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xslfoloadoptions/) con la ruta de la hoja de estilos.
1. Establezca ParsingErrorsHandlingType a ThrowExceptionImmediately.
1. Construye un [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) a partir de la ruta XML y opciones.
1. Guarde el archivo de salida con [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XslFoLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertXSLFO_to_PDF(String path_infile, String path_outfile)
	{
		String infilenameXSL = path_infile.Replace(u".xml", u".xslt");
		// Instantiate XslFoLoadOption object
		auto options = MakeObject<XslFoLoadOptions>(infilenameXSL);

		// Set error handling strategy
		options->ParsingErrorsHandlingType = XslFoLoadOptions::ParsingErrorsHandlingTypes::ThrowExceptionImmediately;
		// Create Document object
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```
