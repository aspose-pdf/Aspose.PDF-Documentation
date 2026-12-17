---
title: "Processar um PDF gerado pelo Qt em C++"
linktitle: "Processar PDFs gerados pelo Qt"
type: docs
weight: 20
url: /pt/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/
description: "Realizar pós-processamento de um PDF criado pelo QPdfWriter do Qt com Aspose.PDF for C++ para salvar uma cópia em PDF/A-3a e outra criptografada com AES-256."
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Criar cópias de arquivamento e criptografadas de um PDF do Qt"
Abstract: "Escrever um PDF temporário com QPdfWriter e usá-lo para criar PDF/A-3a separados e arquivos criptografados AES-256. Verificar o formato de arquivamento e inspecionar as permissões na cópia criptografada."
---

O exemplo `pdf-cpp-qt-integration` demonstra como adicionar pós-processamento a um fluxo de trabalho de geração PDF que já utiliza Qt. O Qt desenha a página com `QPainter` e grava um arquivo temporário PDF com `QPdfWriter`. Após o Qt concluir a gravação, Aspose.PDF for C++ abre o PDF pelo seu caminho de arquivo e salva duas cópias: uma convertida para PDF/A-3a para arquivamento e outra criptografada com AES-256.

## 1. Compilar o exemplo de integração

Use Qt 6.9 ou posterior com Core, Gui e o plug-in de plataforma offscreen, além dos [requisitos comuns de compilação](/pdf/pt/cpp/work-with-pdf-documents-in-qt/#before-you-begin). O código fonte chama `QPdfWriter::setAuthor()`, que o Qt introduziu no 6.9. [Referência de QPdfWriter no Qt](https://doc.qt.io/qt-6/qpdfwriter.html)

### Configurar o alvo do Qt

Em `CMakeLists.txt`, requer CMake 3.16 e C++17. A primeira chamada `find_package()` procura por Qt 6 ou Qt 5 e define `QT_VERSION_MAJOR`. A segunda carrega Core e Gui para essa versão. Selecione um kit Qt 6.9 ou mais recente para compilar o exemplo conforme escrito. Core fornece as classes de arquivo temporário, caminho e registro. Gui fornece `QGuiApplication`, `QPdfWriter` e `QPainter`.

```cmake
find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Core Gui)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Core Gui)
```

### Adicionar o SDK do Aspose.PDF

O exemplo aponta `AsposePdfSdkDir` para a raiz do projeto e define caminhos para as duas bibliotecas compartilhadas Linux x86-64 incluídas sob `lib/`. CMake interrompe na fase de configuração se alguma das bibliotecas estiver ausente. O alvo de interface `AsposePdfSdk` passa os diretórios de cabeçalhos e bibliotecas do SDK e CodePorting para `SimplePdfIntegration` quando o executável o vincula. Isso permite que um único alvo carregue todas as configurações do SDK. [Bibliotecas de interface do CMake](https://cmake.org/cmake/help/latest/command/add_library.html#interface-libraries)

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

O `BUILD_RPATH` do executável aponta para o diretório `lib/` do projeto. Se você instalar o exemplo, as regras de instalação colocam o executável e as bibliotecas compartilhadas nos diretórios padrão de binários e bibliotecas da plataforma. `INSTALL_RPATH` localiza as bibliotecas instaladas em relação ao executável.

A partir da raiz do projeto de exemplo, configure e compile o executável.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. Criar um PDF temporário com o Qt

Em `main.cpp`, defina `QT_QPA_PLATFORM` como `offscreen` antes de construir `QGuiApplication`. O aplicativo de console inicializa as classes de pintura do Qt sem uma tela, executa as etapas de processamento em `main()` e sai.

Abra um `QTemporaryFile` no diretório temporário do sistema. O Qt substitui `XXXXXX` no modelo por um valor único. Se a abertura falhar, registre um erro e saia com o status `1`. Salve o nome de arquivo gerado e feche o manipulador de arquivo para que `QPdfWriter` possa abrir o mesmo caminho. O objeto `QTemporaryFile` permanece em escopo para remover o arquivo quando `main()` retornar. [Referência de QTemporaryFile no Qt](https://doc.qt.io/qt-6/qtemporaryfile.html)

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

Passe o caminho temporário para `QPdfWriter`. Defina o tamanho da página para A4, a resolução para 300 DPI, e o título e o autor do documento. Verifique se o pintor está ativo antes de desenhar o texto de exemplo em Arial de 16 pontos. Chame `painter.end()` para concluir a gravação antes que Aspose.PDF abra o arquivo.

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

## 3. Converter o PDF do Qt em PDF/A-3a

Construa ambos os caminhos de saída a partir do diretório de trabalho atual. Use `toSystemString()` para converter os caminhos do Qt para o tipo `System::String` do SDK. Chame `convertToPdfA3a()` com o caminho temporário PDF e o caminho para `converted_pdfa_3a.pdf`.

O auxiliar abre a origem como um Aspose.PDF `Document` e passa `PDF_A_3A` em `PdfFormatConversionOptions`. Se `Convert()` relatar falha, o auxiliar registra o erro e devolve `false`, e `main()` sai com o status `1`. Após conversão bem-sucedida, o auxiliar salva a cópia de arquivamento e devolve `true`.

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

## 4. Salvar uma cópia criptografada separada

Depois que a cópia de arquivo é salva, `main()` chama `createEncryptedPdf()` com o caminho temporário original PDF e o caminho para `encrypted.pdf`. O auxiliar abre a origem como um novo `Document`, aplica as configurações de criptografia e salva o resultado. Isso mantém a cópia de arquivo disponível para a validação de PDF/A.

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

A chamada `Encrypt()` usa `AESx256` e a predefinição de permissões `ForbidAll`. A senha de usuário vazia permite que o arquivo seja aberto sem prompt, e `Demo!123` é a senha do proprietário da amostra. O `false` final é o valor da opção `usePdf20`. O `Save()` subsequente grava o arquivo criptografado.

Se qualquer uma das etapas de processamento lançar uma exceção padrão C++, `main()` registra sua mensagem e devolve o status `1`. Quando ambas as gravações são bem‑sucedidas, o aplicativo imprime seus caminhos e devolve o status `0`.

## 5. Executar e verificar os resultados

A partir da raiz do projeto de exemplo, execute o binário em um diretório de trabalho gravável.

```bash
cd build
./SimplePdfIntegration
```

1. Verifique o console para uma mensagem que relata ambos os caminhos de saída. Se a conversão PDF/A falhar, o programa encerra antes de criar a cópia criptografada.
2. Abra `converted_pdfa_3a.pdf` e confirme que ele contém o texto gerado pelo Qt. Para verificar a conformidade PDF/A-3a com o veraPDF, execute `verapdf --flavour 3a converted_pdfa_3a.pdf`.
3. Abra `encrypted.pdf` e inspeccione suas propriedades de segurança em um leitor PDF que exiba criptografia e permissões.

No Linux, o `pdfinfo encrypted.pdf` do Poppler relata `algorithm:AES-256` e mostra impressão, cópia, edição e anotações como proibidas. O PDF temporário é removido quando o programa termina.

[Voltar ao guia de PDF no Qt](/pdf/pt/cpp/work-with-pdf-documents-in-qt/)
