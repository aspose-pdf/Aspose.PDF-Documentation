---
title: Administrar anotaciones PDF en C++
linktitle: Clase PdfAnnotationEditor
type: docs
weight: 40
url: /es/cpp/pdfannotationeditor-class/
description: Eliminar, extraer, aplanar, modificar y transferir anotaciones e intercambiar datos de anotaciones a través de XFDF usando Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Editar e intercambiar datos de anotaciones de PDF en C++
Abstract: Use PdfAnnotationEditor para filtrar, modificar y eliminar anotaciones o transferirlas a otro PDF. Los ejemplos incluyen viajes de ida y vuelta XFDF, extracción de texto, reemplazo de autor y configuraciones de aplanado.
---

Utilice [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/) para eliminar, extraer, aplanar, modificar y transferir anotaciones y intercambiar datos de anotaciones a través de XFDF.

Los ejemplos de importación de anotaciones crean páginas de destino en blanco antes de importar anotaciones; no copian el contenido original de la página. El ejemplo de aplanado habilita ApplyRedactions.

Los fragmentos son funciones de ejemplo independientes con sus inclusiones del SDK y espacios de nombres de ejemplo. Configure el SDK de Aspose.PDF for C++, proporcione los recursos de entrada referenciados por el ejemplo y elija rutas de salida con escritura. Los ejemplos conservan los nombres de campo de origen, los índices de página, las coordenadas y las opciones.

## Flujos de trabajo de PdfAnnotationEditor

