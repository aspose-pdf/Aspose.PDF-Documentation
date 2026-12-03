---
title: 在 C++ 中处理 PDF 工件
linktitle: 处理工件
type: docs
weight: 170
url: /zh/cpp/artifacts/
description: 在 C++ 中添加、检查和移除 PDF 工件，包括背景、水印、页眉、页脚以及 Bates 编号。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中管理 PDF 页面工件
Abstract: 选择任务指南，以添加和移除 PDF 工件、读取水印详细信息以及统计分页工件子类型。示例使用原生 C++ 工件 API。
---

PDF 工件代表页面元素，例如装饰性背景、循环的页眉和页脚以及水印。在标记的 PDF 中，工件将这些元素与有意义的文档内容区分开来。

## 选择指南

### 添加工件

- [添加背景 ](/pdf/zh/cpp/add-backgrounds/)
- [添加水印 ](/pdf/zh/cpp/add-watermarks/)
- [添加 Bates 编号 ](/pdf/zh/cpp/add-bates-numbering/)
- [添加页眉和页脚 ](/pdf/zh/cpp/artifacts-header-footer/)

### 检查工件

- [按子类型统计分页工件 ](/pdf/zh/cpp/counting-artifacts/)
- [提取水印详情 ](/pdf/zh/cpp/extract-watermarks/)

### 删除工件

- [移除背景 ](/pdf/zh/cpp/remove-backgrounds/)
- [移除水印 ](/pdf/zh/cpp/remove-watermarks/)
- [删除 Bates 编号 ](/pdf/zh/cpp/remove-bates-numbering/)
- [删除页眉和页脚 ](/pdf/zh/cpp/remove-headers-footers/)

## 使用 artifact API

使用 [Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) 来访问 [ArtifactCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/).。[Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) 基类为 [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/), [WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/), [HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/), [FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/), 和 [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/) 提供通用属性。

| 任务 | API 属性和方法 |
| --- | --- |
| 对工件进行分类 | 检查 `get_Type()` 和 `get_Subtype()`。 |
| 读取水印详细信息 | 使用 `get_Text()` 和 `get_Rectangle()`。 |
| 配置文本 | 使用 `get_TextState()` 或 `SetTextAndState()`。 |
| 配置放置 | 设置工件对齐方式和边距。 |
| 配置外观 | 设置旋转和不透明度；使用 `set_IsBackground(true)` 将放置在页面内容后面。 |
| 添加或删除工件 | 调用 `ArtifactCollection::Add()` 或 `Delete()`。 |

大多数示例处理第一页。Bates 编号使用文档页面集合；两个 C++ 添加示例也会附加两页空白页。删除指南说明了它们删除的人工工件分类。
