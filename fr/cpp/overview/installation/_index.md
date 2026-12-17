---
title: Installer la bibliothèque C++
linktitle: Installation
type: docs
weight: 40
url: /fr/cpp/installation/
description: Installez ou mettez à jour le package Aspose.PDF.Cpp NuGet et préparez un projet C++ pour le traitement de PDF.
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Installez et référencez le SDK natif C++ PDF
Abstract: Ajoutez Aspose.PDF for C++ à un projet Visual Studio via NuGet ou utilisez une distribution SDK téléchargée. Restaurez le package, configurez le projet et vérifiez la configuration à l’aide d’un petit exemple en PDF.
---

## Installer Aspose.PDF for C++ sur Windows

Utilisez le package [Aspose.PDF.Cpp natif](https://www.nuget.org/packages/Aspose.PDF.Cpp/) lors de l’ajout d’Aspose.PDF à un projet C++.

### Installation avec NuGet

1. Ouvrez votre projet C++ dans Visual Studio.
1. Sélectionnez **Outils > NuGet Gestionnaire de packages > Console du Gestionnaire de packages**.
1. Exécutez la commande suivante :

   ```powershell
   Install-Package Aspose.PDF.Cpp
   ```

1. Restaurez les packages, puis générez le projet.
1. Exécutez un petit exemple de création de document pour vérifier la configuration.

Pour sélectionner une version spécifique, ajoutez l'option `-Version` accompagnée d'une version de package disponible.

### Mettre à jour une installation existante

Exécutez la commande suivante dans la console Package Manager :

```powershell
Update-Package Aspose.PDF.Cpp
```

Reconstruire et vérifier les flux de travail PDF de l’application après la mise à jour.

### Installer à partir d’une distribution

Téléchargez un SDK adapté depuis [Les versions d’Aspose](https://releases.aspose.com/pdf/cpp/). Configurez les chemins d'inclusion, les chemins des bibliothèques et le déploiement en temps d'exécution à l'aide des instructions fournies avec cette distribution.

Consultez [Exigences système](/pdf/fr/cpp/system-requirements/) et [Licence](/pdf/fr/cpp/licensing/) avant le déploiement.

## Installer Aspose.PDF for C++ sur Linux

L'archive ZIP du SDK Linux inclut les fichiers d'entête, les bibliothèques partagées, un projet d'exemple et les documents de licence. Par exemple, `Aspose.PDF.Cpp.26.11.Linux.zip` présente la structure suivante (les fichiers d'entête et les fichiers de compilation générés sont abbreviés) :

```text
Aspose.PDF.Cpp.26.11.Linux.zip
├── ReadMe.txt
├── include/
│   ├── Aspose.PDF.Cpp/
│   │   └── ...
│   └── asposecpplib/
│       └── ...
├── lib/
│   ├── libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so
│   └── libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so
├── example/
│   ├── CMakeLists.txt
│   ├── build_clang.sh
│   ├── source/
│   │   └── main.cpp
│   └── build/
│       ├── Aspose.Pdf.Cpp.Example
│       ├── helloworld.pdf
│       ├── helloworld.docx
│       ├── CMakeCache.txt
│       ├── CMakeFiles/
│       │   └── ...
│       ├── cmake_install.cmake
│       └── Makefile
└── license/
    ├── 3rdParty.pdf
    └── eula.txt
```

- **`ReadMe.txt`** décrit la prise en charge de Clang pour cette version, la exigence minimale de CMake 3.18 et la configuration des polices pour l'exemple inclus.
- **`include/Aspose.PDF.Cpp/`** contient les entêtes de l'API PDF. **`include/asposecpplib/`** contient les entêtes du framework C++ de soutien. Ajoutez à la fois `include/` et `include/asposecpplib/` aux chemins d'inclusion de votre projet, comme illustré dans l'exemple CMake ci-dessous.
- **`lib/`** contient les bibliothèques partagées Aspose.PDF et CodePorting pour Linux x86-64. Liez les deux bibliothèques et mettez-les à disposition du chargeur d'exécution. Conservez ensemble les entêtes et les bibliothèques provenant de la même version.
- **`example/`** contient un projet CMake et le code source qui créent `helloworld.pdf` et `helloworld.docx`. L’archive comprend également un exécutable, des documents générés et des artefacts de construction CMake dans `example/build/`. Recompilez l’exemple pour votre environnement plutôt que de réutiliser sa configuration CMake en cache. Le script `build_clang.sh` fourni supprime et recrée `build/` par rapport au répertoire courant, donc exécutez‑le depuis `example/` seulement après avoir préservé les fichiers dont vous avez besoin.
- **`license/`** contient le contrat de licence utilisateur final et les mentions tierces. Ces documents n’activent pas une licence achetée ; voir [Gestion des licences](/pdf/fr/cpp/licensing/) pour les instructions d’activation.

Les instructions ci‑dessous ciblent Linux x86-64 et utilisent un exemple séparé qui crée `hello-world.pdf`. Extrayez les répertoires `include/` et `lib/` de l’archive à côté de votre projet, en préservant leur structure interne, puis suivez la configuration Ubuntu et les étapes CMake partagées ci‑dessus.

### Installation sur Ubuntu 18.04

Sur Ubuntu 18.04 (Bionic Beaver), préparez un environnement x86-64 avant de poursuivre avec l'exemple Linux. Choisissez une version SDK dont les exigences prennent en charge cette distribution ; ces commandes n'établissent pas la compatibilité avec chaque version SDK.

Installez Clang 6 et la police de secours de l'exemple :

```sh
sudo apt update
sudo apt install build-essential clang-6.0 unzip fontconfig fonts-dejavu-core
uname -m
clang++-6.0 --version
```

Ubuntu 18.04 fournit [Clang 6 par défaut](https://ubuntu.com/developers/docs/reference/availability/llvm/). Si votre version SDK nécessite un compilateur plus récent, installez ce compilateur pris en charge et utilisez son nom d'exécutable ci-dessous.

Le paquet CMake 3.10 de la distribution est plus ancien que le minimum 3.18 utilisé par ce guide. Installez CMake 3.18 ou une version ultérieure depuis les [téléchargements officiels de CMake](https://cmake.org/download/), en choisissant une version et une méthode d'installation compatibles avec Ubuntu 18.04. Assurez-vous que l'installation se trouve sur votre `PATH`, puis vérifiez la version :

```sh
cmake --version
```

Continuez avec les étapes 2 et 3 ci-dessous pour extraire le SDK Linux et créer `CMakeLists.txt` et `src/main.cpp`. DejaVu Serif suffit pour la police de secours de l'exemple ; l'installation des polices Microsoft core est facultative.

Pour l'étape 4, utilisez un répertoire de construction séparé et sélectionnez explicitement le compilateur installé :

```sh
cmake -S . -B build/ubuntu1804 -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++-6.0
cmake --build build/ubuntu1804 --config Release
ldd ./dist/aspose-pdf-example
./dist/aspose-pdf-example
test -s hello-world.pdf
```

Vérifiez que `ldd` ne signale aucune bibliothèque comme `not found`, puis ouvrez `hello-world.pdf` et vérifiez la sortie décrite à l'étape 4. Si une bibliothèque nécessite une version plus récente de GLIBC ou GLIBCXX, utilisez un SDK compatible avec Ubuntu 18.04 ou migrez vers un système d'exploitation pris en charge par ce SDK.

### Installation sur Ubuntu 26.04

Sur Ubuntu 26.04 LTS, installez les outils de construction et la police de secours de l’exemple :

```sh
sudo apt update
sudo apt install build-essential clang cmake unzip fontconfig fonts-dejavu-core
uname -m
clang++ --version
cmake --version
```

Pour cet exemple, `uname -m` doit signaler `x86_64`. Le projet nécessite la prise en charge de C++17 et CMake 3.18 ou ultérieur. Ubuntu 26.04 fournit [Clang 21 par défaut](https://ubuntu.com/developers/docs/reference/availability/llvm/). Consultez les [exigences et les notes de version pour votre version du SDK](https://releases.aspose.com/pdf/cpp/) avant de choisir un compilateur ; la disponibilité de ces outils ne confirme pas à elle seule la prise en charge du SDK pour Ubuntu 26.04.

L'exemple essaye Times New Roman et revient à DejaVu Serif, qui est installé ci‑dessus. Optionnellement, installez les polices de base Microsoft :

```sh
sudo apt install ttf-mscorefonts-installer
sudo fc-cache -f -v
```

Complétez les étapes 2 et 3 dans la configuration partagée ci‑dessous, puis construisez et exécutez l'exemple avec un répertoire de construction séparé :

```sh
cmake -S . -B build/ubuntu2604 -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/ubuntu2604 --config Release
ldd ./dist/aspose-pdf-example
./dist/aspose-pdf-example
test -s hello-world.pdf
```

Vérifiez que `ldd` ne signale aucune bibliothèque comme `not found`. Ouvrez `hello-world.pdf` et vérifiez la sortie décrite à l'étape 4 ci-dessous.

### Configuration commune du projet sous Linux

Après avoir installé les outils pour votre version d'Ubuntu (étape 1), utilisez la disposition du SDK suivante et un exemple pour chaque distribution. Conservez les en-têtes et les bibliothèques partagées de la même version du SDK.

#### 2. Ajouter le SDK Linux au projet

Sur la [page des versions d’Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/), sélectionnez votre version et téléchargez son archive ZIP Linux.

Créez un répertoire de projet, puis extrayez les dossiers `include/` et `lib/` de l’archive ZIP. Conservez intégralement la structure de répertoires présente dans les deux dossiers.

#### 3. Créer le projet CMake et l'exemple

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

#### 4. Construire et vérifier l'installation

À partir du répertoire du projet, exécutez :

```sh
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
```

CMake enregistre l'exécutable Release dans `dist/`. Lorsque vous l'exécutez depuis le répertoire du projet, il crée `hello-world.pdf` dans ce répertoire. Ouvrez le PDF et confirmez qu'il contient une page avec « Hello, world! » en texte jaune sur fond bleu. Un filigrane d'évaluation apparaît à moins d'appliquer une licence ; voir [Gestion des licences](/pdf/fr/cpp/licensing/) pour plus de détails.

#### Résolution des problèmes

- **Un fichier d’en-tête ou une bibliothèque manque à la compilation.** Vérifiez la structure du répertoire extrait et comparez les noms de fichiers aux entrées de `target_include_directories` et de `target_link_libraries` dans le fichier CMake du projet.
- **Une bibliothèque partagée manque à l’exécution.** Exécutez `ldd ./dist/aspose-pdf-example` et recherchez les entrées non résolues. Pour une compilation locale, conservez les bibliothèques extraites dans le répertoire `lib/`. Si vous déployez l’exécutable ailleurs, déployez les bibliothèques nécessaires et configurez le chargeur pour qu’il les trouve sur le système cible.
- **L’exemple signale une police manquante.** Exécutez `fc-list : family | sort -u` et vérifiez que Times New Roman ou DejaVu Serif est accessible pour le compte qui exécute l’exemple.

## Installer Aspose.PDF for C++ sur macOS

Utilisez le SDK macOS avec Apple Clang et CMake pour compiler une application en ligne de commande qui génère un PDF d’une page.

### 1. Installer les outils de compilation et vérifier l’architecture

Suivez les instructions d'Apple pour [installer les outils en ligne de commande Xcode](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/), puis installez CMake 3.18 ou ultérieur à l'aide d'un installateur provenant de la [page de téléchargements CMake](https://cmake.org/download/) qui prend en charge votre version de macOS.

```sh
xcode-select --install
clang++ --version
cmake --version
uname -m
```

Utilisez `arm64` pour une compilation native Apple Silicon ou `x86_64` pour une compilation Intel. Sur Apple Silicon, exécutez les commandes dans une session Terminal native pour compiler pour `arm64`. Consultez les [exigences système](/pdf/fr/cpp/system-requirements/) de votre version SDK. Les [notes de version 23.8](https://releases.aspose.com/pdf/cpp/release-notes/2023/aspose-pdf-for-cpp-23-8-release-notes/) décrivent l’introduction du support Apple Silicon.

L’exemple utilise Times New Roman et se rabat sur Arial si nécessaire. Utilisez Font Book pour mettre au moins une de ces polices à la disposition du compte qui exécute l’exemple.

### 2. Télécharger et extraire le SDK macOS

Sur la [page des versions d’Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/), sélectionnez votre version et téléchargez l’archive ZIP intitulée **macOS**.

Créez un répertoire de projet. Extrayez l’archive et placez ses répertoires `include/` et `lib/` dans le répertoire du projet en conservant leur contenu. Depuis le répertoire du projet, listez les bibliothèques partagées et les architectures qu’elles prennent en charge :

```sh
find lib -name '*.dylib' -exec file {} \;
```

Repérez les bibliothèques Aspose.PDF et CodePorting partagées compatibles avec l’architecture cible. Vous pouvez aussi utiliser les bibliothèques universelles si elles prennent en charge cette architecture. Conservez les en-têtes et les deux bibliothèques de la même version du SDK.

### 3. Créer le projet d’exemple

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

### 4. Construire et vérifier l'installation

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

CMake enregistre l’exécutable dans `dist/`. Lorsque vous l’exécutez depuis le répertoire du projet, il crée `hello-world.pdf` dans ce répertoire. Ouvrez le PDF et confirmez qu’il contient une page avec « Hello, world! » en texte jaune sur fond bleu. Suivez les [instructions de licence](/pdf/fr/cpp/licensing/) pour appliquer une licence et supprimer les restrictions d’évaluation.

### Dépannage

- **Le linker signale une architecture incompatible.** Utilisez `lipo -archs` sur chaque dylib et vérifiez que les deux contiennent l’architecture transmise à CMake. Utilisez un répertoire de compilation neuf lors d’un changement d’architecture.
- **macOS renvoie l’erreur « Bibliothèque non chargée. »** Exécutez `otool -L ./dist/aspose-pdf-example` pour inspecter les chemins de dépendance enregistrés. Conservez les bibliothèques du SDK à leurs emplacements configurés et inspectez leurs chemins de dépendance à l’aide de `otool -L` si la bibliothèque manquante est une dépendance indirecte.
- **L’échantillon signale une police manquante.** Ouvrez Font Book et vérifiez que Times New Roman ou Arial est installé et activé.
