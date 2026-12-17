---
title: "Trabalhar com documentos PDF no Qt"
linktitle: "Trabalhar com PDF no Qt"
type: docs
weight: 40
url: /pt/cpp/work-with-pdf-documents-in-qt/
description: "Crie aplicativos Qt C++ que convertem PDF, processam PDF gerados pelo Qt e exibem PDF em um visualizador Qt."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Converta, processe e visualize PDF no Qt com C++"
Abstract: "Escolha um exemplo Qt para converter um PDF existente, processar um documento criado pelo QPdfWriter ou exibir uma tabela PDF no QPdfView. Revise os requisitos de compilação para Linux compartilhados por todos os três projetos."
---

Use Aspose.PDF for C++ para converter ou gerar PDF em um aplicativo Qt. Estes guias mostram como converter um PDF existente, processar um PDF criado pelo Qt ou exibir um documento Aspose.PDF em um visualizador Qt.

## Escolher um guia

- [Converter arquivos PDF em um aplicativo Qt Widgets](/pdf/pt/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/) para transformar um PDF existente em DOCX, XLSX ou PDF/A-2b a partir de uma caixa de diálogo da área de trabalho.
- [Processar PDFs gerados pelo Qt](/pdf/pt/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/) para criar um PDF com `QPdfWriter` e então salvar cópias arquivísticas e criptografadas com Aspose.PDF.
- [Exibir PDFs no Qt](/pdf/pt/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/) para salvar uma tabela CSV como um PDF com Aspose.PDF e abri‑la em `QPdfView`.

## Antes de começar {#before-you-begin}

- Use Linux x86-64 com uma glibc e tempo de execução libstdc++ compatíveis, CMake 3.16 ou posterior, e um compilador C++17. Os projetos de exemplo do CMake referenciam bibliotecas compartilhadas Linux.
- Instale a versão do Qt e os módulos de desenvolvimento listados em seu guia. Os comandos de compilação e execução foram verificados no Ubuntu 24.04 x86-64 com Qt 6.9.3, GCC 13.3 e CMake 3.28.
- Para uma instalação autônoma do Qt, defina `CMAKE_PREFIX_PATH` para o diretório do kit Qt antes de executar o CMake. Por exemplo, use `export CMAKE_PREFIX_PATH=/path/to/Qt/6.9.3/gcc_64` e substitua pelo caminho de sua instalação.
- Instale as bibliotecas de desenvolvimento OpenGL para desktop (`libgl-dev` no Ubuntu 24.04) para o kit Qt testado. O conversor e o visualizador também precisam de uma sessão gráfica e das dependências para seu plugin de plataforma Qt. Para X11, essas dependências incluem `libxcb-cursor0` e `libxcb-shape0` no Ubuntu 24.04. [Requisitos do Qt para Linux](https://doc.qt.io/qt-6/linux-requirements.html)
- Comece a partir do diretório raiz do projeto de exemplo nomeado. Mantenha os cabeçalhos Aspose.PDF e os cabeçalhos de tempo de execução do CodePorting sob `include/` e as duas bibliotecas compartilhadas do SDK sob `lib/`. Os alvos de exemplo incluem ambos os diretórios de cabeçalhos e definem um RPATH de compilação para que os executáveis possam encontrar as bibliotecas compartilhadas.
