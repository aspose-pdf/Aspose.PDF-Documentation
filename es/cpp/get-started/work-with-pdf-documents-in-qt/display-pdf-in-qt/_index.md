---
title: "Mostrar un PDF generado en una aplicación de Qt Widgets"
linktitle: "Mostrar PDF en Qt"
type: docs
weight: 30
url: /es/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/
description: Crear una tabla PDF a partir de datos CSV con Aspose.PDF for C++, luego cargar y mostrar el PDF guardado con Qt.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Crear una tabla PDF a partir de CSV y previsualizarla en Qt"
Abstract: "Leer filas CSV y generar una tabla PDF con encabezado repetido en C++. Cargar el archivo guardado en QPdfDocument y mostrarlo en QPdfView."
---

El ejemplo `pdf-cpp-qt-viewer` pasa un PDF de Aspose.PDF for C++ a Qt. Aspose.PDF crea una tabla a partir de datos CSV y lo guarda como PDF. Qt carga el archivo guardado con `QPdfDocument` y lo muestra con `QPdfView` en la misma ventana donde el usuario seleccionó el CSV.

## 1. Compilar el visor

Utilice Qt 6 con Widgets, Pdf y PdfWidgets y los [requisitos comunes de compilación](/pdf/es/cpp/work-with-pdf-documents-in-qt/#before-you-begin).

### Configurar el destino de Qt

En `CMakeLists.txt`, requiere CMake 3.16 y C++17. Encuentre los módulos Qt 6 usados por el visor. Widgets proporciona la ventana principal, el botón y el selector de archivos. Pdf proporciona `QPdfDocument`, que carga el PDF guardado. PdfWidgets proporciona `QPdfView`, que lo muestra.

Llame a `qt_standard_project_setup()` antes de crear el ejecutable. Esto habilita `AUTOMOC` para el código de meta‑objeto de Qt y `AUTOUIC` para generar `ui_mainwindow.h` desde el formulario de Designer. Incluya el punto de entrada de la aplicación, la implementación de la ventana, el encabezado y el formulario en el objetivo. [Configuración del proyecto Qt](https://doc.qt.io/qt-6/qt-standard-project-setup.html)

```cmake
find_package(Qt6 REQUIRED COMPONENTS Widgets Pdf PdfWidgets)

qt_standard_project_setup()

qt_add_executable(SimplePdfViewer
    main.cpp
    mainwindow.cpp
    mainwindow.h
    mainwindow.ui
)
```

### Añadir el SDK de Aspose.PDF

Agregue `include/` para los encabezados Aspose.PDF y `include/asposecpplib/` para los encabezados del tiempo de ejecución de CodePorting. Enlace el ejecutable con los tres módulos Qt y ambas bibliotecas compartidas Linux x86-64 empaquetadas. En el bloque de propiedades del objetivo, `BUILD_RPATH` apunta a `${CMAKE_SOURCE_DIR}/lib` para que el ejecutable pueda encontrar esas bibliotecas cuando lo ejecute desde el árbol de compilación.

```cmake
target_include_directories(SimplePdfViewer PRIVATE
    ${CMAKE_SOURCE_DIR}/include
    ${CMAKE_SOURCE_DIR}/include/asposecpplib
)

target_link_libraries(SimplePdfViewer PRIVATE
    Qt${QT_VERSION_MAJOR}::Widgets
    Qt${QT_VERSION_MAJOR}::Pdf
    Qt${QT_VERSION_MAJOR}::PdfWidgets
    ${CMAKE_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so
    ${CMAKE_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so
)
```

Desde la raíz del proyecto de ejemplo, configure y compile el ejecutable.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. Configurar la ventana del visor

Abrir `mainwindow.ui` en Qt Designer para ver la ventana **Simple PDF Viewer**. El widget central apila el botón **Create PDF from CSV...** (`createPdfFromCsvButton`) encima del área de vista previa (`pdfViewerContainer`). La vista previa comienza en blanco. Una barra de estado en la parte inferior muestra la ruta del archivo guardado o un error.

En `mainwindow.cpp`, el constructor crea un `QPdfDocument` y un `QPdfView`, luego llama a `ui->setupUi(this)` para crear los widgets a partir del formulario. Coloca la vista en el contenedor de vista previa sin márgenes adicionales, adjunta el documento, habilita el desplazamiento entre páginas y ajusta cada página a la vista. La llamada final `connect()` conecta la señal `clicked` del botón a `onCreatePdfFromCsvClicked()`. [Referencia de QPdfView en Qt](https://doc.qt.io/qt-6/qpdfview.html)

```cpp
auto *viewerLayout = new QVBoxLayout(ui->pdfViewerContainer);
viewerLayout->setContentsMargins(0, 0, 0, 0);
viewerLayout->addWidget(m_pdfView);

m_pdfView->setDocument(m_pdfDocument);
m_pdfView->setPageMode(QPdfView::PageMode::MultiPage);
m_pdfView->setZoomMode(QPdfView::ZoomMode::FitInView);

connect(ui->createPdfFromCsvButton, &QPushButton::clicked,
        this, &MainWindow::onCreatePdfFromCsvClicked);
```

## 3. Cargar las filas del CSV y crear la tabla PDF

Cuando el usuario hace clic en **Create PDF from CSV...**, `onCreatePdfFromCsvClicked()` abre el selector **Select CSV file** con los filtros **CSV files** y **All files**. Si el usuario cancela, el manejador devuelve antes de leer o escribir un archivo.

1. Llame a `LoadCsvRows()` con la ruta seleccionada. Lee una línea a la vez, rastrea la fila más larga y rellena las filas más cortas con celdas vacías. Use CSV UTF-8 con un registro por línea. El analizador maneja comas entre comillas y comillas dobles dentro de un campo.
2. Si el CSV no se puede abrir o está vacío, muestre **CSV error** y regrese. El asistente `showError()` del ejemplo muestra los detalles tanto en la barra de estado como en un cuadro de mensaje.
3. Use `QFileInfo` para construir la ruta PDF en el directorio del CSV. `completeBaseName()` conserva los puntos en el nombre, de modo que `schedule.v2.csv` se convierte en `schedule.v2.pdf`.
4. Pase las filas analizadas, el recuento de columnas y la ruta de salida a `CreatePdfWithTable()`. Si la generación o el guardado falla, muestre **PDF creation error** y regrese antes de intentar cargar el archivo.

```cpp
const QFileInfo csvFileInfo(csvPath);
const QString pdfPath =
    csvFileInfo.absolutePath() + QLatin1Char('/') + csvFileInfo.completeBaseName() + QStringLiteral(".pdf");

if (!CreatePdfWithTable(rows, columnCount, pdfPath, &errorMessage)) {
    showError(tr("PDF creation error"), errorMessage);
    return;
}
```

En `CreatePdfWithTable()`, crea un documento, agrega una página y rellena una tabla con las filas analizadas. El ejemplo aplica bordes y relleno de celdas, luego sombrea la primera fila y la repite en páginas subsiguientes. Añade la tabla a los párrafos de la página y guarda el documento mediante Aspose.PDF.

```cpp
auto document = System::MakeObject<Aspose::Pdf::Document>();
auto page = document->get_Pages()->Add();
auto table = System::MakeObject<Aspose::Pdf::Table>();

table->set_ColumnAdjustment(Aspose::Pdf::ColumnAdjustment::AutoFitToWindow);
table->set_Border(System::MakeObject<Aspose::Pdf::BorderInfo>(
    Aspose::Pdf::BorderSide::All, 0.5f, Aspose::Pdf::Color::get_Gray()));
table->set_DefaultCellBorder(System::MakeObject<Aspose::Pdf::BorderInfo>(
    Aspose::Pdf::BorderSide::All, 0.5f, Aspose::Pdf::Color::get_LightGray()));
table->set_DefaultCellPadding(System::MakeObject<Aspose::Pdf::MarginInfo>(4.0, 4.0, 4.0, 4.0));
table->set_RepeatingRowsCount(1);

for (std::size_t rowIndex = 0; rowIndex < rows.size(); ++rowIndex) {
    const QStringList &rowValues = rows[rowIndex];
    auto row = table->get_Rows()->Add();

    if (rowIndex == 0) {
        row->set_BackgroundColor(Aspose::Pdf::Color::get_LightGray());
    }

    for (int columnIndex = 0; columnIndex < columnCount; ++columnIndex) {
        row->get_Cells()->Add(ToSystemString(rowValues.at(columnIndex)));
    }
}

page->get_Paragraphs()->Add(table);
document->Save(ToSystemString(pdfPath));
```

## 4. Cargar el PDF guardado

Después de que `CreatePdfWithTable()` tenga éxito, el controlador de clics pasa la ruta guardada a `QPdfDocument::load()`. La vista adjunta muestra el documento una vez que se carga, y la barra de estado muestra la ruta de salida durante diez segundos. Si la carga falla, el controlador muestra **PDF viewer error** y reporta la ruta del PDF que ya había sido guardada. [Referencia de QPdfDocument en Qt](https://doc.qt.io/qt-6/qpdfdocument.html)

```cpp
const QPdfDocument::Error loadError = m_pdfDocument->load(pdfPath);
if (loadError != QPdfDocument::Error::None) {
    showError(tr("PDF viewer error"), tr("The PDF was created, but the viewer could not open it."));
    statusBar()->showMessage(tr("Created PDF at %1").arg(pdfPath), 10000);
    return;
}

statusBar()->showMessage(tr("Created and loaded PDF: %1").arg(pdfPath), 10000);
```

## 5. Ejecutar y comprobar los resultados

```bash
./build/SimplePdfViewer
```

1. Haga clic en **Create PDF from CSV...** y seleccione `sample_data/schedule.csv`. Use una copia escribible si la carpeta de ejemplo es de solo lectura.
2. Compruebe que `schedule.pdf` aparezca junto al CSV y que la tabla sea visible en la ventana.
3. Pruebe un CSV lo suficientemente largo como para ocupar varias páginas. Desplácese hacia abajo y confirme que la primera fila se repite como encabezado de la tabla.

[Volver a la guía de PDF en Qt](/pdf/es/cpp/work-with-pdf-documents-in-qt/)
