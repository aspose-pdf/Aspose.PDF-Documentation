---
title: "Converter arquivos PDF em um aplicativo Qt Widgets"
linktitle: "Converter PDF no Qt"
type: docs
weight: 10
url: /pt/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/
description: Use Qt Widgets para a interface do conversor e Aspose.PDF for C++ para salvar PDFs como DOCX, XLSX ou PDF/A-2b.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Criar um conversor de PDF no Qt para DOCX, XLSX e PDF/A-2b"
Abstract: "Criar um diálogo Qt Widgets que valide um caminho PDF e salve o arquivo convertido ao lado do original. Verifique a saída e revise o log de conversão se a conversão PDF/A-2b falhar."
---

O exemplo `pdf-cpp-qt-converter` demonstra como usar Qt e Aspose.PDF for C++ em uma única aplicação com acoplamento mínimo. Qt Widgets fornece a interface de desktop para selecionar um PDF, escolher um formato de saída e relatar o resultado. Aspose.PDF abre o PDF selecionado, converte‑o para DOCX, XLSX ou PDF/A-2b, e salva o resultado ao lado do arquivo fonte.

O manipulador do botão conecta as duas partes. Ele lê o caminho e o formato selecionados dos controles Qt, depois usa as APIs Aspose.PDF para processar o documento.

## 1. Compilar o conversor

