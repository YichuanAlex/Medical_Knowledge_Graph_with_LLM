# Medical Knowledge Graph with LLM | 医学知识图谱与大语言模型

<div align="center">

**Medical AI | Knowledge Graph | Large Language Models | 医学 AI | 知识图谱 | 大语言模型**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![LLM](https://img.shields.io/badge/LLM-Medical%20Domain-green.svg)]()
[![Neo4j](https://img.shields.io/badge/Neo4j-Graph%20Database-blue.svg)](https://neo4j.com/)

**Author | 作者**: YichuanAlex (Zixi Jiang)  
**Email | 邮箱**: jiangzixi1527435659@gmail.com  
**Last Updated | 最后更新**: 2026-03-24

</div>

---

## Overview | 项目概述

**English:**  
This project integrates large language models (LLMs) with medical knowledge graphs to provide accurate, evidence-based medical responses. The system combines the reasoning capabilities of LLMs (Llama, Qwen, DeepSeek, GLM, etc.) with structured medical knowledge from Neo4j graph databases. It includes medical named entity recognition (NER), knowledge graph querying, and multi-agent collaboration for comprehensive medical question answering.

**中文:**  
本项目将大语言模型（LLMs）与医学知识图谱相结合，提供准确、循证的医学回答。系统结合了 LLMs（Llama、Qwen、DeepSeek、GLM 等）的推理能力和 Neo4j 图数据库的结构化医学知识。包括医学命名实体识别（NER）、知识图谱查询和多 agent 协作，用于全面的医学问答。

---

## Research Background | 研究背景

**English:**  
Medical AI systems face challenges in providing accurate, trustworthy responses. Pure LLM-based approaches may generate hallucinations or outdated information. Knowledge graphs provide structured, verified medical knowledge but lack flexibility in natural language understanding. This project addresses these limitations by combining LLMs with knowledge graphs for reliable medical AI assistance.

**中文:**  
医学 AI 系统在提供准确、可信的回答方面面临挑战。纯基于 LLM 的方法可能产生幻觉或过时信息。知识图谱提供结构化、验证的医学知识，但缺乏自然语言理解的灵活性。本项目通过将 LLMs 与知识图谱相结合来解决这些限制，实现可靠的医学 AI 辅助。

---

## Research Objectives | 研究目标

**English:**
1. Integrate multiple LLM models for medical text understanding
2. Build and query medical knowledge graphs using Neo4j
3. Implement medical named entity recognition for entity extraction
4. Develop multi-agent collaboration for comprehensive responses
5. Provide evidence-based medical answers with knowledge graph support

**中文:**
1. 集成多种 LLM 模型用于医学文本理解
2. 使用 Neo4j 构建和查询医学知识图谱
3. 实现医学命名实体识别用于实体提取
4. 开发多 agent 协作用于全面回答
5. 提供有知识图谱支持的循证医学回答

---

## Methodology | 研究方法

### 1. LLM Integration | LLM 集成

**English:**
- **Model Support**: Llama, Qwen, DeepSeek, GLM, and other medical LLMs
- **Model Loading**: Unified interface for loading different model architectures
- **Inference**: Efficient generation with medical domain optimization
- **Fine-tuning**: Domain-specific adaptation for medical tasks

**中文:**
- **模型支持**: Llama、Qwen、DeepSeek、GLM 等医学 LLMs
- **模型加载**: 加载不同模型架构的统一接口
- **推理**: 医学领域优化的有效生成
- **微调**: 医学任务的领域特定适配

### 2. Knowledge Graph Integration | 知识图谱集成

**English:**
- **Database**: Neo4j graph database for medical knowledge storage
- **Schema**: Diseases, symptoms, treatments, drugs, relationships
- **Querying**: Cypher queries for knowledge retrieval
- **Integration**: Combine LLM outputs with graph-based evidence

**中文:**
- **数据库**: Neo4j 图数据库用于医学知识存储
- **模式**: 疾病、症状、治疗、药物、关系
- **查询**: Cypher 查询用于知识检索
- **集成**: 将 LLM 输出与基于图谱的证据相结合

### 3. Medical Named Entity Recognition | 医学命名实体识别

**English:**
- **Model**: Hugging Face transformers for NER
- **Entities**: Diseases, symptoms, drugs, procedures, anatomy
- **Training**: Fine-tuned on medical corpora
- **Inference**: Real-time entity extraction from medical text

**中文:**
- **模型**: Hugging Face transformers 用于 NER
- **实体**: 疾病、症状、药物、手术、解剖
- **训练**: 在医学语料上微调
- **推理**: 从医学文本实时提取实体

### 4. Multi-Agent Collaboration | 多 Agent 协作

**English:**
- **Agent Roles**: 
  - Query understanding agent
  - Knowledge retrieval agent
  - Response generation agent
  - Fact-checking agent
- **Collaboration**: Agents work together to produce accurate responses
- **Validation**: Cross-verify information from multiple sources

**中文:**
- **Agent 角色**: 
  - 查询理解 agent
  - 知识检索 agent
  - 回答生成 agent
  - 事实核查 agent
- **协作**: Agents 协作产生准确回答
- **验证**: 从多个来源交叉验证信息

---

## Project Structure | 项目结构

```
LLM-medical-KG-main/
│
├── README.md                              # Project documentation | 项目文档
├── requirements.txt                       # Python dependencies | Python 依赖
├── setup.py                               # Package setup | 包设置
│
├── multi_agent.py                         # Multi-agent system | 多 agent 系统
│   ├── load_model()                       # Load LLM models | 加载 LLM 模型
│   ├── connect_neo4j()                    # Connect to graph DB | 连接图数据库
│   ├── generate_response()                # Generate medical response | 生成医学回答
│   └── query_knowledge_graph()            # Query Neo4j | 查询 Neo4j
│
├── cmner.py                               # Medical NER | 医学命名实体识别
│   ├── NER class                          # Named entity recognition | 命名实体识别
│   ├── extract_entities()                 # Extract medical entities | 提取医学实体
│   └── load_ner_model()                   # Load NER model | 加载 NER 模型
│
├── kg_integration.py                      # Knowledge graph integration | 知识图谱集成
│   ├── build_graph()                      # Build medical KG | 构建医学 KG
│   ├── query_graph()                      # Query medical knowledge | 查询医学知识
│   └── integrate_llm_kg()                 # Combine LLM + KG | 结合 LLM + KG
│
├── model_configs/                         # Model configurations | 模型配置
│   ├── llama_config.json                  # Llama model config | Llama 模型配置
│   ├── qwen_config.json                   # Qwen model config | Qwen 模型配置
│   ├── deepseek_config.json               # DeepSeek config | DeepSeek 配置
│   └── glm_config.json                    # GLM model config | GLM 模型配置
│
├── data/                                  # Medical data | 医学数据
│   ├── raw/                               # Raw medical data | 原始医学数据
│   ├── processed/                         # Processed data | 处理后数据
│   └── kg_exports/                        # KG export files | KG 导出文件
│
├── knowledge_graph/                       # Knowledge graph files | 知识图谱文件
│   ├── schema/                            # Graph schema | 图谱模式
│   ├── nodes/                             # Node definitions | 节点定义
│   └── relationships/                     # Relationship definitions | 关系定义
│
├── models/                                # Trained models | 训练模型
│   ├── ner_model/                         # NER model checkpoint | NER 模型检查点
│   └── llm_finetuned/                     # Fine-tuned LLM | 微调 LLM
│
└── examples/                              # Usage examples | 使用示例
    ├── medical_qa.py                      # Medical Q&A example | 医学问答示例
    └── kg_query_example.py                # KG query example | KG 查询示例
```

---

## Key Features | 主要特性

**English:**
1. **Multi-LLM Support**: Unified interface for Llama, Qwen, DeepSeek, GLM
2. **Knowledge Graph Integration**: Neo4j-based medical knowledge storage and retrieval
3. **Medical NER**: Accurate entity extraction from medical text
4. **Multi-Agent System**: Collaborative agents for comprehensive responses
5. **Evidence-Based Answers**: Combine LLM generation with KG evidence
6. **Scalable Architecture**: Easy to add new models and knowledge sources

**中文:**
1. **多 LLM 支持**: Llama、Qwen、DeepSeek、GLM 的统一接口
2. **知识图谱集成**: 基于 Neo4j 的医学知识存储和检索
3. **医学 NER**: 从医学文本准确提取实体
4. **多 Agent 系统**: 协作 agents 用于全面回答
5. **循证回答**: 将 LLM 生成与 KG 证据相结合
6. **可扩展架构**: 易于添加新模型和知识源

---

## Installation and Usage | 安装与使用

### Prerequisites | 前置条件

**English:**
- Python 3.8 or higher
- Neo4j database (local or cloud instance)
- GPU for LLM inference (recommended)
- Hugging Face transformers

**中文:**
- Python 3.8 或更高版本
- Neo4j 数据库（本地或云实例）
- LLM 推理用 GPU（推荐）
- Hugging Face transformers

### Installation Steps | 安装步骤

**English:**
```bash
# 1. Clone the repository
git clone https://github.com/YichuanAlex/Medical_KG_LLM.git

# 2. Navigate to project directory
cd LLM-medical-KG-main

# 3. Install dependencies
pip install -r requirements.txt

# 4. Install Neo4j driver
pip install neo4j
```

**中文:**
```bash
# 1. 克隆仓库
git clone https://github.com/YichuanAlex/Medical_KG_LLM.git

# 2. 进入项目目录
cd LLM-medical-KG-main

# 3. 安装依赖
pip install -r requirements.txt

# 4. 安装 Neo4j 驱动
pip install neo4j
```

### Configuration | 配置

**English:**
```python
# Configure Neo4j connection
NEO4J_URI = "bolt://localhost:7687"
NEO4J_USER = "neo4j"
NEO4J_PASSWORD = "your_password"

# Configure LLM model
MODEL_NAME = "llama-2-7b"  # or qwen, deepseek, glm
MODEL_PATH = "/path/to/model"
```

**中文:**
```python
# 配置 Neo4j 连接
NEO4J_URI = "bolt://localhost:7687"
NEO4J_USER = "neo4j"
NEO4J_PASSWORD = "your_password"

# 配置 LLM 模型
MODEL_NAME = "llama-2-7b"  # 或 qwen, deepseek, glm
MODEL_PATH = "/path/to/model"
```

### Usage Example | 使用示例

**English:**
```python
from multi_agent import load_model, connect_neo4j, generate_response

# Load LLM model
model = load_model("llama")

# Connect to Neo4j
graph_db = connect_neo4j(NEO4J_URI, NEO4J_USER, NEO4J_PASSWORD)

# Generate medical response
question = "What are the symptoms of diabetes?"
response = generate_response(model, graph_db, question)
print(response)
```

**中文:**
```python
from multi_agent import load_model, connect_neo4j, generate_response

# 加载 LLM 模型
model = load_model("llama")

# 连接 Neo4j
graph_db = connect_neo4j(NEO4J_URI, NEO4J_USER, NEO4J_PASSWORD)

# 生成医学回答
question = "糖尿病的症状有哪些？"
response = generate_response(model, graph_db, question)
print(response)
```

---

## License | 许可证

**English:**
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

**中文:**
本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件。

---

## Contact | 联系方式

**English:**
- **Author**: Zixi Jiang (YichuanAlex)
- **Email**: jiangzixi1527435659@gmail.com
- **GitHub**: https://github.com/YichuanAlex

**中文:**
- **作者**: 姜子曦 (YichuanAlex)
- **邮箱**: jiangzixi1527435659@gmail.com
- **GitHub**: https://github.com/YichuanAlex

---

## Keywords | 关键词

**English:**  
Medical AI, Knowledge Graph, Large Language Models, LLM, Neo4j, Named Entity Recognition, NER, Healthcare, Multi-Agent Systems, Deep Learning, Medical Q&A

**中文:**  
医学 AI、知识图谱、大语言模型、LLM、Neo4j、命名实体识别、NER、医疗、多 Agent 系统、深度学习、医学问答

---

<div align="center">

**Thank you for your interest in this project!**  
**感谢您对本项目的关注!**

⭐ **If you find this project helpful, please give it a star!**  
**如果您觉得本项目有帮助，请给个星星!**

</div>
