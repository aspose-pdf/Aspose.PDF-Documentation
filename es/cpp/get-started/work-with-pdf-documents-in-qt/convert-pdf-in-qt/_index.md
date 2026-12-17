---
title: "Convertir archivos PDF en una aplicación de Qt Widgets"
linktitle: "Convertir PDFs en Qt"
type: docs
weight: 10
url: /es/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/
description: "Utilizar Qt Widgets para la interfaz del convertidor y Aspose.PDF for C++ para guardar PDFs como DOCX, XLSX o PDF/A-2b."
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
---

El ejemplo `pdf-cpp-qt-converter` demuestra cómo utilizar Qt y Aspose.PDF for C++ en una misma aplicación con acoplamiento mínimo. Qt Widgets proporciona la interfaz de escritorio para seleccionar un PDF, elegir un formato de salida e informar el resultado. Aspose.PDF abre el PDF seleccionado, lo convierte a DOCX, XLSX o PDF/A-2b y guarda el resultado junto al archivo fuente.

El controlador del botón conecta ambas partes. Lee la ruta y el formato seleccionados desde los controles de Qt y luego utiliza las API de Aspose.PDF para procesar el documento.

## 1. Compilar el convertidor

Utilice Qt 5 o Qt 6 con Widgets y [Requisitos de compilación comunes](/pdf/es/cpp/work-with-pdf-documents-in-qt/#before-you-begin).

### Configurar el objetivo de Qt

En `CMakeLists.txt`, requiera CMake 3.16 y C++17. Habilite `CMAKE_AUTOUIC` para que CMake genere `ui_dialog.h` a partir de `dialog.ui`, y habilite `CMAKE_AUTOMOC` para que genere código de objeto meta para la declaración `Q_OBJECT` en `dialog.h`. El ejemplo también habilita `CMAKE_AUTORCC` para los archivos de recursos Qt. [CMake Qt integration](https://cmake.org/cmake/help/v3.28/manual/cmake-qt.7.html)

La primera llamada a `find_package()` selecciona Qt 6 o Qt 5 y establece `QT_VERSION_MAJOR`. La segunda carga Widgets para esa versión. Construya `SimplePdfConverter` a partir de `main.cpp`, `dialog.cpp`, `dialog.h` y `dialog.ui`, y luego enlácelo a `Qt${QT_VERSION_MAJOR}::Widgets`. En Linux de escritorio, el ejemplo utiliza `qt_add_executable()` para Qt 6 y `add_executable()` para Qt 5. Para Qt 6, `MANUAL_FINALIZATION` pospone la finalización hasta la llamada `qt_finalize_executable()` al final del archivo. [Qt target creation and finalization](https://doc.qt.io/qt-6/qt-add-executable.html)

### Agregar el SDK de Aspose.PDF

Después de crear el destino, establezca las rutas de encabezado y biblioteca relativas al directorio del proyecto de ejemplo. El SDK Linux x86-64 incluido tiene dos bibliotecas compartidas. Enlace la biblioteca Aspose.PDF y el tiempo de ejecución CodePorting, y agregue ambos directorios de encabezado para que las directivas de inclusión como `<Aspose.PDF.Cpp/Document.h>` y `<system/exception.h>` se resuelvan correctamente.

~~~cmake
set(ASPOSE_PDF_INCLUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/include")
set(ASPOSE_PDF_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so")
set(ASPOSE_PDF_TRANSLATOR_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so")
~~~

El ejemplo verifica `Document.h` y ambas bibliotecas en tiempo de configuración y se detiene con un error indicando el archivo o directorio faltante. Luego agrega las rutas de inclusión, enlaza las bibliotecas y establece `BUILD_RPATH` al directorio `lib/` del ejemplo para que el ejecutable en el árbol de compilación pueda encontrar las bibliotecas empaquetadas en tiempo de ejecución.

~~~cmake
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
~~~

Abra una terminal en la raíz del proyecto de ejemplo y ejecute la compilación.

~~~bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
~~~

## 2. Configurar el cuadro de diálogo del conversor

En `main.cpp`, cree un `QApplication`, muestre el `Dialog` y inicie el bucle de eventos. En Qt Designer, abra `dialog.ui` para ver la ventana **Simple PDF Converter**. En la parte superior se encuentra un campo de estado de solo lectura, seguido por el campo editable **Path** debajo. **Browse** se ubica a la derecha, debajo del campo de ruta. Las tres opciones de formato están apiladas a la izquierda, con **Convert** debajo de ellas.

| Controlar | Nombre del objeto Qt Designer | Propósito |
| --- | --- | --- |
| Campo de estado de solo lectura | `lineEdit_2` | Muestra si la entrada está lista, la ruta guardada o un error. |
| campo **Path** | `lineEdit` | Acepta una ruta tipada o la ruta seleccionada a través de **Browse**. |
| **Browse** botón | `pushButton` | Abre el PDF selector de archivos. |
| **to DOCX**, **to XLSX**, **to PDF/A** | `radioButton`, `radioButton_2`, `radioButton_3` | Selecciona el formato de salida. DOCX se selecciona cuando se abre la ventana. |
| Botón **Convert** | `pushButton_2` | Inicia la conversión. El botón se deshabilita al inicio. |

El constructor llama a `ui->setupUi(this)` para crear los widgets. Qt conecta automáticamente cada señal `clicked` del botón con la ranura privada correspondiente en `dialog.h` utilizando `on_<object_name>_<signal_name>()`. Mantenga los nombres del objeto y la ranura sincronizados si cambia el nombre de un botón en Qt Designer. [Qt automatic slot connections](https://doc.qt.io/qt-6/qmetaobject.html#connectSlotsByName)

### Gestionar el clic en Browse

`on_pushButton_clicked()` abre **Select a PDF file** en el directorio de inicio del usuario con un filtro `*.pdf`. Cuando el usuario elige un archivo, el controlador copia su ruta en `lineEdit`. Si se cancela, se devuelve una ruta vacía, por lo que se conserva el valor existente del campo.

~~~cpp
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
~~~

Ya sea que el usuario escriba una ruta o la seleccione mediante **Browse**, al cambiar el campo se activa `validateInputFile()` a través de su señal `textChanged`. La validación recorta la ruta, verifica que identifique un archivo existente y compara el sufijo con `pdf` sin distinción entre mayúsculas y minúsculas. El diálogo actualiza el estado y habilita **Convert** únicamente después de que superen estas comprobaciones.

## 3. Convertir y guardar el PDF seleccionado

### Validar la entrada y elegir una ruta de salida

1. En `Dialog::on_pushButton_2_clicked()`, vuelva a leer la ruta actual y quite los espacios de los extremos. Compruebe si la ruta está vacía, si falta el archivo o si el sufijo no es `.pdf`. Esto detecta cambios como un archivo trasladado después de que el cuadro de diálogo habilitó **Convert**. En caso de error, escriba el motivo en `lineEdit_2` y salga del controlador.
2. Lea el botón de opción seleccionado y elija la extensión `docx`, `xlsx` o `pdf`. Si no se ha seleccionado ninguna opción, muestre un error y salga del controlador.
3. Utilice `QFileInfo::completeBaseName()` y el directorio de origen para generar `<base>_convert.<extension>`. Por ejemplo, elegir **to PDF/A** para `report.v2.pdf` produce `report.v2_convert.pdf` junto con la entrada.

~~~cpp
const QString outputPath = sourceInfo.dir().filePath(
    QStringLiteral("%1_convert.%2").arg(sourceInfo.completeBaseName(), outputExtension));
~~~

### Ejecutar la conversión seleccionada

Una vez que el controlador de Qt tenga la ruta de entrada, la ruta de salida y el formato, cargue el archivo de origen en un objeto `Document` de Aspose.PDF dentro del bloque `try`. El auxiliar `toSystemString()` convierte rutas de Qt a cadenas de Aspose utilizando UTF-8. Para DOCX o XLSX, pase las opciones de guardado correspondientes a `Document::Save()`. Para PDF/A-2b, llame a `Document::Convert()` antes de guardar.

~~~cpp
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
~~~

Para PDF/A, `ConvertErrorAction::Delete` permite que el SDK elimine contenido que no puede convertirse. El registro de conversión se escribe en `<output>.log.xml`. Si `Convert()` devuelve `false`, el controlador muestra la ruta del registro y devuelve el control antes de guardar el PDF.

Si la carga, conversión o guardado generan una Aspose.PDF o una excepción estándar de C++, el controlador muestra el mensaje de la excepción en el campo de estado y devuelve el control. Después de un guardado correcto, muestra `Success:` seguido de la ruta de salida.

## 4. Ejecutar y verificar los resultados

~~~bash
./build/SimplePdfConverter
~~~

1. Haga clic en **Browse** y seleccione un PDF en un directorio escribible, como `report.pdf`.
2. Seleccione **to DOCX** y, a continuación, haga clic en **Convert**. Compruebe el campo de estado y abra `report_convert.docx`.
3. Repita con **to XLSX** y **to PDF/A**. Verifique `report_convert.xlsx`, `report_convert.pdf` y el registro de conversión de PDF/A `report_convert.pdf.log.xml`.

[Volver a Trabajar con documentos PDF en Qt](/pdf/es/cpp/work-with-pdf-documents-in-qt/)
