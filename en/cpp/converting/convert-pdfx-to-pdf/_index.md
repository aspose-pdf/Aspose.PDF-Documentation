---
title: Convert PDF/A and PDF/UA to PDF in C++
linktitle: Convert PDF/A and PDF/UA to PDF
type: docs
weight: 120
url: /cpp/convert-pdfa-to-pdf/
aliases:
    - /cpp/convert-pdfua-to-pdf/
description: Remove PDF/A or PDF/UA compliance information and save the result as a regular PDF using Aspose.PDF for C++.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Remove PDF/A or PDF/UA Compliance Information in C++
Abstract: Open an existing PDF/A or PDF/UA document and remove its compliance information with the Document API. Removing PDF/UA compliance information does not automatically remove all document tags.
---

Use the Document API to remove PDF/A or PDF/UA compliance information and save the result as a regular PDF. Choose the method that matches the input document.

Configure the Aspose.PDF for C++ SDK and create the output directory before running an example. Each function takes an existing input file and a writable output path.

## Remove PDF/A compliance information

Open a PDF/A document and remove its PDF/A compliance information before saving.

This operation removes PDF/A compliance information. It does not convert the document to another archival PDF standard.

1. Open the input PDF/A file as a [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Call [RemovePdfaCompliance()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/removepdfacompliance/).
1. Save the output file with [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertPDFAtoPDF(String path_infile, String path_outfile)
	{
		auto document = MakeObject<Document>(path_infile);
		// Remove PDF/A compliance information
		document->RemovePdfaCompliance();
		// Save updated document
		document->Save(path_outfile);
	}
}
```

## Remove PDF/UA compliance information

Call RemovePdfUaCompliance() before saving. Removing compliance information does not itself remove all document tags.

1. Open the input PDF/UA document.
1. Call [Document::RemovePdfUaCompliance()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/removepdfuacompliance/).
1. Save the result as PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfUaToPdf(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	document->RemovePdfUaCompliance();
	document->Save(outputFile);
}
}
```

## Related conversion guides

- [PDF Conversion](/pdf/cpp/converting/)
- [Convert PDF to PDF/A, PDF/E, and PDF/X](/pdf/cpp/convert-pdf-to-pdfx/)
