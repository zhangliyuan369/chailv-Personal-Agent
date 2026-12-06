# 商旅个人智能助手

一个面向差旅场景的多智能体助手。项目通过自然语言理解出行需求，组合多个 Skill 完成政策问答、行程规划、费用估算与方案比较，并通过对话记忆提供连续交互。支持命令行和 Web 两种使用方式。

![系统架构](文档/assets/architecture.png)

## 功能特性

- **行程规划**：根据目的地、日期、天数和个人偏好生成行程，结合约束求解与结果校验；信息不足时主动追问。
- **差旅知识问答**：基于本地知识库检索差旅标准、报销政策和预订指南，结合向量检索、关键词检索与可选重排序。
- **出行辅助**：提供费用预估、预算检查、行程冲突检查、方案比较、天气与相关信息查询。
- **个性化记忆**：记录用户偏好与行程，结合会话上下文支持多轮对话和行程调整。
- **可视化界面**：通过聊天、行程时间轴、地图、洞察与历史足迹页面查看结果。
- **工程化保障**：支持任务持久化与恢复、输出校验、请求幂等、重试与熔断、执行追踪和指标采集。

![聊天界面](文档/assets/frontend_images/聊天页_卡片与足迹入口.png)

## 技术架构

后端使用 Python、FastAPI 和 AgentScope；前端使用 Next.js、React、TypeScript 和 MapLibre。意图识别负责生成调度计划，Skill 调度器按依赖组织信息查询与分析任务；行程规划使用 OR-Tools CP-SAT 辅助求解。知识检索使用 Milvus Lite 和本地嵌入模型。PostgreSQL、Redis 和 pi-durable 分别用于长期记忆、缓存及任务持久化；服务不可用时可降级到本地路径。

```text
用户 → CLI / Web → FastAPI → 意图识别 → Skill 调度 → 汇总、校验与记忆更新
                                      ├─ 信息查询、知识检索、偏好与记忆
                                      └─ 行程规划、费用估算、比较与冲突检查
```

## 快速开始

### 环境准备

- Python 3.13（原运行文档使用 3.13.5）
- Node.js 22.19 或更高版本及 npm
- 一个 OpenAI 兼容模型服务的 Base URL、API Key 和模型名称
- 知识库功能需要本地 `bge-m3` 嵌入模型，放在 `data/models/bge-m3/`；该目录未提交到仓库。可选的重排序模型及配置细节见[关键代码说明](文档/关键代码说明.md)。

以下命令以 Windows PowerShell 为例，在仓库根目录执行。其他平台可参考[运行文档](文档/如何运行.md)。

```powershell
git clone https://github.com/zhangliyuan369/-Personal-Agent.git
cd .\-Personal-Agent
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

配置模型服务（在启动后端和可选服务的终端中均需设置）：

```powershell
$env:AIGC_BASE_URL = "你的 OpenAI 兼容服务地址"
$env:AIGC_APP_ID = "你的 API Key"
$env:FILL_THOUGHT_MODEL = "你的模型名称"
```

配置也可在 `config.py` 中查看。建议使用环境变量，避免将密钥提交到仓库。

准备好嵌入模型后，初始化知识库：

```powershell
python skills/ask-question/script/init_knowledge_base.py
```

该脚本处理 `skills/ask-question/data/documents/` 下的文档并建立本地索引。模型文件不在仓库中，需自行获取；若未准备模型，知识库相关功能无法按上述方式初始化。

### 启动 Web 应用

分别打开两个终端，后端终端激活虚拟环境并设置模型环境变量：

```powershell
# 终端 1：Python API
python -m uvicorn server:app --host 0.0.0.0 --port 8000
```

```powershell
# 终端 2：Web 前端
cd web-next
npm install
npm run dev
```

访问 [http://localhost:3000](http://localhost:3000)。

也可以在已激活虚拟环境并配置模型的终端中运行 `python cli.py`，使用命令行交互。输入 `help` 可查看可用命令。

### 可选：任务持久化服务

pi-durable 提供任务 checkpoint 和恢复能力；不启动时后端会降级到本地执行路径。在新终端中设置与后端相同的模型地址和 API Key，并指定模型：

```powershell
$env:AIGC_BASE_URL = "你的 OpenAI 兼容服务地址"
$env:AIGC_APP_ID = "你的 API Key"
$env:INTENT_MODEL = "你的模型名称"
cd services/pi-durable
npm install
npm run build
npm start
```

默认监听 `127.0.0.1:8788`，再启动 Python API。也可设置 `PI_DURABLE_ENABLED=0` 关闭该服务的调用。PostgreSQL 和 Redis 同样是可选组件：连接失败时分别降级为本地 JSON 和进程内存；连接参数及数据库初始化方法见[运行文档](文档/如何运行.md)和 `config.py`。

## 项目结构

```text
├── agents/                 # 意图识别、Skill 调度与注册
├── context/                # 短期和长期记忆
├── skills/                 # 差旅 Skill 定义及部分实现
├── services/pi-durable/    # Node.js 持久化任务服务
├── utils/                  # 契约、校验、追踪与容错等工具
├── web-next/               # Next.js 前端
├── tests/eval/             # 评测数据、运行入口与评分工具
├── 文档/                   # 运行说明、架构与界面截图
├── cli.py                  # 命令行入口
├── server.py               # FastAPI 入口
├── config.py               # 模型、存储及服务配置
└── requirements.txt        # Python 依赖
```

## 测试与评测

```powershell
# Python 检查与评测入口
python tests/eval/run_eval.py

# pi-durable 测试
cd services/pi-durable
npm test
```

端到端评测涉及模型调用，可能产生费用；运行结果写入 `tests/results/`。评测覆盖意图路由、端到端结果、多轮场景及部分确定性校验，详细说明见[运行文档](文档/如何运行.md)。

## 更多文档

- [运行与评测说明](文档/如何运行.md)
- [架构与关键代码说明](文档/关键代码说明.md)
- [Skill 说明](skills/README.md)