- [Eliminar todas las anotaciones por tipo](#delete-all-annotations-by-type)
- [Eliminar todas las anotaciones](#delete-all-annotations)
- [Eliminar anotación por nombre](#delete-annotation-by-name)
- [Extraer anotaciones](#extract-annotations)
- [Aplanar anotaciones](#flatten-annotations)
- [Importar anotaciones](#import-annotations)
- [Importar y exportar todas las anotaciones XFDF](#import-export-all-annotations-xfdf)
- [Importar exportar anotaciones seleccionadas XFDF](#import-export-selected-annotations-xfdf)
- [Modificar autor de anotaciones](#modify-annotations-author)
- [Modificar anotaciones](#modify-annotations)

## Eliminar todas las anotaciones por tipo {#delete-all-annotations-by-type}

Eliminar anotaciones de Texto y Texto Libre del PDF vinculado.

1. Cree [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Elimine las anotaciones seleccionadas con [PdfAnnotationEditor::DeleteAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/deleteannotations/).
1. Guarde el PDF resultante con [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void DeleteAllAnnotationsByType(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);

    editor->DeleteAnnotations(u"Text");
    editor->DeleteAnnotations(u"FreeText");

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_AnnotationEditor
```

## Eliminar todas las anotaciones {#delete-all-annotations}

Eliminar todas las anotaciones del PDF vinculado.

1. Cree [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Elimine las anotaciones seleccionadas con [PdfAnnotationEditor::DeleteAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/deleteannotations/).
1. Guarde el PDF resultante con [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DeleteAllAnnotations(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);
    editor->DeleteAnnotations();
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_AnnotationEditor
```

## Eliminar anotación por nombre {#delete-annotation-by-name}

Elimina la anotación llamada sample-note-1.

1. Cree [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Elimine la anotación nombrada con [PdfAnnotationEditor::DeleteAnnotation()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/deleteannotation/).
1. Guarde el PDF resultante con [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void DeleteAnnotationByName(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);
    editor->DeleteAnnotation(u"sample-note-1");
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_AnnotationEditor
```

## Extraer anotaciones {#extract-annotations}

Extraiga el texto y el contenido de las anotaciones de texto libre en todas las páginas y escríbalos en un archivo de texto.

1. Cree [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Extraiga los tipos de anotación seleccionados y el rango de páginas con [PdfAnnotationEditor::ExtractAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/extractannotations/).
1. Escriba los valores recopilados en el archivo de texto de salida.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/Annotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void ExtractAnnotations(String inputFile, String outputFile)
{
    auto types = MakeArray<Annotations::AnnotationType>(
        {Annotations::AnnotationType::FreeText, Annotations::AnnotationType::Text});

    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);
    String contents;
    for (auto annotation : editor->ExtractAnnotations(1, editor->get_Document()->get_Pages()->get_Count(), types))
        contents += annotation->get_Contents() + u"\n";
    System::IO::File::WriteAllText(outputFile, contents);
}
} // namespace Facades::Examples::PDF_AnnotationEditor
```

## Aplanar anotaciones {#flatten-annotations}

Aplanar anotaciones con la aplicación de redacción habilitada, eventos deshabilitados, botones ocultos y apariencias actualizadas.

1. Configure [Form::FlattenSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/form/flattensettings/) para la redacción, eventos, botones y manejo de la apariencia.
1. Cree [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Aplique los ajustes de aplanado con [PdfAnnotationEditor::FlatteningAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/flatteningannotations/).
1. Guarde el PDF resultante con [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void FlattenAnnotations(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);

    auto settings = MakeObject<Forms::Form::FlattenSettings>();
    settings->set_ApplyRedactions(true);
    settings->set_CallEvents(false);
    settings->set_HideButtons(true);
    settings->set_UpdateAppearances(true);
    editor->FlatteningAnnotations(settings);

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_AnnotationEditor
```

## Importar anotaciones {#import-annotations}

Crea un destino en blanco con el mismo número de páginas que el origen e importa sus anotaciones.

1. Cree [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/).
1. Cree o abre el [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y prepara sus páginas como se muestra.
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Importe anotaciones al objetivo PDF con [PdfAnnotationEditor::ImportAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/importannotations/).
1. Guarde el PDF resultante con [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void ImportAnnotations(String inputFile, String outputFile)
{
    auto source = MakeObject<Document>(inputFile);
    auto target = MakeObject<Document>();
    for (int i = 0; i < source->get_Pages()->get_Count(); ++i)
        target->get_Pages()->Add();
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(target);
    editor->ImportAnnotations(MakeArray<String>({inputFile}));
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_AnnotationEditor
```

## Importar exportar todas las anotaciones XFDF {#import-export-all-annotations-xfdf}

Exporta anotaciones a outputFile.xfdf, luego importa ese archivo en un documento en blanco con el mismo número de páginas.

1. Cree [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/).
1. Cree o abre el [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y prepara sus páginas como se muestra.
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Exporte todas las anotaciones con [PdfAnnotationEditor::ExportAnnotationsToXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/exportannotationstoxfdf/).
1. Importe las anotaciones XFDF con [PdfAnnotationEditor::ImportAnnotationsFromXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/importannotationsfromxfdf/).
1. Guarde el PDF resultante con [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void ImportExportAllAnnotationsXfdf(String inputFile, String outputFile)
{
    String xfdfFile = outputFile + u".xfdf";
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);
    int count = editor->get_Document()->get_Pages()->get_Count();
    auto stream = System::IO::File::Create(xfdfFile);
    editor->ExportAnnotationsToXfdf(stream);
    stream->Close();
    auto target = MakeObject<Document>();
    for (int page = 0; page < count; ++page)
    {
        target->get_Pages()->Add();
    }
    auto importer = MakeObject<PdfAnnotationEditor>();
    importer->BindPdf(target);
    importer->ImportAnnotationsFromXfdf(xfdfFile);
    importer->Save(outputFile);
}
} // namespace Facades::Examples::PDF_AnnotationEditor
```

## Importar/exportar anotaciones seleccionadas XFDF {#import-export-selected-annotations-xfdf}

Exporta solo anotaciones de Texto y Texto libre a lo largo del rango de páginas de origen, luego importa el XFDF en páginas de destino en blanco.

1. Cree [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/).
1. Cree o abra el [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) y prepare sus páginas como se muestra.
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Exporte los tipos de anotación seleccionados con [PdfAnnotationEditor::ExportAnnotationsXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/exportannotationsxfdf/).
1. Importe las anotaciones XFDF con [PdfAnnotationEditor::ImportAnnotationsFromXfdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/importannotationsfromxfdf/).
1. Guarde el PDF resultante con [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/AnnotationType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void ImportExportSelectedAnnotationsXfdf(String inputFile, String outputFile)
{
    String xfdfFile = outputFile + u".xfdf";
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);
    int count = editor->get_Document()->get_Pages()->get_Count();
    auto stream = System::IO::File::Create(xfdfFile);
    auto types = MakeArray<Annotations::AnnotationType>(
        {Annotations::AnnotationType::FreeText, Annotations::AnnotationType::Text});
    editor->ExportAnnotationsXfdf(stream, 1, count, types);
    stream->Close();
    auto target = MakeObject<Document>();
    for (int page = 0; page < count; ++page)
    {
        target->get_Pages()->Add();
    }
    auto importer = MakeObject<PdfAnnotationEditor>();
    importer->BindPdf(target);
    importer->ImportAnnotationsFromXfdf(xfdfFile);
    importer->Save(outputFile);
}
} // namespace Facades::Examples::PDF_AnnotationEditor
```

## Modificar autor de anotaciones {#modify-annotations-author}

Reemplace al autor Aspose User con el usuario Aspose.PDF en todo el rango de páginas del documento.

1. Cree [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Reemplace los autores de anotaciones coincidentes con [PdfAnnotationEditor::ModifyAnnotationsAuthor()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/modifyannotationsauthor/).
1. Guarde el PDF resultante con [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void ModifyAnnotationsAuthor(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);

    editor->ModifyAnnotationsAuthor(1, editor->get_Document()->get_Pages()->get_Count(), u"Aspose User",
                                    u"Aspose.PDF user");

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_AnnotationEditor
```

## Modificar anotaciones {#modify-annotations}

Utiliza una plantilla TextAnnotation para actualizar el título, el asunto y el contenido de la anotación en la página 1.

1. Cree [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/).
1. Vincule la entrada PDF con [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Aplique la plantilla de anotación con [PdfAnnotationEditor::ModifyAnnotations()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/modifyannotations/).
1. Guarde el PDF resultante con [PdfAnnotationEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfannotationeditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfAnnotationEditor.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/TextAnnotation.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <system/string.h>

namespace Facades::Examples::PDF_AnnotationEditor
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfAnnotationEditor;

void ModifyAnnotations(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfAnnotationEditor>();
    editor->BindPdf(inputFile);

    auto annotation = MakeObject<Annotations::TextAnnotation>(editor->get_Document()->get_Pages()->idx_get(1),
                                                              MakeObject<Rectangle>(200, 400, 400, 600));
    annotation->set_Title(u"Updated title");
    annotation->set_Subject(u"Updated subject");
    annotation->set_Contents(u"Updated sample contents for the annotation");
    editor->ModifyAnnotations(1, 1, annotation);

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_AnnotationEditor
```
