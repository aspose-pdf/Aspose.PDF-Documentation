---
title: Criar documentos PDF em C++
linktitle: Criar documentos PDF
type: docs
weight: 10
url: /pt/cpp/create-pdf-document/
description: Criar documentos PDF a partir de texto e tornar PDFs digitalizados pesquisáveis com Tesseract OCR usando Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Criar PDFs de texto e documentos digitalizados pesquisáveis em C++
Abstract: Saiba como criar uma página PDF contendo texto com Aspose.PDF for C++. Utilize uma chamada de retorno externa hOCR do Tesseract para adicionar texto pesquisável a um PDF digitalizado, ou renderize páginas como imagens e combine a saída do Tesseract PDF.
---

Criar documentos PDF a partir de texto e tornar PDFs digitalizados pesquisáveis com Tesseract OCR usando Aspose.PDF for C++.

Os exemplos abaixo cobrem três fluxos de trabalho: criar um novo documento, adicionar texto de OCR por meio de um retorno de chamada hOCR e reconstruir um documento a partir de páginas renderizadas. Cada função aceita um caminho de PDF por meio de `outputFile`. Os exemplos de OCR também aceitam um PDF existente por meio de `inputFile`.

## Criar um PDF com texto

O exemplo a seguir cria um PDF de uma única página contendo **Hello World!**. O parâmetro `outputFile` especifica o caminho de destino do PDF. Um novo `Document` não possui páginas, portanto adicione uma página antes de adicionar texto.

