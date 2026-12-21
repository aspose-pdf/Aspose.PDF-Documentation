---
title: "Manipuler des documents PDF dans Qt"
linktitle: "Manipuler des PDF dans Qt"
type: docs
weight: 40
url: /fr/cpp/work-with-pdf-documents-in-qt/
description: Utilisez Qt et Aspose.PDF for C++ ensemble pour convertir des PDF depuis une interface Qt, post‑traiter les PDF générés par Qt et prévisualiser les PDF créés par Aspose.PDF.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Convertissez, traitez et visualisez des PDF dans Qt avec C++"
Abstract: "Choisissez un exemple Qt pour convertir un PDF existant, traiter un document créé par QPdfWriter ou afficher une table PDF dans QPdfView. Consultez les exigences de compilation sous Linux partagées par les trois projets."
---

Qt et Aspose.PDF for C++ peuvent travailler ensemble dans un même projet avec un simple transfert. Dans le convertisseur, Qt fournit l'interface graphique et transmet le chemin du fichier sélectionné ainsi que le format de sortie au code de conversion, qui utilise Aspose.PDF. Les deux autres exemples passent un PDF enregistré d'une bibliothèque à l'autre.

## Choisir un guide

- [Convertir des fichiers PDF dans une application Qt Widgets](/pdf/fr/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/). Choisissez le PDF source et le format de sortie dans une boîte de dialogue Qt, puis utilisez Aspose.PDF pour enregistrer le résultat en DOCX, XLSX ou PDF/A-2b.
- [Traiter des PDF générés par Qt](/pdf/fr/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/). Créer un PDF avec `QPdfWriter`, puis utilisez Aspose.PDF pour enregistrer des copies archivées et chiffrées séparées.
- [Afficher des PDF dans Qt](/pdf/fr/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/). Créer une table PDF à partir de données CSV avec Aspose.PDF, puis ouvrez le fichier enregistré dans le visualiseur PDF de Qt.

## Avant de commencer {#before-you-begin}

- Utilisez Linux x86-64 avec une glibc et un runtime libstdc++ compatibles, CMake 3.16 ou version ultérieure, et un compilateur C++17. Les projets d'exemple CMake font référence à des bibliothèques partagées Linux.
- Installez la version de Qt et les modules de développement répertoriés dans votre guide. Les commandes de construction et d'exécution ont été vérifiées sur Ubuntu 24.04 x86-64 avec Qt 6.9.3, GCC 13.3 et CMake 3.28.
- Pour une installation Qt autonome, définissez `CMAKE_PREFIX_PATH` sur le répertoire du kit Qt avant d'exécuter CMake. Par exemple, utilisez `export CMAKE_PREFIX_PATH=/path/to/Qt/6.9.3/gcc_64` et remplacez-le par le chemin de votre installation.
- Installez les bibliothèques de développement OpenGL de bureau (`libgl-dev` sur Ubuntu 24.04) pour le kit Qt testé. Le convertisseur et le visualiseur nécessitent également une session graphique et les dépendances de son plug‑in de plateforme Qt. Pour X11, ces dépendances incluent `libxcb-cursor0` et `libxcb-shape0` sur Ubuntu 24.04. [Exigences de Qt pour Linux](https://doc.qt.io/qt-6/linux-requirements.html)
- Commencez à partir du répertoire racine du projet d'exemple nommé. Conservez les en-têtes Aspose.PDF et les en-têtes du runtime CodePorting sous `include/` ainsi que les deux bibliothèques partagées du SDK sous `lib/`. Les cibles d'exemple incluent les deux répertoires d'en-têtes et définissent un RPATH de construction afin que les exécutables puissent trouver les bibliothèques partagées.
