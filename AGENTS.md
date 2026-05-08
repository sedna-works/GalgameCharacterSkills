# AGENTS.md — GalgameCharacterSkills

> 本文件面向 AI 编程助手。阅读者应对本项目一无所知，所有信息均基于当前代码库的实际内容编写，不做假设与泛化。

---

## 项目概述

**GalgameCharacterSkills** 是一个基于 Flask 的本地 Web 工具，用于从 Galgame/视觉小说/任意长文本中蒸馏单个角色的信息，并生成：

1. **结构化摘要（summary）** — 对文本切片后逐段归纳角色信息
2. **技能包（skills）** — 基于摘要生成角色技能描述
3. **角色卡（character card）** — 生成适用于 SillyTavern 的 JSON/PNG 角色卡

项目支持 VNDB 信息增强（可选）、任务中断后的 checkpoint 恢复、以及并发切片处理。

- **语言**：Python >= 3.10
- **主要框架**：Flask 3.0.3 + Flask-CORS
- **LLM 交互**：通过 `litellm` 统一适配多种模型提供商
- **前端**：单页 HTML 模板（`galgame_character_skills/web/index.html`），由 Flask 直接托管
- **项目管理**：`setuptools`（`pyproject.toml`）

---

## 启动与运行

### 安装依赖

```bash
# 推荐以可编辑模式安装（会同时安装 pyproject.toml 中的依赖）
pip install -e .

# 或仅安装 requirements.txt 中的锁定版本
pip install -r requirements.txt
```

### 配置

项目根目录下创建 `.env` 文件（已从 `.env.example` 复制）：

```bash
cp .env.example .env
```

关键环境变量（均以 `GCS_` 为前缀）：

| 变量名 | 说明 |
|--------|------|
| `GCS_BASEURL` | LLM 服务 Base URL，如 `https://api.openai.com/v1` 或 `http://localhost:11434/v1`。目前需手动确认是否带 `/v1`。 |
| `GCS_MODELNAME` | 模型名称，如 `openai/gpt-4o-mini`、`ollama/llama3` |
| `GCS_APIKEY` | 对应服务的 API Key |
| `GCS_MAX_RETRIES` | 可选，正整数，默认 3 |
| `GCS_WORKSPACE_DIR` | 可选，工作区根目录。留空时使用项目根目录；相对路径基于项目根目录解析 |

配置优先级：**环境变量** > **`.env` 文件** > **空默认值**。配置在启动时通过 `get_app_settings()` 预热缓存。

### 启动服务

```bash
python main.py
```

默认行为：
- 绑定 `127.0.0.1:5000`
- 自动在后台线程打开浏览器访问上述地址
- `debug=False`, `threaded=True`

### 运行测试

```bash
pytest
```

测试配置位于 `pyproject.toml`：
- `testpaths = ["tests"]`
- `pythonpath = ["."]`

---

## 技术栈与核心依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| Flask | 3.0.3 | Web 框架 |
| flask-cors | 4.0.0 | 跨域支持 |
| litellm | ~1.83 | 统一 LLM 调用接口 |
| tiktoken | 0.12.0 | Token 估算 |
| pillow | 12.0.0 | PNG 角色卡图片合成 |
| requests | 2.32.5 | HTTP 请求（VNDB 等） |
| pytest | 8.3.5 | 测试框架 |

---

## 代码组织与架构分层

项目采用明确的分层架构。核心依赖方向：

```
routes -> api -> application -> domain
application -> gateways / files / checkpoint / llm / workspace
```

### 目录结构

