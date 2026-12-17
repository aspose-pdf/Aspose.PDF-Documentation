---
title: Trabalhar com documentos PDF no Qt
linktitle: Trabalhar com PDFs no Qt
type: docs
weight: 40
url: /pt/cpp/work-with-pdf-documents-in-qt/
description: Use Qt e Aspose.PDF for C++ juntos para converter PDFs a partir de uma interface gráfica Qt, pós-processar PDFs gerados pelo Qt e visualizar PDFs criados pelo Aspose.PDF.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
---

Qt e Aspose.PDF for C++ podem trabalhar juntos em um único projeto com uma entrega simples. No conversor, o Qt fornece a interface gráfica e passa o caminho do arquivo selecionado e o formato de saída para o código de conversão, que usa Aspose.PDF. Os outros dois exemplos transferem um PDF salvo de uma biblioteca para a outra.

## Escolher um guia

- [Converter arquivos PDF em um aplicativo Qt Widgets](/pdf/pt/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/). Escolha o PDF de origem e o formato de saída em uma caixa de diálogo Qt, então use Aspose.PDF para salvar o resultado como DOCX, XLSX ou PDF/A-2b.
- [Processar um PDF gerado pelo Qt](/pdf/pt/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/). Criar um PDF com `QPdfWriter`, em seguida, usar Aspose.PDF para salvar cópias de arquivo e criptografadas separadas.
- [Exibir um PDF gerado no Qt](/pdf/pt/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/). Criar uma tabela PDF a partir de dados CSV com Aspose.PDF, em seguida, abrir o arquivo salvo no visualizador de PDF do Qt.

## Antes de começar {#before-you-begin}

- Use Linux x86-64 com um runtime glibc e libstdc++ compatíveis, CMake 3.16 ou posterior, e um compilador C++17. Os projetos de exemplo do CMake referenciam bibliotecas compartilhadas Linux.
- Instale a versão do Qt e os módulos de desenvolvimento listados em seu guia. Os comandos de compilação e execução foram verificados no Ubuntu 24.04 x86-64 com Qt 6.9.3, GCC 13.3 e CMake 3.28.
- Para uma instalação Qt independente, defina `CMAKE_PREFIX_PATH` para o diretório do kit Qt antes de executar o CMake. Por exemplo, use `export CMAKE_PREFIX_PATH=/path/to/Qt/6.9.3/gcc_64` e substitua o caminho da sua instalação.
- Instale as bibliotecas de desenvolvimento OpenGL de desktop (`libgl-dev` no Ubuntu 24.04) para o kit Qt testado. O conversor e o visualizador também precisam de uma sessão gráfica e das dependências do plugin de plataforma Qt. Para X11, essas dependências incluem `libxcb-cursor0` e `libxcb-shape0` no Ubuntu 24.04. [Requisitos do Qt para Linux](https://doc.qt.io/qt-6/linux-requirements.html)
- Inicie a partir do diretório raiz do projeto de exemplo nomeado. Mantenha os cabeçalhos Aspose.PDF e os cabeçalhos de tempo de execução do CodePorting sob `include/` e as duas bibliotecas compartilhadas do SDK sob `lib/`. Os alvos do exemplo incluem ambos os diretórios de cabeçalhos e definem um RPATH de compilação para que os executáveis possam encontrar as bibliotecas compartilhadas.
