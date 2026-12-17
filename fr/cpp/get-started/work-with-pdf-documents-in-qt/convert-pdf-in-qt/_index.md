---
title: "Convertir des fichiers PDF dans une application Qt Widgets"
linktitle: "Convertir des PDF dans Qt"
type: docs
weight: 10
url: /fr/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/
description: Utilisez Qt Widgets pour l'interface du convertisseur et Aspose.PDF for C++ pour enregistrer les PDF au format DOCX, XLSX ou PDF/A-2b.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Créer un convertisseur PDF avec Qt pour DOCX, XLSX et PDF/A-2b"
Abstract: "Créer une boîte de dialogue Qt Widgets qui valide un chemin PDF et enregistre le fichier converti à côté de l'original. Vérifiez la sortie et examinez le journal de conversion si la conversion PDF/A-2b échoue."
---

L'exemple `pdf-cpp-qt-converter` montre comment utiliser Qt et Aspose.PDF for C++ dans une même application avec un couplage minimal. Qt Widgets fournit l'interface de bureau pour sélectionner un PDF, choisir un format de sortie et afficher le résultat. Aspose.PDF ouvre le PDF sélectionné, le convertit en DOCX, XLSX ou PDF/A-2b, et enregistre le résultat à côté du fichier source.

Le gestionnaire du bouton connecte les deux parties. Il lit le chemin et le format sélectionnés à partir des contrôles Qt, puis utilise les API Aspose.PDF pour traiter le document.

## 1. Compiler le convertisseur