```
galgame_character_skills/
├── app.py                    # Flask 应用组合根：创建 app、注册路由、装配依赖
├── __init__.py               # 顶层懒加载导出（create_app, open_browser）
│
├── routes/                   # HTTP 路由层：URL 绑定、参数读取、转交 adapter
│   ├── root.py
│   ├── files.py
│   ├── summary.py
│   ├── tasks.py
│   ├── checkpoints.py
│   └── vndb.py
│
├── api/                      # 接口编排层：参数校验、任务分发、结果组装
│   ├── task_api.py           # 任务入口（summarize / skills / chara_card）
│   ├── checkpoint_api.py
│   ├── checkpoint_service.py
│   ├── validators.py         # 前置校验装饰器
│   └── ...
│
├── application/              # 用例层：核心业务流程
│   ├── app_container.py      # AppDependencies / TaskRuntimeDependencies 装配
│   ├── shared/               # 任务准备、结果工厂、状态管理等横切逻辑
│   ├── summarize/            # 文本归纳流程
│   ├── skills/               # 技能生成流程
│   ├── character_card/       # 角色卡生成流程
│   ├── resume_dispatcher.py  # checkpoint 恢复分发
│   ├── tool_loop_runner.py   # 通用 tool loop 骨架
│   └── compression_*.py      # 上下文压缩策略
│
├── domain/                   # 领域层：稳定的数据契约和任务类型定义
│   ├── task_requests.py      # SummarizeRequest / GenerateSkillsRequest / GenerateCharacterCardRequest
│   ├── task_types.py         # 任务类型常量
│   └── service_result.py     # 统一结果结构（ok_result / fail_result）
│
├── gateways/                 # 网关层：基础设施抽象边界
│   ├── llm_gateway.py
│   ├── tool_gateway.py
│   ├── storage_gateway.py
│   ├── checkpoint_gateway.py
│   ├── vndb_gateway.py
│   └── executor_gateway.py
│
├── checkpoint/               # checkpoint 子系统：状态持久化、恢复、进度管理
│   ├── manager.py
│   ├── store.py
│   ├── resume.py
│   ├── progress.py
│   └── slice_results.py
│
├── llm/                      # LLM 子系统：prompt 构造、消息流、provider 配置
│   ├── prompts/              # 各场景 prompt 模板
│   ├── transport.py
│   ├── runtime.py
│   ├── message_flows.py
│   └── ...
│
├── files/                    # 文件处理：扫描、切片、summary 发现
│   ├── processor.py
│   └── summary_discovery.py
│
├── workspace/                # 工作区路径约定
│   └── paths.py
│
├── web/                      # 前端静态页面
│   └── index.html
│
├── character_card/           # 角色卡专用工具（图片下载、PNG 嵌入 JSON）
├── skills/                   # 技能生成专用辅助（上下文构建、后处理）
├── vndb/                     # VNDB 数据清洗与特征过滤
├── utils/                    # 通用工具（token 估算、路径、JSON 适配器等）
└── config/                   # 配置读取与缓存
    └── settings.py
```

### 关键入口

| 文件 | 职责 |
|------|------|
| `main.py` | 本地启动入口：创建 app、开浏览器、运行 Flask |
| `galgame_character_skills/app.py` | 组合根：`create_app()` 装配所有依赖并注册路由 |
| `galgame_character_skills/application/app_container.py` | 构建 `AppDependencies`（应用级）和 `TaskRuntimeDependencies`（任务级） |

### 运行时依赖分层

- **`AppDependencies`**（应用级共享）：`file_processor`、`ckpt_manager`、`r18_traits`
- **`TaskRuntimeDependencies`**（任务级）：`checkpoint_gateway`、`llm_gateway`、`tool_gateway`、`storage_gateway`、`vndb_gateway`、`executor_gateway`、工作区路径函数等

设计意图：让 `application/` 层只依赖能力接口，不依赖具体实现，便于测试替换。

---

## 核心业务流程

### 1. summarize（文本归纳）

1. 接收文本文件路径与角色名
2. 按 `slice_size_k`（默认 50K token 量级）切片
3. 调用 LLM 逐片归纳角色信息
4. 保存切片结果到工作区 `summaries/`
5. 更新 checkpoint 进度
6. 汇总返回任务结果

### 2. generate_skills（技能生成）

1. 查找角色已生成的 summary 文件
2. 构建技能生成上下文
3. 进入 LLM tool loop
4. 生成技能产物并写入 `skills/`

### 3. generate_chara_card（角色卡生成）

1. 读取分析结果（summary）
2. 按需压缩上下文
3. 进入角色卡字段写入流程
4. 生成 JSON 角色卡
5. 如有 VNDB 图片则合成 PNG 角色卡（将 JSON 嵌入 PNG）
6. 输出到 `cards/`

### 输入与输出目录约定

