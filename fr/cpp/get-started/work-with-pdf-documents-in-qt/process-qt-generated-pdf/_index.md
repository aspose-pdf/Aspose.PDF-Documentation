---
title: "Traiter un PDF généré par Qt en C++"
linktitle: "Traiter des PDF générés par Qt"
type: docs
weight: 20
url: /fr/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/
description: Post-traiter un PDF créé par QPdfWriter de Qt avec Aspose.PDF for C++ pour enregistrer des copies distinctes PDF/A-3a et chiffrées AES-256.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Créez des copies d'archivage et chiffrées d'un PDF Qt"
Abstract: "Écrivez un PDF temporaire avec QPdfWriter et utilisez-le pour créer des PDF/A-3a distincts et des fichiers chiffrés AES-256. Vérifiez le format d'archivage et inspectez les permissions de la copie chiffrée."
---

L'exemple `pdf-cpp-qt-integration` montre comment ajouter un post-traitement à un flux de génération de PDF qui utilise déjà Qt. Qt dessine la page avec `QPainter` et écrit un PDF temporaire avec `QPdfWriter`. Après que Qt ait fini d'écrire, Aspose.PDF for C++ ouvre le PDF par son chemin de fichier et enregistre deux copies, l'une convertie en PDF/A-3a pour l'archivage et l'autre chiffrée avec AES-256.

## 1. Compiler l’exemple d’intégration