Use Qt 5 ou Qt 6 com Widgets e os [requisitos comuns de compilação](/pdf/pt/cpp/work-with-pdf-documents-in-qt/#before-you-begin).

### Configurar o alvo do Qt

Em `CMakeLists.txt`, exija CMake 3.16 e C++17. Ative `CMAKE_AUTOUIC` para que o CMake gere `ui_dialog.h` a partir de `dialog.ui`, e ative `CMAKE_AUTOMOC` para que ele gere código de meta‑objeto para a declaração `Q_OBJECT` em `dialog.h`. O exemplo também habilita `CMAKE_AUTORCC` para arquivos de recurso Qt. [Integração do Qt com o CMake](https://cmake.org/cmake/help/v3.28/manual/cmake-qt.7.html)

A primeira chamada `find_package()` seleciona Qt 6 ou Qt 5 e define `QT_VERSION_MAJOR`. A segunda carrega Widgets para essa versão. Construa `SimplePdfConverter` a partir de `main.cpp`, `dialog.cpp`, `dialog.h` e `dialog.ui`, então o vincule a `Qt${QT_VERSION_MAJOR}::Widgets`. No Linux desktop, o exemplo usa `qt_add_executable()` para Qt 6 e `add_executable()` para Qt 5. Para Qt 6, `MANUAL_FINALIZATION` adia a finalização até a chamada `qt_finalize_executable()` no final do arquivo. [Criação e finalização do alvo do Qt](https://doc.qt.io/qt-6/qt-add-executable.html)

### Adicionar o SDK do Aspose.PDF

Depois de criar o alvo, defina os caminhos dos cabeçalhos e das bibliotecas relativos ao diretório do projeto de exemplo. O SDK Linux x86-64 incluído possui duas bibliotecas compartilhadas. Vincule a biblioteca Aspose.PDF e o runtime CodePorting, e adicione ambos os diretórios de cabeçalhos para que inclusões como `<Aspose.PDF.Cpp/Document.h>` e `<system/exception.h>` sejam resolvidas.

```cmake
set(ASPOSE_PDF_INCLUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/include")
set(ASPOSE_PDF_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so")
set(ASPOSE_PDF_TRANSLATOR_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so")
```

O exemplo verifica `Document.h` e ambas as bibliotecas durante a configuração e interrompe com um erro indicando o arquivo ou diretório ausente. Em seguida, adiciona os caminhos de inclusão, vincula as bibliotecas e define `BUILD_RPATH` para o diretório `lib/` do exemplo, para que o executável na árvore de compilação possa encontrar as bibliotecas incluídas em tempo de execução.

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

Abra um shell na raiz do projeto de exemplo e execute a compilação.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. Configurar a caixa de diálogo do conversor

Em `main.cpp`, crie um `QApplication`, exiba o `Dialog` e inicie o loop de eventos. No Qt Designer, abra `dialog.ui` para ver a janela **Simple PDF Converter**. Um campo de status somente leitura fica na parte superior, com o campo editável **Path** abaixo. **Browse** fica abaixo do campo de caminho à direita. As três opções de formato estão empilhadas à esquerda, com **Convert** abaixo delas.

| Controle | Nome do objeto Qt Designer | Objetivo |
| --- | --- | --- |
| Campo de status somente leitura | `lineEdit_2` | Mostra se a entrada está pronta, o caminho salvo ou um erro. |
| campo **Path** | `lineEdit` | Aceita um caminho digitado ou o caminho selecionado através de **Browse**. |
| botão **Browse** | `pushButton` | Abre o seletor de arquivos PDF. |
| **to DOCX**, **to XLSX**, **to PDF/A** | `radioButton`, `radioButton_2`, `radioButton_3` | Seleciona o formato de saída. DOCX é selecionado quando a janela abre. |
| botão **Convert** | `pushButton_2` | Inicia a conversão. O botão está desativado na inicialização. |

O construtor chama `ui->setupUi(this)` para criar os widgets. O Qt conecta automaticamente o sinal `clicked` de cada botão ao slot privado correspondente em `dialog.h` usando `on_<object_name>_<signal_name>()`. Mantenha os nomes dos objetos e dos slots sincronizados se você renomear um botão no Qt Designer. [Conexões automáticas de slots do Qt](https://doc.qt.io/qt-6/qmetaobject.html#connectSlotsByName)

### Tratar o clique em Browse

`on_pushButton_clicked()` abre **Select a PDF file** no diretório home do usuário com um filtro `*.pdf`. Quando o usuário escolhe um arquivo, o manipulador copia seu caminho para `lineEdit`. Cancelar retorna um caminho vazio, portanto o valor atual do campo é preservado.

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

Se o usuário digita um caminho ou o seleciona através de **Browse**, a alteração do campo dispara `validateInputFile()` por meio de seu sinal `textChanged`. A validação remove espaços do caminho, verifica se ele corresponde a um arquivo existente e compara a extensão com `pdf` ignorando maiúsculas e minúsculas. O diálogo atualiza o status e habilita **Convert** somente após essas verificações serem aprovadas.

## 3. Converter e salvar o PDF selecionado

### Validar a entrada e escolher o caminho de saída

1. Em `Dialog::on_pushButton_2_clicked()`, leia e recorte novamente o caminho atual. Verifique se o caminho está vazio, se o arquivo está ausente ou se o sufixo é diferente de `.pdf`. Isso captura alterações, como um arquivo que foi movido após o diálogo ter habilitado **Convert**. Em caso de falha, escreva o motivo em `lineEdit_2` e retorne.
2. Leia o botão de opção marcado e selecione a extensão `docx`, `xlsx` ou `pdf`. Se nenhuma opção for selecionada, exiba um erro e retorne.
3. Use `QFileInfo::completeBaseName()` e o diretório de origem para construir `<base>_convert.<extension>`. Por exemplo, escolher **to PDF/A** para `report.v2.pdf` produz `report.v2_convert.pdf` ao lado da entrada.

```cpp
const QString outputPath = sourceInfo.dir().filePath(
    QStringLiteral("%1_convert.%2").arg(sourceInfo.completeBaseName(), outputExtension));
```

### Executar a conversão selecionada

Assim que o manipulador Qt tiver o caminho de entrada, o caminho de saída e o formato, carregue a fonte em um Aspose.PDF `Document` dentro do bloco `try`. O auxiliar `toSystemString()` converte caminhos Qt em strings Aspose usando UTF-8. Para DOCX ou XLSX, passe as opções de salvamento correspondentes para `Document::Save()`. Para PDF/A-2b, chame `Document::Convert()` antes de salvar.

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

Para PDF/A, `ConvertErrorAction::Delete` permite que o SDK remova conteúdo que não pode ser convertido. O registro de conversão é escrito em `<output>.log.xml`. Se `Convert()` retornar `false`, o manipulador exibe o caminho do registro e retorna antes de salvar o PDF.

Se o carregamento, a conversão ou a gravação lançarem um Aspose.PDF ou uma exceção padrão C++, o manipulador exibe a mensagem da exceção no campo de status e retorna. Após uma gravação bem‑sucedida, ele exibe `Success:` seguido pelo caminho de saída.

## 4. Executar e verificar os resultados

```bash
./build/SimplePdfConverter
```

1. Clique em **Browse** e selecione um PDF em um diretório gravável, como `report.pdf`.
2. Selecione **to DOCX**, então clique em **Convert**. Verifique o campo de status e abra `report_convert.docx`.
3. Repita com **to XLSX** e **to PDF/A**. Verifique se há `report_convert.xlsx`, `report_convert.pdf` e o registro de conversão PDF/A `report_convert.pdf.log.xml`.

[Voltar ao guia de PDF no Qt](/pdf/pt/cpp/work-with-pdf-documents-in-qt/)
