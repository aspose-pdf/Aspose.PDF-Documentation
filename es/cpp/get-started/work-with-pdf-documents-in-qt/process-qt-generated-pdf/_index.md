---
title: "Procesar un PDF generado por Qt en C++"
linktitle: "Procesar archivos PDF generados por Qt"
type: docs
weight: 20
url: /es/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/
description: Post-procesar un PDF creado por QPdfWriter de Qt con Aspose.PDF for C++ para guardar copias separadas PDF/A-3a y cifradas con AES-256.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Crear copias archivísticas y cifradas de un PDF de Qt"
Abstract: "Escribir un PDF temporal con QPdfWriter y usarlo para crear PDF/A-3a separados y archivos cifrados con AES-256. Verificar el formato de archivo y examinar los permisos en la copia cifrada."
---

El ejemplo `pdf-cpp-qt-integration` muestra cómo agregar posprocesamiento a un flujo de trabajo de generación de PDF que ya usa Qt. Qt dibuja la página con `QPainter` y escribe un PDF temporal con `QPdfWriter`. Después de que Qt termina de escribir, Aspose.PDF for C++ abre el PDF por su ruta de archivo y guarda dos copias, una convertida a PDF/A-3a para archivado y otra encriptada con AES-256.

## 1. Compilar el ejemplo de integración