Utilisez Qt 6.9 ou une version ultérieure avec Core, Gui et le plugin de plateforme offscreen, plus les [prérequis communs de compilation](/pdf/fr/cpp/work-with-pdf-documents-in-qt/#before-you-begin). Le code source appelle `QPdfWriter::setAuthor()`, que Qt a introduit dans la version 6.9. [Référence de QPdfWriter dans Qt](https://doc.qt.io/qt-6/qpdfwriter.html)

### Configurer la cible Qt

Dans `CMakeLists.txt`, requiert CMake 3.16 et C++17. Le premier appel `find_package()` recherche Qt 6 ou Qt 5 et définit `QT_VERSION_MAJOR`. Le deuxième charge Core et Gui pour cette version. Sélectionnez un kit Qt 6.9 ou plus récent pour construire l'exemple tel qu'il est écrit. Core fournit les classes de fichiers temporaires, de chemin et de journalisation. Gui fournit `QGuiApplication`, `QPdfWriter` et `QPainter`.

```cmake
find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Core Gui)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Core Gui)
```

### Ajouter le SDK Aspose.PDF

L'exemple pointe `AsposePdfSdkDir` vers la racine du projet et définit les chemins vers les deux bibliothèques partagées Linux x86-64 regroupées sous `lib/`. CMake s'arrête lors de la configuration si l'une des bibliothèques est manquante. La cible d'interface `AsposePdfSdk` transmet les répertoires d'en-têtes et les bibliothèques du SDK et de CodePorting à `SimplePdfIntegration` lorsque l'exécutable se lie à celle-ci. Cela permet à une seule cible de porter tous les paramètres du SDK. [Bibliothèques d’interface CMake](https://cmake.org/cmake/help/latest/command/add_library.html#interface-libraries)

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

La propriété `BUILD_RPATH` de l’exécutable pointe vers le répertoire `lib/` du projet. Si vous installez l'exemple, les règles d'installation placent l'exécutable et les bibliothèques partagées dans les répertoires binaires et bibliothèques standards de la plateforme. `INSTALL_RPATH` localise les bibliothèques installées par rapport à l'exécutable.

À partir de la racine du projet d'exemple, configurez et construisez l'exécutable.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. Créer un PDF temporaire avec Qt

Dans `main.cpp`, définissez `QT_QPA_PLATFORM` à `offscreen` avant de construire `QGuiApplication`. L'application console initialise les classes de peinture de Qt sans affichage, exécute les étapes de traitement dans `main()`, puis se termine.

Ouvrez un `QTemporaryFile` dans le répertoire temporaire du système. Qt remplace `XXXXXX` dans le modèle par une valeur unique. Si l'ouverture échoue, consignez une erreur et quittez avec le statut `1`. Enregistrez le nom de fichier généré et fermez le handle du fichier afin que `QPdfWriter` puisse ouvrir le même chemin. L'objet `QTemporaryFile` reste en portée pour supprimer le fichier lorsque `main()` retourne. [Référence de QTemporaryFile dans Qt](https://doc.qt.io/qt-6/qtemporaryfile.html)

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

Passez le chemin temporaire à `QPdfWriter`. Définissez la taille de la page à A4, la résolution à 300 DPI, ainsi que le titre et l'auteur du document. Vérifiez que le peintre est actif avant de dessiner le texte d'exemple en Arial 16 points. Appelez `painter.end()` pour terminer l'écriture avant que Aspose.PDF n'ouvre le fichier.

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

## 3. Convertir le PDF de Qt au format PDF/A-3a

Construisez les deux chemins de sortie à partir du répertoire de travail actuel. Utilisez `toSystemString()` pour convertir les chemins Qt en type `System::String` du SDK. Appelez `convertToPdfA3a()` avec le chemin temporaire PDF et le chemin pour `converted_pdfa_3a.pdf`.

L’assistant ouvre la source en tant que Aspose.PDF `Document` et transmet `PDF_A_3A` dans `PdfFormatConversionOptions`. Si `Convert()` signale un échec, l’assistant consigne l’erreur et renvoie `false`, et `main()` se termine avec le statut `1`. Après une conversion réussie, l’assistant enregistre la copie d’archivage et renvoie `true`.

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

## 4. Enregistrer une copie chiffrée distincte

Après que la copie d'archivage est enregistrée, `main()` appelle `createEncryptedPdf()` avec le chemin temporaire original PDF et le chemin pour `encrypted.pdf`. Le helper ouvre la source comme un nouveau `Document`, applique les paramètres de chiffrement et enregistre le résultat. Cela maintient la copie d'archivage disponible pour PDF/A validation.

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

L'appel `Encrypt()` utilise `AESx256` et le préréglage de permissions `ForbidAll`. Le mot de passe utilisateur vide permet d'ouvrir le fichier sans invite, et `Demo!123` est le mot de passe propriétaire de l'échantillon. Le `false` final est la valeur de l'option `usePdf20`. Le `Save()` suivant écrit le fichier chiffré.

Si l'une des étapes de traitement lève une exception standard C++, `main()` enregistre son message et renvoie le statut `1`. Lorsque les deux sauvegardes réussissent, l'application affiche leurs chemins et renvoie le statut `0`.

## 5. Exécuter et vérifier les résultats

Depuis la racine du projet d'exemple, exécutez le fichier exécutable dans un répertoire de travail accessible en écriture.

```bash
cd build
./SimplePdfIntegration
```

1. Vérifiez la console pour un message indiquant les deux chemins de sortie. Si la conversion PDF/A échoue, le programme se termine avant de créer la copie chiffrée.
2. Ouvrez `converted_pdfa_3a.pdf` et confirmez qu'il contient le texte dessiné par Qt. Pour vérifier la conformité PDF/A-3a avec veraPDF, exécutez `verapdf --flavour 3a converted_pdfa_3a.pdf`.
3. Ouvrez `encrypted.pdf` et inspectez ses propriétés de sécurité dans un lecteur PDF qui affiche le chiffrement et les permissions.

Sur Linux, le `pdfinfo encrypted.pdf` de Poppler signale `algorithm:AES-256` et indique que l'impression, la copie, la modification et les annotations sont interdites. La source temporaire PDF est supprimée lorsque le programme se termine.

[Retour au guide des PDF dans Qt](/pdf/fr/cpp/work-with-pdf-documents-in-qt/)