Utilisez Qt 5 ou Qt 6 avec Widgets et les [prérequis communs de compilation](/pdf/fr/cpp/work-with-pdf-documents-in-qt/#before-you-begin).

### Configurer la cible Qt

Dans `CMakeLists.txt`, requérez CMake 3.16 et C++17. Activez `CMAKE_AUTOUIC` afin que CMake génère `ui_dialog.h` à partir de `dialog.ui`, et activez `CMAKE_AUTOMOC` pour qu’il génère le code méta-objet de la déclaration `Q_OBJECT` dans `dialog.h`. L’exemple active également `CMAKE_AUTORCC` pour les fichiers de ressources Qt. [Intégration de Qt à CMake](https://cmake.org/cmake/help/v3.28/manual/cmake-qt.7.html)

Le premier appel `find_package()` sélectionne Qt 6 ou Qt 5 et définit `QT_VERSION_MAJOR`. Le second charge les Widgets pour cette version. Construisez `SimplePdfConverter` à partir de `main.cpp`, `dialog.cpp`, `dialog.h` et `dialog.ui`, puis liez‑le à `Qt${QT_VERSION_MAJOR}::Widgets`. Sur Linux de bureau, l’exemple utilise `qt_add_executable()` pour Qt 6 et `add_executable()` pour Qt 5. Pour Qt 6, `MANUAL_FINALIZATION` reporte la finalisation jusqu’à l’appel `qt_finalize_executable()` à la fin du fichier. [Création et finalisation de la cible Qt](https://doc.qt.io/qt-6/qt-add-executable.html)

### Ajouter le SDK Aspose.PDF

Après avoir créé la cible, définissez les chemins d’en-tête et de bibliothèque relatifs au répertoire du projet d’exemple. Le SDK Linux x86-64 fourni comprend deux bibliothèques partagées. Liez la bibliothèque Aspose.PDF et le runtime CodePorting, et ajoutez les deux répertoires d’en-têtes afin que des inclusions telles que `<Aspose.PDF.Cpp/Document.h>` et `<system/exception.h>` soient résolues.

```cmake
set(ASPOSE_PDF_INCLUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/include")
set(ASPOSE_PDF_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so")
set(ASPOSE_PDF_TRANSLATOR_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so")
```

L’exemple vérifie la présence de `Document.h` et des deux bibliothèques lors de la configuration et s’arrête avec une erreur indiquant le fichier ou répertoire manquant. Il ajoute ensuite les chemins d’inclusion, lie les bibliothèques et définit `BUILD_RPATH` sur le répertoire `lib/` de l’exemple afin que l’exécutable dans l’arbre de construction puisse trouver les bibliothèques fournies au moment de l’exécution.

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

Ouvrez un shell à la racine du projet d’exemple et lancez la construction.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. Configurer la boîte de dialogue du convertisseur

Dans `main.cpp`, créez un `QApplication`, affichez le `Dialog`, et démarrez la boucle d'événements. Dans Qt Designer, ouvrez `dialog.ui` pour voir la fenêtre **Simple PDF Converter**. Un champ d'état en lecture seule se trouve en haut, avec le champ **Path** éditable en dessous. **Browse** se trouve en dessous du champ de chemin à droite. Les trois options de format sont empilées à gauche, avec **Convert** en dessous.

| Contrôle | Nom d'objet Qt Designer | Objectif |
| --- | --- | --- |
| Champ d'état en lecture seule | `lineEdit_2` | Affiche si l'entrée est prête, le chemin enregistré ou une erreur. |
| champ **Path** | `lineEdit` | Accepte un chemin tapé ou le chemin sélectionné via **Browse**. |
| bouton **Browse** | `pushButton` | Ouvre le PDF sélecteur de fichiers. |
| **to DOCX**, **to XLSX**, **to PDF/A** | `radioButton`, `radioButton_2`, `radioButton_3` | Sélectionne le format de sortie. DOCX est sélectionné lorsque la fenêtre s'ouvre. |
| bouton **Convert** | `pushButton_2` | Démarre la conversion. Le bouton est désactivé au démarrage. |

Le constructeur appelle `ui->setupUi(this)` pour créer les widgets. Qt connecte automatiquement le signal `clicked` de chaque bouton au slot privé correspondant dans `dialog.h` en utilisant `on_<object_name>_<signal_name>()`. Gardez les noms d'objet et de slot synchronisés si vous renommez un bouton dans Qt Designer. [Connexions automatiques de slot Qt](https://doc.qt.io/qt-6/qmetaobject.html#connectSlotsByName)

### Gérer le clic sur Browse

`on_pushButton_clicked()` ouvre **Select a PDF file** dans le répertoire personnel de l'utilisateur avec un filtre `*.pdf`. Lorsque l'utilisateur choisit un fichier, le gestionnaire copie son chemin dans `lineEdit`. L'annulation renvoie un chemin vide, de sorte que la valeur existante du champ est conservée.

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

Que l'utilisateur saisisse un chemin ou en sélectionne un via **Browse**, la modification du champ déclenche `validateInputFile()` via son signal `textChanged`. La validation supprime les espaces du chemin, vérifie qu'il correspond à un fichier existant et compare le suffixe avec `pdf` sans tenir compte de la casse. La boîte de dialogue met à jour le statut et active **Convert** uniquement après que ces vérifications réussissent.

## 3. Convertir et enregistrer le PDF sélectionné

### Valider la saisie et choisir le chemin de sortie

1. Dans `Dialog::on_pushButton_2_clicked()`, lisez et tronquez à nouveau le chemin actuel. Vérifiez un chemin vide, un fichier manquant ou un suffixe autre que `.pdf`. Cela détecte les changements tels qu'un fichier déplacé après que le dialogue a activé **Convert**. En cas d'échec, écrivez la raison dans `lineEdit_2` et retournez.
2. Lisez le bouton radio coché et sélectionnez l'extension `docx`, `xlsx` ou `pdf`. Si aucune option n'est sélectionnée, affichez une erreur et retournez.
3. Utilisez `QFileInfo::completeBaseName()` et le répertoire source pour construire `<base>_convert.<extension>`. Par exemple, choisir **to PDF/A** pour `report.v2.pdf` génère `report.v2_convert.pdf` à côté de l'entrée.

```cpp
const QString outputPath = sourceInfo.dir().filePath(
    QStringLiteral("%1_convert.%2").arg(sourceInfo.completeBaseName(), outputExtension));
```

### Exécuter la conversion sélectionnée

Une fois que le gestionnaire Qt possède le chemin d'entrée, le chemin de sortie et le format, chargez la source dans un Aspose.PDF `Document` à l'intérieur du bloc `try`. L'assistant `toSystemString()` convertit les chemins Qt en chaînes Aspose en utilisant UTF-8. Pour DOCX ou XLSX, transmettez les options d'enregistrement correspondantes à `Document::Save()`. Pour PDF/A-2b, appelez `Document::Convert()` avant d'enregistrer.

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

Pour PDF/A, `ConvertErrorAction::Delete` permet au SDK de supprimer le contenu qui ne peut pas être converti. Le journal de conversion est écrit dans `<output>.log.xml`. Si `Convert()` renvoie `false`, le gestionnaire affiche le chemin du journal et retourne avant d'enregistrer le PDF.

Si le chargement, la conversion ou l'enregistrement déclenche une Aspose.PDF ou une exception C++ standard, le gestionnaire affiche le message d'exception dans le champ d'état et retourne. Après un enregistrement réussi, il affiche `Success:` suivi du chemin de sortie.

## 4. Exécuter et vérifier les résultats

```bash
./build/SimplePdfConverter
```

1. Cliquez sur **Browse** et sélectionnez un PDF dans un répertoire inscriptible, tel que `report.pdf`.
2. Sélectionnez **to DOCX**, puis cliquez sur **Convert**. Vérifiez le champ d'état et ouvrez `report_convert.docx`.
3. Répétez avec **to XLSX** et **to PDF/A**. Vérifiez la présence de `report_convert.xlsx`, `report_convert.pdf`, et le journal de conversion PDF/A `report_convert.pdf.log.xml`.

[Retour au guide des PDF dans Qt](/pdf/fr/cpp/work-with-pdf-documents-in-qt/)
