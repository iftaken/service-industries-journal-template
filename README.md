# Service Industries Journal LaTeX Template

[![GitHub release](https://img.shields.io/github/release/iftaken/service-industries-journal-template/all.svg)](https://github.com/iftaken/service-industries-journal-template/releases)
[![Compile](https://github.com/iftaken/service-industries-journal-template/actions/workflows/compile.yml/badge.svg)](https://github.com/iftaken/service-industries-journal-template/actions/workflows/compile.yml)

心河Paper LaTeX 模板，适配 Taylor & Francis 旗下 **Service Industries Journal** 期刊格式要求。

## 关于期刊

Service Industries Journal 是服务管理领域的国际权威期刊，由 Taylor & Francis 出版。该期刊发表关于服务运营、服务业供应链、服务创新、数字化转型、服务质量、客户体验管理、服务营销等方向的高质量研究。

- **出版商**: Taylor & Francis
- **ISSN**: 0264-2069 (Print), 1743-9507 (Online)
- **官网**: https://www.tandfonline.com/toc/fsij20/current
- **范围**: 服务运营、服务业供应链、服务创新、数字化转型、服务质量、客户体验、服务营销、人力资源管理

## 快速开始

### 在线编译（推荐）

点击 [Use this template](https://github.com/iftaken/service-industries-journal-template/generate) 创建自己的论文仓库，GitHub Actions 会自动编译并在 Releases 中发布 PDF。

### 本地编译

#### 使用 Tectonic

```bash
tectonic -X compile main.tex
```

#### 使用 latexmk

```bash
latexmk -pdf main.tex
```

#### 使用 Make

```bash
make          # 编译生成 main.pdf
make clean    # 清理中间文件
```

### Docker 编译

```bash
docker run --rm --platform linux/amd64 \
  -v $(pwd):/app \
  -v ~/.cache/paper-tectonic:/root/.cache/Tectonic \
  crpi-b75iph3qtzyryyvz.cn-hangzhou.personal.cr.aliyuncs.com/paper-prod/paper-sandbox-cli:latest \
  tectonic -X compile main.tex
```

## 文件结构

```
.
├── main.tex              # 论文主文件
├── main.pdf              # 编译输出
├── references.bib        # 参考文献数据库
├── Makefile              # 编译快捷命令
├── latexmkrc             # latexmk 配置
├── init.sh               # 初始化脚本
├── .gitignore            # 排除编译产物
└── AGENTS.md             # Agent 配置
```

## 模板说明

本模板使用标准 `article` 文档类，配合 `natbib` 宏包和 APA 参考文献样式，适配 Taylor & Francis 旗下 Service Industries Journal 期刊投稿格式要求。

### 格式特点

| 设置 | 值 |
|------|-----|
| 文档类 | article（标准 LaTeX） |
| 字号 | 12pt |
| 纸张 | A4 |
| 字体 | Times New Roman（mathptmx） |
| 行距 | 双倍行距（投稿用） |
| 参考文献样式 | APA 作者-年制（natbib + apa） |
| 页边距 | 2.5 cm 四周 |

### 引用命令

- `\citet{key}`: 文本引用 — Author (Year)
- `\citep{key}`: 括号引用 — (Author, Year)
- `\bibliographystyle{apa}`: APA 参考文献格式

### 获取官方 interact.cls

Taylor & Francis 官方 `interact.cls` 文档类不可公开分发。本模板使用标准 `article` 类，格式设置参考 T&F 投稿指南。在最终投稿前，可从 Taylor & Francis Author Services 获取官方模板：

1. 访问 [Taylor & Francis Author Services](https://authorservices.taylorandfrancis.com/)
2. 下载 Service Industries Journal 专属 LaTeX 模板
3. 将 `interact.cls` 放入项目目录并调整文档类声明

## 示例内容

模板包含一篇关于「数据驱动的服务业供应链韧性：需求中断管理的多级框架」的示例论文，涉及：

- 服务业供应链管理 (Service Supply Chain Management)
- 供应链韧性 (Supply Chain Resilience)
- 数据驱动运营 (Data-Driven Operations)
- 需求中断管理 (Demand Disruption Management)
- 数字化转型 (Digital Transformation)
- 容量管理 (Capacity Management)
- 服务主导逻辑 (Service-Dominant Logic)
- 多级供应链 (Multi-Echelon Supply Chain)
- 动态能力理论 (Dynamic Capabilities Theory)

## 许可

本仓库所有文件采用 MIT License。
