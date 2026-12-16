---
title: "Trabajar con documentos PDF en Qt"
linktitle: "Trabajar con PDF en Qt"
type: docs
weight: 40
url: /es/cpp/work-with-pdf-documents-in-qt/
description: "Cree aplicaciones Qt C++ que conviertan PDF, procesen los PDF generados por Qt y muestren PDF en un visor Qt."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Convierta, procese y visualice PDF en Qt con C++"
Abstract: "Elija una muestra Qt para convertir un PDF existente, procesar un documento creado por QPdfWriter, o mostrar una tabla PDF en QPdfView. Revise los requisitos de compilación para Linux compartidos por los tres proyectos."
---

Utilice Aspose.PDF for C++ para convertir o generar PDF en una aplicación Qt. Estas guías muestran cómo convertir un PDF existente, procesar un PDF creado por Qt, o mostrar un documento Aspose.PDF en un visor Qt.

## Elegir una guía

- [Convertir archivos PDF en una aplicación de Qt Widgets](/pdf/es/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/) para convertir un PDF existente en DOCX, XLSX, o PDF/A-2b desde un cuadro de diálogo de escritorio.
- [Procesar archivos PDF generados por Qt](/pdf/es/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/) para crear un PDF con `QPdfWriter` y luego guardar copias archivadas y cifradas con Aspose.PDF.
- [Mostrar PDF en Qt](/pdf/es/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/) para guardar una tabla CSV como un PDF con Aspose.PDF y abrirlo en `QPdfView`.

## Antes de comenzar {#before-you-begin}

- Utilice Linux x86-64 con una glibc y tiempo de ejecución libstdc++ compatibles, CMake 3.16 o posterior, y un compilador C++17. Los proyectos de muestra de CMake hacen referencia a bibliotecas compartidas de Linux.
- Instale la versión de Qt y los módulos de desarrollo enumerados en su guía. Los comandos de compilación y ejecución se verificaron en Ubuntu 24.04 x86-64 con Qt 6.9.3, GCC 13.3 y CMake 3.28.
- Para una instalación independiente de Qt, establezca `CMAKE_PREFIX_PATH` al directorio del kit Qt antes de ejecutar CMake. Por ejemplo, use `export CMAKE_PREFIX_PATH=/path/to/Qt/6.9.3/gcc_64` y sustitúya su ruta de instalación.
- Instale las bibliotecas de desarrollo OpenGL de escritorio (`libgl-dev` en Ubuntu 24.04) para el kit Qt probado. El conversor y el visor también necesitan una sesión gráfica y las dependencias de su complemento de plataforma Qt. Para X11, esas dependencias incluyen `libxcb-cursor0` y `libxcb-shape0` en Ubuntu 24.04. [Requisitos de Qt para Linux](https://doc.qt.io/qt-6/linux-requirements.html)
- Comienza desde el directorio raíz del proyecto de muestra con nombre. Mantén los encabezados Aspose.PDF y los encabezados de tiempo de ejecución de CodePorting bajo `include/` y las dos bibliotecas compartidas del SDK bajo `lib/`. Los objetivos de la muestra incluyen ambos directorios de encabezados y establecen un RPATH de compilación para que los ejecutables puedan encontrar las bibliotecas compartidas.
