---
title: "Exibir um PDF gerado em um aplicativo Qt Widgets"
linktitle: "Exibir PDFs no Qt"
type: docs
weight: 30
url: /pt/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/
description: Crie uma tabela PDF a partir de dados CSV com Aspose.PDF for C++, depois carregue e exiba o PDF salvo com Qt.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Crie uma tabela PDF a partir de CSV e visualize-a no Qt"
Abstract: "Leia linhas CSV e gere uma tabela PDF com cabeçalho repetido em C++ . Carregue o arquivo salvo no QPdfDocument e exiba-o no QPdfView."
---

O exemplo `pdf-cpp-qt-viewer` passa um PDF de Aspose.PDF for C++ ao Qt. Aspose.PDF cria uma tabela a partir de dados CSV e a salva como PDF. O Qt carrega o arquivo salvo com `QPdfDocument` e o exibe com `QPdfView` na mesma janela onde o usuário selecionou o CSV.

## 1. Compilar o visualizador

Use Qt 6 com Widgets, Pdf e PdfWidgets e os [requisitos comuns de compilação](/pdf/pt/cpp/work-with-pdf-documents-in-qt/#before-you-begin).

### Configurar o alvo do Qt

Em `CMakeLists.txt`, exija CMake 3.16 e C++17. Encontre os módulos Qt 6 usados pelo visualizador. Widgets fornece a janela principal, botão e seletor de arquivos. Pdf fornece `QPdfDocument`, que carrega o PDF salvo. PdfWidgets fornece `QPdfView`, que o exibe.

Chame `qt_standard_project_setup()` antes de criar o executável. Isso habilita `AUTOMOC` para o código de meta‑objeto do Qt e `AUTOUIC` para gerar `ui_mainwindow.h` a partir do formulário do Designer. Inclua o ponto de entrada da aplicação, a implementação da janela, o cabeçalho e o formulário no alvo. [Configuração do projeto Qt](https://doc.qt.io/qt-6/qt-standard-project-setup.html)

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

### Adicionar o SDK do Aspose.PDF

Adicione `include/` para os cabeçalhos Aspose.PDF e `include/asposecpplib/` para os cabeçalhos de tempo de execução do CodePorting. Vincule o executável aos três módulos Qt e às duas bibliotecas compartilhadas Linux x86-64 incluídas. No bloco de propriedades do alvo, `BUILD_RPATH` aponta para `${CMAKE_SOURCE_DIR}/lib` para que o executável encontre essas bibliotecas ao executá‑lo a partir da árvore de compilação.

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

A partir da raiz do projeto de exemplo, configure e compile o executável.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. Configurar a janela do visualizador

Abra `mainwindow.ui` no Qt Designer para ver a janela **Simple PDF Viewer**. O widget central empilha o botão **Create PDF from CSV...** (`createPdfFromCsvButton`) acima da área de visualização (`pdfViewerContainer`). A visualização começa em branco. Uma barra de status na parte inferior exibe o caminho do arquivo salvo ou um erro.

Em `mainwindow.cpp`, o construtor cria um `QPdfDocument` e um `QPdfView`, então chama `ui->setupUi(this)` para criar os widgets a partir do formulário. Ele coloca a visualização no contêiner de pré-visualização sem margens extras, anexa o documento, habilita a rolagem entre as páginas e ajusta cada página à visualização. A chamada final `connect()` conecta o sinal `clicked` do botão ao `onCreatePdfFromCsvClicked()`. [Referência de QPdfView no Qt](https://doc.qt.io/qt-6/qpdfview.html)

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

## 3. Carregar as linhas do CSV e criar a tabela no PDF

Quando o usuário clica em **Create PDF from CSV...**, `onCreatePdfFromCsvClicked()` abre o seletor **Select CSV file** com os filtros **CSV files** e **All files**. Se o usuário cancelar, o manipulador retorna antes de ler ou gravar um arquivo.

1. Chame `LoadCsvRows()` com o caminho selecionado. Ele lê uma linha por vez, rastreia a linha mais longa e preenche linhas mais curtas com células vazias. Use CSV UTF-8 com um registro por linha. O analisador trata vírgulas entre aspas e aspas duplas dentro de um campo.
2. Se o CSV não puder ser aberto ou estiver vazio, mostre **CSV error** e retorne. O auxiliar `showError()` da amostra exibe os detalhes tanto na barra de status quanto em uma caixa de mensagem.
3. Use `QFileInfo` para construir o caminho PDF no diretório do CSV. `completeBaseName()` preserva pontos no nome, de modo que `schedule.v2.csv` se torna `schedule.v2.pdf`.
4. Passe as linhas analisadas, a contagem de colunas e o caminho de saída para `CreatePdfWithTable()`. Se a geração ou a gravação falhar, mostre **PDF creation error** e retorne antes de tentar carregar o arquivo.

```cpp
const QFileInfo csvFileInfo(csvPath);
const QString pdfPath =
    csvFileInfo.absolutePath() + QLatin1Char('/') + csvFileInfo.completeBaseName() + QStringLiteral(".pdf");

if (!CreatePdfWithTable(rows, columnCount, pdfPath, &errorMessage)) {
    showError(tr("PDF creation error"), errorMessage);
    return;
}
```

Em `CreatePdfWithTable()`, crie um documento, adicione uma página e preencha uma tabela a partir das linhas analisadas. O exemplo aplica bordas e preenchimento de células, depois sombreia a primeira linha e a repete nas páginas subsequentes. Ele adiciona a tabela aos parágrafos da página e salva o documento através de Aspose.PDF.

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

## 4. Carregar o PDF salvo

Depois que `CreatePdfWithTable()` for bem‑sucedido, o manipulador de clique passa o caminho salvo para `QPdfDocument::load()`. A visualização anexada exibe o documento assim que ele é carregado, e a barra de status mostra o caminho de saída por dez segundos. Se o carregamento falhar, o manipulador exibe **PDF viewer error** e relata o caminho do PDF que já havia sido salvo. [Referência de QPdfDocument no Qt](https://doc.qt.io/qt-6/qpdfdocument.html)

```cpp
const QPdfDocument::Error loadError = m_pdfDocument->load(pdfPath);
if (loadError != QPdfDocument::Error::None) {
    showError(tr("PDF viewer error"), tr("The PDF was created, but the viewer could not open it."));
    statusBar()->showMessage(tr("Created PDF at %1").arg(pdfPath), 10000);
    return;
}

statusBar()->showMessage(tr("Created and loaded PDF: %1").arg(pdfPath), 10000);
```

## 5. Executar e verificar os resultados

```bash
./build/SimplePdfViewer
```

1. Clique em **Create PDF from CSV...** e selecione `sample_data/schedule.csv`. Use uma cópia gravável se a pasta de exemplo for somente‑leitura.
2. Verifique se `schedule.pdf` aparece ao lado do CSV e se a tabela está visível na janela.
3. Teste um CSV suficientemente longo para abranger várias páginas. Role para baixo e confirme que a primeira linha se repete como cabeçalho da tabela.

[Voltar ao guia de PDF no Qt](/pdf/pt/cpp/work-with-pdf-documents-in-qt/)