| 类型 | 路径 | 说明 |
|------|------|------|
| 输入文本 | `resource/` | 当前主流程输入目录 |
| 摘要输出 | `summaries/` | 角色归纳结果 |
| 技能输出 | `skills/` | 技能包输出 |
| 角色卡输出 | `cards/` | JSON / PNG 角色卡 |
| checkpoint | `checkpoints/` | 任务状态与恢复数据 |

以上输出目录受 `GCS_WORKSPACE_DIR` 控制：留空时位于项目根目录，配置后切换到对应工作区根目录。

---

## 接口与请求链路

### 通用响应格式

```json
// 成功
{"success": true, ...}

// 失败
{"success": false, "message": "..."}
```

当前采用“统一 JSON 结果优先”风格：**业务成功和失败大多都返回 HTTP 200**，由 `success` 字段表达业务状态。

### 主要接口速查

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/files` | 扫描资源文件 |
| POST | `/api/files/upload` | 上传文件 |
| POST | `/api/files/tokens` | 估算文件 token |
| POST | `/api/slice` | 文本切片 |
| GET | `/api/config` | 获取当前配置 |
| GET | `/api/summaries/roles` | 列出已有 summary 的角色 |
| POST | `/api/summaries/files` | 获取角色 summary 文件列表 |
| POST | `/api/context-limit` | 获取模型上下文限制 |
| POST | `/api/vndb` | 查询 VNDB 信息 |
| POST | `/api/summarize` | 执行 summarize 任务 |
| POST | `/api/skills` | 执行 skills/chara_card 任务（由 `mode` 字段分发） |
| GET | `/api/checkpoints` | 列出 checkpoints |
| GET | `/api/checkpoints/<id>` | 获取单个 checkpoint |
| DELETE | `/api/checkpoints/<id>` | 删除 checkpoint |
| POST | `/api/checkpoints/<id>/resume` | 从 checkpoint 恢复任务 |

### 请求处理主链路

```
Flask route -> JsonApiAdapter -> api facade/service -> application -> gateways/files/llm/checkpoint -> dict result -> jsonify
```

- **`JsonApiAdapter`** 统一处理 JSON body 读取和响应包装（`run_with_body`、`response`）
- **参数校验**集中在 `api/validators.py`，失败时直接返回 `{"success": false, "message": "..."}`
- **查询型接口**链路较短，可能止步于 `api service`
- **恢复型接口**经由 `ResumeTaskDispatcher` 分发到对应任务流程

---

## 测试策略

### 测试框架

- **pytest**（配置在 `pyproject.toml`）
- 测试目录：`tests/`，结构与源码目录 `galgame_character_skills/` 大致对应

### 测试风格

- **大量使用伪造对象（fake/stub）**：通过 `types.SimpleNamespace` 快速构造 gateway 假货，避免真实初始化
- **使用 `monkeypatch`**：替换模块级函数或方法，隔离外部依赖
- **不启动真实 Flask 服务**：单元测试聚焦在各层内部逻辑，不跑端到端 HTTP

### 测试目录对应关系

```
tests/
├── api/                # api 层测试
├── application/        # 用例层测试
├── checkpoint/         # checkpoint 子系统测试
├── config/             # 配置模块测试
├── domain/             # 领域模型测试
├── gateways/           # 网关层测试
├── llm/                # LLM 子系统测试
├── utils/              # 工具函数测试
└── workspace/          # 工作区路径测试
```

### 运行测试

```bash
pytest              # 运行全部测试
pytest -x           # 遇到第一个失败即停止
pytest -v           # 详细输出
```

---

## 代码风格与开发约定

### 语言与注释

- **源码中的注释、文档字符串（docstring）、架构文档均以中文编写**
- 对外 API 的返回消息也以中文为主
- AI 助手修改代码时，**应保持中文注释和 docstring 风格**

### Docstring 格式

模块级函数/方法统一使用以下结构：

```python
def example_func(arg: str) -> int:
    """简短描述。

    Args:
        arg: 参数说明。

    Returns:
        int: 返回值说明。

    Raises:
        Exception: 异常说明。
    """
