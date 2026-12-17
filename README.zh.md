# OceanBase 开发者快速指南 🧭

[English](./README.md)

[应用与示例](#application-projects) · [SDK 与驱动](#sdk-projects) · [AI 框架与智能体](#ai-frameworks) · [插件与连接器](#plugin-projects) · [MCP 服务](#mcp-resources)

## 按场景选项目 🧾

| 项目 | 核心定位 | 快速上手 |
| --- | --- | --- |
| [OceanSeek](https://github.com/oceanbase/oceanseek) | 存算分离、湖库一体的分布式 AI 数据库。可用 SQL 混合检索多模态数据、调用模型，在数据沙箱中评测智能体。 | [Docker Compose / Helm 部署](https://open.oceanbase.com/oceanseek-quickstart) |
| [OceanBase](https://github.com/oceanbase/oceanbase) | 高可用、可横向扩展的分布式关系数据库，支撑核心交易和实时分析。 | [社区版快速部署](https://open.oceanbase.com/quickStart) |
| [seekdb](https://github.com/oceanbase/seekdb) | 轻量、可嵌入的 AI 原生搜索数据库，支持智能体状态存储、混合检索和写时复制沙箱。 | [通过 SDK 体验混合搜索](https://docs.seekdb.ai/seekdb/zh-CN/experince-hybrid-search-with-sdk/) |
| [PowerContext](https://github.com/oceanbase/powercontext) | 管理智能体上下文，支持可溯源的长期记忆、多智能体协作和自进化，减少 Token 消耗。 | [手动安装或让智能体安装](https://powercontext.oceanbase.io/zh/docs/get-started/quickstart/) |

<details>
<summary>用 Python 在本地跑一次向量检索</summary>

向量 `[0.9, 0.1]` 更接近正东还是正北？这个示例在临时目录中启动 seekdb，直接写入两个方向的向量，无需下载嵌入模型或配置 API 密钥。

请在[支持的 Linux 或搭载 Apple 芯片的 macOS 系统](https://github.com/oceanbase/seekdb-bindings/blob/main/python/README.md#requirements)上激活 Python 3.11 或更高版本的虚拟环境。

```bash
python3 -m pip install pyseekdb
python3 - <<'PY'
from contextlib import closing
from tempfile import TemporaryDirectory

import pyseekdb

with TemporaryDirectory() as path, closing(pyseekdb.Client(path=path, database="test")) as db:
    points = db.create_collection(
        name="points", configuration=pyseekdb.HNSWConfiguration(dimension=2), embedding_function=None
    )
    points.add(ids=["east", "north"], embeddings=[[1.0, 0.0], [0.0, 1.0]])
    points.refresh_index()
    result = points.query(query_embeddings=[[0.9, 0.1]], n_results=1)
    print(result["ids"][0][0])
PY
```

查询结果是 `east`。把查询坐标换成 `[0.1, 0.9]` 再运行一次，结果会变成 `north`。

</details>

<a id="application-projects"></a>

## 应用与示例 🧪

| 项目 | 可以动手做什么 |
| --- | --- |
| [ob-samples](https://github.com/oceanbase/ob-samples/blob/master/README-CN.md) | 用 Go、Java、JavaScript 或 Python 通过驱动或 ORM 连接 OceanBase。 |
| [DevCon 2026 电影检索实战](https://github.com/oceanbase/devcon/tree/main/2026/seekdb-workshop) | 在 Notebook 中用同一份电影数据对比 SQL 与 JSON 过滤、全文检索、向量检索和混合检索。 |
| [pyseekdb RAG 教程](https://github.com/oceanbase/pyseekdb/blob/develop/demo/rag/README_CN.md) | 把 Markdown 文件导入 seekdb，通过 Streamlit 界面提问。生成回答需要大模型 API 密钥。 |
| [ChatBot](https://github.com/ob-labs/ChatBot) | 用 OceanBase 文档搭建检索增强生成（RAG）问答机器人。 |
| [image-search](https://github.com/ob-labs/image-search) | 上传一张图片，利用 OceanBase 中的图像向量查找相似图片。 |
| [TravelAssist](https://github.com/ob-labs/TravelAssist) | 结合地理位置过滤和语义检索，查找符合需求的附近景点。 |
| [MineKB](https://github.com/ob-labs/mine-kb) | 在基于 seekdb 的桌面应用中管理本地文档并提问。 |
| [dsh-pet-powercontext](https://github.com/ob-labs/dsh-pet-powercontext) | 为桌面宠物启用 PowerContext 和 seekdb，让它跨会话记住用户偏好。 |
| [oceanbase-demos](https://github.com/oceanbase/oceanbase-demos/tree/master/demos) | 体验混合检索、物化视图和集群扩缩容。 |
| [devcon](https://github.com/oceanbase/devcon) | 浏览历届 OceanBase 开发者大会的实战教程和演示。 |

<a id="sdk-projects"></a>

## SDK 与驱动 🧩

已有数据库服务时，可以选用驱动执行 SQL，或用检索 SDK 管理集合、检索数据。要在应用中启动本地 seekdb，可以选支持嵌入式模式的 SDK，也可以用语言绑定启动实例，再通过 MySQL 驱动查询。

### 检索 SDK

| 项目 | 语言 | 适用场景 |
| --- | --- | --- |
| [pyseekdb](https://github.com/oceanbase/pyseekdb) | Python | 使用嵌入式 seekdb、远程 seekdb 或 OceanBase 管理集合，执行向量、全文或混合检索。 |
| [seekdb-js](https://github.com/oceanbase/seekdb-js) | JavaScript / TypeScript | 在嵌入式或服务端模式下使用集合 API，结合混合检索与关系查询。 |
| [pyobvector](https://github.com/oceanbase/pyobvector) | Python | 使用兼容 Milvus 的 API，或通过 SQLAlchemy 构建向量查询。 |
| [obvector4j](https://github.com/oceanbase/obvector4j) | Java | 在 OceanBase MySQL 兼容模式下通过 JDBC 管理向量表，结合过滤条件做相似度检索。 |
| [ob-labs/seekdb-go](https://github.com/ob-labs/seekdb-go) | Go | 在集合中做向量检索，或融合向量和全文检索结果。 |
| [seekdb-rs](https://github.com/ob-labs/seekdb-rs) | Rust | 连接 seekdb 或 OceanBase 服务端的实验性客户端。 |

### 嵌入式 seekdb

| 项目 | 接入方式 |
| --- | --- |
| [seekdb-bindings](https://github.com/oceanbase/seekdb-bindings) | 在 C、Python、Node.js、Java、Rust 或 Android 应用中启动和关闭本地 seekdb。 |
| [oceanbase/seekdb-go](https://github.com/oceanbase/seekdb-go) | 在 Go 应用中启动本地实例，将连接参数交给 MySQL 驱动。 |
| [seekdb-swift](https://github.com/oceanbase/seekdb-swift) | 在 iOS 应用进程内运行 seekdb，通过 MySQL 客户端连接。 |

### SQL 客户端、驱动与 ORM

| 项目 | 适用场景 |
| --- | --- |
| [obclient](https://github.com/oceanbase/obclient) | 在终端连接 OceanBase，交互式执行 SQL。 |
| [obconnector-j](https://github.com/oceanbase/obconnector-j) | 通过 JDBC 连接 OceanBase 的 MySQL 或 Oracle 兼容模式租户。 |
| [obconnector-c](https://github.com/oceanbase/obconnector-c) | 通过 OceanBase 原生客户端库接入 C 应用。 |
| [ob-connector-odbc](https://github.com/oceanbase/ob-connector-odbc) | 让支持 ODBC 的应用连接 OceanBase。 |
| [go-oceanbase-driver](https://github.com/oceanbase/go-oceanbase-driver) | 通过 Go 的 `database/sql` 接口访问 OceanBase。 |
| [OceanBase SQLAlchemy](https://github.com/oceanbase/ecology-plugins/tree/main/oceanbase-sqlalchemy-plugin) | 在 OceanBase Oracle 兼容模式下使用 SQLAlchemy 方言。 |
| [pyobsql](https://github.com/oceanbase/ecology-plugins/tree/main/pyobsql-oceanbase-plugin) | 在 Python 中使用 JSON 表和 OceanBase 的 SQLAlchemy 扩展。 |

### 键值访问

Java 应用可以通过 [obkv-hbase-client-java](https://github.com/oceanbase/obkv-hbase-client-java) 使用 HBase API，或通过 [obkv-table-client-java](https://github.com/oceanbase/obkv-table-client-java) 直接访问表数据。Go 版客户端已弃用，[Table 客户端归档](https://github.com/oceanbase/obkv-table-client-go)可供维护已有项目时参考。

<a id="ai-frameworks"></a>

## AI 框架与智能体 🤖

| 项目 | 适用场景 |
| --- | --- |
| [PowerContext](https://github.com/oceanbase/powercontext) | PowerMem 的后续项目。智能体可按权限[共享记忆、交接任务](https://github.com/oceanbase/powercontext/blob/master/docs/zh/docs/workflows/memory-and-handoff.md)。Dream 提出的记忆和提示词修订经审核后生效。 |
| [langchain-oceanbase](https://github.com/oceanbase/langchain-oceanbase) | 为 LangChain 构建检索器，或持久化 LangGraph 检查点与长期记忆。参见 [Python 示例](https://github.com/oceanbase/langchain-oceanbase/tree/develop/examples)。 |
| [LangGraph Checkpoint OceanBase](https://github.com/oceanbase/ecology-plugins/tree/main/langgraph-checkpoint-oceanbase-plugin) | 在 OceanBase MySQL 兼容模式下使用独立的 LangGraph 检查点插件。 |
| [OceanBase Haystack](https://github.com/oceanbase/ecology-plugins/tree/main/oceanbase-haystack) | 在 Haystack 流水线中存储文档，执行稠密向量、稀疏向量或混合检索。 |
| [oceanbase-skills](https://github.com/oceanbase/oceanbase-skills) | 让 Claude Code、Cursor 等编程智能体按指引部署和诊断 OceanBase，或使用 seekdb 导入和查询数据。 |
| [seekdb Agent Skills](https://github.com/oceanbase/seekdb-ecology-plugins/tree/main/agent-skills) | 让智能体查阅 seekdb 文档、导入数据并构建查询。 |

<a id="plugin-projects"></a>

## 插件与连接器 🔌

### 开发工具

| 工具 | 适用场景 |
| --- | --- |
| [seekdb-cli](https://github.com/oceanbase/seekdb-ecology-plugins/tree/main/seekdb-cli) | 通过脚本或智能体运行 SQL、查看表结构、管理向量集合，默认输出 JSON。 |
| [obcli](https://github.com/oceanbase/ecology-plugins/tree/main/oceanbase-cli) | 从命令行通过 MySQL 协议执行 SQL，默认只读。 |
| [OceanBase SQL Helper](https://github.com/oceanbase/ecology-plugins/tree/main/oceanbase-sql-helper-plugin) | 在 VS Code 中查阅 OceanBase SQL 关键字文档。 |
| [seekdb Cursor Extension](https://github.com/oceanbase/seekdb-ecology-plugins/tree/main/cursor-extension) | 将 seekdb 文档添加到项目的 `.cursor/rules` 目录。 |

### 数据集成与应用

| 集成 | 适用场景 |
| --- | --- |
| [connectors-oceanbase](https://github.com/oceanbase/connectors-oceanbase/tree/main/docs/oceanbase/zh) | 将 MySQL、GitHub、S3 等数据源的内容同步到 OceanBase。 |
| [spark-connector-oceanbase](https://github.com/oceanbase/spark-connector-oceanbase) | 在 Spark 中通过 OceanBase Catalog 读写表。 |
| [flink-connector-oceanbase](https://github.com/oceanbase/flink-connector-oceanbase) | 在 Flink 中通过 JDBC 读写数据，或使用旁路导入批量写入。 |
| [kafka-connect-oceanbase](https://github.com/oceanbase/kafka-connect-oceanbase) | 在 Kafka 和 OceanBase 的 MySQL 或 Oracle 兼容模式租户之间同步数据。 |
| [trino-oceanbase](https://github.com/oceanbase/trino-oceanbase) | 在 Trino 中查询 OceanBase MySQL 或 Oracle 兼容模式下的表。 |
| [Flyway](https://github.com/oceanbase/ecology-plugins/tree/main/flyway-oceanbase-plugin) | 在 OceanBase MySQL 或 Oracle 兼容模式下执行数据库结构迁移。 |
| [Metabase](https://github.com/oceanbase/ecology-plugins/tree/main/metabase-oceanbase-plugin) | 基于 OceanBase MySQL 或 Oracle 兼容模式下的数据制作仪表盘。 |
| [WordPress](https://github.com/oceanbase/ecology-plugins/tree/main/wordpress-oceanbase-plugin) | 用 OceanBase 的 MySQL 兼容模式存储 WordPress 数据。 |

### Dify

| 场景 | 接入方式 |
| --- | --- |
| 存储应用和插件元数据 | 按 [Dify 官方部署指南](https://github.com/langgenius/dify/blob/main/docker/README.md#select-a-database-or-vector-store)配置 `DB_TYPE` 和连接参数。Dify 和官方插件服务均支持 MySQL、OceanBase 和 seekdb。 |
| 检索知识库文档 | 通过 `VECTOR_STORE` 为新建索引选择向量存储，参见 [OceanBase 配置](https://github.com/langgenius/dify/blob/main/docker/envs/vectorstores/oceanbase.defaults)和 [seekdb 配置](https://github.com/langgenius/dify/blob/main/docker/envs/vectorstores/seekdb.defaults)。 |
| 在工作流中查询业务数据 | 用 [dify-plugin-oceanbase](https://github.com/oceanbase/dify-plugin-oceanbase) 查看表结构、根据自然语言生成 SQL 并执行查询。 |
| 在工作流中读写记忆、交接任务 | 使用实验性的 [PowerContext 工具插件](https://github.com/oceanbase/powercontext/blob/master/docs/zh/docs/integrations/dify.md)。需单独部署 PowerContext Server，用 Dify CLI 从源码打包并安装插件，再在工作流中显式调用工具。 |

<a id="mcp-resources"></a>

## MCP 服务 🧰

按任务选择模型上下文协议（MCP）服务，点击服务名查看配置说明。更多信息见 [awesome-oceanbase-mcp](https://github.com/oceanbase/awesome-oceanbase-mcp/blob/main/README_CN.md)。

| 服务 | 适用场景 |
| --- | --- |
| [OceanBase](https://github.com/oceanbase/awesome-oceanbase-mcp/blob/main/src/oceanbase_mcp_server/README_CN.md) | 查看表结构、读取数据并执行 SQL。 |
| [PowerContext](https://github.com/oceanbase/powercontext/blob/master/docs/zh/docs/develop/interfaces.md#http-和-mcp) | 通过 PowerContext 服务的 `/mcp` 端点记录来源、召回记忆并查询交接报告。 |
| [OCP](https://github.com/oceanbase/awesome-oceanbase-mcp/blob/main/src/ocp_mcp_server/README_CN.md) | 在 OceanBase 云平台中查看集群和监控数据。 |
| [OBCloud](https://github.com/oceanbase/awesome-oceanbase-mcp/blob/main/src/obcloud_mcp_server/README.md) | 查看 OBCloud 项目中的云实例和租户。 |
| [okctl](https://github.com/oceanbase/awesome-oceanbase-mcp/blob/main/doc/okctl_mcp_server_CN.md) | 管理 Kubernetes 上的集群、租户和备份策略。 |
| [obdiag](https://github.com/oceanbase/awesome-oceanbase-mcp/blob/main/doc/obdiag_mcp_server_CN.md) | 收集诊断信息，排查 OceanBase 故障。 |
| [obshell](https://github.com/oceanbase/awesome-oceanbase-mcp/blob/main/doc/obshell_mcp_server_CN.md) | 通过 obshell 部署和管理 OceanBase 集群。 |

<a id="contributing"></a>

## 贡献 🤝

发现链接失效或想推荐项目，欢迎[提交 Issue](https://github.com/oceanbase/quickstart/issues)。提交 PR 时，请同步更新中英文 README，附上项目链接、适用场景和可运行的示例（如有）。

## 社区与支持 💬

[OceanBase 问答社区](https://ask.oceanbase.com/) · [钉钉群 33254054](https://github.com/oceanbase/oceanbase/blob/master/images/dingtalk.png) · [seekdb 讨论区](https://github.com/oceanbase/seekdb/discussions) · [Discord](https://discord.gg/74cF8vbNEs)
