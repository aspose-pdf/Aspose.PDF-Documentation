---
title: Trabajar con documentos PDF en Qt
linktitle: Trabajar con PDFs en Qt
type: docs
weight: 40
url: /es/cpp/work-with-pdf-documents-in-qt/
description: Utilice Qt y Aspose.PDF for C++ juntos para convertir PDFs desde una interfaz gráfica Qt, procesar PDFs generados por Qt y previsualizar PDFs creados por Aspose.PDF.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
---

Qt y Aspose.PDF for C++ pueden trabajar juntos en un solo proyecto con un intercambio sencillo de datos. En el convertidor, Qt proporciona la interfaz gráfica y pasa la ruta del archivo seleccionado y el formato de salida al código de conversión, que utiliza Aspose.PDF. Los otros dos ejemplos trasladan un PDF guardado de una biblioteca a la otra.

## Elegir una guía

- [Convertir archivos PDF en una aplicación Qt Widgets](/pdf/es/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/). Elija el PDF de origen y el formato de salida en un diálogo Qt, luego use Aspose.PDF para guardar el resultado como DOCX, XLSX, o PDF/A-2b.
- [Procesar un PDF generado por Qt](/pdf/es/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/). Crear un PDF con `QPdfWriter`, luego usar Aspose.PDF para guardar copias de archivo y encriptadas por separado.
- [Mostrar un PDF generado en Qt](/pdf/es/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/). Crear una tabla PDF a partir de datos CSV con Aspose.PDF, luego abrir el archivo guardado en el visor de PDF de Qt.

## Antes de comenzar {#before-you-begin}

- Utilice Linux x86-64 con un runtime compatible de glibc y libstdc++, CMake 3.16 o posterior, y un compilador C++17. Los proyectos de muestra de CMake hacen referencia a bibliotecas compartidas de Linux.
- Instale la versión de Qt y los módulos de desarrollo enumerados en su guía. Los comandos de compilación y ejecución se verificaron en Ubuntu 24.04 x86-64 con Qt 6.9.3, GCC 13.3 y CMake 3.28.
- Para una instalación independiente de Qt, establezca `CMAKE_PREFIX_PATH` al directorio del kit de Qt antes de ejecutar CMake. Por ejemplo, use `export CMAKE_PREFIX_PATH=/path/to/Qt/6.9.3/gcc_64` y reemplace con la ruta de su instalación.
- Instale las bibliotecas de desarrollo OpenGL de escritorio (`libgl-dev` en Ubuntu 24.04) para el kit Qt probado. El conversor y el visor también necesitan una sesión gráfica y las dependencias de su complemento de plataforma Qt. Para X11, esas dependencias incluyen `libxcb-cursor0` y `libxcb-shape0` en Ubuntu 24.04. [Requisitos de Qt para Linux](https://doc.qt.io/qt-6/linux-requirements.html)
- Comience desde el directorio raíz del proyecto de muestra nombrado. Mantenga los encabezados Aspose.PDF y los encabezados de tiempo de ejecución de CodePorting bajo `include/` y las dos bibliotecas compartidas del SDK bajo `lib/`. Los objetivos de la muestra incluyen ambos directorios de encabezados y establecen un RPATH de compilación para que los ejecutables puedan encontrar las bibliotecas compartidas.
