---
title: "Afficher un PDF généré dans une application Qt Widgets"
linktitle: "Afficher des PDF dans Qt"
type: docs
weight: 30
url: /fr/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/
description: Créer un tableau PDF à partir de données CSV avec Aspose.PDF for C++, puis charger et afficher le PDF enregistré avec Qt.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Créer une table PDF à partir d'un CSV et la prévisualiser dans Qt"
Abstract: "Lire les lignes CSV et générer un tableau PDF avec un en‑tête répété en C++. Charger le fichier enregistré dans QPdfDocument et l'afficher dans QPdfView."
---

L'exemple `pdf-cpp-qt-viewer` passe un PDF depuis Aspose.PDF for C++ à Qt. Aspose.PDF crée une table à partir de données CSV et l'enregistre en tant que PDF. Qt charge le fichier enregistré avec `QPdfDocument` et l'affiche avec `QPdfView` dans la même fenêtre où l'utilisateur a sélectionné le CSV.

## 1. Compiler la visionneuse

Utilisez Qt 6 avec Widgets, Pdf et PdfWidgets et les [prérequis communs de compilation](/pdf/fr/cpp/work-with-pdf-documents-in-qt/#before-you-begin).

### Configurer la cible Qt

Dans `CMakeLists.txt`, exigez CMake 3.16 et C++17. Trouvez les modules Qt 6 utilisés par le visualiseur. Widgets fournit la fenêtre principale, le bouton et le sélecteur de fichiers. Pdf fournit `QPdfDocument`, qui charge le PDF enregistré. PdfWidgets fournit `QPdfView`, qui l'affiche.

Appelez `qt_standard_project_setup()` avant de créer l'exécutable. Cela active `AUTOMOC` pour le code méta-objet de Qt's et `AUTOUIC` pour générer `ui_mainwindow.h` à partir du formulaire Designer. Incluez le point d'entrée de l'application, l'implémentation de la fenêtre, l'en-tête et le formulaire dans la cible. [Configuration du projet Qt](https://doc.qt.io/qt-6/qt-standard-project-setup.html)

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

### Ajouter le SDK Aspose.PDF

Ajoutez `include/` pour les en-têtes Aspose.PDF et `include/asposecpplib/` pour les en-têtes d'exécution CodePorting. Liez l'exécutable aux trois modules Qt et aux deux bibliothèques partagées Linux x86-64 empaquetées. Dans le bloc des propriétés de la cible, `BUILD_RPATH` pointe vers `${CMAKE_SOURCE_DIR}/lib` afin que l'exécutable puisse trouver ces bibliothèques lorsqu'il est exécuté depuis l'arborescence de construction.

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

À partir de la racine du projet d'exemple, configurez et construisez l'exécutable.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. Configurer la fenêtre de la visionneuse

Ouvrez `mainwindow.ui` dans Qt Designer pour voir la fenêtre **Simple PDF Viewer**. Le widget central empile le bouton **Create PDF from CSV...** (`createPdfFromCsvButton`) au-dessus de la zone d'aperçu (`pdfViewerContainer`). L'aperçu commence vide. Une barre d'état en bas indique le chemin du fichier enregistré ou une erreur.

Dans `mainwindow.cpp`, le constructeur crée un `QPdfDocument` et un `QPdfView`, puis appelle `ui->setupUi(this)` pour créer les widgets à partir du formulaire. Il place la vue dans le conteneur d'aperçu sans marges supplémentaires, attache le document, active le défilement entre les pages, et ajuste chaque page à la vue. L'appel final `connect()` connecte le signal `clicked` du bouton à `onCreatePdfFromCsvClicked()`. [Référence de QPdfView dans Qt](https://doc.qt.io/qt-6/qpdfview.html)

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

## 3. Charger les lignes du fichier CSV et créer le tableau PDF

Lorsque l'utilisateur clique sur **Create PDF from CSV...**, `onCreatePdfFromCsvClicked()` ouvre le sélecteur **Select CSV file** avec les filtres **CSV files** et **All files**. Si l'utilisateur annule, le gestionnaire retourne avant de lire ou d'écrire un fichier.

1. Appelez `LoadCsvRows()` avec le chemin sélectionné. Il lit une ligne à la fois, suit la ligne la plus longue et remplit les lignes plus courtes avec des cellules vides. Utilisez le CSV UTF-8 avec un enregistrement par ligne. L'analyseur gère les virgules entre guillemets et les guillemets doublés au sein d'un champ.
2. Si le CSV ne peut pas être ouvert ou est vide, affichez **CSV error** et retournez. L'assistant `showError()` de l'échantillon affiche les détails à la fois dans la barre d'état et dans une boîte de dialogue.
3. Utilisez `QFileInfo` pour construire le chemin PDF dans le répertoire du CSV. `completeBaseName()` préserve les points dans le nom, ainsi `schedule.v2.csv` devient `schedule.v2.pdf`.
4. Passez les lignes analysées, le nombre de colonnes et le chemin de sortie à `CreatePdfWithTable()`. Si la génération ou l'enregistrement échoue, affichez **PDF creation error** et retournez avant de tenter de charger le fichier.

```cpp
const QFileInfo csvFileInfo(csvPath);
const QString pdfPath =
    csvFileInfo.absolutePath() + QLatin1Char('/') + csvFileInfo.completeBaseName() + QStringLiteral(".pdf");

if (!CreatePdfWithTable(rows, columnCount, pdfPath, &errorMessage)) {
    showError(tr("PDF creation error"), errorMessage);
    return;
}
```

Dans `CreatePdfWithTable()`, créez un document, ajoutez une page et remplissez un tableau à partir des lignes analysées. L'exemple applique des bordures et un remplissage des cellules, puis colore la première ligne et la répète sur les pages suivantes. Il ajoute le tableau aux paragraphes de la page et enregistre le document via Aspose.PDF.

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

## 4. Charger le PDF enregistré

Après que `CreatePdfWithTable()` réussisse, le gestionnaire de clic transmet le chemin enregistré à `QPdfDocument::load()`. La vue attachée affiche le document une fois chargé, et la barre d’état montre le chemin de sortie pendant dix secondes. Si le chargement échoue, le gestionnaire affiche **PDF viewer error** et signale le chemin du PDF déjà enregistré. [Référence de QPdfDocument dans Qt](https://doc.qt.io/qt-6/qpdfdocument.html)

```cpp
const QPdfDocument::Error loadError = m_pdfDocument->load(pdfPath);
if (loadError != QPdfDocument::Error::None) {
    showError(tr("PDF viewer error"), tr("The PDF was created, but the viewer could not open it."));
    statusBar()->showMessage(tr("Created PDF at %1").arg(pdfPath), 10000);
    return;
}

statusBar()->showMessage(tr("Created and loaded PDF: %1").arg(pdfPath), 10000);
```

## 5. Exécuter et vérifier les résultats

```bash
./build/SimplePdfViewer
```

1. Cliquez sur **Create PDF from CSV...** et sélectionnez `sample_data/schedule.csv`. Utilisez une copie modifiable si le dossier d'exemple est en lecture seule.
2. Vérifiez que `schedule.pdf` apparaît à côté du CSV et que le tableau est visible dans la fenêtre.
3. Essayez un CSV suffisamment long pour s'étendre sur plusieurs pages. Faites défiler vers le bas et confirmez que la première ligne se répète en tant qu'en-tête du tableau.

[Retour au guide des PDF dans Qt](/pdf/fr/cpp/work-with-pdf-documents-in-qt/)
