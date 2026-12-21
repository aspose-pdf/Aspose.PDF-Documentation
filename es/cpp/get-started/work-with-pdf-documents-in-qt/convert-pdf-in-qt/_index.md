---
title: "Convertir archivos PDF en una aplicación de Qt Widgets"
linktitle: "Convertir PDF en Qt"
type: docs
weight: 10
url: /es/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/
description: "Utilizar Qt Widgets para la interfaz del convertidor y Aspose.PDF for C++ para guardar PDFs como DOCX, XLSX o PDF/A-2b."
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Construir un conversor PDF con Qt para DOCX, XLSX y PDF/A-2b"
Abstract: "Construir un cuadro de diálogo Qt Widgets que valide una ruta PDF y guarde el archivo convertido junto al original. Verifique la salida y revise el registro de conversión si falla la conversión de PDF/A-2b."
---

El ejemplo `pdf-cpp-qt-converter` demuestra cómo utilizar Qt y Aspose.PDF for C++ en una misma aplicación con acoplamiento mínimo. Qt Widgets proporciona la interfaz de escritorio para seleccionar un PDF, elegir un formato de salida e informar el resultado. Aspose.PDF abre el PDF seleccionado, lo convierte a DOCX, XLSX o PDF/A-2b y guarda el resultado junto al archivo fuente.

El controlador del botón conecta ambas partes. Lee la ruta y el formato seleccionados desde los controles de Qt y luego utiliza las API de Aspose.PDF para procesar el documento.

## 1. Compilar el conversor