1. Crie um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Adicione uma página por meio de [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Adicione um [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) contendo Hello World! aos parágrafos da página.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateNewDocument(String outputFile) {
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Hello World!"));
    document->Save(outputFile);
}
```

## Criar um PDF pesquisável com um retorno de chamada hOCR

Instalar o Tesseract e os dados de idioma necessários separadamente. O retorno de chamada invoca um executável OCR externo; o Aspose.PDF consome sua saída hOCR para adicionar texto pesquisável ao PDF escaneado. hOCR contém o texto reconhecido e sua posição dentro da imagem.

Definir `tesseractExecutable` como o executável instalado e `language` como um código de idioma instalado, como `eng`. Definir `tessdata` como o diretório de dados do seu idioma. O exemplo passa esse caminho para o Tesseract por meio de `TESSDATA_PREFIX`.

A função `CreateSearchablePdf` abre o PDF escaneado e passa um retorno de chamada `Document::CallBackGetHocr` para `Convert(callback, true)`. O retorno de chamada grava cada imagem fornecida em um bitmap temporário e aguarda a conclusão do processamento pelo Tesseract. Seu objeto de limpeza remove o bitmap e o arquivo hOCR quando o retorno de chamada é concluído ou ocorre uma exceção.

1. Fornecer o caminho do executável do Tesseract e um código de idioma OCR instalado.
1. Crie uma função de retorno (callback) `Document::CallBackGetHocr` que salve cada imagem como um mapa de bits temporário.
1. Execute o Tesseract para gerar hOCR e verifique seu código de saída.
1. Leia a saída do hOCR e remova os arquivos temporários.
1. Abra o PDF de entrada como uma [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Chame [Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) com a função de retorno e verifique o resultado retornado.
1. Salve o resultado com [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <filesystem>
#include <functional>
#include <system/diagnostics/process.h>
#include <system/diagnostics/process_start_info.h>
#include <system/diagnostics/process_window_style.h>
#include <system/console.h>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/path.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateSearchablePdf(String inputFile, String outputFile)
{
	String tesseractExecutable ( u"C:\\Program Files\\Tesseract-OCR\\tesseract.exe");
	String language ( u"eng");

    Document::CallBackGetHocr callback(
        std::function<String(const SharedPtr<System::Drawing::Image>&)>(
        [tesseractExecutable, language](const SharedPtr<System::Drawing::Image>& image) {
            const auto tempFile = System::IO::Path::GetTempFileNameSafe();
            struct TemporaryFiles {
                String path;
                ~TemporaryFiles() {
                    std::error_code error;
                    std::filesystem::remove(std::filesystem::path(path.ToWCS()), error);
                    std::filesystem::remove(std::filesystem::path((path + u".hocr").ToWCS()), error);
                }
            } cleanup{tempFile};
            auto bitmap = MakeObject<System::Drawing::Bitmap>(image);
            bitmap->Save(tempFile, System::Drawing::Imaging::ImageFormat::get_Bmp());
            const auto arguments = String::Format(u"\"{0}\" \"{0}\" -l \"{1}\" hocr", tempFile, language);
            auto info = MakeObject<Diagnostics::ProcessStartInfo>(tesseractExecutable, arguments);
			const String tessdata(u"C:\\Program Files\\Tesseract-OCR\\tessdata");
			info->get_EnvironmentVariables()->Add(u"TESSDATA_PREFIX", tessdata);
            info->set_UseShellExecute(false);
            info->set_CreateNoWindow(false);
            info->set_WindowStyle(Diagnostics::ProcessWindowStyle::Normal);
            auto process = Diagnostics::Process::Start(info);
            if (process == nullptr) {
                throw InvalidOperationException(u"Could not start Tesseract.");
            }
            process->WaitForExit();
            if (process->get_ExitCode() != 0) {
                throw InvalidOperationException(u"Tesseract failed to generate hOCR.");
            }
            return System::IO::File::ReadAllText(tempFile + u".hocr");
        }));
    auto document = MakeObject<Document>(inputFile);
    if (!document->Convert(callback, true)) {
        throw InvalidOperationException(u"Searchable PDF conversion failed.");
    }
    document->Save(outputFile);
}
```

## Criar um PDF pesquisável a partir das páginas renderizadas

O exemplo `CreateSearchablePdf2` utiliza a saída PDF do Tesseract em vez de um retorno de chamada hOCR. Ele renderiza cada página de origem como uma imagem PNG a 600 DPI, executa o Tesseract para criar um PDF pesquisável para essa imagem e mescla os PDFs gerados na ordem das páginas. A saída é reconstruída a partir das imagens renderizadas, portanto, os elementos interativos existentes e a estrutura do documento não são preservados por este fluxo de trabalho.

Instale o Tesseract e os dados linguísticos necessários antes de executar o exemplo. Atualize `tesseractExecutable`, `language` e `tessdata` para a sua instalação. O diretório de saída já deve existir e ser gravável. Este exemplo reutiliza `page.png` e `page.pdf` nesse diretório; utilize um diretório dedicado sem arquivos com esses nomes e evite execuções sobrepostas. Os arquivos temporários são excluídos após cada mesclagem bem-sucedida, mas podem permanecer caso o processamento falhe.

1. Abra o PDF de entrada como um [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Crie um `PngDevice` com resolução de 600 DPI.
1. Defina os caminhos dos arquivos temporários no diretório de saída.
1. Crie um documento vazio para o resultado combinado.
1. Renderize cada página no arquivo temporário PNG e feche o fluxo de saída.
1. Execute o Tesseract com a opção de saída `pdf` e verifique seu código de saída.
1. Mescle o PDF da página gerada no documento de resultado.
1. Exclua a imagem temporária e o PDF da página.
1. Salve o PDF combinado e pesquisável em `outputFile`.

```cpp
#include <filesystem>
#include <functional>
#include <system/diagnostics/process.h>
#include <system/diagnostics/process_start_info.h>
#include <system/diagnostics/process_window_style.h>
#include <system/console.h>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/path.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateSearchablePdf2(String inputFile, String outputFile)
{
	String tesseractExecutable ( u"C:\\Program Files\\Tesseract-OCR\\tesseract.exe");
	String language (u"eng");
	String tessdata(u"C:\\Program Files\\Tesseract-OCR\\tessdata");

	auto document = MakeObject<Document>(inputFile);
	auto pngDevice = MakeObject<Aspose::Pdf::Devices::PngDevice>(MakeObject<Aspose::Pdf::Devices::Resolution>(600));
	String outputDirectory = System::IO::Path::GetDirectoryName(outputFile);
    String tempImage = System::IO::Path::Combine(outputDirectory, u"page.png");
    String tempDoc = System::IO::Path::Combine(outputDirectory, u"page");
    String tempPdf = System::IO::Path::Combine(outputDirectory, u"page.pdf");
    String tempLog = System::IO::Path::Combine(outputDirectory, u"page.log");

	auto resultDocument = MakeObject<Document>();
	const auto arguments = String::Format(u"\"{0}\" \"{1}\" -l {2} --tessdata-dir \"{3}\" pdf", tempImage, tempDoc, language, tessdata);
	System::Console::WriteLine(u"Running Tesseract with arguments: " + arguments);
	for (const auto& page : document->get_Pages())
	{
		auto stream = System::IO::File::OpenWrite(tempImage);
		pngDevice->Process(page, stream);
		stream->Close();

		auto info = MakeObject<Diagnostics::ProcessStartInfo>(tesseractExecutable, arguments);
		info->set_UseShellExecute(false);
		info->set_CreateNoWindow(true);
		info->set_WindowStyle(Diagnostics::ProcessWindowStyle::Normal);
		auto process = Diagnostics::Process::Start(info);
		if (process == nullptr) {
		    throw InvalidOperationException(u"Could not start Tesseract.");
		}
		process->WaitForExit();
		if (process->get_ExitCode() != 0) {
		    throw InvalidOperationException(u"Tesseract failed to generate hOCR.");
		}

		resultDocument->Merge(MakeArray<String>({ tempPdf }));

		System::IO::File::Delete(tempImage);
		System::IO::File::Delete(tempPdf);
	}

	resultDocument->Save(outputFile);
}
```