```

### 类型注解

- 使用 Python 3.10+ 特性，如 `str | None`、`list[str]`
- 数据契约优先使用 `@dataclass`
- 冻结配置类使用 `@dataclass(frozen=True)`

### 分层依赖规则（必须遵守）

1. **`routes/`** 只注册 HTTP 路由，不直接拼装复杂业务流程
2. **`api/`** 只做参数校验和分发，不依赖具体 Flask 对象
3. **`application/`** 实现完整用例，可依赖 `domain/`、`gateways/`、`checkpoint/`、`files/`、`llm/`、`workspace/`，但**不应依赖 `routes/` 或 HTTP 请求对象**
4. **`domain/`** 尽量只依赖标准库，**不应依赖任何外部层**
5. **`gateways/`** 抽象基础设施，**不应依赖路由层或业务流程**
6. **checkpoint 保存优先通过 gateway 注入完成**，不要在流程代码中绕过 gateway 直接绑定具体实现
7. **`llm/`** 只承载模型交互、prompt、消息流，不承载任务级 workflow 或恢复编排

### 异常与边界

- 配置解析失败、文件读取失败等通常向上抛出，由上层决定如何包装为 `fail_result`
- 切片处理、LLM 调用等长流程中的失败通常写入 checkpoint，支持后续恢复

---

## 安全与敏感信息

### 配置安全

- `.env` 文件已被 `.gitignore` 忽略，**不应将真实 API Key 提交到版本控制**
- `GCS_APIKEY` 等敏感信息通过环境变量或 `.env` 提供

### 输入安全

- 文件上传与路径处理由 `FileProcessor` 和 `workspace/paths.py` 管理
- 当前实现面向本地单机使用，**未设计多用户鉴权或沙箱隔离**

### VNDB 使用注意

- VNDB 信息增强为可选功能
- 如果角色在 VNDB 中信息不全或不准确，建议不使用
- **切勿对非 VN 角色强行使用 VNDB 增强**，即使目标角色有视觉小说同名版本

---

## 已知限制与注意事项

1. **Gemini 系列模型**可能受安全策略影响，导致某些文本无法稳定处理
2. **生成结果需要人工检查**，尤其是非 VN 角色或输入文本质量较差的情况
3. **LLM Base URL 的 `/v1` 处理**：目前需手动在 `GCS_BASEURL` 中写完整（如 `https://api.openai.com/v1`），后续版本会优化自动兼容
4. **输入文件质量直接影响输出**：建议清理引擎指令、无关路线、无关角色主线和冲突内容
5. **运行时长**受模型速度、并发、文本长度、切片数和压缩策略影响
6. 不要把多路线的所有内容一次性全部塞入；若角色常以外号/代称出现，建议通过 `instruction` 补充说明

---

## 文档索引

项目文档树位于 `docs/`，按架构主题组织：

| 文档 | 内容 |
|------|------|
| `docs/architecture/overview.md` | 架构总览、系统视角、核心业务流程 |
| `docs/architecture/dependency-rules.md` | 分层依赖方向与职责边界 |
| `docs/architecture/runtime-composition.md` | 启动流程与依赖装配 |
| `docs/architecture/request-lifecycle.md` | 请求从路由到结果的主链路 |
| `docs/application/README.md` | Application 层职责与结构 |
| `docs/api/*.md` | 各 API 专题说明 |
| `docs/reference/api-contract.md` | 接口契约速查 |
| `docs/reference/glossary.md` | 术语表 |
| `docs/checkpoint/*.md` | checkpoint 机制详解 |
| `docs/llm/*.md` | LLM 交互、prompt、provider 配置 |

---

## 快速参考：修改代码时应检查的位置

| 修改目标 | 应查看/修改的目录 |
|----------|-------------------|
| 新增 HTTP 接口 | `routes/`、`api/`、`application/` |
| 修改 summarize 流程 | `application/summarize/`、`llm/prompts/summarize.py` |
| 修改 skills 流程 | `application/skills/`、`llm/prompts/skills.py` |
| 修改角色卡流程 | `application/character_card/`、`llm/prompts/character_card.py`、`character_card/` |
| 新增/替换 LLM provider | `llm/`、`gateways/llm_gateway.py` |
| 修改 checkpoint 行为 | `checkpoint/`、`gateways/checkpoint_gateway.py` |
| 修改文件处理逻辑 | `files/`、`gateways/storage_gateway.py` |
| 修改配置项 | `config/settings.py`、`.env.example`、文档 |
| 新增测试 | `tests/` 下对应目录 |

---

*本文件基于项目实际代码与文档编写，随代码演进需同步更新。*