Usa Qt 5 o Qt 6 con Widgets y los [requisitos comunes de compilación](/pdf/es/cpp/work-with-pdf-documents-in-qt/#before-you-begin).

### Configurar el destino de Qt

En `CMakeLists.txt`, requiera CMake 3.16 y C++17. Habilite `CMAKE_AUTOUIC` para que CMake genere `ui_dialog.h` a partir de `dialog.ui`, y habilite `CMAKE_AUTOMOC` para que genere código de meta‑objeto para la declaración `Q_OBJECT` en `dialog.h`. El ejemplo también habilita `CMAKE_AUTORCC` para archivos de recursos de Qt. [Integración de Qt con CMake](https://cmake.org/cmake/help/v3.28/manual/cmake-qt.7.html)

La primera llamada `find_package()` selecciona Qt 6 o Qt 5 y establece `QT_VERSION_MAJOR`. La segunda carga Widgets para esa versión. Construya `SimplePdfConverter` a partir de `main.cpp`, `dialog.cpp`, `dialog.h` y `dialog.ui`, luego vincúlelo con `Qt${QT_VERSION_MAJOR}::Widgets`. En Linux de escritorio, el ejemplo usa `qt_add_executable()` para Qt 6 y `add_executable()` para Qt 5. Para Qt 6, `MANUAL_FINALIZATION` difiere la finalización hasta la llamada `qt_finalize_executable()` al final del archivo. [Creación y finalización del destino de Qt](https://doc.qt.io/qt-6/qt-add-executable.html)

### Añadir el SDK de Aspose.PDF

Después de crear el objetivo, establezca las rutas de encabezados y bibliotecas relativas al directorio del proyecto de ejemplo. El SDK Linux x86-64 incluido tiene dos bibliotecas compartidas. Vincule la biblioteca Aspose.PDF y el tiempo de ejecución de CodePorting, y añada ambos directorios de encabezados para que inclusiones como `<Aspose.PDF.Cpp/Document.h>` y `<system/exception.h>` se resuelvan.

```cmake
set(ASPOSE_PDF_INCLUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/include")
set(ASPOSE_PDF_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so")
set(ASPOSE_PDF_TRANSLATOR_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so")
```

El ejemplo verifica `Document.h` y ambas bibliotecas en tiempo de configuración y se detiene con un error indicando el archivo o directorio faltante. Luego agrega las rutas de inclusión, vincula las bibliotecas y establece `BUILD_RPATH` al directorio `lib/` del ejemplo para que el ejecutable en el árbol de compilación pueda encontrar las bibliotecas incluidas en tiempo de ejecución.

```cmake
target_include_directories(SimplePdfConverter PRIVATE
    "${ASPOSE_PDF_INCLUDE_DIR}"
    "${ASPOSE_PDF_INCLUDE_DIR}/asposecpplib"
)

target_link_libraries(SimplePdfConverter PRIVATE
    "${ASPOSE_PDF_LIBRARY}"
    "${ASPOSE_PDF_TRANSLATOR_LIBRARY}"
)

set_target_properties(SimplePdfConverter PROPERTIES
    BUILD_RPATH "${CMAKE_CURRENT_SOURCE_DIR}/lib"
)
```

Abra una terminal en la raíz del proyecto de ejemplo y ejecute la compilación.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. Configurar el cuadro de diálogo del conversor

En `main.cpp`, crea un `QApplication`, muestra el `Dialog` y comienza el bucle de eventos. En Qt Designer, abre `dialog.ui` para ver la ventana **Simple PDF Converter**. Un campo de estado de solo lectura se encuentra en la parte superior, con el campo editable **Path** debajo. **Browse** está debajo del campo de ruta a la derecha. Las tres opciones de formato están apiladas a la izquierda, con **Convert** debajo de ellas.

| Control | Nombre del objeto de Qt Designer | Propósito |
| --- | --- | --- |
| Campo de estado de solo lectura | `lineEdit_2` | Muestra si la entrada está lista, la ruta guardada o un error. |
| campo **Path** | `lineEdit` | Acepta una ruta escrita o la ruta seleccionada a través de **Browse**. |
| botón **Browse** | `pushButton` | Abre el selector de archivos PDF. |
| **to DOCX**, **to XLSX**, **to PDF/A** | `radioButton`, `radioButton_2`, `radioButton_3` | Selecciona el formato de salida. DOCX se selecciona cuando se abre la ventana. |
| botón **Convert** | `pushButton_2` | Inicia la conversión. El botón está deshabilitado al iniciar. |

El constructor llama a `ui->setupUi(this)` para crear los widgets. Qt conecta automáticamente la señal `clicked` de cada botón al slot privado correspondiente en `dialog.h` usando `on_<object_name>_<signal_name>()`. Mantenga los nombres de los objetos y slots sincronizados si renombra un botón en Qt Designer. [Conexiones automáticas de slots de Qt](https://doc.qt.io/qt-6/qmetaobject.html#connectSlotsByName)

### Gestionar el clic en Browse

`on_pushButton_clicked()` abre **Select a PDF file** en el directorio home del usuario con un filtro `*.pdf`. Cuando el usuario elige un archivo, el manejador copia su ruta en `lineEdit`. Cancelar devuelve una ruta vacía, por lo que se conserva el valor existente del campo.

```cpp
void Dialog::on_pushButton_clicked()
{
    QString filePath = QFileDialog::getOpenFileName(
        this,
        tr("Select a PDF file"),
        QDir::homePath(),
        tr("PDF files (*.pdf)")
        );
    if (!filePath.isEmpty()) {
        ui->lineEdit->setText(filePath);
    }
}
```

Ya sea que el usuario escriba una ruta o la seleccione mediante **Browse**, cambiar el campo activa `validateInputFile()` a través de su señal `textChanged`. La validación recorta la ruta, verifica que corresponda a un archivo existente y compara la extensión con `pdf` sin importar mayúsculas o minúsculas. El cuadro de diálogo actualiza el estado y habilita **Convert** solo después de que estas comprobaciones pasen.

## 3. Convertir y guardar el PDF seleccionado

### Validar la entrada y elegir una ruta de salida

1. En `Dialog::on_pushButton_2_clicked()`, lea y recorte la ruta actual nuevamente. Verifique si la ruta está vacía, si falta el archivo o si el sufijo es distinto de `.pdf`. Esto detecta cambios como que un archivo haya sido movido después de que el diálogo habilitó **Convert**. En caso de falla, escriba la razón en `lineEdit_2` y retorne.
2. Lea el botón de opción marcado y seleccione la extensión `docx`, `xlsx` o `pdf`. Si no se selecciona ninguna opción, muestre un error y retorne.
3. Utilice `QFileInfo::completeBaseName()` y el directorio de origen para construir `<base>_convert.<extension>`. Por ejemplo, al elegir **to PDF/A** para `report.v2.pdf` se produce `report.v2_convert.pdf` junto a la entrada.

```cpp
const QString outputPath = sourceInfo.dir().filePath(
    QStringLiteral("%1_convert.%2").arg(sourceInfo.completeBaseName(), outputExtension));
```

### Ejecutar la conversión seleccionada

Una vez que el controlador de Qt tenga la ruta de entrada, la ruta de salida y el formato, cargue el archivo de origen en un objeto `Document` de Aspose.PDF dentro del bloque `try`. El auxiliar `toSystemString()` convierte rutas de Qt a cadenas de Aspose utilizando UTF-8. Para DOCX o XLSX, pase las opciones de guardado correspondientes a `Document::Save()`. Para PDF/A-2b, llame a `Document::Convert()` antes de guardar.

```cpp
auto document = System::MakeObject<Aspose::Pdf::Document>(toSystemString(sourcePath));

if (ui->radioButton->isChecked()) {
    auto options = System::MakeObject<Aspose::Pdf::DocSaveOptions>();
    options->set_Format(Aspose::Pdf::DocSaveOptions::DocFormat::DocX);
    document->Save(toSystemString(outputPath), options);
} else if (ui->radioButton_2->isChecked()) {
    auto options = System::MakeObject<Aspose::Pdf::ExcelSaveOptions>();
    options->set_Format(Aspose::Pdf::ExcelSaveOptions::ExcelFormat::XLSX);
    document->Save(toSystemString(outputPath), options);
} else {
    const QString logPath = outputPath + QStringLiteral(".log.xml");
    const bool converted = document->Convert(
        toSystemString(logPath),
        Aspose::Pdf::PdfFormat::PDF_A_2B,
        Aspose::Pdf::ConvertErrorAction::Delete);
    if (!converted) {
        ui->lineEdit_2->setText(tr("Error: PDF/A conversion failed. See %1").arg(logPath));
        return;
    }

    document->Save(toSystemString(outputPath));
}
```

Para PDF/A, `ConvertErrorAction::Delete` permite que el SDK elimine contenido que no se puede convertir. El registro de conversión se escribe en `<output>.log.xml`. Si `Convert()` devuelve `false`, el controlador muestra la ruta del registro y retorna antes de guardar el PDF.

Si la carga, conversión o guardado lanza un Aspose.PDF o una excepción estándar de C++, el controlador muestra el mensaje de la excepción en el campo de estado y retorna. Después de un guardado exitoso, muestra `Success:` seguido de la ruta de salida.

## 4. Ejecutar y comprobar los resultados

```bash
./build/SimplePdfConverter
```

1. Haz clic en **Browse** y selecciona un PDF en un directorio con permisos de escritura, como `report.pdf`.
2. Selecciona **to DOCX**, luego haz clic en **Convert**. Verifica el campo de estado y abre `report_convert.docx`.
3. Repite con **to XLSX** y **to PDF/A**. Busca `report_convert.xlsx`, `report_convert.pdf`, y el registro de conversión PDF/A `report_convert.pdf.log.xml`.

[Volver a la guía de PDF en Qt](/pdf/es/cpp/work-with-pdf-documents-in-qt/)
