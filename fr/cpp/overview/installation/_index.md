---
title: Installez la bibliothèque C++
linktitle: Installation
type: docs
weight: 40
url: /fr/cpp/installation/
description: Installez ou mettez à jour le package Aspose.PDF.Cpp NuGet et préparez un projet C++ pour le traitement de PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Installez et référencez le SDK natif C++ PDF
Abstract: Ajoutez Aspose.PDF for C++ à un projet Visual Studio via NuGet ou utilisez une distribution SDK téléchargée. Restaurez le package, configurez le projet et vérifiez la configuration à l’aide d’un petit exemple en PDF.
---

# Installer Aspose.PDF for C++ sur Windows

Utilisez le package [Aspose.PDF.Cpp natif](https://www.nuget.org/packages/Aspose.PDF.Cpp/) lors de l’ajout d’Aspose.PDF à un projet C++.

## Installation avec NuGet

1. Ouvrez votre projet C++ dans Visual Studio.
1. Sélectionnez Outils > NuGet Package Manager > Console du gestionnaire de packages.
1. Exécutez la commande suivante :

```powershell
Install-Package Aspose.PDF.Cpp
```

1. Restaurez les packages, puis générez le projet.
1. Exécutez un petit exemple de création de document pour vérifier la configuration.

Pour sélectionner une version spécifique, ajoutez l'option -Version avec une version de package disponible.

## Mettre à jour une installation existante

Exécuter la commande suivante dans la console Package Manager :

```powershell
Update-Package Aspose.PDF.Cpp
```

Reconstruire et vérifier les flux de travail PDF de l’application après la mise à jour.

## Installer à partir d’une distribution

Téléchargez un SDK adapté depuis [Les versions d’Aspose](https://releases.aspose.com/pdf/cpp/). Configurez les chemins d'inclusion, les chemins des bibliothèques et le déploiement en temps d'exécution à l'aide des instructions fournies avec cette distribution.

Consultez [Exigences système](/pdf/fr/cpp/system-requirements/) et [Licence](/pdf/fr/cpp/licensing/) avant le déploiement.

# Installer Aspose.PDF for C++ sur Linux

Installer Aspose.PDF for C++ à côté de votre projet, lier ses bibliothèques partagées avec CMake, puis générer un PDF pour vérifier la configuration. L’exemple ci-dessous cible Linux x86-64.

## 1. Installer les outils de compilation et une police de caractères

L'exemple utilise Clang avec la prise en charge de C++17 et CMake 3.18 ou une version ultérieure. Sur Ubuntu ou Debian, installer les outils de compilation et la police de caractères de secours de l'exemple :

```sh
sudo apt update
sudo apt install build-essential clang cmake unzip fontconfig fonts-dejavu-core
uname -m
clang++ --version
cmake --version
```

Pour cet exemple x86-64, `uname -m` devrait afficher `x86_64`. Consultez les exigences système et les notes de version du SDK que vous comptez utiliser, notamment si vous compilez sur une autre architecture. [Aspose.PDF pour les exigences système C++](https://docs.aspose.com/pdf/fr/cpp/system-requirements/)

Installez le pack de polices de base Microsoft sur la machine qui exécute l'exemple. Sur Ubuntu et Debian, ce paquet s'appelle `ttf-mscorefonts-installer`. Il fournit Times New Roman, que cet exemple essaie en premier, ainsi qu'Ariel, utilisé dans l'exemple de version du fournisseur.

```sh
sudo apt install ttf-mscorefonts-installer
sudo fc-cache -f -v
```

Cet exemple recourt à DejaVu Serif lorsque Times New Roman n'est pas disponible.

## 2. Ajoutez le Kit de développement Linux à votre projet

Téléchargez l’archive ZIP d’Aspose.PDF for C++ Linux correspondant à la version choisie. [Aspose.PDF pour les téléchargements C++](https://releases.aspose.com/pdf/cpp/)

Créez un répertoire de projet, puis extrayez les dossiers `include/` et `lib/` de l’archive ZIP. Conservez intégralement la structure de répertoires présente dans les deux dossiers.

## 3. Créer le projet CMake et l'exemple

Enregistrez ce fichier sous `CMakeLists.txt` à côté de `include/` et de `lib/`. Si votre version du SDK utilise des noms de fichiers de bibliothèques partagées différents, mettez à jour les deux chemins dans `target_link_libraries` afin qu’ils correspondent aux fichiers présents dans `lib/`.

```cmake
cmake_minimum_required(VERSION 3.18)

project(aspose-pdf-example LANGUAGES CXX)

add_executable(aspose-pdf-example src/main.cpp)
set_target_properties(aspose-pdf-example PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY_RELEASE "${PROJECT_SOURCE_DIR}/dist"
)
target_compile_features(aspose-pdf-example PRIVATE cxx_std_17)
target_include_directories(aspose-pdf-example SYSTEM PRIVATE
    "${PROJECT_SOURCE_DIR}/include"
    "${PROJECT_SOURCE_DIR}/include/asposecpplib"
)
target_link_libraries(aspose-pdf-example PRIVATE
    "${PROJECT_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so"
    "${PROJECT_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so"
)
```

Créez un répertoire `src/` et enregistrez ce fichier sous le nom `src/main.cpp`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Exceptions/FontNotFoundException.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SimpleExample(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto text = MakeObject<TextFragment>(u"Hello, world!");
    text->set_Position(MakeObject<Position>(100, 600));
    text->get_TextState()->set_FontSize(12);
    try
    {
        text->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    }
    catch (const FontNotFoundException&)
    {
        text->get_TextState()->set_Font(FontRepository::FindFont(u"DejaVu Serif"));
    }
    text->get_TextState()->set_BackgroundColor(Color::get_Blue());
    text->get_TextState()->set_ForegroundColor(Color::get_Yellow());
    MakeObject<TextBuilder>(page)->AppendText(text);
    document->Save(outputFile);
}

int main()
{
    SimpleExample(u"hello-world.pdf");
}
```

## 4. Construire et vérifier l'installation

À partir du répertoire du projet, exécutez :

```sh
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
```

CMake place l'exécutable Release dans `dist/`. Le programme écrit `hello-world.pdf` dans le répertoire de travail actuel, qui, dans cet exemple, est le répertoire du projet. Ouvrez le PDF et vérifiez qu’il contient une seule page comportant le texte « Hello, world ! » en jaune sur un fond bleu. Un filigrane d’évaluation s’affiche lorsque l’application s’exécute sans licence. [Aspose.PDF pour les téléchargements C++](https://releases.aspose.com/pdf/cpp/)

## Résolution des problèmes

- **Un fichier d’en-tête ou une bibliothèque manque à la compilation.** Vérifiez la structure du répertoire extrait et comparez les noms de fichiers aux entrées de `target_include_directories` et de `target_link_libraries` dans le fichier CMake du projet.
- **Une bibliothèque partagée manque à l’exécution.** Exécutez `ldd ./dist/aspose-pdf-example` et recherchez les entrées non résolues. Pour une compilation locale, conservez les bibliothèques extraites dans le répertoire `lib/`. Si vous déployez l’exécutable ailleurs, déployez les bibliothèques nécessaires et configurez le chargeur pour qu’il les trouve sur le système cible.
- **L’exemple signale une police manquante.** Exécutez `fc-list : family | sort -u` et vérifiez que Times New Roman ou DejaVu Serif est accessible pour le compte qui exécute l’exemple.

# Installer Aspose.PDF for C++ sur macOS

Utilisez le SDK macOS avec Apple Clang et CMake pour compiler une application en ligne de commande qui génère un PDF d’une page.

## 1. Installer les outils de compilation et vérifier l’architecture

Installez les outils de ligne de commande d’Xcode et CMake 3.18 ou une version ultérieure. [Outils en ligne de commande Apple](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/) · [Téléchargements CMake](https://cmake.org/download/)

```sh
xcode-select --install
clang++ --version
cmake --version
uname -m
```

Utilisez `arm64` pour une compilation native sur Apple Silicon ou `x86_64` pour Intel. Sur Apple Silicon, exécutez les commandes dans une session Terminal native pour compiler en `arm64`. Vérifiez les prérequis de votre version du SDK. [Configuration requise pour Aspose.PDF for C++](https://docs.aspose.com/pdf/fr/cpp/system-requirements/) · [Prise en charge d’Apple Silicon par Aspose](https://releases.aspose.com/pdf/cpp/release-notes/2023/aspose-pdf-for-cpp-23-8-release-notes/)

L’exemple utilise Times New Roman et se rabat sur Arial si nécessaire. Utilisez Font Book pour mettre au moins une de ces polices à la disposition du compte qui exécute l’exemple.

## 2. Télécharger et extraire le SDK macOS

Téléchargez l’archive ZIP portant la mention **macOS** pour la version choisie. [Téléchargements Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/)

Créez un répertoire de projet. Extrayez l’archive et placez ses répertoires `include/` et `lib/` dans le répertoire du projet en conservant leur contenu. Depuis le répertoire du projet, listez les bibliothèques partagées et les architectures qu’elles prennent en charge :

```sh
find lib -name '*.dylib' -exec file {} \;
```

Repérez les bibliothèques Aspose.PDF et CodePorting partagées compatibles avec l’architecture cible. Vous pouvez aussi utiliser les bibliothèques universelles si elles prennent en charge cette architecture. Conservez les en-têtes et les deux bibliothèques de la même version du SDK.

## 3. Créer le projet d’exemple

Enregistrer ce fichier sous le nom `CMakeLists.txt` à côté des dossiers `include/` et `lib/`.

```cmake
cmake_minimum_required(VERSION 3.18)
project(aspose-pdf-example LANGUAGES CXX)

set(ASPOSE_PDF_LIBRARY "" CACHE FILEPATH "Aspose.PDF dylib")
set(CODEPORTING_LIBRARY "" CACHE FILEPATH "CodePorting dylib")

foreach(library IN ITEMS ASPOSE_PDF_LIBRARY CODEPORTING_LIBRARY)
    if(NOT EXISTS "${${library}}")
        message(FATAL_ERROR "Set ${library} to an existing dylib")
    endif()
endforeach()

get_filename_component(aspose_lib_dir "${ASPOSE_PDF_LIBRARY}" DIRECTORY)
get_filename_component(codeporting_lib_dir "${CODEPORTING_LIBRARY}" DIRECTORY)

add_executable(aspose-pdf-example src/main.cpp)
target_compile_features(aspose-pdf-example PRIVATE cxx_std_17)
target_include_directories(aspose-pdf-example SYSTEM PRIVATE
    "${PROJECT_SOURCE_DIR}/include"
    "${PROJECT_SOURCE_DIR}/include/asposecpplib"
)
target_link_libraries(aspose-pdf-example PRIVATE
    "${ASPOSE_PDF_LIBRARY}"
    "${CODEPORTING_LIBRARY}"
)
set_target_properties(aspose-pdf-example PROPERTIES
    BUILD_RPATH "${aspose_lib_dir};${codeporting_lib_dir}"
    RUNTIME_OUTPUT_DIRECTORY_RELEASE "${PROJECT_SOURCE_DIR}/dist"
)
```

Créer un répertoire `src/` et enregistrer ce fichier sous le nom `src/main.cpp`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Exceptions/FontNotFoundException.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SimpleExample(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto text = MakeObject<TextFragment>(u"Hello, world!");
    text->set_Position(MakeObject<Position>(100, 600));
    text->get_TextState()->set_FontSize(12);
    try
    {
        text->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    }
    catch (const FontNotFoundException&)
    {
        text->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    }
    text->get_TextState()->set_BackgroundColor(Color::get_Blue());
    text->get_TextState()->set_ForegroundColor(Color::get_Yellow());
    MakeObject<TextBuilder>(page)->AppendText(text);
    document->Save(outputFile);
}

int main()
{
    SimpleExample(u"hello-world.pdf");
}
```

## 4. Construire et vérifier l'installation

À partir du répertoire du projet, remplacez les deux chemins de substitution par les fichiers réels que vous avez identifiés dans `lib/`. Définissez `CMAKE_OSX_ARCHITECTURES` à `x86_64` pour une compilation sur Intel.

```sh
cmake -S . -B build/release \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CXX_COMPILER=clang++ \
  -DCMAKE_OSX_ARCHITECTURES=arm64 \
  -DASPOSE_PDF_LIBRARY="$PWD/lib/<Aspose.PDF library filename>.dylib" \
  -DCODEPORTING_LIBRARY="$PWD/lib/<CodePorting library filename>.dylib"
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
open -a Preview hello-world.pdf
```

L'exécutable est placé dans `dist/` et génère `hello-world.pdf` dans le répertoire de travail actuel. Vérifiez que le PDF contient une seule page avec « Hello, world ! » en texte jaune sur un fond bleu. Le SDK fonctionne en mode d'évaluation jusqu'à ce qu'une licence soit activée. [Aspose.PDF pour les téléchargements C++](https://releases.aspose.com/pdf/cpp/)

## Dépannage

- **Le linker signale une architecture incompatible.** Utilisez `lipo -archs` sur chaque dylib et vérifiez que les deux contiennent l’architecture transmise à CMake. Utilisez un répertoire de compilation neuf lors d’un changement d’architecture.
- **macOS renvoie l’erreur « Bibliothèque non chargée. »** Exécutez `otool -L ./dist/aspose-pdf-example` pour inspecter les chemins de dépendance enregistrés. Conservez les bibliothèques du SDK à leurs emplacements configurés et inspectez leurs chemins de dépendance à l’aide de `otool -L` si la bibliothèque manquante est une dépendance indirecte.
- **L’échantillon signale une police manquante.** Ouvrez Font Book et vérifiez que Times New Roman ou Arial est installé et activé.
