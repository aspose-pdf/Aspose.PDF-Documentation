---
title: Traiter un PDF généré par Qt en C++
linktitle: Traiter les PDF générés par Qt
type: docs
weight: 20
url: /fr/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/
description: Post-traiter un PDF créé par QPdfWriter de Qt avec Aspose.PDF for C++ pour enregistrer des copies distinctes PDF/A-3a et chiffrées AES-256.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
---

L'exemple `pdf-cpp-qt-integration` montre comment ajouter un post-traitement à un flux de génération de PDF qui utilise déjà Qt. Qt dessine la page avec `QPainter` et écrit un PDF temporaire avec `QPdfWriter`. Après que Qt ait fini d'écrire, Aspose.PDF for C++ ouvre le PDF par son chemin de fichier et enregistre deux copies, l'une convertie en PDF/A-3a pour l'archivage et l'autre chiffrée avec AES-256.

## 1. Construire l'exemple d'intégration

Utilisez Qt 6.9 ou version ultérieure avec Core, Gui et le plug-in de plateforme hors écran, ainsi que les [pré-requis de construction partagés](/pdf/fr/cpp/work-with-pdf-documents-in-qt/#before-you-begin). Le code source appelle `QPdfWriter::setAuthor()`, que Qt a introduit dans la version 6.9. [Référence Qt QPdfWriter](https://doc.qt.io/qt-6/qpdfwriter.html)

### Configurer la cible Qt

Dans `CMakeLists.txt`, requiert CMake 3.16 et C++17. Le premier appel `find_package()` recherche Qt 6 ou Qt 5 et définit `QT_VERSION_MAJOR`. Le second charge Core et Gui pour cette version. Sélectionnez un kit Qt 6.9 ou plus récent pour compiler l'exemple tel qu'il est écrit. Core fournit les classes de fichier temporaire, de chemin et de journalisation. Gui fournit `QGuiApplication`, `QPdfWriter` et `QPainter`.

~~~cmake
find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Core Gui)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Core Gui)
~~~

### Ajouter le SDK Aspose.PDF

L'exemple pointe `AsposePdfSdkDir` vers la racine du projet et définit les chemins vers les deux bibliothèques partagées Linux x86-64 fournies sous `lib/`. CMake s'arrête au moment de la configuration si l'une ou l'autre bibliothèque est manquante. La cible d'interface `AsposePdfSdk` transmet les répertoires d'en-têtes et les bibliothèques du SDK et de CodePorting à `SimplePdfIntegration` lorsque l'exécutable s'y lie. Cela permet à une seule cible de porter tous les paramètres du SDK. [bibliothèques d'interface CMake](https://cmake.org/cmake/help/latest/command/add_library.html#interface-libraries)

~~~cmake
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
~~~

L’exécutable `BUILD_RPATH` pointe vers le répertoire `lib/` du projet. Si vous installez l’exemple, les règles d’installation placent l’exécutable et les bibliothèques partagées dans les répertoires binaires et de bibliothèques standard de la plateforme. `INSTALL_RPATH` localise les bibliothèques installées par rapport à l’exécutable.

Depuis la racine du projet d'exemple, configurez et compilez l'exécutable.

~~~bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
~~~

## 2. Écrire un PDF temporaire avec Qt

Dans `main.cpp`, définissez `QT_QPA_PLATFORM` sur `offscreen` avant de créer `QGuiApplication`. L'application console initialise les classes de peinture de Qt sans affichage, exécute les étapes de traitement dans `main()`, puis quitte.

Ouvrez un `QTemporaryFile` dans le répertoire temporaire du système. Qt remplace `XXXXXX` dans le modèle par une valeur unique. Si l'ouverture échoue, consignez une erreur et quittez avec le statut `1`. Enregistrez le nom de fichier généré et fermez le handle du fichier afin que `QPdfWriter` puisse ouvrir le même chemin. L'objet `QTemporaryFile` reste en portée pour supprimer le fichier lorsque `main()` retourne. [Qt QTemporaryFile reference](https://doc.qt.io/qt-6/qtemporaryfile.html)

~~~cpp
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
~~~

Passez le chemin temporaire à `QPdfWriter`. Définissez la taille de la page à A4, la résolution à 300 DPI, ainsi que le titre et l'auteur du document. Vérifiez que le peintre est actif avant de dessiner le texte d'exemple en Arial 16 points. Appelez `painter.end()` pour terminer l'écriture avant que Aspose.PDF n'ouvre le fichier.

~~~cpp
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
~~~

## 3. Convertir le PDF Qt en PDF/A-3a

Le PDF temporaire est l'entrée des deux étapes de post-traitement. Construisez les deux chemins de sortie à partir du répertoire de travail actuel. Utilisez `toSystemString()` pour convertir les chemins Qt en type `System::String` du SDK, puis appelez `convertToPdfA3a()` avec le chemin du PDF temporaire et le chemin pour `converted_pdfa_3a.pdf`.

Le helper ouvre la source en tant que Aspose.PDF `Document` et transmet `PDF_A_3A` dans `PdfFormatConversionOptions`. Si `Convert()` signale un échec, le helper journalise l'erreur et renvoie `false`, et `main()` quitte avec le statut `1`. Après une conversion réussie, le helper enregistre la copie d'archivage et renvoie `true`.

~~~cpp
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
~~~

## 4. Enregistrer une copie chiffrée distincte

Après que la copie d'archives est enregistrée, `main()` appelle `createEncryptedPdf()` avec le chemin PDF temporaire original et le chemin pour `encrypted.pdf`. L'assistant ouvre la source comme un nouveau `Document`, applique les paramètres de chiffrement et enregistre le résultat. Cela maintient la copie d'archives disponible pour la validation PDF/A.

~~~cpp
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
~~~

L’appel `Encrypt()` utilise `AESx256` et le jeu de permissions `ForbidAll`. Le mot de passe utilisateur vide permet d’ouvrir le fichier sans invite, et `Demo!123` est le mot de passe propriétaire de l’exemple. Le dernier `false` est la valeur de l’option `usePdf20`. Le `Save()` suivant écrit le fichier chiffré.

Si l'une des étapes de traitement lève une exception standard C++, `main()` consigne son message et renvoie le statut `1`. Lorsque les deux sauvegardes réussissent, l'application affiche leurs chemins et renvoie le statut `0`.

## 5. Exécuter l’exemple et vérifier les résultats

À partir de la racine du projet exemple, exécutez l'exécutable dans un répertoire de travail accessible en écriture.

~~~bash
cd build
./SimplePdfIntegration
~~~

1. Vérifiez la console pour un message indiquant les deux chemins de sortie. Si la conversion PDF/A échoue, le programme se termine avant de créer la copie chiffrée.
2. Ouvrez `converted_pdfa_3a.pdf` et confirmez qu’il contient le texte dessiné par Qt. Pour vérifier la conformité de PDF/A-3a avec veraPDF, exécutez `verapdf --flavour 3a converted_pdfa_3a.pdf`.
3. Ouvrez `encrypted.pdf` et inspectez ses propriétés de sécurité dans un lecteur PDF qui affiche le chiffrement et les autorisations.

Sur Linux, le `pdfinfo encrypted.pdf` de Poppler signale `algorithm:AES-256` et indique que l’impression, la copie, la modification et les annotations sont interdits. Le PDF source temporaire est supprimé lorsque le programme se ferme.

[Retour au travail avec des documents PDF dans Qt](/pdf/fr/cpp/work-with-pdf-documents-in-qt/)
