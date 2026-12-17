# OceanBase Developer Quickstart 🧭

[简体中文](./README.zh.md)

[Applications and demos](#application-projects) · [SDKs and drivers](#sdk-projects) · [AI frameworks and agents](#ai-frameworks) · [Plugins and connectors](#plugin-projects) · [MCP servers](#mcp-resources)

## Choose a project by use case 🧾

| Project | What it does | Get started |
| --- | --- | --- |
| [OceanSeek](https://github.com/oceanbase/oceanseek) | A distributed AI database with a lakebase architecture and separate compute and storage. Use SQL for multimodal hybrid search and model inference, and data sandboxes to evaluate agents. | [Deploy with Docker Compose or Helm](https://docs.oceanbase.com/oceanbase-ai-database/get-started-community-edition) |
| [OceanBase](https://github.com/oceanbase/oceanbase) | A highly available, horizontally scalable distributed SQL database for core transactions and real-time analytics. | [Deploy Community Edition](https://docs.oceanbase.com/oceanbase-database/quick-start-oceanbase-community-edition) |
| [seekdb](https://github.com/oceanbase/seekdb) | A lightweight, embeddable AI-native search database for agent state, hybrid search and copy-on-write sandboxes. | [Try hybrid search with the SDK](https://docs.seekdb.ai/seekdb/experince-hybrid-search-with-sdk/) |
| [PowerContext](https://github.com/oceanbase/powercontext) | Manage agent context to support traceable long-term memory, multi-agent collaboration and self-improvement while reducing token use. | [Install manually or with a coding agent](https://powercontext.oceanbase.io/en/docs/get-started/quickstart/) |

<details>
<summary>Try vector search locally with Python</summary>

Which point is closer to `[0.9, 0.1]`, east or north? This example uses two fixed vectors in a temporary seekdb directory. It needs no embedding model or API key.

Activate a Python 3.11+ virtual environment on [Linux or Apple silicon macOS](https://github.com/oceanbase/seekdb-bindings/blob/main/python/README.md#requirements).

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

The result is `east`. Swap the query coordinates to `[0.1, 0.9]` and run it again to get `north`.

</details>

<a id="application-projects"></a>

## Applications and demos 🧪

| Project | What you can try |
| --- | --- |
| [ob-samples](https://github.com/oceanbase/ob-samples) | Connect from Go, Java, JavaScript or Python with a driver or ORM. |
| [DevCon 2026 movie search workshop (Chinese)](https://github.com/oceanbase/devcon/tree/main/2026/seekdb-workshop) | Compare SQL and JSON filters, full-text search, vector search and rank fusion on the same movie dataset in a notebook. |
| [pyseekdb RAG tutorial](https://github.com/oceanbase/pyseekdb/blob/develop/demo/rag/README.md) | Import Markdown files into seekdb and ask questions through a Streamlit app. Generating answers requires an LLM API key. |
| [ChatBot](https://github.com/ob-labs/ChatBot) | Build a retrieval-augmented generation (RAG) chatbot that answers questions using OceanBase documentation. |
| [image-search](https://github.com/ob-labs/image-search) | Upload an image and find similar pictures using vectors stored in OceanBase. |
| [TravelAssist](https://github.com/ob-labs/TravelAssist) | Combine geographic filters and semantic search to find nearby attractions. |
| [MineKB](https://github.com/ob-labs/mine-kb) | Organize local documents and query them in a seekdb desktop app. |
| [dsh-pet-powercontext](https://github.com/ob-labs/dsh-pet-powercontext) | Give a desktop companion memory across sessions with the optional PowerContext and seekdb integration. |
| [oceanbase-demos](https://github.com/oceanbase/oceanbase-demos/tree/master/demos) | Explore hybrid search, materialized views and cluster scaling. |
| [devcon](https://github.com/oceanbase/devcon) | Browse workshops and demos from OceanBase Developer Conferences. |

<a id="sdk-projects"></a>

## SDKs and drivers 🧩

If you already have a database server, choose a driver for SQL or a search SDK for collections and retrieval. To run seekdb locally, pick an SDK with embedded mode or use a language binding with a MySQL driver.

### Search SDKs

| Project | Language | When to use it |
| --- | --- | --- |
| [pyseekdb](https://github.com/oceanbase/pyseekdb) | Python | Manage collections and run vector, full-text or hybrid search on embedded seekdb, a seekdb server or OceanBase. |
| [seekdb-js](https://github.com/oceanbase/seekdb-js) | JavaScript / TypeScript | Use the collection API in embedded or server mode and combine hybrid search with relational queries. |
| [pyobvector](https://github.com/oceanbase/pyobvector) | Python | Use a Milvus-compatible API or build vector queries with SQLAlchemy. |
| [obvector4j](https://github.com/oceanbase/obvector4j) | Java | Manage vector tables and combine similarity search with filters over JDBC in OceanBase MySQL mode. |
| [ob-labs/seekdb-go](https://github.com/ob-labs/seekdb-go) | Go | Query collections by vector or combine vector and full-text results. |
| [seekdb-rs](https://github.com/ob-labs/seekdb-rs) | Rust | Experimental client for seekdb and OceanBase servers. |

### Embedded seekdb

| Project | Integration |
| --- | --- |
| [seekdb-bindings](https://github.com/oceanbase/seekdb-bindings) | Start and stop local seekdb from C, Python, Node.js, Java, Rust or Android apps. |
| [oceanbase/seekdb-go](https://github.com/oceanbase/seekdb-go) | Start a local instance in Go and pass its connection options to a MySQL driver. |
| [seekdb-swift](https://github.com/oceanbase/seekdb-swift) | Run seekdb inside an iOS app and connect with a MySQL client. |

### SQL clients, drivers and ORMs

| Project | Use case |
| --- | --- |
| [obclient](https://github.com/oceanbase/obclient) | Connect to OceanBase and run SQL interactively from the terminal. |
| [obconnector-j](https://github.com/oceanbase/obconnector-j) | Use JDBC in OceanBase MySQL or Oracle compatibility mode. |
| [obconnector-c](https://github.com/oceanbase/obconnector-c) | Connect from C with the native OceanBase client library. |
| [ob-connector-odbc](https://github.com/oceanbase/ob-connector-odbc) | Connect applications that use ODBC. |
| [go-oceanbase-driver](https://github.com/oceanbase/go-oceanbase-driver) | Use Go’s `database/sql` interface with OceanBase. |
| [OceanBase SQLAlchemy](https://github.com/oceanbase/ecology-plugins/tree/main/oceanbase-sqlalchemy-plugin) | Use the SQLAlchemy dialect for OceanBase Oracle mode. |
| [pyobsql](https://github.com/oceanbase/ecology-plugins/tree/main/pyobsql-oceanbase-plugin) | Work with JSON tables and OceanBase SQLAlchemy extensions in Python. |

### Key-value access

Java applications can use [obkv-hbase-client-java](https://github.com/oceanbase/obkv-hbase-client-java) for the HBase API or [obkv-table-client-java](https://github.com/oceanbase/obkv-table-client-java) for direct table access. The Go clients are deprecated. The [Go Table client](https://github.com/oceanbase/obkv-table-client-go) remains available as an archive.

<a id="ai-frameworks"></a>

## AI frameworks and agents 🤖

| Project | Use case |
| --- | --- |
| [PowerContext](https://github.com/oceanbase/powercontext) | PowerMem’s successor lets authorized agents [share memories and hand off tasks](https://github.com/oceanbase/powercontext/blob/master/docs/en/docs/workflows/memory-and-handoff.md). Dream proposes memory and prompt revisions that take effect after approval. |
| [langchain-oceanbase](https://github.com/oceanbase/langchain-oceanbase) | Build a LangChain retriever or persist LangGraph checkpoints and long-term memory. See the [Python examples](https://github.com/oceanbase/langchain-oceanbase/tree/develop/examples). |
| [LangGraph Checkpoint OceanBase](https://github.com/oceanbase/ecology-plugins/tree/main/langgraph-checkpoint-oceanbase-plugin) | Use the standalone LangGraph checkpoint saver for OceanBase MySQL mode. |
| [OceanBase Haystack](https://github.com/oceanbase/ecology-plugins/tree/main/oceanbase-haystack) | Store documents and run dense, sparse or hybrid retrieval in Haystack pipelines. |
| [oceanbase-skills](https://github.com/oceanbase/oceanbase-skills) | Use Claude Code, Cursor or other coding agents to deploy and diagnose OceanBase or import and query data in seekdb. |
| [seekdb Agent Skills](https://github.com/oceanbase/seekdb-ecology-plugins/tree/main/agent-skills) | Look up seekdb documentation, import data and build queries from an agent. |

<a id="plugin-projects"></a>

## Plugins and connectors 🔌

### Developer tools

| Tool | Use case |
| --- | --- |
| [seekdb-cli](https://github.com/oceanbase/seekdb-ecology-plugins/tree/main/seekdb-cli) | Run SQL, inspect schemas and manage vector collections from scripts or agents. Output defaults to JSON. |
| [obcli](https://github.com/oceanbase/ecology-plugins/tree/main/oceanbase-cli) | Run SQL from the command line over the MySQL protocol. Queries are read-only by default. |
| [OceanBase SQL Helper](https://github.com/oceanbase/ecology-plugins/tree/main/oceanbase-sql-helper-plugin) | Look up OceanBase SQL keywords in VS Code. |
| [seekdb Cursor Extension](https://github.com/oceanbase/seekdb-ecology-plugins/tree/main/cursor-extension) | Add seekdb documentation to the project’s `.cursor/rules` directory. |

### Data integration and applications

| Integration | Use case |
| --- | --- |
| [connectors-oceanbase](https://github.com/oceanbase/connectors-oceanbase/tree/main/docs/oceanbase/en) | Sync data from sources such as MySQL, GitHub and S3 into OceanBase. |
| [spark-connector-oceanbase](https://github.com/oceanbase/spark-connector-oceanbase) | Read and write OceanBase tables in Spark using the OceanBase catalog. |
| [flink-connector-oceanbase](https://github.com/oceanbase/flink-connector-oceanbase) | Read and write data with Flink using JDBC or use direct load for bulk imports. |
| [kafka-connect-oceanbase](https://github.com/oceanbase/kafka-connect-oceanbase) | Move data between Kafka and OceanBase in MySQL or Oracle mode. |
| [trino-oceanbase](https://github.com/oceanbase/trino-oceanbase) | Query OceanBase tables from Trino in MySQL or Oracle mode. |
| [Flyway](https://github.com/oceanbase/ecology-plugins/tree/main/flyway-oceanbase-plugin) | Run schema migrations in OceanBase MySQL or Oracle mode. |
| [Metabase](https://github.com/oceanbase/ecology-plugins/tree/main/metabase-oceanbase-plugin) | Build dashboards from OceanBase data in MySQL or Oracle mode. |
| [WordPress](https://github.com/oceanbase/ecology-plugins/tree/main/wordpress-oceanbase-plugin) | Use OceanBase in MySQL mode as the WordPress database. |

### Dify

| Use case | Integration |
| --- | --- |
| Store application and plugin metadata | Follow the [Dify deployment guide](https://github.com/langgenius/dify/blob/main/docker/README.md#select-a-database-or-vector-store) to set `DB_TYPE` and the connection parameters. Dify and its plugin daemon both support MySQL, OceanBase and seekdb. |
| Search knowledge base documents | Set `VECTOR_STORE` to select the backend for new indexes. See the settings for [OceanBase](https://github.com/langgenius/dify/blob/main/docker/envs/vectorstores/oceanbase.defaults) and [seekdb](https://github.com/langgenius/dify/blob/main/docker/envs/vectorstores/seekdb.defaults). |
| Query business data in a workflow | Use [dify-plugin-oceanbase](https://github.com/oceanbase/dify-plugin-oceanbase) to inspect schemas, generate SQL from natural language and run queries. |
| Read and write memories or hand off tasks in a workflow | Deploy PowerContext Server separately. Package the experimental [PowerContext tool plugin](https://github.com/oceanbase/powercontext/blob/master/docs/en/docs/integrations/dify.md) from source with the Dify CLI, install it and call its tools explicitly in the workflow. |

<a id="mcp-resources"></a>

## MCP servers 🧰

The links below open the documentation for each Model Context Protocol (MCP) server. See [awesome-oceanbase-mcp](https://github.com/oceanbase/awesome-oceanbase-mcp) for the OceanBase collection.

| Server | Use case |
| --- | --- |
| [OceanBase](https://github.com/oceanbase/awesome-oceanbase-mcp/blob/main/src/oceanbase_mcp_server/README.md) | Inspect tables, read data and run SQL. |
| [PowerContext](https://github.com/oceanbase/powercontext/blob/master/docs/en/docs/develop/interfaces.md#http-and-mcp) | Use the PowerContext server’s `/mcp` endpoint to capture sources, recall memories and look up handoffs. |
| [OCP](https://github.com/oceanbase/awesome-oceanbase-mcp/blob/main/src/ocp_mcp_server/README.md) | Inspect clusters and monitoring data in OceanBase Cloud Platform. |
| [OBCloud](https://github.com/oceanbase/awesome-oceanbase-mcp/blob/main/src/obcloud_mcp_server/README.md) | List cloud instances and tenants in an OBCloud project. |
| [okctl](https://github.com/oceanbase/awesome-oceanbase-mcp/blob/main/doc/okctl_mcp_server.md) | Manage clusters, tenants and backup policies on Kubernetes. |
| [obdiag](https://github.com/oceanbase/awesome-oceanbase-mcp/blob/main/doc/obdiag_mcp_server.md) | Collect diagnostic information and troubleshoot OceanBase issues. |
| [obshell](https://github.com/oceanbase/awesome-oceanbase-mcp/blob/main/doc/obshell_mcp_server.md) | Deploy and manage OceanBase clusters with obshell. |

<a id="contributing"></a>

## Contributing 🤝

[Open an issue](https://github.com/oceanbase/quickstart/issues) to report a broken link or suggest a project. For pull requests, update both READMEs and include a link to the project, its use case and a working example when available.

## Community and support 💬

[Discord](https://discord.gg/74cF8vbNEs) · [seekdb Discussions](https://github.com/oceanbase/seekdb/discussions) · [OceanBase forum (Chinese)](https://ask.oceanbase.com/)
