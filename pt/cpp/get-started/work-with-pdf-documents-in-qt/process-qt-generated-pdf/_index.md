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
---

O exemplo `pdf-cpp-qt-integration` demonstra como adicionar pós-processamento a um fluxo de trabalho de geração PDF que já utiliza Qt. O Qt desenha a página com `QPainter` e grava um arquivo temporário PDF com `QPdfWriter`. Após o Qt concluir a gravação, Aspose.PDF for C++ abre o PDF pelo seu caminho de arquivo e salva duas cópias: uma convertida para PDF/A-3a para arquivamento e outra criptografada com AES-256.

## 1. Compilar o exemplo de integração

Utilize Qt 6.9 ou posterior com Core, Gui e o plug-in de plataforma offscreen, além do [Pré-requisitos comuns de compilação](/pdf/pt/cpp/work-with-pdf-documents-in-qt/#before-you-begin). O código-fonte chama `QPdfWriter::setAuthor()`, recurso introduzido pelo Qt na versão 6.9. [Qt QPdfWriter reference](https://doc.qt.io/qt-6/qpdfwriter.html)

### Configurar o alvo do Qt

Em `CMakeLists.txt`, exija o CMake 3.16 e o C++17. A primeira chamada a `find_package()` busca pelo Qt 6 ou Qt 5 e define `QT_VERSION_MAJOR`. A segunda carrega os módulos Core e Gui para essa versão. Selecione um kit do Qt 6.9 ou mais recente para compilar a amostra conforme escrita. O módulo Core fornece as classes para arquivo temporário, caminho e registro de logs. O módulo Gui fornece `QGuiApplication`, `QPdfWriter` e `QPainter`.

~~~cmake
find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Core Gui)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Core Gui)
~~~

### Adicionar o SDK do Aspose.PDF

O ponto de exemplo `AsposePdfSdkDir` aponta para a raiz do projeto e define os caminhos para as duas bibliotecas compartilhadas Linux x86-64 agrupadas sob `lib/`. O CMake interrompe a configuração caso alguma dessas bibliotecas esteja ausente. O alvo de interface `AsposePdfSdk` passa os diretórios de cabeçalhos e bibliotecas do SDK e do CodePorting para o `SimplePdfIntegration` quando o executável se vincula a ele. Isso permite que um único alvo carregue todas as configurações do SDK. [CMake interface libraries](https://cmake.org/cmake/help/latest/command/add_library.html#interface-libraries)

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

O `BUILD_RPATH` do executável aponta para o diretório `lib/` do projeto. Se você instalar o exemplo, as regras de instalação colocarão o executável e as bibliotecas compartilhadas nos diretórios padrão de binários e bibliotecas da plataforma. O `INSTALL_RPATH` localiza as bibliotecas instaladas em relação ao executável.

A partir da raiz do projeto de exemplo, configure e compile o executável.

~~~bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
~~~

## 2. Criar um PDF temporário com o Qt

Em `main.cpp`, defina `QT_QPA_PLATFORM` como `offscreen` antes de construir `QGuiApplication`. O aplicativo de console inicializa as classes de pintura do Qt sem uma exibição, executa as etapas de processamento em `main()` e é encerrado.

Abra um `QTemporaryFile` no diretório temporário do sistema. O Qt substitui `XXXXXX` no modelo por um valor exclusivo. Caso a abertura falhe, registre um erro e saia com o status `1`. Salve o nome de arquivo gerado e feche o descritor de arquivo para que `QPdfWriter` possa abrir o mesmo caminho. O objeto `QTemporaryFile` permanece no escopo para remover o arquivo quando `main()` for retornado. [Qt QTemporaryFile reference](https://doc.qt.io/qt-6/qtemporaryfile.html)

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

Passe o caminho temporário para `QPdfWriter`. Defina o tamanho da página como A4, a resolução como 300 DPI e o título e autor do documento. Verifique se o pintor está ativo antes de desenhar o texto de exemplo em Arial de 16 pontos. Chame `painter.end()` para finalizar a gravação antes que Aspose.PDF abra o arquivo.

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

## 3. Converter o PDF gerado pelo Qt em PDF/A-3a

O PDF temporário é a entrada para ambas as etapas de pós-processamento. Construa ambos os caminhos de saída a partir do diretório de trabalho atual. Utilize `toSystemString()` para converter os caminhos do Qt para o tipo `System::String` do SDK, e depois chame `convertToPdfA3a()` com o caminho temporário PDF e o caminho para `converted_pdfa_3a.pdf`.

O utilitário abre a fonte como um Aspose.PDF `Document` e passa `PDF_A_3A` em `PdfFormatConversionOptions`. Caso `Convert()` relate falha, o utilitário registra o erro e retorna `false`, e `main()` sai com o status `1`. Após a conversão bem-sucedida, o utilitário salva a cópia de arquivamento e retorna `true`.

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

## 4. Salvar uma cópia criptografada separada

Após a cópia de arquivamento ser salva, `main()` chama `createEncryptedPdf()` com o caminho original temporário PDF e o caminho para `encrypted.pdf`. O utilitário abre a fonte como uma nova instância de `Document`, aplica as configurações de criptografia e salva o resultado. Isso mantém a cópia de arquivamento disponível para validação pelo PDF/A.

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

A chamada `Encrypt()` utiliza `AESx256` e a predefinição de permissões `ForbidAll`. A senha de usuário vazia permite que o arquivo seja aberto sem exibição de prompt, e `Demo!123` é a senha de proprietário do exemplo. O `false` final corresponde ao valor da opção `usePdf20`. O `Save()` subsequente grava o arquivo criptografado.

Se qualquer etapa de processamento gerar uma exceção padrão do C++ , `main()` registra sua mensagem e retorna o status `1`. Quando ambos os salvamentos são bem-sucedidos, o aplicativo exibe seus caminhos e retorna o status `0`.

## 5. Executar o exemplo e verificar os resultados

A partir da raiz do projeto de exemplo, execute o executável em um diretório de trabalho gravável.

~~~bash
cd build
./SimplePdfIntegration
~~~

1. Verifique o console em busca de uma mensagem relatando ambos os caminhos de saída. Se a conversão PDF/A falhar, o programa será encerrado antes de criar a cópia criptografada.
2. Abra o `converted_pdfa_3a.pdf` e confirme que ele contém o texto desenhado pelo Qt. Para verificar a conformidade do PDF/A-3a com o veraPDF, execute `verapdf --flavour 3a converted_pdfa_3a.pdf`.
3. Abra o `encrypted.pdf` e inspecione suas propriedades de segurança em um leitor PDF que exiba criptografia e permissões.

No Linux, o `pdfinfo encrypted.pdf` do Poppler relata o `algorithm:AES-256` e indica que impressão, cópia, edição e anotações são proibidas. A fonte temporária PDF é removida ao encerrar o programa.

[Voltar para Trabalhar com PDFs no Qt](/pdf/pt/cpp/work-with-pdf-documents-in-qt/)
