---
title: Mostrar un PDF generado en una aplicación Qt Widgets
linktitle: Mostrar PDFs en Qt
type: docs
weight: 30
url: /es/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/
description: Crear una tabla PDF a partir de datos CSV con Aspose.PDF for C++, luego cargar y mostrar el PDF guardado con Qt.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
---

El ejemplo `pdf-cpp-qt-viewer` pasa un PDF de Aspose.PDF for C++ a Qt. Aspose.PDF crea una tabla a partir de datos CSV y lo guarda como PDF. Qt carga el archivo guardado con `QPdfDocument` y lo muestra con `QPdfView` en la misma ventana donde el usuario seleccionó el CSV.

## 1. Construir el visor

Utilice Qt 6 con Widgets, Pdf y PdfWidgets y los [Requisitos de compilación comunes](/pdf/es/cpp/work-with-pdf-documents-in-qt/#before-you-begin).

### Configurar el objetivo de Qt

En `CMakeLists.txt`, se requiere CMake 3.16 y C++17. Encuentre los módulos Qt 6 que usa el visor. Widgets proporciona la ventana principal, el botón y el selector de archivos. Pdf proporciona `QPdfDocument`, que carga el PDF guardado. PdfWidgets proporciona `QPdfView`, que lo muestra.

Llama a `qt_standard_project_setup()` antes de crear el ejecutable. Esto habilita `AUTOMOC` para el código meta‑objeto de Qt y `AUTOUIC` para generar `ui_mainwindow.h` del formulario Designer. Incluye el punto de entrada de la aplicación, la implementación de la ventana, el encabezado y el formulario en el destino. [Referencia de configuración del proyecto Qt](https://doc.qt.io/qt-6/qt-standard-project-setup.html)

~~~cmake
find_package(Qt6 REQUIRED COMPONENTS Widgets Pdf PdfWidgets)

qt_standard_project_setup()

qt_add_executable(SimplePdfViewer
    main.cpp
    mainwindow.cpp
    mainwindow.h
    mainwindow.ui
)
~~~

### Agregar el SDK de Aspose.PDF

Agregue `include/` para los encabezados Aspose.PDF y `include/asposecpplib/` para los encabezados del tiempo de ejecución de CodePorting. Enlace el ejecutable a los tres módulos Qt y a ambas bibliotecas compartidas Linux x86-64 empaquetadas. En el bloque de propiedades del objetivo, `BUILD_RPATH` apunta a `${CMAKE_SOURCE_DIR}/lib` para que el ejecutable pueda encontrar esas bibliotecas cuando lo ejecute desde el árbol de compilación.

~~~cmake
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
~~~

Desde la raíz del proyecto de ejemplo, configura y compila el ejecutable.

~~~bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
~~~

## 2. Configurar la ventana del visor

Abrir `mainwindow.ui` en Qt Designer para ver la ventana **Simple PDF Viewer**. El widget central apila el botón **Create PDF from CSV...** (`createPdfFromCsvButton`) sobre el área de vista previa (`pdfViewerContainer`). La vista previa comienza vacía. Una barra de estado en la parte inferior muestra la ruta del archivo guardado o un error.

En `mainwindow.cpp`, el constructor crea un `QPdfDocument` y un `QPdfView`, luego llama a `ui->setupUi(this)` para crear los widgets desde el formulario. Coloca la vista en el contenedor de vista previa sin márgenes adicionales, adjunta el documento, habilita el desplazamiento entre páginas y ajusta cada página a la vista. La llamada final `connect()` conecta la señal `clicked` del botón a `onCreatePdfFromCsvClicked()`. [Qt QPdfView reference](https://doc.qt.io/qt-6/qpdfview.html)

~~~cpp
auto *viewerLayout = new QVBoxLayout(ui->pdfViewerContainer);
viewerLayout->setContentsMargins(0, 0, 0, 0);
viewerLayout->addWidget(m_pdfView);

m_pdfView->setDocument(m_pdfDocument);
m_pdfView->setPageMode(QPdfView::PageMode::MultiPage);
m_pdfView->setZoomMode(QPdfView::ZoomMode::FitInView);

connect(ui->createPdfFromCsvButton, &QPushButton::clicked,
        this, &MainWindow::onCreatePdfFromCsvClicked);
~~~

## 3. Cargar filas CSV y crear la tabla PDF

Cuando el usuario hace clic en **Create PDF from CSV...**, `onCreatePdfFromCsvClicked()` abre el **Select CSV file** selector con filtros **CSV files** y **All files**. Si el usuario cancela, el controlador devuelve antes de leer o escribir un archivo.

1. Llame a `LoadCsvRows()` con la ruta seleccionada. Lee una línea a la vez, rastrea la fila más larga y rellena las filas más cortas con celdas vacías. Use CSV UTF-8 con un registro por línea. El analizador gestiona comas entre comillas y comillas dobles dentro de un campo.
2. Si el CSV no se puede abrir o está vacío, muestre **CSV error** y retorne. El helper `showError()` de la muestra muestra los detalles tanto en la barra de estado como en un cuadro de mensaje.
3. Utilice `QFileInfo` para construir la ruta del PDF en el directorio del CSV. `completeBaseName()` conserva los puntos en el nombre, por lo que `schedule.v2.csv` se convierte en `schedule.v2.pdf`.
4. Pase las filas analizadas, el recuento de columnas y la ruta de salida a `CreatePdfWithTable()`. Si la generación o el guardado falla, muestre **PDF creation error** y retorne antes de intentar cargar el archivo.

~~~cpp
const QFileInfo csvFileInfo(csvPath);
const QString pdfPath =
    csvFileInfo.absolutePath() + QLatin1Char('/') + csvFileInfo.completeBaseName() + QStringLiteral(".pdf");

if (!CreatePdfWithTable(rows, columnCount, pdfPath, &errorMessage)) {
    showError(tr("PDF creation error"), errorMessage);
    return;
}
~~~

En `CreatePdfWithTable()`, crea un documento, agrega una página y rellena una tabla con las filas analizadas. El ejemplo aplica bordes y relleno de celdas, luego sombrea la primera fila y la repite en las páginas siguientes. Añade la tabla a los párrafos de la página y guarda el documento mediante Aspose.PDF.

~~~cpp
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
~~~

## 4. Cargar el PDF guardado

Después de que `CreatePdfWithTable()` tenga éxito, el controlador de clic pasa la ruta guardada a `QPdfDocument::load()`. La vista adjunta muestra el documento una vez que se carga, y la barra de estado muestra la ruta de salida durante diez segundos. Si la carga falla, el controlador muestra **PDF viewer error** y reporta la ruta del PDF que ya se había guardado. [Qt QPdfDocument reference](https://doc.qt.io/qt-6/qpdfdocument.html)

~~~cpp
const QPdfDocument::Error loadError = m_pdfDocument->load(pdfPath);
if (loadError != QPdfDocument::Error::None) {
    showError(tr("PDF viewer error"), tr("The PDF was created, but the viewer could not open it."));
    statusBar()->showMessage(tr("Created PDF at %1").arg(pdfPath), 10000);
    return;
}

statusBar()->showMessage(tr("Created and loaded PDF: %1").arg(pdfPath), 10000);
~~~

## 5. Ejecutar y comprobar el resultado

~~~bash
./build/SimplePdfViewer
~~~

1. Haga clic en **Create PDF from CSV...** y seleccione `sample_data/schedule.csv`. Use una copia con permisos de escritura si la carpeta de ejemplo es de solo lectura.
2. Verifique que `schedule.pdf` aparezca junto al CSV y que la tabla sea visible en la ventana.
3. Pruebe un CSV lo suficientemente largo como para abarcar varias páginas. Desplácese hacia abajo y confirme que la primera fila se repite como encabezado de la tabla.

[Vuelve al trabajo con documentos PDF en Qt](/pdf/es/cpp/work-with-pdf-documents-in-qt/)
