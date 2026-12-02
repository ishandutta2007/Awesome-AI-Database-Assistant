# Awesome AI Database Assistant [![Awesome](https://awesome.re)](https://awesome.re)

> **A curated directory of the best open-source and SaaS AI database assistants, Text-to-SQL engines, AI SQL generators, Generative BI (GenBI) tools, database MCP servers, and PostgreSQL AI extensions.**

Whether you are looking to **chat with your database in plain English**, automate **SQL query generation and optimization**, connect **LLM agents to PostgreSQL, MySQL, MongoDB, or Snowflake via MCP**, or deploy **open-weights Text-to-SQL models**, this list brings together the top tools in the ecosystem.

🌟 **Star this repository** if you find it useful! 🌟



## Contents



- [Open-Source Software](#open-source-software)

  - [Text-to-SQL & Generative BI (GenBI) Engines](#text-to-sql--generative-bi-genbi-engines)

  - [AI-Powered SQL Clients, Database GUIs & Studio IDEs](#ai-powered-sql-clients-database-guis--studio-ides)

  - [Database MCP Servers & AI Agent Connectors](#database-mcp-servers--ai-agent-connectors)

  - [PostgreSQL / Database AI Extensions & Vector Engines](#postgresql--database-ai-extensions--vector-engines)

  - [Query Optimization, Schema Design & Data Analysis Copilots](#query-optimization-schema-design--data-analysis-copilots)

  - [Open-Weights Text-to-SQL Foundation Models](#open-weights-text-to-sql-foundation-models)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### Text-to-SQL & Generative BI (GenBI) Engines



* [Vanna.AI](https://vanna.ai) - Open-source Python RAG framework for accurate Text-to-SQL generation across PostgreSQL, MySQL, Snowflake, BigQuery, DuckDB, and ClickHouse. ([Source Code](https://github.com))

* [Wren AI](https://getwren.ai) - Open-source GenBI SQL agent enabling teams to query databases in plain English, model semantic layers, and automatically generate charts and summaries. ([Source Code](https://github.com))

* [Dataherald](https://dataherald.com) - Open-source natural-language-to-SQL engine built for enterprise question-answering over relational databases and data warehouses. ([Source Code](https://github.com))

* [DB-GPT](https://dbgpt.site) - Open-source AI-native data app development framework featuring Text-to-SQL, multi-agent database analysis, and Generative BI visualizations. ([Source Code](https://github.com))

* [Querybook](https://querybook.org) - Open-source big data IDE and notebook platform with AI-assisted SQL query generation, error fixing, and table documentation. ([Source Code](https://github.com))

* [SQLGlot](https://sqlglot.com) - No-dependency Python SQL parser, transpiler, and optimizer frequently used as the AST validation layer in Text-to-SQL pipelines. ([Source Code](https://github.com))



### AI-Powered SQL Clients, Database GUIs & Studio IDEs



* [Chat2DB](https://chat2db.ai) - Intelligent, general-purpose SQL client and reporting tool integrating AI for natural-language SQL generation, query optimization, and schema explanation. ([Source Code](https://github.com))

* [SQLChat](https://sqlchat.ai) - Open-source chat-based SQL client and database editor supporting PostgreSQL, MySQL, TiDB, and SQL Server via natural language. ([Source Code](https://github.com))

* [Beekeeper Studio (Community Edition)](https://beekeeperstudio.io) - Modern, cross-platform open-source SQL editor and database manager with plugin/AI query assistance support. ([Source Code](https://github.com))

* [DBeaver Community](https://dbeaver.io) - Free, universal open-source database tool for developers and DBAs supporting virtually every relational and NoSQL database. ([Source Code](https://github.com))

* [ChartDB](https://chartdb.io) - Open-source database diagrams editor that visualizes schemas instantly with a single smart query and offers AI-powered DDL export across dialects. ([Source Code](https://github.com))

* [pgAdmin 4](https://pgadmin.org) - Leading open-source administration and development platform for PostgreSQL with integrated query tools and schema inspection. ([Source Code](https://github.com))



### Database MCP Servers & AI Agent Connectors



* [GenAI Toolbox for Databases (Google)](https://github.com) - Open-source MCP server by Google for connecting AI agents securely to PostgreSQL, MySQL, BigQuery, AlloyDB, Spanner, and SQLite.

* [Postgres & SQLite MCP Reference Servers](https://github.com) - Official Model Context Protocol servers giving AI assistants read-only schema inspection and SQL query capabilities.

* [MongoDB MCP Server](https://github.com) - Official open-source MCP server enabling AI assistants to inspect collections, indexes, and execute MongoDB queries.

* [Supabase MCP Server](https://github.com) - Open-source MCP server connecting AI coding assistants directly to Supabase projects, Postgres schemas, Edge Functions, and logs.

* [Neon MCP Server](https://github.com) - Official open-source MCP server allowing AI agents to manage Neon Postgres branches, run SQL queries, and execute migrations.

* [DBHub](https://github.com) - Universal zero-dependency MCP server implementing a standardized database gateway for Postgres, MySQL, MariaDB, SQL Server, and SQLite.



### PostgreSQL / Database AI Extensions & Vector Engines



* [pgvector](https://github.com) - Open-source vector similarity search extension for PostgreSQL enabling hybrid relational + semantic AI queries inside Postgres.

* [pgai (Timescale)](https://github.com) - Open-source PostgreSQL extension bringing automated embedding creation, LLM reasoning, and RAG workflows directly inside SQL queries.

* [PostgresML](https://postgresml.org) - Open-source GPU-accelerated machine learning and AI extension allowing developers to train models and run LLM inference inside PostgreSQL. ([Source Code](https://github.com))

* [MindsDB](https://mindsdb.com) - Open-source AI platform for federated data allowing developers to query LLMs, ML models, and vector stores using standard SQL. ([Source Code](https://github.com))

* [Lantern](https://lantern.dev) - Open-source PostgreSQL vector database extension with HNSW indexing and automated embedding generation pipelines. ([Source Code](https://github.com))



### Query Optimization, Schema Design & Data Analysis Copilots



* [Dexter / HypoPG](https://github.com) - Open-source hypothetical index extension for PostgreSQL used by AI tuning agents to test index recommendations safely without disk overhead.

* [pgMustard / dalibo ://dalibo.com (PEV2)](https://github.com) - Open-source PostgreSQL execution plan visualizer for diagnosing slow queries and feeding structured `EXPLAIN ANALYZE` plans to AI assistants.

* [PandasAI](https://pandas-ai.com) - Open-source Python library integrating generative AI with SQL connectors and DataFrames for conversational database exploration. ([Source Code](https://github.com))

* [Metabase](https://metabase.com) - Open-source business intelligence and visual SQL query builder with AI-assisted data exploration features. ([Source Code](https://github.com))



### Open-Weights Text-to-SQL Foundation Models



* [SQLCoder (Defog)](https://github.com) - Specialized open-weights Text-to-SQL language models fine-tuned to outperform general-purpose models on complex analytical SQL queries.

* [OmniSQL (Seekr / RUC)](https://github.com) - Open-weights family of high-performing Text-to-SQL models synthesized across millions of realistic database schemas.

* [Qwen2.5-Coder (Alibaba)](https://github.com) - State-of-the-art open-weights code and SQL generation models supporting complex schema linking and multi-dialect query synthesis.



---



## SaaS / Hosted Platforms



* [MongoDB Atlas AI Assistant (MongoDB Compass / Atlas)](https://mongodb.com) - Built-in generative AI assistant in MongoDB Compass and Atlas that translates natural language into MongoDB aggregation pipelines and queries.

* [Supabase AI Assistant](https://supabase.com) - Context-aware AI assistant built into Supabase Studio for writing SQL queries, designing RLS policies, generating schemas, and debugging Postgres functions.

* [Neon AI & Postgres Copilot](https://neon.tech) - Serverless Postgres platform offering AI-assisted SQL generation, query optimization, and instant database branching for AI agents.

* [Outerbase](https://outerbase.com) - Modern cloud database interface featuring EZQL natural-language querying, AI schema generation, inline data editing, and automated dashboards.

* [Seek AI](https://seek.ai) - Enterprise generative AI platform for data enabling business users to ask complex analytical questions against cloud data warehouses in plain English.

* [Julius AI](https://julius.ai) - AI data analyst platform connecting directly to Postgres, MySQL, Snowflake, and BigQuery to run SQL/Python analyses and generate charts via chat.

* [Databricks Assistant](https://databricks.com) - Context-aware AI companion integrated into Databricks SQL Editor and Unity Catalog for authoring SQL, fixing errors, and explaining table metadata.

* [GitHub Copilot (with Database & SQL Extensions)](https://github.com) - AI pair programmer supporting inline SQL generation, ORM migrations, and live schema awareness inside VS Code and JetBrains DataGrip.

* [Snowflake Copilot](https://snowflake.com) - LLM-powered assistant embedded in Snowflake Snowsight that translates natural-language questions into SQL and suggests query refinements.

---

## Contributing

Contributions are welcome! If you know of an open-source AI database assistant, Text-to-SQL engine, database MCP server, or AI SQL client that should be listed, please open a pull request or issue.

## License

This repository is licensed under the [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) license.
