# LangChain Learning

LangChain 学习项目，包含 Prompt模板、输出解析器、链、记忆管理、RAG、工具等核心概念实践。

## 环境配置

1. 创建虚拟环境
```bash
python3 -m venv venv
source venv/bin/activate
```

2. 安装依赖
```bash
pip install -r requirements.txt
```

3. 配置 API Key
```bash
cp .env.example .env
# 编辑 .env 填入你的 DeepSeek API Key
```

## 启动 Jupyter

```bash
source venv/bin/activate
jupyter notebook
```

## 目录结构

```
langchain-learning/
├── venv/                # 虚拟环境
├── .env                 # API密钥（不提交）
├── .env.example         # 密钥模板
├── requirements.txt     # 依赖清单
├── README.md            # 项目说明
└── notebooks/           # Jupyter笔记本
    ├── 01_prompt_template.ipynb
    ├── 02_output_parser.ipynb
    ├── 03_chains.ipynb
    ├── 04_memory.ipynb
    ├── 05_rag.ipynb
    └── 06_tools.ipynb
```

## 学习路径

1. Prompt模板 - 动态构建提示词
2. 输出解析器 - 结构化模型输出
3. 链 - LCEL工作流
4. 记忆管理 - 多轮对话
5. RAG - 知识库检索
6. 工具深入 - 自定义工具扩展模型能力

## 模型配置

本项目使用 DeepSeek 模型，兼容 OpenAI API 格式。