Utiliza Qt 6.9 o posterior con Core, Gui y el complemento de plataforma offscreen, además de los [requisitos comunes de compilación](/pdf/es/cpp/work-with-pdf-documents-in-qt/#before-you-begin). El código fuente llama a `QPdfWriter::setAuthor()`, que Qt introdujo en la 6.9. [Referencia de QPdfWriter en Qt](https://doc.qt.io/qt-6/qpdfwriter.html)

### Configurar el destino de Qt

En `CMakeLists.txt`, requiere CMake 3.16 y C++17. La primera llamada `find_package()` busca Qt 6 o Qt 5 y establece `QT_VERSION_MAJOR`. La segunda carga Core y Gui para esa versión. Seleccione un kit Qt 6.9 o más reciente para compilar el ejemplo tal como está escrito. Core proporciona las clases de archivo temporal, ruta y registro. Gui proporciona `QGuiApplication`, `QPdfWriter` y `QPainter`.

```cmake
find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Core Gui)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Core Gui)
```

### Añadir el SDK de Aspose.PDF

El ejemplo apunta `AsposePdfSdkDir` a la raíz del proyecto y define rutas a las dos bibliotecas compartidas de Linux x86-64 empaquetadas bajo `lib/`. CMake se detiene en tiempo de configuración si falta alguna de las bibliotecas. El objetivo de interfaz `AsposePdfSdk` pasa los directorios de encabezados y bibliotecas del SDK y CodePorting a `SimplePdfIntegration` cuando el ejecutable lo enlaza. Esto permite que un objetivo lleve todas las configuraciones del SDK. [Bibliotecas de interfaz de CMake](https://cmake.org/cmake/help/latest/command/add_library.html#interface-libraries)

```cmake
add_library(AsposePdfSdk INTERFACE)
target_include_directories(AsposePdfSdk INTERFACE
    "$<BUILD_INTERFACE:${AsposePdfSdkDir}/include>"
    "$<BUILD_INTERFACE:${AsposePdfSdkDir}/include/asposecpplib>"
)
target_link_libraries(AsposePdfSdk INTERFACE
    "${AsposePdfLibrary}"
    "${CodePortingLibrary}"
)

add_executable(SimplePdfIntegration
    main.cpp
)
target_link_libraries(SimplePdfIntegration PRIVATE
    Qt${QT_VERSION_MAJOR}::Core
    Qt${QT_VERSION_MAJOR}::Gui
    AsposePdfSdk
)
```

El `BUILD_RPATH` del ejecutable apunta al directorio `lib/` del proyecto. Si instalas el ejemplo, las reglas de instalación colocan el ejecutable y las bibliotecas compartidas en los directorios binarios y de bibliotecas estándar de la plataforma. `INSTALL_RPATH` localiza las bibliotecas instaladas en relación con el ejecutable.

Desde la raíz del proyecto de ejemplo, configure y compile el ejecutable.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. Crear un PDF temporal con Qt

En `main.cpp`, establece `QT_QPA_PLATFORM` a `offscreen` antes de crear `QGuiApplication`. La aplicación de consola inicializa las clases de pintura de Qt sin una pantalla, ejecuta los pasos de procesamiento en `main()` y sale.

Abre un `QTemporaryFile` en el directorio temporal del sistema. Qt reemplaza `XXXXXX` en la plantilla con un valor único. Si la apertura falla, registra un error y sale con el estado `1`. Guarda el nombre de archivo generado y cierra el descriptor de archivo para que `QPdfWriter` pueda abrir la misma ruta. El objeto `QTemporaryFile` permanece en alcance para eliminar el archivo cuando `main()` devuelve. [Referencia de QTemporaryFile en Qt](https://doc.qt.io/qt-6/qtemporaryfile.html)

```cpp
qputenv("QT_QPA_PLATFORM", "offscreen");
QGuiApplication app(argc, argv);

QTemporaryFile temporaryPdf(QDir::temp().filePath("simple-pdf-integration-XXXXXX.pdf"));
temporaryPdf.setAutoRemove(true);
if (!temporaryPdf.open())
{
    qCritical() << "Failed to create temporary PDF file.";
    return 1;
}

const QString temporaryPdfPath = temporaryPdf.fileName();
temporaryPdf.close();
```

Pase la ruta temporal a `QPdfWriter`. Establezca el tamaño de página a A4, la resolución a 300 DPI, y el título y autor del documento. Verifique que el pintor esté activo antes de dibujar el texto de muestra en Arial de 16 puntos. Llame a `painter.end()` para finalizar la escritura antes de que Aspose.PDF abra el archivo.

```cpp
QPdfWriter writer(temporaryPdfPath);
writer.setPageSize(QPageSize(QPageSize::A4));
writer.setResolution(300);
writer.setAuthor("Aspose User");
writer.setTitle("Demo PDF");

QPainter painter(&writer);
if (!painter.isActive())
{
    qCritical() << "Failed to initialize PDF writer.";
    return 1;
}

painter.setFont(QFont("Arial", 16));
painter.drawText(200, 200, "Generated from a Qt 6 Console App!");
painter.end();
```

## 3. Convertir el PDF de Qt a PDF/A-3a

Construya ambas rutas de salida desde el directorio de trabajo actual. Utilice `toSystemString()` para convertir las rutas de Qt al tipo `System::String` del SDK. Llame a `convertToPdfA3a()` con la ruta temporal PDF y la ruta para `converted_pdfa_3a.pdf`.

El asistente abre la fuente como un Aspose.PDF `Document` y pasa `PDF_A_3A` en `PdfFormatConversionOptions`. Si `Convert()` informa un fallo, el asistente registra el error y devuelve `false`, y `main()` sale con el estado `1`. Tras una conversión exitosa, el asistente guarda la copia de archivo y devuelve `true`.

```cpp
bool convertToPdfA3a(const System::String &sourcePath,
                     const System::String &outputPath)
{
    auto pdfaDocument = System::MakeObject<Aspose::Pdf::Document>(sourcePath);
    auto pdfaOptions = System::MakeObject<Aspose::Pdf::PdfFormatConversionOptions>(
        Aspose::Pdf::PdfFormat::PDF_A_3A);

    if (!pdfaDocument->Convert(pdfaOptions))
    {
        qCritical() << "PDF/A 3a conversion failed.";
        return false;
    }

    pdfaDocument->Save(outputPath);
    return true;
}
```

## 4. Guardar una copia cifrada independiente

Después de que se guarde la copia archivada, `main()` llama a `createEncryptedPdf()` con la ruta temporal original PDF y la ruta para `encrypted.pdf`. El ayudante abre la fuente como un nuevo `Document`, aplica la configuración de cifrado y guarda el resultado. Esto mantiene la copia archivada disponible para la validación de PDF/A.

```cpp
void createEncryptedPdf(const System::String &sourcePath,
                        const System::String &outputPath,
                        const System::String &ownerPassword)
{
    auto encryptedDocument = System::MakeObject<Aspose::Pdf::Document>(sourcePath);
    auto forbidAll = Aspose::Pdf::Facades::DocumentPrivilege::get_ForbidAll();
    encryptedDocument->Encrypt(
        System::String(""),
        ownerPassword,
        forbidAll,
        Aspose::Pdf::CryptoAlgorithm::AESx256,
        false);
    encryptedDocument->Save(outputPath);
}
```

El llamado `Encrypt()` usa `AESx256` y el preset de permisos `ForbidAll`. La contraseña de usuario vacía permite que el archivo se abra sin un mensaje, y `Demo!123` es la contraseña del propietario de la muestra. El último `false` es el valor de la opción `usePdf20`. El siguiente `Save()` escribe el archivo cifrado.

Si cualquiera de los pasos de procesamiento lanza una excepción estándar de C++ , `main()` registra su mensaje y devuelve el estado `1`. Cuando ambas guardas tienen éxito, la aplicación imprime sus rutas y devuelve el estado `0`.

## 5. Ejecutar y comprobar los resultados

Desde la raíz del proyecto de ejemplo, ejecuta el ejecutable en un directorio de trabajo con permisos de escritura.

```bash
cd build
./SimplePdfIntegration
```

1. Revisa la consola para ver un mensaje que informe ambas rutas de salida. Si la conversión PDF/A falla, el programa sale antes de crear la copia cifrada.
2. Abre `converted_pdfa_3a.pdf` y confirma que contiene el texto dibujado por Qt. Para comprobar la conformidad PDF/A-3a con veraPDF, ejecuta `verapdf --flavour 3a converted_pdfa_3a.pdf`.
3. Abre `encrypted.pdf` e inspecciona sus propiedades de seguridad en un lector PDF que muestra el cifrado y los permisos.

En Linux, el `pdfinfo encrypted.pdf` de Poppler informa `algorithm:AES-256` y muestra la impresión, copia, edición y anotaciones como no permitidas. El origen temporal PDF se elimina cuando el programa sale.

[Volver a la guía de PDF en Qt](/pdf/es/cpp/work-with-pdf-documents-in-qt/)
