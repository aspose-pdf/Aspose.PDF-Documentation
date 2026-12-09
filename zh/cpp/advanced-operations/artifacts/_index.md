---
title: "在 C++ 中处理 PDF 文档对象"
linktitle: "处理文档对象"
type: docs
weight: 170
url: /zh/cpp/artifacts/
description: "在 C++ 中添加、检查和移除 PDF 文档对象，包括背景、水印、页眉、页脚和 Bates 编号。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "管理 PDF 页面对象在 C++ 中"
Abstract: "选择用于添加和移除 PDF 文档对象、阅读水印详情以及统计分页对象子类型的指南。示例使用原生 C++ 对象 API。"
---

PDF 文档对象代表页面元素，如装饰性背景、连续页眉和页脚以及水印。在带标签的 PDF 中，文档对象将这些元素与有意义的文档内容区分开。

## 选择向导

### 添加文件

- [添加背景](/pdf/zh/cpp/add-backgrounds/)
- [添加水印](/pdf/zh/cpp/add-watermarks/)
- [添加页码](/pdf/zh/cpp/add-bates-numbering/)
- [添加页眉和页脚](/pdf/zh/cpp/artifacts-header-footer/)

### 检查文件

- [按子类型统计分页人工制品](/pdf/zh/cpp/counting-artifacts/)
- [提取水印详情](/pdf/zh/cpp/extract-watermarks/)

### 移除人工制品

- [移除背景](/pdf/zh/cpp/remove-backgrounds/)
- [移除水印](/pdf/zh/cpp/remove-watermarks/)
- [删除 Bates 编号](/pdf/zh/cpp/remove-bates-numbering/)
- [删除页眉和页脚](/pdf/zh/cpp/remove-headers-footers/)

## 使用 artifact API

使用 [Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) 访问 [ArtifactCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/)。[Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) 基类为 [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/)、[WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/)、[HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/)、[FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/) 和 [BatesNArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/batesnartifact/) 提供通用属性。

| 任务 | API 属性和方法 |
| --- | --- |
| 分类 artifact | 检查 `get_Type()` 和 `get_Subtype()`。 |
| 查看水印详情 | 使用 `get_Text()` 和 `get_Rectangle()`。 |
| 配置文本 | 使用 `get_TextState()` 或 `SetTextAndState()`。 |
| 配置位置 | 设置构件对齐和边距。 |
| 配置外观 | 设置旋转和不透明度；使用 `set_IsBackground(true)` 以将构件置于页面内容后方。 |
| 添加或删除构件 | 调用 `ArtifactCollection::Add()` 或 `Delete()`。 |

大多数示例处理第一页。 Bates 编号使用文档页面集合；两个 C++ 添加示例也附加两页空白页。删除指南说明它们删除的构件分类。
