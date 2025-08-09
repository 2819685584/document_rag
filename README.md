# Qwen3 RAG Chat Application

[//]: # (![demo]&#40;./assets/demo.gif&#41;)

一个基于 Streamlit、LlamaIndex 和 Nebius AI 的 Qwen3 模型构建的 RAG 聊天应用程序。
允许用户上传 PDF 文档，并通过 AI 驱动的聊天界面与文档进行交互。

## 特点

- 📄 PDF 文档上传与预览
- 💬 交互式聊天界面
- 🤖 基于 Qwen3-235B-A22B 模型
- 🔍 使用 LlamaIndex 实现高级 RAG
- 🎯 采用 BAAI/bge-en-icl 提供高质量向量嵌入
- 🔄 实时文档处理
- 💭 透明的 AI 推理展示

## 前置条件

- Python 3.10
- [Nebius AI Studio](https://studio.nebius.com/) Account
- Nebius AI [API Keys](https://studio.nebius.com/?modals=create-api-key)

## 安装步骤

1. 克隆代码仓库

```bash
git clone https://github.com/Arindam200/awesome-ai-apps.git
cd rag_apps/qwen3_rag
```

2. 安装依赖包：

```bash
pip install -r requirements.txt
```

3. 配置环境变量：
   在项目根目录创建 `.env` 文件，并添加 Nebius API 密钥：

```
NEBIUS_API_KEY=your_api_key_here
```

## 使用方法

1. 运行 Streamlit 应用：

```bash
streamlit run main.py
```

2. 打开浏览器并访问终端输出的本地地址（通常是 http://localhost:8501）

3. 在侧边栏上传 PDF 文档

4. 开始与文档进行聊天！

## 功能详情

### 文档处理

+ 支持 PDF 文件上传

+ 侧边栏实时文档预览

+ 通过 LlamaIndex 自动建立文档索引

### 聊天界面

+ 简洁直观的聊天 UI

+ 支持多种消息类型

+ 提供清除聊天记录功能

+ 可展开的 AI 推理过程显示

### 模型选项

- 主模型：Qwen3-235B-A22B
- 备用模型：DeepSeek-V3
- 向量嵌入模型：BAAI/bge-en-icl

## 架构

该应用由以下部分组成：

- 使用 Streamlit 构建网页界面
- 使用 LlamaIndex 进行文档处理与 RAG 实现
- 使用 LlamaIndex 进行文档处理与 RAG 实现
- 使用 PyPDF2 处理 PDF 文件

