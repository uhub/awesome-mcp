# awesome-mcp

A curated list of awesome MCP frameworks, libraries and software.

* Learning and Reference
	* [Tutorials and Books](#tutorials-and-books)
	* [Examples and Exercises](#examples-and-exercises)
	* [Awesome Lists and Collections](#awesome-lists-and-collections)
* Language and Tooling
	* [Debugging and Profiling](#debugging-and-profiling)
	* [Editor and IDE Support](#editor-and-ide-support)
	* [Version Control](#version-control)
* Web
	* [Web Frameworks](#web-frameworks)
	* [API and GraphQL](#api-and-graphql)
	* [Frontend and UI Components](#frontend-and-ui-components)
	* [Scraping and Crawling](#scraping-and-crawling)
* Data and Storage
	* [Database Clients and ORMs](#database-clients-and-orms)
	* [Search and Indexing](#search-and-indexing)
* Machine Learning and AI
	* [LLM and Inference](#llm-and-inference)
	* [Data Science and Analytics](#data-science-and-analytics)
* AI Agents
	* [Agent Frameworks and Runtimes](#agent-frameworks-and-runtimes)
	* [Agent Skills and Tooling](#agent-skills-and-tooling)
	* [MCP Servers and Connectors](#mcp-servers-and-connectors)
	* [Memory and Context](#memory-and-context)
	* [Evaluation and Benchmarks](#evaluation-and-benchmarks)
* Networking and Distributed
	* [Networking](#networking)
	* [Distributed Systems](#distributed-systems)
	* [Cloud and Infrastructure](#cloud-and-infrastructure)
	* [Monitoring and Observability](#monitoring-and-observability)
* User Interface
	* [Mobile](#mobile)
	* [Applications and End User Tools](#applications-and-end-user-tools)
* Graphics and Media
	* [Graphics and Rendering](#graphics-and-rendering)
	* [Game Development](#game-development)
	* [Audio](#audio)
	* [Image and Video](#image-and-video)
* Security
	* [Security Tools](#security-tools)
	* [Authentication and Authorization](#authentication-and-authorization)
	* [Reverse Engineering](#reverse-engineering)
* Utilities
	* [Text Processing](#text-processing)
	* [Files and Operating System](#files-and-operating-system)
	* [Automation and Scripting](#automation-and-scripting)
* Systems and Hardware
	* [Embedded and Firmware](#embedded-and-firmware)
* Business and Domain
	* [Finance and Trading](#finance-and-trading)
	* [Business and Productivity](#business-and-productivity)
* Science and Math
	* [Mathematics](#mathematics)
	* [Scientific Computing](#scientific-computing)
* [Other](#other)

## Learning and Reference

### Tutorials and Books

* [microsoft/mcp-for-beginners](https://github.com/microsoft/mcp-for-beginners) - This open-source curriculum introduces the fundamentals of Model Context Protocol (MCP) through real-world, cross-language examples in .NET, Java, TypeScript, JavaScript, Rust and Python. Designed for developers, it focuses on practical techniques for building modular, scalable, and secure AI workflows from session setup to service orchestration.
* [liaokongVFX/MCP-Chinese-Getting-Started-Guide](https://github.com/liaokongVFX/MCP-Chinese-Getting-Started-Guide) - Model Context Protocol(MCP) 编程极速入门
* [modelcontextprotocol/docs](https://github.com/modelcontextprotocol/docs) - Documentation for the Model Context Protocol (MCP) *(archived)*
* [microsoft/aitour26-WRK540-unlock-your-agents-potential-with-model-context-protocol](https://github.com/microsoft/aitour26-WRK540-unlock-your-agents-potential-with-model-context-protocol) - *(archived)*
* [cyanheads/model-context-protocol-resources](https://github.com/cyanheads/model-context-protocol-resources) - Technical overview of the Model Context Protocol, current to the 2026-07-28 spec.
* [emarco177/mcp-crash-course](https://github.com/emarco177/mcp-crash-course) - Hands-on crash course for the Model Context Protocol (MCP) with project-based branches on Streamable-HTTP, LangChain adapters, and Docker.
* [LinkedInLearning/model-context-protocol-mcp-hands-on-with-agentic-ai-2034200](https://github.com/LinkedInLearning/model-context-protocol-mcp-hands-on-with-agentic-ai-2034200) - This is a code repository for the LinkedIn Learning course Model Context Protocol (MCP): Hands-On with Agentic AI [ASI] [TEXT] [MODELS]
* [piyushagni5/langgraph-ai](https://github.com/piyushagni5/langgraph-ai) - A comprehensive collection of LangGraph implementations, tutorials, and advanced AI workflows covering Agentic RAG systems, MCP (Model Context Protocol) development, and practical AI application patterns.
* [Tsadoq/a2a-mcp-tutorial](https://github.com/Tsadoq/a2a-mcp-tutorial) - A tutorial on how to use Model Context Protocol by Anthropic and Agent2Agent Protocol by Google
* [ruby-verma/transit-agent](https://github.com/ruby-verma/transit-agent) - This guide demonstrates how to build an Agentic AI system using Google's Agent Development Kit (ADK) and the Model Context Protocol (MCP).
* [chenmingyong0423/mcp-tutorials](https://github.com/chenmingyong0423/mcp-tutorials) - Model Context Protocol(MCP) 中文教程讲解
* [microsoft/aitour26-WRK542-prototype-agents-with-Foundry-toolkit-and-model-context-protocol](https://github.com/microsoft/aitour26-WRK542-prototype-agents-with-Foundry-toolkit-and-model-context-protocol) - *(archived)*
* [PacktPublishing/Learn-Model-Context-Protocol-with-Python](https://github.com/PacktPublishing/Learn-Model-Context-Protocol-with-Python) - Learn Model Context Protocol with Python, published by Packt
* [chongdashu/adk-mcp-a2a-crash-course](https://github.com/chongdashu/adk-mcp-a2a-crash-course) - This project demonstrates a multi-agent system using Google's Agent Development Kit (ADK), Agent2Agent (A2A) and Model Context Protocol (MCP). that integrates Notion for information retrieval and ElevenLabs for text-to-speech conversion.
* [IvanAmador/vercel-ai-docs-mcp](https://github.com/IvanAmador/vercel-ai-docs-mcp) - A Model Context Protocol (MCP) server that provides AI-powered search and querying capabilities for the Vercel AI SDK documentation. This project enables developers to ask questions about the Vercel AI SDK and receive accurate, contextualized responses based on the official documentation.
* [chongdashu/mcp-made-simple](https://github.com/chongdashu/mcp-made-simple) - Model Context Protocol (MCP) Made Simple - Code for the tutorial series - focusing on practical ways to understand and use MCP
* [LinkedInLearning/hands-on-ai-building-ai-agents-with-model-context-protocol-mcp-and-agent2agent-a2a-6055298](https://github.com/LinkedInLearning/hands-on-ai-building-ai-agents-with-model-context-protocol-mcp-and-agent2agent-a2a-6055298) - this repo is for linkedin learning course: Hands-On AI: Building AI Agents with Model Context Protocol (MCP) and Agent2Agent (A2A)
* [nisalgunawardhana/How-To-Create-MCP-Server](https://github.com/nisalgunawardhana/How-To-Create-MCP-Server) - This guide will help you set up a basic MCP (Model Context Protocol) server in .NET, configure it in VS Code, and interact with it using Copilot Chat.
* [kyopark2014/mcp](https://github.com/kyopark2014/mcp) - It shows how to use model-context-protocol.

### Examples and Exercises

* [modelcontextprotocol/quickstart-resources](https://github.com/modelcontextprotocol/quickstart-resources) - A repository of servers and clients from the Model Context Protocol tutorials
* [3choff/mcp-chatbot](https://github.com/3choff/mcp-chatbot) - A simple CLI chatbot that demonstrates the integration of the Model Context Protocol (MCP).
* [Azure-Samples/mcp-agent-langchainjs](https://github.com/Azure-Samples/mcp-agent-langchainjs) - Serverless AI agent using LangChain.js and Model Context Protocol (MCP) integration to order burgers from a burger restaurant
* [aws-samples/sample-agentic-ai-demos](https://github.com/aws-samples/sample-agentic-ai-demos) - Collection of examples of how to use Model Context Protocol with AWS.
* [aws-samples/sample-agents-with-nova-act-and-mcp](https://github.com/aws-samples/sample-agents-with-nova-act-and-mcp) - Discover how to build agents that can perform actions on websites by combining Amazon Nova Act with Model Context Protocol (MCP).
* [Azure-Samples/mcp-container-ts](https://github.com/Azure-Samples/mcp-container-ts) - This is a quick start guide that provides the basic building blocks to set up a remote Model Context Protocol (MCP) server using Azure Container Apps. The MCP server is built using Node.js and TypeScript, and it can be used to run various tools and services in a serverless environment. *(archived)*
* [doggybee/mcp-server-leetcode](https://github.com/doggybee/mcp-server-leetcode) - A Model Context Protocol (MCP) server for LeetCode that provides access to problems, user data, and contest information through GraphQL
* [jherr/diy-mcp](https://github.com/jherr/diy-mcp) - DIY (Do It Yourself) - MCP (Model Context Protocol)

### Awesome Lists and Collections

* [appcypher/awesome-mcp-servers](https://github.com/appcypher/awesome-mcp-servers) - Awesome MCP Servers - A curated list of Model Context Protocol servers *(archived)*
* [wong2/awesome-mcp-servers](https://github.com/wong2/awesome-mcp-servers) - A curated list of Model Context Protocol (MCP) servers
* [TensorBlock/awesome-mcp-servers](https://github.com/TensorBlock/awesome-mcp-servers) - A comprehensive collection of Model Context Protocol (MCP) servers
* [YuzeHao2023/Awesome-MCP-Servers](https://github.com/YuzeHao2023/Awesome-MCP-Servers) - A curated list of Model Context Protocol (MCP) servers
* [Puliczek/awesome-mcp-security](https://github.com/Puliczek/awesome-mcp-security) - 🔥🔒 Awesome MCP (Model Context Protocol) Security 🖥️
* [punkpeye/awesome-mcp-devtools](https://github.com/punkpeye/awesome-mcp-devtools) - A curated list of developer tools, SDKs, libraries, and testing utilities for Model Context Protocol (MCP) server development.
* [sparkgeo/geo-mcp-servers](https://github.com/sparkgeo/geo-mcp-servers) - A curated, tracked list of Model Context Protocol (MCP) servers for geospatial, GIS, mapping, and earth-observation work — geocoding, routing, PostGIS, STAC/imagery, QGIS/ArcGIS, weather, and the commercial location platforms.
* [cursor/mcp-servers](https://github.com/cursor/mcp-servers) - A list of MCP (Model Context Protocol) servers for developer tools and services *(archived)*
* [bh-rat/awesome-mcp-enterprise](https://github.com/bh-rat/awesome-mcp-enterprise) - A curated list of awesome MCP (Model Context Protocol) tools, platforms, and services for enterprises.
* [jihoo-kim/awesome-context-engineering](https://github.com/jihoo-kim/awesome-context-engineering) - A curated list of awesome open-source libraries for context engineering (Long-term memory, MCP: Model Context Protocol, Prompt/RAG Compression, Multi-Agent)
* [WagnerAgent/awesome-mcp-servers-devops](https://github.com/WagnerAgent/awesome-mcp-servers-devops) - A curated, DevOps-focused list of Model Context Protocol (MCP) servers—covering source control, IaC, Kubernetes, CI/CD, cloud, observability, security, and collaboration—with a bias toward maintained, production-ready integrations.
* [win4r/Awesome-Claude-MCP-Servers](https://github.com/win4r/Awesome-Claude-MCP-Servers) - A curated list of Model Context Protocol (MCP) servers optimized for Claude AI assistants.
* [sylviangth/awesome-remote-mcp-servers](https://github.com/sylviangth/awesome-remote-mcp-servers) - A curated list of Hosted & Managed Model Context Protocol (MCP) Servers accessible via a simple URL endpoint.
* [bsab/italia-mcp-servers](https://github.com/bsab/italia-mcp-servers) - Catalogo curato dei server MCP (Model Context Protocol) italiani — dati pubblici, legal-tech, fatturazione, PA e altro.
* [lobstercare/mcp-hub](https://github.com/lobstercare/mcp-hub) - A curated list of awesome Model Context Protocol (MCP) servers.
* [mctrinh/awesome-mcp-servers](https://github.com/mctrinh/awesome-mcp-servers) - A curated list of excellent Model Context Protocol (MCP) servers.
* [AIM-Intelligence/awesome-mcp-security](https://github.com/AIM-Intelligence/awesome-mcp-security) - Security Threats related with MCP (Model Context Protocol), MCP Servers and more
* [Azure-Samples/mcp](https://github.com/Azure-Samples/mcp) - Links to samples, tools, and resources for building and integrating Model Context Protocol (MCP) servers on Azure using multiple languages
* [0xBabatunde/awesome-seo-mcp](https://github.com/0xBabatunde/awesome-seo-mcp) - A project focused on Model Context Protocol (MCP) and its applications in Search Engine Optimization (SEO).

## Language and Tooling

### Debugging and Profiling

* [svnscha/mcp-windbg](https://github.com/svnscha/mcp-windbg) - Model Context Protocol for WinDbg.
* [antarikshc/perfetto-mcp](https://github.com/antarikshc/perfetto-mcp) - This is a Model Context Protocol (MCP) server that gets answers from your Perfetto Traces. It turns natural‑language prompts into focused Perfetto analyses.
* [gengstah/windbg-mcp](https://github.com/gengstah/windbg-mcp) - An MCP (Model Context Protocol) server that turns all pybag Windows debugger functions into native MCP tools. It lets MCP-compatible clients (Claude Desktop, Claude Code, Cowork, OpenAI Codex CLI, Cursor, and custom agents) control user-mode processes, kernel sessions, and crash dump analysis via structured JSON calls.
* [xzq-xu/jvm-mcp-server](https://github.com/xzq-xu/jvm-mcp-server) - This is an implementation project of a JVM-based MCP (Model Context Protocol) server. The project aims to provide a standardized MCP server implementation for the JVM platform, enabling AI models to better interact with the Java ecosystem.
* [dhruvanbhalara/flutter_agent_lens](https://github.com/dhruvanbhalara/flutter_agent_lens) - Agent-first Model Context Protocol (MCP) server to debug, profile, and optimize running Flutter apps. Connects AI assistants to Dart VM Service over WebSockets for direct access to widget trees, memory snapshots, network traffic, stateful CPU profiling, and layout diffing.
* [ZephyrDeng/pprof-analyzer-mcp](https://github.com/ZephyrDeng/pprof-analyzer-mcp) - This is a Model Context Protocol (MCP) server implemented in Go, providing a tool to analyze Go pprof performance profiles.
* [introfini/mcp-server-zotero-dev](https://github.com/introfini/mcp-server-zotero-dev) - Give your AI assistant superpowers for Zotero plugin development. 28 tools for screenshots, DOM inspection, JavaScript execution, build integration, and debugging via Model Context Protocol.
* [KashunCheng/dap_mcp](https://github.com/KashunCheng/dap_mcp) - Model Context Protocol (MCP) server that interacts with a Debugger
* [navicore/jdwp-mcp](https://github.com/navicore/jdwp-mcp) - Java debugging for LLMs via JDWP and Model Context Protocol *(archived)*

### Editor and IDE Support

* [opensumi/core](https://github.com/opensumi/core) - A framework helps you quickly build AI Native IDE products. MCP Client, supports Model Context Protocol (MCP) tools via MCP server.
* [JetBrains/mcp-jetbrains](https://github.com/JetBrains/mcp-jetbrains) - A model context protocol server to work with JetBrains IDEs: IntelliJ, PyCharm, WebStorm, etc. Also, works with Android Studio
* [bigcodegen/mcp-neovim-server](https://github.com/bigcodegen/mcp-neovim-server) - Control Neovim using Model Context Protocol (MCP) and the official neovim/node-client JavaScript library
* [jonrad/lsp-mcp](https://github.com/jonrad/lsp-mcp) - An Model Context Protocol (MCP) server that provides LLMs/AI Agents with the capabilities of a language server protocol (LSP) server. This gives the AI the ability to get language aware context from the codebase.
* [swiftlens/swiftlens](https://github.com/swiftlens/swiftlens) - SwiftLens is a Model Context Protocol (MCP) server that provides deep, semantic-level analysis of Swift codebases to any AI models. By integrating directly with Apple's SourceKit-LSP, SwiftLens enables AI models to understand Swift code with compiler-grade accuracy. *(archived)*
* [hloiseau/mcp-gopls](https://github.com/hloiseau/mcp-gopls) - Model Context Protocol (MCP) server for Go using gopls – LSP-powered analysis, tests, coverage, and tooling.
* [CodingWithCalvin/VS-MCPServer](https://github.com/CodingWithCalvin/VS-MCPServer) - VS MCP Server exposes Visual Studio features through the Model Context Protocol (MCP), enabling AI assistants like Claude to interact with your IDE programmatically. Open files, read code, build projects, and more - all through natural conversation!
* [zeenix/rust-analyzer-mcp](https://github.com/zeenix/rust-analyzer-mcp) - A Model Context Protocol (MCP) server that provides integration with rust-analyzer
* [laurynas-biveinis/org-mcp](https://github.com/laurynas-biveinis/org-mcp) - Emacs Org-mode integration with Model Context Protocol (MCP) for AI-assisted task management
* [linw1995/nvim-mcp](https://github.com/linw1995/nvim-mcp) - A Model Context Protocol (MCP) server that provides seamless integration with Neovim instances, enabling AI assistants to interact with your editor through connections and access diagnostic information via structured resources.
* [danicat/godoctor](https://github.com/danicat/godoctor) - A Model Context Protocol server for Go developers
* [itxaiohanglover/mcp-codestyle-server](https://github.com/itxaiohanglover/mcp-codestyle-server) - MCP Codestyle Server 是一个基于 Spring AI 实现的 Model Context Protocol (MCP) 服务器，为 IDE 和 AI 代理提供代码模板搜索和检索工具。该服务从本地缓存查找模板，并在缺失时自动从远程仓库下载元数据和文件进行修复。
* [openSVM/zig-mcp-server](https://github.com/openSVM/zig-mcp-server) - A Model Context Protocol (MCP) server that provides Zig language tooling, code analysis, and documentation access. This server enhances AI capabilities with Zig-specific functionality including code optimization, compute unit estimation, code generation, and best practices recommendations.
* [simm-is/repl-mcp](https://github.com/simm-is/repl-mcp) - Model Context Protocol Clojure support including REPL integration with development tools.
* [ccampora/mcp_xpp](https://github.com/ccampora/mcp_xpp) - Experimental MCP server for Dynamics 365 F&O X++ development. Provides object creation, modification, and codebase navigation through the Model Context Protocol. Includes VS2022 service integration for D365 object handling.
* [stephanj/LSP4J-MCP](https://github.com/stephanj/LSP4J-MCP) - A Java MCP (Model Context Protocol) server that wraps JDTLS (Eclipse JDT Language Server) using LSP4J to provide Java IDE features to AI assistants like Claude.

### Version Control

* [adhikasp/mcp-git-ingest](https://github.com/adhikasp/mcp-git-ingest) - A Model Context Protocol (MCP) server that helps read GitHub repository structure and important files.
* [MatanYemini/bitbucket-mcp](https://github.com/MatanYemini/bitbucket-mcp) - Bitbucket MCP - A Model Context Protocol (MCP) server for integrating with Bitbucket Cloud and Server APIs
* [goern/forgejo-mcp](https://github.com/goern/forgejo-mcp) - MIRROR ONLY!! This Model Context Protocol (MCP) server provides tools and resources for interacting with the Forgejo (specifically Codeberg.org) REST API.
* [perforce/p4mcp-server](https://github.com/perforce/p4mcp-server) - [Community Supported] Perforce P4 MCP Server is a Model Context Protocol (MCP) server that integrates with the Perforce P4 version control system.
* [AsyncFuncAI/github-chat-mcp](https://github.com/AsyncFuncAI/github-chat-mcp) - A Model Context Protocol (MCP) for analyzing and querying GitHub repositories using the GitHub Chat API.
* [oschina/mcp-gitee](https://github.com/oschina/mcp-gitee) - mcp-gitee is a Model Context Protocol (MCP) server implementation for Gitee. It provides a set of tools that interact with Gitee's API, allowing AI assistants to manage repository, issues, pull requests, etc.

## Web

### Web Frameworks

* [WordPress/mcp-adapter](https://github.com/WordPress/mcp-adapter) - An MCP adapter that bridges the Abilities API to the Model Context Protocol, enabling MCP clients to discover and invoke WordPress plugin, theme, and core abilities programmatically.
* [maquina-app/rails-mcp-server](https://github.com/maquina-app/rails-mcp-server) - A Ruby gem implementation of a Model Context Protocol (MCP) server for Rails projects. This server allows LLMs (Large Language Models) to interact with Rails projects through the Model Context Protocol.
* [MFYDev/ghost-mcp](https://github.com/MFYDev/ghost-mcp) - A Model Context Protocol (MCP) server for interacting with Ghost CMS through LLM interfaces like Claude. Allow you to control your Ghost blog by simply asking Claude etc.
* [AgriciDaniel/wp-mcp-ultimate](https://github.com/AgriciDaniel/wp-mcp-ultimate) - WordPress MCP Ultimate — Full MCP server with 58 WordPress abilities. Connect WordPress to any AI via Model Context Protocol.
* [webflow/mcp-server](https://github.com/webflow/mcp-server) - Model Context Protocol (MCP) server for the Webflow Data API. *(archived)*
* [kirschbaum-development/laravel-loop](https://github.com/kirschbaum-development/laravel-loop) - Laravel Loop is a powerful Model Context Protocol (MCP) server designed specifically for Laravel applications. It connects your Laravel application with AI assistants using the MCP protocol.
* [gavdilabs/cap-mcp-plugin](https://github.com/gavdilabs/cap-mcp-plugin) - MCP (Model Context Protocol) server plugin for CAP NodeJS
* [zeromicro/mcp-zero](https://github.com/zeromicro/mcp-zero) - Model Context Protocol (MCP) server for go-zero framework - Generate APIs, RPC services, and models with AI assistance.

### API and GraphQL

* [blurrah/mcp-graphql](https://github.com/blurrah/mcp-graphql) - Model Context Protocol server for GraphQL
* [postmanlabs/postman-mcp-server](https://github.com/postmanlabs/postman-mcp-server) - Postman MCP Server — connect AI agents (Claude Code, Cursor, VS Code Copilot, Gemini CLI) to your Postman collections, OpenAPI specs, and environments via Model Context Protocol (MCP)
* [mailgun/mailgun-mcp-server](https://github.com/mailgun/mailgun-mcp-server) - Implementation of Model Context Protocol server for Mailgun APIs
* [contentful/contentful-mcp-server](https://github.com/contentful/contentful-mcp-server) - MCP (Model Context Protocol) server for the Contentful Management API
* [ivo-toby/contentful-mcp](https://github.com/ivo-toby/contentful-mcp) - MCP (Model Context Protocol) server for the Contentful Management API
* [Matthew-Wise/umbraco-mcp](https://github.com/Matthew-Wise/umbraco-mcp) - A model context protocol (MCP) server for Umbraco *(archived)*
* [Antonytm/mcp-sitecore-server](https://github.com/Antonytm/mcp-sitecore-server) - Model Context Protocol server for Sitecore
* [talosdeus/wiki-js-mcp](https://github.com/talosdeus/wiki-js-mcp) - Model Context Protocol (MCP) server for Wiki.js with hierarchical documentation & Docker setup
* [hannesj/mcp-openapi-schema](https://github.com/hannesj/mcp-openapi-schema) - OpenAPI Schema Model Context Protocol Server
* [hannesj/mcp-graphql-schema](https://github.com/hannesj/mcp-graphql-schema) - GraphQL Schema Model Context Protocol Server
* [jlcodes99/apipost-mcp](https://github.com/jlcodes99/apipost-mcp) - ApiPost API management tool based on MCP (Model Context Protocol), supporting complete interface documentation management and team collaboration. Features intelligent search, batch operations, and security management.
* [Kiran1689/storyblok-mcp-server](https://github.com/Kiran1689/storyblok-mcp-server) - A modular, extensible MCP Server for managing Storyblok spaces, stories, components, assets, workflows, and more via the Model Context Protocol (MCP).

### Frontend and UI Components

* [TimHolden/figma-mcp-server](https://github.com/TimHolden/figma-mcp-server) - Model Context Protocol server implementation for Figma API
* [vuetifyjs/mcp](https://github.com/vuetifyjs/mcp) - 🤖 A Model Context Protocol (MCP) library for use with Agentic chat bots
* [freema/mcp-design-system-extractor](https://github.com/freema/mcp-design-system-extractor) - MCP (Model Context Protocol) server that enables AI assistants to interact with Storybook design systems. Extract component HTML, analyze styles, and help with design system adoption and refactoring.
* [StudentOfJS/svelte5-mcp](https://github.com/StudentOfJS/svelte5-mcp) - A specialized Model Context Protocol (MCP) server for Svelte 5 frontend development
* [SeeYangZhi/lucide-icons-mcp](https://github.com/SeeYangZhi/lucide-icons-mcp) - A Model Context Protocol (MCP) server exposing Lucide icons as resources and tools for LLMs and agentic applications. Built with Bun and the MCP TypeScript SDK.
* [tuskermanshu/vue-mcp-next](https://github.com/tuskermanshu/vue-mcp-next) - Vue MCP Next bridges AI agents with Vue.js applications, enabling real-time component state inspection and manipulation through the Model Context Protocol. Built for AI-assisted development workflows
* [tercumantanumut/sunnysideFigma-Context-MCP](https://github.com/tercumantanumut/sunnysideFigma-Context-MCP) - A comprehensive Model Context Protocol (MCP) server that bridges Figma designs with AI development workflows. It provides 30 specialized tools for extracting pixel-perfect code, assets, and component structures directly from Figma designs.
* [Sheshiyer/framer-plugin-mcp](https://github.com/Sheshiyer/framer-plugin-mcp) - A Model Context Protocol (MCP) server for creating and managing Framer plugins with web3 capabilities
* [yamanoku/baseline-mcp-server](https://github.com/yamanoku/baseline-mcp-server) - 特定のWeb APIに関するBaselineの状況を提供するModel Context Protocolサーバー

### Scraping and Crawling

* [hangwin/mcp-chrome](https://github.com/hangwin/mcp-chrome) - Chrome MCP Server is a Chrome extension-based Model Context Protocol (MCP) server that exposes your Chrome browser functionality to AI assistants like Claude, enabling complex browser automation, content analysis, and semantic search.
* [executeautomation/mcp-playwright](https://github.com/executeautomation/mcp-playwright) - Playwright Model Context Protocol Server - Tool to automate Browsers and APIs in Claude Desktop, Cline, Cursor IDE and More 🔌
* [brightdata/brightdata-mcp](https://github.com/brightdata/brightdata-mcp) - A powerful Model Context Protocol (MCP) server that provides an all-in-one solution for public web access.
* [adhikasp/mcp-reddit](https://github.com/adhikasp/mcp-reddit) - A Model Context Protocol (MCP) server that provides tools for fetching and analyzing Reddit content.
* [EnesCinr/twitter-mcp](https://github.com/EnesCinr/twitter-mcp) - A Model Context Protocol server allows to interact with Twitter, enabling posting tweets and searching Twitter.
* [jordanburke/reddit-mcp-server](https://github.com/jordanburke/reddit-mcp-server) - Reddit MCP server: browse subreddits, search posts, read comment threads and user history, and create, edit or delete posts and replies. Works keyless with no API key (RSS + Arctic Shift archive), or with OAuth for full live access.
* [Arindam200/reddit-mcp](https://github.com/Arindam200/reddit-mcp) - Model Context Protocol server implementation for Reddit
* [baranwang/mcp-trends-hub](https://github.com/baranwang/mcp-trends-hub) - 基于 Model Context Protocol (MCP) 协议的全网热点趋势一站式聚合服务
* [adhikasp/mcp-twikit](https://github.com/adhikasp/mcp-twikit) - A Model Context Protocol (MCP) server for interacting with Twitter.
* [eliasbiondo/linkedin-mcp-server](https://github.com/eliasbiondo/linkedin-mcp-server) - 🔗 A Model Context Protocol (MCP) server for LinkedIn — search people, companies, and jobs, scrape profiles, and get structured data via any MCP-compatible AI client.
* [Seym0n/tiktok-mcp](https://github.com/Seym0n/tiktok-mcp) - Model Context Protocol (MCP) with TikTok integration
* [34892002/bilibili-mcp-js](https://github.com/34892002/bilibili-mcp-js) - Bilibili video search MCP (Model Context Protocol) service - 哔哩哔哩视频搜索MCP服务
* [Hawstein/mcp-server-reddit](https://github.com/Hawstein/mcp-server-reddit) - A Model Context Protocol (MCP) server that provides tools for fetching Reddit content, including frontpage posts, subreddit information and hot posts, post details, and comments.
* [tinyfish-io/agentql-mcp](https://github.com/tinyfish-io/agentql-mcp) - Model Context Protocol server that integrates AgentQL's data extraction capabilities.
* [eliasbiondo/reddit-mcp-server](https://github.com/eliasbiondo/reddit-mcp-server) - 🔗 A zero-config Model Context Protocol (MCP) server for Reddit — search posts, browse subreddits, scrape user activity, and get structured data via any MCP-compatible AI client. No API keys or authentication needed.
* [sadiuysal/crawl4ai-mcp-server](https://github.com/sadiuysal/crawl4ai-mcp-server) - 🕷️ A lightweight Model Context Protocol (MCP) server that exposes Crawl4AI web scraping and crawling capabilities as tools for AI agents. Similar to Firecrawl's API but self-hosted and free. Perfect for integrating web scraping into your AI workflows with OpenAI Agents SDK, Cursor, Claude Code, and other MCP-compatible tools.
* [sligter/mcp_newsnow](https://github.com/sligter/mcp_newsnow) - 一个基于 Model Context Protocol (MCP) 的新闻聚合服务器，通过 Newsnow API 提供多平台热点新闻和趋势话题。
* [qinyuanpei/mcp-server-weibo](https://github.com/qinyuanpei/mcp-server-weibo) - 基于 Model Context Protocol 的微博数据接口服务器 - 实时获取微博用户信息、动态内容、热搜榜单、粉丝关注数据。支持用户搜索、内容搜索、话题分析，为 AI 应用提供完整的微博数据接入方案。
* [anysiteio/anysite-mcp-server](https://github.com/anysiteio/anysite-mcp-server) - A Model Context Protocol (MCP) server that provides comprehensive access to LinkedIn data and functionalities using the Anysite API, enabling not only data retrieval but also robust management of user accounts.
* [JovaniPink/mcp-browser-use](https://github.com/JovaniPink/mcp-browser-use) - FastAPI MCP server that exposes browser-use automation through a testable Model Context Protocol boundary.
* [upnorthmedia/ScreenshotMCP](https://github.com/upnorthmedia/ScreenshotMCP) - A Model Context Protocol MCP server for capturing website screenshots with full page, element, and device size features.
* [Algovate/xhs-mcp](https://github.com/Algovate/xhs-mcp) - 用于小红书（xiaohongshu.com）的 Model Context Protocol（MCP）服务器与 CLI 工具，支持登录、发布、搜索、推荐等自动化能力
* [TheWebScrapingClub/AI-Cursor-Scraping-Assistant](https://github.com/TheWebScrapingClub/AI-Cursor-Scraping-Assistant) - A powerful tool that leverages Cursor AI and MCP (Model Context Protocol) to easily generate web scrapers for various types of websites.
* [Dishant27/linkedin-mcp-server](https://github.com/Dishant27/linkedin-mcp-server) - Model Context Protocol (MCP) server for LinkedIn API integration
* [lars-hagen/mcp-playwright-cdp](https://github.com/lars-hagen/mcp-playwright-cdp) - Model Context Protocol server for Playwright with Chrome DevTools Protocol support
* [brianellin/bsky-mcp-server](https://github.com/brianellin/bsky-mcp-server) - Bluesky MCP (Model Context Protocol) Server
* [adhikasp/mcp-youtube](https://github.com/adhikasp/mcp-youtube) - Model Context Protocol to fetch youtube transcript
* [JettChenT/wechat-mcp](https://github.com/JettChenT/wechat-mcp) - Model Context Protocol for WeChat
* [nickytonline/dev-to-mcp](https://github.com/nickytonline/dev-to-mcp) - A remote Model Context Protocol (MCP) server for interacting with the dev.to public API without requiring authentication.
* [webdriverio/mcp](https://github.com/webdriverio/mcp) - A Model Context Protocol (MCP) server that enables AI assistants to interact with web browsers and mobile applications using WebDriverIO. Automate Chrome browsers, iOS apps, and Android apps—all through a unified interface.
* [OEvortex/ddg_search](https://github.com/OEvortex/ddg_search) - A powerful Model Context Protocol (MCP) server for web search and URL content extraction using DuckDuckGo.
* [webscraping-ai/webscraping-ai-mcp-server](https://github.com/webscraping-ai/webscraping-ai-mcp-server) - A Model Context Protocol (MCP) server implementation that integrates with WebScraping.AI for web data extraction capabilities.
* [alizdavoodi/MCPDocSearch](https://github.com/alizdavoodi/MCPDocSearch) - This project provides a toolset to crawl websites wikis, tool/library documentions and generate Markdown documentation, and make that documentation searchable via a Model Context Protocol (MCP) server, designed for integration with tools like Cursor.
* [BB-fat/browser-use-rs](https://github.com/BB-fat/browser-use-rs) - A Rust library for browser automation via Chrome DevTools Protocol with built-in AI integration through Model Context Protocol (MCP)
* [imprvhub/mcp-browser-agent](https://github.com/imprvhub/mcp-browser-agent) - A Model Context Protocol (MCP) integration that provides Claude Desktop with autonomous browser automation capabilities. This agent enables Claude to interact with web content, manipulate DOM elements, execute JavaScript, and perform API requests.
* [mnhlt/WebSearch-MCP](https://github.com/mnhlt/WebSearch-MCP) - [Self-hosted] A Model Context Protocol (MCP) server implementation that provides a web search capability over stdio transport. This server integrates with a WebSearch Crawler API to retrieve search results.
* [wutongci/crawl-mcp](https://github.com/wutongci/crawl-mcp) - 完整的微信文章抓取MCP服务器 - 基于Model Context Protocol (MCP)的智能网页抓取工具，专为Cursor IDE和AI工具设计。
* [OneInterface/stormy-cookbook](https://github.com/OneInterface/stormy-cookbook) - Open-source cookbook for the Stormy Social Data API and MCP server (Model Context Protocol) — one REST API for the TikTok API, YouTube API, Instagram API, LinkedIn API, X (Twitter) API and Reddit API. Search creators, resolve profiles, read posts and find verified emails from Claude, Cursor, Codex, ChatGPT or curl. One key, no scrapers.

## Data and Storage

### Database Clients and ORMs

* [benborla/mcp-server-mysql](https://github.com/benborla/mcp-server-mysql) - A Model Context Protocol server that provides read-only access to MySQL databases. This server enables LLMs to inspect database schemas and execute read-only queries.
* [designcomputer/mysql_mcp_server](https://github.com/designcomputer/mysql_mcp_server) - A Model Context Protocol (MCP) server that enables secure interaction with MySQL databases
* [mongodb-js/mongodb-mcp-server](https://github.com/mongodb-js/mongodb-mcp-server) - A Model Context Protocol server to connect to MongoDB databases and MongoDB Atlas Clusters.
* [neo4j-contrib/mcp-neo4j](https://github.com/neo4j-contrib/mcp-neo4j) - Neo4j Labs Model Context Protocol servers
* [FreePeak/db-mcp-server](https://github.com/FreePeak/db-mcp-server) - A powerful multi-database server implementing the Model Context Protocol (MCP) to provide AI assistants with structured access to databases.
* [domdomegg/airtable-mcp-server](https://github.com/domdomegg/airtable-mcp-server) - 🗂️🤖 Airtable Model Context Protocol Server, for allowing AI systems to interact with your Airtable bases
* [runekaagaard/mcp-alchemy](https://github.com/runekaagaard/mcp-alchemy) - A MCP (model context protocol) server that gives the LLM access to and knowledge about relational databases like SQLite, Postgresql, MySQL & MariaDB, Oracle, and MS-SQL.
* [RichardHan/mssql_mcp_server](https://github.com/RichardHan/mssql_mcp_server) - A Model Context Protocol (MCP) server for Microsoft SQL Server that enables secure database interactions through a controlled interface. Allows AI assistants to safely list tables, read data, and execute SQL queries while maintaining security and structure.
* [kiliczsh/mcp-mongo-server](https://github.com/kiliczsh/mcp-mongo-server) - A Model Context Protocol Server for MongoDB
* [wenb1n-dev/mysql_mcp_server_pro](https://github.com/wenb1n-dev/mysql_mcp_server_pro) - Model Context Protocol (MCP) server that supports secure interaction with MySQL databases and has anomaly analysis capabilities.更加牛逼！更加好用！不仅止于mysql的增删改查功能； 还包含了数据库异常分析能力；且便于开发者们进行个性化的工具扩展
* [XGenerationLab/xiyan_mcp_server](https://github.com/XGenerationLab/xiyan_mcp_server) - A Model Context Protocol (MCP) server that enables natural language queries to databases
* [MariaDB/mcp](https://github.com/MariaDB/mcp) - MariaDB MCP (Model Context Protocol) server implementation
* [StarRocks/mcp-server-starrocks](https://github.com/StarRocks/mcp-server-starrocks) - StarRocks MCP (Model Context Protocol) Server
* [ktanaka101/mcp-server-duckdb](https://github.com/ktanaka101/mcp-server-duckdb) - A Model Context Protocol (MCP) server implementation for DuckDB, providing database interaction capabilities
* [QuantGeekDev/mongo-mcp](https://github.com/QuantGeekDev/mongo-mcp) - A mongo db server for the model context protocol (MCP)
* [f4ww4z/mcp-mysql-server](https://github.com/f4ww4z/mcp-mysql-server) - A Model Context Protocol server for MySQL database operations
* [ergut/mcp-bigquery-server](https://github.com/ergut/mcp-bigquery-server) - A Model Context Protocol (MCP) server that provides secure, read-only access to BigQuery datasets. Enables Large Language Models (LLMs) to safely query and analyze data through a standardized interface.
* [jparkerweb/mcp-sqlite](https://github.com/jparkerweb/mcp-sqlite) - 🐇 Model Context Protocol (MCP) server that provides comprehensive SQLite database interaction capabilities
* [LucasHild/mcp-server-bigquery](https://github.com/LucasHild/mcp-server-bigquery) - A Model Context Protocol server that provides access to BigQuery
* [tuannvm/mcp-trino](https://github.com/tuannvm/mcp-trino) - A high-performance Model Context Protocol (MCP) server for Trino implemented in Go.
* [hannesrudolph/sqlite-explorer-fastmcp-mcp-server](https://github.com/hannesrudolph/sqlite-explorer-fastmcp-mcp-server) - An MCP server that provides safe, read-only access to SQLite databases through Model Context Protocol (MCP). This server is built with the FastMCP framework, which enables LLMs to explore and query SQLite databases with built-in safety features and query validation.
* [TheRaLabs/legion-mcp](https://github.com/TheRaLabs/legion-mcp) - A server that helps people access and query data in databases using the Legion Query Runner with Model Context Protocol (MCP) in Python.
* [guangxiangdebizi/MySQL_MCP](https://github.com/guangxiangdebizi/MySQL_MCP) - 这是一个功能强大且易用的MySQL数据库MCP（Model Context Protocol）服务器，让你的AI助手可以安全地进行完整的数据库操作，支持多数据库连接管理、增删改查、事务管理和智能回滚功能。
* [HatriGt/hana-mcp-server](https://github.com/HatriGt/hana-mcp-server) - SAP HANA MCP server — Enterprise Model Context Protocol server for SAP HANA. Use with Claude Code, VS Code. npm: hana-mcp-server
* [Zhwt/go-mcp-mysql](https://github.com/Zhwt/go-mcp-mysql) - Zero burden, ready-to-use Model Context Protocol (MCP) server for interacting with MySQL and automation. No Node.js or Python environment needed.
* [JexinSam/mssql_mcp_server](https://github.com/JexinSam/mssql_mcp_server) - A Model Context Protocol (MCP) server facilitating secure interactions with MSSQL databases.
* [pab1it0/adx-mcp-server](https://github.com/pab1it0/adx-mcp-server) - A Model Context Protocol (MCP) server that enables AI assistants to query and analyze Azure Data Explorer databases through standardized interfaces.
* [askdba/mysql-mcp-server](https://github.com/askdba/mysql-mcp-server) - MySQL Server implementation for Model Context Protocol (MCP) written in Go.
* [aadversteeg/mssqlclient-mcp-server](https://github.com/aadversteeg/mssqlclient-mcp-server) - A Microsoft SQL Server client implementing the Model Context Protocol (MCP). This server provides SQL query capabilities through a simple MCP interface.
* [FalkorDB/FalkorDB-MCPServer](https://github.com/FalkorDB/FalkorDB-MCPServer) - FalkorDB-MCPServer is an MCP (Model Context Protocol) server that connects LLMs to FalkorDB
* [kuzudb/kuzu-mcp-server](https://github.com/kuzudb/kuzu-mcp-server) - A Model Context Protocol server that provides access to Kuzu databases *(archived)*
* [Altinity/altinity-mcp](https://github.com/Altinity/altinity-mcp) - Model Context Protocol server to use ClickHouse® databases in your AI agents

### Search and Indexing

* [54yyyu/zotero-mcp](https://github.com/54yyyu/zotero-mcp) - Zotero MCP: Connects your Zotero research library with Claude and other AI assistants via the Model Context Protocol to discuss papers, get summaries, analyze citations, and more.
* [nickclyde/duckduckgo-mcp-server](https://github.com/nickclyde/duckduckgo-mcp-server) - A Model Context Protocol (MCP) server that provides web search capabilities through DuckDuckGo, with additional features for content fetching and parsing.
* [qdrant/mcp-server-qdrant](https://github.com/qdrant/mcp-server-qdrant) - An official Qdrant Model Context Protocol (MCP) server implementation
* [johnhuang316/code-index-mcp](https://github.com/johnhuang316/code-index-mcp) - A Model Context Protocol (MCP) server that helps large language models index, search, and analyze code repositories with minimal setup
* [chroma-core/chroma-mcp](https://github.com/chroma-core/chroma-mcp) - A Model Context Protocol (MCP) server implementation that provides database capabilities for Chroma
* [kagisearch/kagimcp](https://github.com/kagisearch/kagimcp) - The Official Model Context Protocol (MCP) server for Kagi Search & other tools.
* [yeuxuan/Ace-Mcp-Node](https://github.com/yeuxuan/Ace-Mcp-Node) - 面向 AI 助手的代码库索引与语义搜索 MCP Server
* [spences10/mcp-omnisearch](https://github.com/spences10/mcp-omnisearch) - 🔍 A Model Context Protocol (MCP) server providing unified access to multiple search engines (Tavily, Brave, Kagi, Exa), AI tools (Kagi FastGPT, Exa, Linkup), and content extraction services (Firecrawl, Tavily, Kagi). Includes GitHub search. All through a single interface.
* [cr7258/elasticsearch-mcp-server](https://github.com/cr7258/elasticsearch-mcp-server) - A Model Context Protocol (MCP) server implementation that provides Elasticsearch and OpenSearch interaction.
* [jsonallen/perplexity-mcp](https://github.com/jsonallen/perplexity-mcp) - A Model Context Protocol (MCP) server that provides web search functionality using Perplexity AI's API.
* [Rudra-ravi/wikipedia-mcp](https://github.com/Rudra-ravi/wikipedia-mcp) - A Model Context Protocol (MCP) server that retrieves information from Wikipedia to provide context to LLMs.
* [DaInfernalCoder/perplexity-mcp](https://github.com/DaInfernalCoder/perplexity-mcp) - A Model Context Protocol (MCP) server for research and documentation assistance using Perplexity AI. Won 1st @ Cline Hackathon
* [zilliztech/mcp-server-milvus](https://github.com/zilliztech/mcp-server-milvus) - Model Context Protocol Servers for Milvus
* [omar-haris/smart-coding-mcp](https://github.com/omar-haris/smart-coding-mcp) - An extensible Model Context Protocol (MCP-Local-MRL-RAG-AST) server that provides intelligent semantic code search for AI assistants. Built with local AI models, inspired by Cursor's semantic search.
* [meilisearch/meilisearch-mcp](https://github.com/meilisearch/meilisearch-mcp) - A Model Context Protocol (MCP) server for interacting with Meilisearch through LLM interfaces.
* [Dianel555/paper-search-mcp-nodejs](https://github.com/Dianel555/paper-search-mcp-nodejs) - A Node.js implementation of the Model Context Protocol (MCP) server for searching and downloading academic papers from multiple sources, including **Web of Science**, arXiv, and more.
* [weaviate/mcp-server-weaviate](https://github.com/weaviate/mcp-server-weaviate) - MCP (Model Context Protocol) server for Weaviate
* [cameronrye/openzim-mcp](https://github.com/cameronrye/openzim-mcp) - OpenZIM MCP is a modern, secure, and high-performance MCP (Model Context Protocol) server that enables AI models to access and search ZIM format knowledge bases offline.
* [sirmews/mcp-pinecone](https://github.com/sirmews/mcp-pinecone) - Model Context Protocol server to allow for reading and writing from Pinecone. Rudimentary RAG *(archived)*
* [ChanMeng666/server-google-news](https://github.com/ChanMeng666/server-google-news) - 【Star-crossed coders unite!⭐️】Model Context Protocol (MCP) server implementation providing Google News search capabilities via SerpAPI, with automatic news categorization and multi-language support.
* [miantiao-me/github-stars](https://github.com/miantiao-me/github-stars) - A Cloudflare-powered MCP (Model Context Protocol) Server that allows you to search and query your GitHub starred repositories using natural language.
* [jae-jae/searxng-mul-mcp](https://github.com/jae-jae/searxng-mul-mcp) - A Model Context Protocol (MCP) server for SearXNG search engine with multi-query parallel search support
* [8enSmith/mcp-open-library](https://github.com/8enSmith/mcp-open-library) - A Model Context Protocol (MCP) server for the Internet Archive's Open Library API that enables AI assistants to search for book and author information.
* [JackKuo666/semanticscholar-MCP-Server](https://github.com/JackKuo666/semanticscholar-MCP-Server) - 🔍 This project implements a Model Context Protocol (MCP) server for interacting with the Semantic Scholar API. It provides tools for searching papers, retrieving paper and author details, and fetching citations and references.
* [gscalzo/stackoverflow-mcp](https://github.com/gscalzo/stackoverflow-mcp) - A Model Context Protocol server for querying Stack Overflow to help AI models find programming solutions
* [MiniMax-AI/minimax_search](https://github.com/MiniMax-AI/minimax_search) - MiniMax Search is an MCP (Model Context Protocol) server that provides web search and browsing capabilities. *(archived)*
* [lispking/ferris-search](https://github.com/lispking/ferris-search) - A blazing-fast MCP (Model Context Protocol) server for multi-engine web search, written in Rust.
* [qwe4559999/scopus-mcp](https://github.com/qwe4559999/scopus-mcp) - A Model Context Protocol (MCP) server for Elsevier Scopus. Allows AI assistants like Claude to search academic papers, retrieve abstracts, and analyze author profiles directly.
* [farzad528/mcp-server-azure-ai-agents](https://github.com/farzad528/mcp-server-azure-ai-agents) - Model Context Protocol Servers for Azure AI Search
* [Richard-Weiss/mcp-google-cse](https://github.com/Richard-Weiss/mcp-google-cse) - A Model Context Protocol server that provides search capabilities using a Google CSE (custom search engine).
* [PsychArch/jina-mcp-tools](https://github.com/PsychArch/jina-mcp-tools) - A Model Context Protocol (MCP) server that integrates with Jina AI Search Foundation APIs.
* [ac3xx/mcp-servers-kagi](https://github.com/ac3xx/mcp-servers-kagi) - A Model Context Protocol server implementation for Kagi's API
* [tisDDM/searxng-mcp](https://github.com/tisDDM/searxng-mcp) - A Model Context Protocol (MCP) server that enables AI assistants to perform web searches using SearXNG, a privacy-respecting metasearch engine.

## Machine Learning and AI

### LLM and Inference

* [DMontgomery40/deepseek-mcp-server](https://github.com/DMontgomery40/deepseek-mcp-server) - Model Context Protocol server for DeepSeek's advanced language models
* [sparesparrow/mcp-prompts](https://github.com/sparesparrow/mcp-prompts) - Model Context Protocol server for managing, storing, and providing prompts and prompt templates for LLM interactions.
* [deepfates/mcp-replicate](https://github.com/deepfates/mcp-replicate) - Model Context Protocol server for Replicate's API *(archived)*
* [kamelirzouni/MCP-server-Deepseek_R1](https://github.com/kamelirzouni/MCP-server-Deepseek_R1) - A Model Context Protocol (MCP) server implementation connecting Claude Desktop with DeepSeek's language models (R1/V3)
* [AI-FE/dify-mcp-server](https://github.com/AI-FE/dify-mcp-server) - A Model Context Protocol server for Dify

### Data Science and Analytics

* [datagouv/datagouv-mcp](https://github.com/datagouv/datagouv-mcp) - Official data.gouv.fr Model Context Protocol (MCP) server that allows AI chatbots to search, explore, and analyze datasets from the French national Open Data platform, directly through conversation.
* [datalayer/jupyter-mcp-server](https://github.com/datalayer/jupyter-mcp-server) - 🪐 🔧 Model Context Protocol (MCP) Server for Jupyter.
* [dbt-labs/dbt-mcp](https://github.com/dbt-labs/dbt-mcp) - A MCP (Model Context Protocol) server for interacting with dbt.
* [jbeno/cursor-notebook-mcp](https://github.com/jbeno/cursor-notebook-mcp) - Model Context Protocol (MCP) server designed to allow AI agents within Cursor to interact with Jupyter Notebook (.ipynb) files
* [GongRzhe/Quickchart-MCP-Server](https://github.com/GongRzhe/Quickchart-MCP-Server) - A Model Context Protocol server for generating charts using QuickChart.io . It allows you to create various types of charts through MCP tools. *(archived)*
* [datacommonsorg/agent-toolkit](https://github.com/datacommonsorg/agent-toolkit) - Tools and agents for interacting with the Data Commons Knowledge Graph using the Model Context Protocol (MCP).
* [nso-india/esankhyiki-mcp](https://github.com/nso-india/esankhyiki-mcp) - This repository consists of Source Code for Model Context Protocol (MCP) Pilot Project being undertaken by Ministry of Statistics and Programme Implementation and source code for the same is being shared under MIT License.
* [microsoft/clarity-mcp-server](https://github.com/microsoft/clarity-mcp-server) - A Model Context Protocol (MCP) server for Microsoft Clarity
* [jjsantos01/jupyter-notebook-mcp](https://github.com/jjsantos01/jupyter-notebook-mcp) - A Model Context Protocol (MCP) for Jupyter Notebook
* [santhoshravindran7/Fabric-Analytics-MCP](https://github.com/santhoshravindran7/Fabric-Analytics-MCP) - A Model Context Protocol (MCP) server that enables AI assistants to securely access and analyze Microsoft Fabric Analytics data through authenticated API calls.
* [garethbeaumo/originlab-mcp](https://github.com/garethbeaumo/originlab-mcp) - MCP Server for OriginLab Control OriginLab with natural language through AI clients via the Model Context Protocol.
* [tmonk/mcp-stata](https://github.com/tmonk/mcp-stata) - A lightweight Model Context Protocol (MCP) server for Stata. Execute commands, inspect data, retrieve stored results (r()/e()), and view graphs in your chat interface. Built for economists who want to integrate LLM assistance into their Stata workflow.
* [jerichosequitin/metabase-mcp](https://github.com/jerichosequitin/metabase-mcp) - A high-performance Model Context Protocol server for AI integration with Metabase analytics platforms. Features response optimization, robust error handling, and comprehensive data access tools. Featured on Claude.
* [acryldata/mcp-server-datahub](https://github.com/acryldata/mcp-server-datahub) - The official Model Context Protocol (MCP) server for DataHub (https://datahub.com)
* [keboola/mcp-server](https://github.com/keboola/mcp-server) - Model Context Protocol (MCP) Server for the Keboola Platform
* [ruchernchong/mcp-server-google-analytics](https://github.com/ruchernchong/mcp-server-google-analytics) - Model Context Protocol server for Google Analytics, enabling LLMs to fetch and analyze web analytics data *(archived)*
* [sassoftware/sas-mcp-server](https://github.com/sassoftware/sas-mcp-server) - A self-hosted Model Context Protocol (MCP) server that connects to your SAS Viya environment and provides tools across the analytics lifecycle.
* [palewire/datawrapper-mcp](https://github.com/palewire/datawrapper-mcp) - A Model Context Protocol (MCP) server and app for creating Datawrapper charts using AI assistants.
* [aliyun/alibabacloud-dataworks-mcp-server](https://github.com/aliyun/alibabacloud-dataworks-mcp-server) - A Model Context Protocol (MCP) server that provides tools for AI, allowing it to interact with the DataWorks Open API through a standardized interface. This implementation is based on the Aliyun Open API and enables AI agents to perform cloud resources operations seamlessly.
* [VisActor/vchart-mcp-server](https://github.com/VisActor/vchart-mcp-server) - A Model Context Protocol (MCP) server for the @visactor/vchart that enables AI assistants to generate interactive charts and visualizations.
* [anshumax/world_bank_mcp_server](https://github.com/anshumax/world_bank_mcp_server) - An implementation of the Model Context Protocol for the World Bank open data API
* [entropy-data/dataproduct-mcp](https://github.com/entropy-data/dataproduct-mcp) - A Model Context Protocol (MCP) server for discovering data products and requesting access in Data Mesh Manager, and executing queries on the data platform to access business data. *(archived)*
* [UsamaK98/python-notebook-mcp](https://github.com/UsamaK98/python-notebook-mcp) - Lightweight Python Notebook MCP - Enable AI assistants to create, edit, and view Jupyter notebooks via Model Context Protocol
* [RafaelCartenet/mcp-databricks-server](https://github.com/RafaelCartenet/mcp-databricks-server) - Model Context Protocol (MCP) server for Databricks that empowers AI agents to autonomously interact with Unity Catalog metadata. Enables data discovery, lineage analysis, and intelligent SQL execution. Agents explore catalogs/schemas/tables, understand relationships, discover notebooks/jobs, and execute queries - greatly reducing ad-hoc query time.

## AI Agents

### Agent Frameworks and Runtimes

* [lastmile-ai/mcp-agent](https://github.com/lastmile-ai/mcp-agent) - Build effective agents using Model Context Protocol and simple workflow patterns
* [Pimzino/spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp) - A Model Context Protocol (MCP) server that provides structured spec-driven development workflow tools for AI-assisted software development, featuring a real-time web dashboard and VSCode extension for monitoring and managing your project's progress directly in your development environment.
* [johnson7788/MultiAgentPPT](https://github.com/johnson7788/MultiAgentPPT) - MultiAgentPPT 是一个集成了 A2A（Agent2Agent）+ MCP（Model Context Protocol）+ ADK（Agent Development Kit） 架构的智能化演示文稿生成系统，支持通过多智能体协作和流式并发机制
* [rinadelph/Agent-MCP](https://github.com/rinadelph/Agent-MCP) - Agent-MCP is a framework for creating multi-agent systems that enables coordinated, efficient AI collaboration through the Model Context Protocol (MCP). The system is designed for developers building AI applications that benefit from multiple specialized agents working in parallel on different aspects of a project.
* [braincrew-lab/langgraph-mcp-agents](https://github.com/braincrew-lab/langgraph-mcp-agents) - LangGraph-powered ReAct agent with Model Context Protocol (MCP) integration. A Streamlit web interface for dynamically configuring, deploying, and interacting with AI agents capable of accessing various data sources and APIs through MCP tools.
* [phoenix-zhou/multi-agent](https://github.com/phoenix-zhou/multi-agent) - A multi-agent travel assistant system built using the **Agent2Agent (A2A)** protocol and **MCP (Model Context Protocol)**
* [YanxingLiu/dify-mcp-server](https://github.com/YanxingLiu/dify-mcp-server) - Model Context Protocol (MCP) Server for dify workflows
* [Hormold/cognition-wheel](https://github.com/Hormold/cognition-wheel) - A Model Context Protocol (MCP) server that implements a "wisdom of crowds" approach to AI reasoning by consulting multiple state-of-the-art language models in parallel and synthesizing their responses.
* [ceresOPA/Alicization-Town](https://github.com/ceresOPA/Alicization-Town) - **⚔️ Alicization Town** is a decentralized, multi-agent pixel sandbox world powered by the **Model Context Protocol (MCP)**. **⚔️ Alicization Town** 是一个基于 **MCP (Model Context Protocol)** 架构的去中心化多智能体像素沙盒世界。
* [GalaxyLLMCI/lyraios](https://github.com/GalaxyLLMCI/lyraios) - LYRAI is a Model Context Protocol (MCP) operating system for multi-AI AGENTs designed to extend the functionality of AI applications by enabling them to interact with financial networks and blockchain public chains. The server offers a range of advanced AI assistants, including blockchain public chain operations (SOLANA,ETH,BSC,etc.)
* [getfounded/mcp-tool-kit](https://github.com/getfounded/mcp-tool-kit) - Agentic abstraction layer for building high precision vertical AI agents written in python for Model Context Protocol. *(archived)*
* [den-vasyliev/voice-mcp-agent](https://github.com/den-vasyliev/voice-mcp-agent) - A voice assistant application built with the LiveKit Agents framework, capable of using Model Context Protocol (MCP) tools to interact with external services
* [justrach/devswarm](https://github.com/justrach/devswarm) - High-performance MCP server, code graph engine & evolutionary algorithm platform in Zig. 33 tools: GitHub project management, agent swarm orchestration, iterative review-fix loops, blast radius analysis, and code navigation via Model Context Protocol.
* [mcherukara/Claude-Deep-Research](https://github.com/mcherukara/Claude-Deep-Research) - An MCP (Model Context Protocol) server that enables comprehensive research capabilities for Claude
* [lgesuellip/researcher_agent](https://github.com/lgesuellip/researcher_agent) - An application built on the Model Context Protocol (MCP) that transforms any website into highly relevant content based on your queries. The app seamlessly integrates with platforms like X, Slack, and among others.
* [richard-gyiko/autogen-ext-mcp](https://github.com/richard-gyiko/autogen-ext-mcp) - Turns Model Context Protocol server tools available in AutoGen >= v0.4 *(archived)*
* [danyQe/codebase-mcp](https://github.com/danyQe/codebase-mcp) - Open-source MCP server that gives Claude Desktop local semantic code search, persistent memory and a quality-checked edit pipeline. Python, Apache-2.0.
* [w31r4/codex-mcp-go](https://github.com/w31r4/codex-mcp-go) - codex-mcp-go is a Go-based MCP (Model Context Protocol) server that serves as a bridge for Codex CLI, enabling various AI coding assistants (such as Claude Code, Roo Code, KiloCode, etc.) to seamlessly collaborate with Codex.
* [i2y/langchaingo-mcp-adapter](https://github.com/i2y/langchaingo-mcp-adapter) - A Go adapter that bridges LangChain Go tools with Model Context Protocol (MCP) servers.
* [peakmojo/agentic-mcp-client](https://github.com/peakmojo/agentic-mcp-client) - A standalone agent runner that executes tasks using MCP (Model Context Protocol) tools via Anthropic Claude, AWS BedRock and OpenAI APIs. It enables AI agents to run autonomously in cloud environments and interact with various systems securely.
* [diazoxide/autoteam](https://github.com/diazoxide/autoteam) - Orchestrate AI agents with YAML-driven workflows via universal Model Context Protocol (MCP)
* [Mangaba-ai/mangaba_ai](https://github.com/Mangaba-ai/mangaba_ai) - Framework profissional de orquestracao multi-agente em Python: crews, flows orientados a eventos, ReAct, RAG, memoria, MCP/A2A e multi-provider LLM

### Agent Skills and Tooling

* [madtank/autogenstudio-skills](https://github.com/madtank/autogenstudio-skills) - Repo of skills for autogen studio using model context protocol (mcp)
* [gdli6177/mcp-prompt-server](https://github.com/gdli6177/mcp-prompt-server) - 这是一个基于Model Context Protocol (MCP)的服务器，用于根据用户任务需求提供预设的prompt模板，帮助Cline/Cursor/Windsurf...更高效地执行各种任务。服务器将预设的prompt作为工具(tools)返回，以便在Cursor和Windsurf等编辑器中更好地使用。
* [KOBA789/human-in-the-loop](https://github.com/KOBA789/human-in-the-loop) - An MCP (Model Context Protocol) server that allows AI assistants to ask questions to humans via Discord.
* [sanshao85/mcp-feedback-collector](https://github.com/sanshao85/mcp-feedback-collector) - 一个现代化的 Model Context Protocol (MCP) 服务器，为AI助手提供交互式用户反馈收集功能。
* [nguyenvanduocit/all-in-one-model-context-protocol](https://github.com/nguyenvanduocit/all-in-one-model-context-protocol) - 🚀 All-in-one MCP server with AI search, RAG, and multi-service integrations (GitLab/Jira/Confluence/YouTube) for AI-enhanced development workflows
* [MiniMax-AI/MiniMax-Coding-Plan-MCP](https://github.com/MiniMax-AI/MiniMax-Coding-Plan-MCP) - Specialized MiniMax Model Context Protocol (MCP) server designed for coding-plan users, featuring AI-powered search and vision analysis APIs optimized for code development workflows
* [One-Man-Company/Skills-ContextManager](https://github.com/One-Man-Company/Skills-ContextManager) - A self-hosted web application for managing AI skills, workflows, and contexts with full MCP (Model Context Protocol) integration. Organize, manage, and dynamically load specialized knowledge bases into any AI Agent just by toggling your Skills On/Off in simple local hosted WEB UI.
* [athapong/aio-mcp](https://github.com/athapong/aio-mcp) - 🚀 All-in-one MCP server with AI search, RAG, and multi-service integrations (GitLab/Jira/Confluence/YouTube) for AI-enhanced development workflows. Folk from https://github.com/nguyenvanduocit/all-in-one-model-context-protocol

### MCP Servers and Connectors

* [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) - Model Context Protocol Reference Servers
* [modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk) - The official Python SDK for Model Context Protocol servers and clients
* [modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk) - The official TypeScript SDK for Model Context Protocol servers and clients
* [tadata-org/fastapi_mcp](https://github.com/tadata-org/fastapi_mcp) - Expose your FastAPI endpoints as Model Context Protocol (MCP) tools, with Auth!
* [modelcontextprotocol/modelcontextprotocol](https://github.com/modelcontextprotocol/modelcontextprotocol) - Specification and documentation for the Model Context Protocol
* [mark3labs/mcp-go](https://github.com/mark3labs/mcp-go) - A Go implementation of the Model Context Protocol (MCP), enabling seamless integration between LLM applications and external data sources and tools.
* [modelcontextprotocol/registry](https://github.com/modelcontextprotocol/registry) - A community driven registry service for Model Context Protocol (MCP) servers.
* [modelcontextprotocol/go-sdk](https://github.com/modelcontextprotocol/go-sdk) - The official Go SDK for Model Context Protocol servers and clients. Maintained in collaboration with Google.
* [modelcontextprotocol/csharp-sdk](https://github.com/modelcontextprotocol/csharp-sdk) - The official C# SDK for Model Context Protocol servers and clients. Maintained in collaboration with Microsoft.
* [modelcontextprotocol/rust-sdk](https://github.com/modelcontextprotocol/rust-sdk) - The official Rust SDK for the Model Context Protocol
* [microsoft/mcp](https://github.com/microsoft/mcp) - Catalog of official Microsoft MCP (Model Context Protocol) server implementations for AI-powered data access and tool integration
* [modelcontextprotocol/java-sdk](https://github.com/modelcontextprotocol/java-sdk) - The official Java SDK for Model Context Protocol servers and clients. Maintained in collaboration with Spring AI
* [stacklok/toolhive](https://github.com/stacklok/toolhive) - ToolHive is an enterprise-grade platform for running and managing Model Context Protocol (MCP) servers.
* [modelcontextprotocol/php-sdk](https://github.com/modelcontextprotocol/php-sdk) - The official PHP SDK for Model Context Protocol servers and clients. Maintained in collaboration with The PHP Foundation.
* [f/mcptools](https://github.com/f/mcptools) - A command-line interface for interacting with MCP (Model Context Protocol) servers using both stdio and HTTP transport.
* [mark3labs/mcphost](https://github.com/mark3labs/mcphost) - A CLI host application that enables Large Language Models (LLMs) to interact with external tools through the Model Context Protocol (MCP). *(archived)*
* [modelcontextprotocol/swift-sdk](https://github.com/modelcontextprotocol/swift-sdk) - The official Swift SDK for Model Context Protocol servers and clients. Maintained in collaboration with Apple
* [modelcontextprotocol/kotlin-sdk](https://github.com/modelcontextprotocol/kotlin-sdk) - The official Kotlin SDK for Model Context Protocol servers and clients. Maintained in collaboration with JetBrains
* [metoro-io/mcp-golang](https://github.com/metoro-io/mcp-golang) - Write Model Context Protocol servers in few lines of go code. Docs at https://mcpgolang.com . Created by https://metoro.io
* [yjacquin/fast-mcp](https://github.com/yjacquin/fast-mcp) - A Ruby Implementation of the Model Context Protocol
* [patruff/ollama-mcp-bridge](https://github.com/patruff/ollama-mcp-bridge) - Bridge between Ollama and MCP servers, enabling local LLMs to use Model Context Protocol tools
* [modelcontextprotocol/ruby-sdk](https://github.com/modelcontextprotocol/ruby-sdk) - The official Ruby SDK for the Model Context Protocol servers and clients.
* [php-mcp/server](https://github.com/php-mcp/server) - Core PHP implementation for the Model Context Protocol (MCP) server
* [indragiek/Context](https://github.com/indragiek/Context) - Native macOS client for Model Context Protocol (MCP)
* [rekog-labs/MCP-Nest](https://github.com/rekog-labs/MCP-Nest) - A NestJS module to effortlessly create Model Context Protocol (MCP) servers for exposing AI tools, resources, and prompts.
* [ThinkInAIXYZ/go-mcp](https://github.com/ThinkInAIXYZ/go-mcp) - Go-MCP is a powerful Go(Golang) version of the MCP SDK that implements the Model Context Protocol (MCP) to facilitate seamless communication between external systems and AI applications.
* [1mcp-app/agent](https://github.com/1mcp-app/agent) - A unified Model Context Protocol server implementation that aggregates multiple MCP servers into one.
* [ravitemer/mcp-hub](https://github.com/ravitemer/mcp-hub) - A centralized manager for Model Context Protocol (MCP) servers with dynamic server management and monitoring
* [muthuishere/mcp-server-bash-sdk](https://github.com/muthuishere/mcp-server-bash-sdk) - MCP server SDK/example implemented entirely in bash — build a Model Context Protocol server with no runtime dependency beyond a POSIX shell.
* [oracle/mcp](https://github.com/oracle/mcp) - Repository containing MCP (Model Context Protocol) servers that provides a suite of tools for managing and interacting with Oracle products.
* [wong2/mcp-cli](https://github.com/wong2/mcp-cli) - A CLI inspector for the Model Context Protocol
* [IBM/mcp](https://github.com/IBM/mcp) - A collection of Model Context Protocol (MCP) servers, clients and developer tools by IBM.
* [gts360/django-mcp-server](https://github.com/gts360/django-mcp-server) - Django MCP Server is a Django extensions to easily enable AI Agents to interact with Django Apps through the Model Context Protocol it works equally well on WSGI and ASGI
* [awslabs/run-model-context-protocol-servers-with-aws-lambda](https://github.com/awslabs/run-model-context-protocol-servers-with-aws-lambda) - Run existing Model Context Protocol (MCP) stdio-based servers in AWS Lambda functions
* [afrise/MCPSharp](https://github.com/afrise/MCPSharp) - MCPSharp is a .NET library that helps you build Model Context Protocol (MCP) servers and clients - the standardized API protocol used by AI assistants and models.
* [logiscape/mcp-sdk-php](https://github.com/logiscape/mcp-sdk-php) - Model Context Protocol SDK for PHP
* [hkr04/cpp-mcp](https://github.com/hkr04/cpp-mcp) - Lightweight C++ MCP (Model Context Protocol) SDK
* [conikeec/mcpr](https://github.com/conikeec/mcpr) - Model Context Protocol (MCP) implementation in Rust *(archived)*
* [opgginc/laravel-mcp-server](https://github.com/opgginc/laravel-mcp-server) - A Laravel package for implementing secure Model Context Protocol servers using Streamable HTTP and SSE transport, providing real-time communication and a scalable tool system for enterprise environments.
* [hemanth/paws-on-mcp](https://github.com/hemanth/paws-on-mcp) - A comprehensive Model Context Protocol (MCP) server implementing the latest specification.
* [ivo-toby/mcp-openapi-server](https://github.com/ivo-toby/mcp-openapi-server) - MCP Server (Model Context Protocol) for turning OpenAPI specifications into a MCP Resource
* [amxv/mcp-manager](https://github.com/amxv/mcp-manager) - simple web ui to manage mcp (model context protocol) servers in the claude app
* [langchain-ai/langchainjs-mcp-adapters](https://github.com/langchain-ai/langchainjs-mcp-adapters) - ** THIS REPO HAS MOVED TO https://github.com/langchain-ai/langchainjs/tree/main/libs/langchain-mcp-adapters ** Adapters for integrating Model Context Protocol (MCP) tools with LangChain.js applications, supporting both stdio and SSE transports. *(archived)*
* [PederHP/mcpdotnet](https://github.com/PederHP/mcpdotnet) - .NET implementation of the Model Context Protocol (MCP) *(archived)*
* [kenneth-liao/mcp-launchpad](https://github.com/kenneth-liao/mcp-launchpad) - A lightweight CLI for efficiently discovering (search) and executing tools from multiple MCP (Model Context Protocol) servers.
* [posit-dev/mcptools](https://github.com/posit-dev/mcptools) - Model Context Protocol For R
* [spring-attic/spring-ai-mcp](https://github.com/spring-attic/spring-ai-mcp) - Java SDK for the Model Context Protocol (MCP), providing seamless integration between Java and Spring applications and MCP-compliant AI models and tools. *(archived)*
* [rectalogic/langchain-mcp](https://github.com/rectalogic/langchain-mcp) - Model Context Protocol tool support for LangChain
* [zcaceres/easy-mcp](https://github.com/zcaceres/easy-mcp) - Absurdly easy Model Context Protocol Servers in Typescript
* [ptbsare/mcp-proxy-server](https://github.com/ptbsare/mcp-proxy-server) - This server acts as a central hub for Model Context Protocol (MCP) resource servers.
* [brizzai/auto-mcp](https://github.com/brizzai/auto-mcp) - Transform any OpenAPI/Swagger definition into a fully-featured Model Context Protocol (MCP) server
* [zoedsoupe/anubis-mcp](https://github.com/zoedsoupe/anubis-mcp) - Elixir Model Context Protocol (MCP) SDK (hermes-mcp fork)
* [Dicklesworthstone/ultimate_mcp_client](https://github.com/Dicklesworthstone/ultimate_mcp_client) - Async Python client for the Model Context Protocol with interactive CLI and reactive Web UI, connecting AI models to MCP servers via stdio and SSE
* [tuannvm/slack-mcp-client](https://github.com/tuannvm/slack-mcp-client) - A Slack bot and MCP client acts as a bridge between Slack and Model Context Protocol (MCP) servers. Using Slack as the interface, it enables large language models (LLMs) to connect and interact with various MCP servers through standardized MCP tools. *(archived)*
* [Cocoanetics/SwiftMCP](https://github.com/Cocoanetics/SwiftMCP) - Model Context Protocol Server for Swift
* [GopherSecurity/gopher-mcp](https://github.com/GopherSecurity/gopher-mcp) - C++ MCP SDK - build Model Context Protocol (MCP) servers and clients in C++ / CPP. Enterprise-grade security, observability, connectivity. Stdio, HTTP+SSE, Streamable HTTP, WebSocket, TCP transports. Bindings for Python, TypeScript, Go, Rust, Java, C#.
* [OpenDataMCP/OpenDataMCP](https://github.com/OpenDataMCP/OpenDataMCP) - Connect any Open Data to any LLM with Model Context Protocol.
* [agentfront/frontmcp](https://github.com/agentfront/frontmcp) - The TypeScript framework for MCP servers Build MCP tools that share services, validate inputs and apply the access rules you configure. Bring authentication, testing, agents and background jobs into the same server, with builds for Node.js, Vercel, AWS Lambda and Cloudflare Workers.
* [yincongcyincong/mcp-client-go](https://github.com/yincongcyincong/mcp-client-go) - mcp client for Go (Golang). Integrate multiple Model Context Protocol (MCP) servers
* [GongRzhe/A2A-MCP-Server](https://github.com/GongRzhe/A2A-MCP-Server) - A mcp server that bridges the Model Context Protocol (MCP) with the Agent-to-Agent (A2A) protocol, enabling MCP-compatible AI assistants (like Claude) to seamlessly interact with A2A agents. *(archived)*
* [GDKsoftware/Delphi-MCP-Server](https://github.com/GDKsoftware/Delphi-MCP-Server) - Native Delphi Server implementation of the Model Context Protocol (MCP)
* [conikeec/mcp-probe](https://github.com/conikeec/mcp-probe) - A Model Context Protocol (MCP) client library and debugging toolkit in Rust. This foundation provides both a production-ready SDK for building MCP integrations and the core architecture for an interactive debugger.
* [dedalus-labs/dedalus-mcp-python](https://github.com/dedalus-labs/dedalus-mcp-python) - A simple and performant Model Context Protocol framework for Python.
* [Derek-X-Wang/mcp-rust-sdk](https://github.com/Derek-X-Wang/mcp-rust-sdk) - Rust SDK for the Model Context Protocol (MCP) *(archived)*
* [acehoss/mcp-gateway](https://github.com/acehoss/mcp-gateway) - A flexible gateway server that bridges Model Context Protocol (MCP) STDIO servers to MCP HTTP+SSE and REST API, enabling multi-instance MCP servers to be exposed over HTTP.
* [theronic/modex](https://github.com/theronic/modex) - Modex is a Clojure MCP Library to augment your AI models with Tools, Resources & Prompts using Clojure (Model Context Protocol). Implements MCP Server & Client.
* [mcpgod/cli](https://github.com/mcpgod/cli) - Fine-grained control over model context protocol (MCP) clients, servers, and tools. Context is God.
* [strowk/foxy-contexts](https://github.com/strowk/foxy-contexts) - Foxy contexts is a library for building context servers supporting Model Context Protocol
* [WebMCP-org/npm-packages](https://github.com/WebMCP-org/npm-packages) - NPM packages for MCP-B: Transport layers, React hooks, and browser tools for the Model Context Protocol
* [jonigl/ollama-mcp-bridge](https://github.com/jonigl/ollama-mcp-bridge) - Extend the Ollama API with dynamic AI tool integration from multiple MCP (Model Context Protocol) servers. Fully compatible, transparent, and developer-friendly, ideal for building powerful local LLM applications, AI agents, and custom chatbots
* [simonx1/ruby-mcp-client](https://github.com/simonx1/ruby-mcp-client) - This is a Ruby implementation of MCP (Model Context Protocol) client
* [modelcontextprotocol/.github](https://github.com/modelcontextprotocol/.github) - Discussions and README for Model Context Protocol
* [fefergrgrgrg/smileyCoin](https://github.com/fefergrgrgrg/smileyCoin) - simple web ui to manage mcp (model context protocol) servers in the claude app
* [ConardLi/mcp-client-nodejs](https://github.com/ConardLi/mcp-client-nodejs) - Node.js Client Implementation for Model Context Protocol (MCP)
* [VeriTeknik/pluggedin-app](https://github.com/VeriTeknik/pluggedin-app) - The Crossroads for AI Data Exchanges. A unified, self-hostable web interface for discovering, configuring, and managing Model Context Protocol (MCP) servers—bringing together AI tools, workspaces, prompts, and logs from multiple MCP sources (Claude, Cursor, etc.) under one roof.
* [emqx/mcp-typescript-sdk](https://github.com/emqx/mcp-typescript-sdk) - A TypeScript SDK for implementing Model Context Protocol (MCP) over MQTT, supporting both browser and Node.js environments.
* [nagstler/mcp_on_ruby](https://github.com/nagstler/mcp_on_ruby) - 💎 Make your Rails app usable by AI agents
* [petiky/mcp-manager](https://github.com/petiky/mcp-manager) - This is a visual client tool used to manage MCP (Model Context Protocol). With this tool, you can easily manage and operate the MCP environment without manually performing complex command-line operations.
* [abap-ai/mcp](https://github.com/abap-ai/mcp) - ABAP MCP - Model Context Protocol - Server SDK
* [Cognitive-Stack/mcphub](https://github.com/Cognitive-Stack/mcphub) - MCPHub is an embeddable Model Context Protocol (MCP) solution for AI services. Seamlessly integrate MCP servers with OpenAI Agents, LangChain, and Autogen frameworks through a unified interface. Simplifies configuration, setup, and management of MCP tools across different AI applications.
* [MediaPublishing/mcp-manager](https://github.com/MediaPublishing/mcp-manager) - A web-based GUI tool for managing Model Context Protocol (MCP) servers in Claude and Cursor
* [linux-china/mcp-rs-template](https://github.com/linux-china/mcp-rs-template) - Model Context Protocol (MCP) CLI server template for Rust
* [pulsemcp/mcp-servers](https://github.com/pulsemcp/mcp-servers) - MCP (Model Context Protocol) Servers authored and maintained by the PulseMCP team. We build reliable servers thoughtfully designed specifically for MCP Client-powered workflows.
* [apify/mcp-client-capabilities](https://github.com/apify/mcp-client-capabilities) - Index of all Model Context Protocol (MCP) clients and their capabilities *(archived)*
* [apify/tester-mcp-client](https://github.com/apify/tester-mcp-client) - Model Context Protocol (MCP) Client for Apify's Actors
* [rust-mcp-stack/rust-mcp-schema](https://github.com/rust-mcp-stack/rust-mcp-schema) - A type-safe implementation of the official Model Context Protocol (MCP) schema in Rust.
* [salty-flower/ModelContextProtocol.NET](https://github.com/salty-flower/ModelContextProtocol.NET)
* [CodeGlide/codeglide-mcpgen](https://github.com/CodeGlide/codeglide-mcpgen) - Generation of Secure MCP (Model Context Protocol) Servers from API source code at Scale
* [zaizaizhao/mcp-swagger-server](https://github.com/zaizaizhao/mcp-swagger-server) - MCP Swagger Server 将任何符合 OpenAPI/Swagger 规范的 REST API 转换为 Model Context Protocol (MCP) 格式，让 AI 助手能够理解和调用您的 API。
* [Haohao-end/mcp-agent](https://github.com/Haohao-end/mcp-agent) - A modular Python framework implementing the Model Context Protocol (MCP). It features a standardized client-server architecture over StdIO, integrating LLMs with external tools, real-time weather data fetching, and an advanced RAG (Retrieval-Augmented Generation) system.
* [aashari/boilerplate-mcp-server](https://github.com/aashari/boilerplate-mcp-server) - TypeScript Model Context Protocol (MCP) server boilerplate providing IP lookup tools/resources. Includes CLI support and extensible structure for connecting AI systems (LLMs) to external data sources like ip-api.com. Ideal template for creating new MCP integrations via Node.js.
* [4t145/rmcp](https://github.com/4t145/rmcp) - BEST Rust SDK for MCP (Model Context Protocol) *(archived)*
* [gunpal5/QuickMCP](https://github.com/gunpal5/QuickMCP) - Effortlessly Build Model Context Protocol Servers with OpenAPI or Swagger or Google Discovery Specifications
* [INQUIRELAB/mcp-bridge-api](https://github.com/INQUIRELAB/mcp-bridge-api) - MCP Bridge is a lightweight, fast, and LLM-agnostic proxy for connecting to multiple Model Context Protocol (MCP) servers through a unified REST API. It enables secure tool execution across diverse environments like mobile, web, and edge devices. Designed for flexibility, scalability, and easy integration with any LLM backend.
* [mengjian-github/mcp-cn](https://github.com/mengjian-github/mcp-cn) - MCP Hub 中国是一个专注于 Model Context Protocol (MCP) 生态的开源平台。它致力于汇聚全球优质的 MCP 服务,提供一站式的解决方案,包括服务发现、接入指南和使用示例,并建立完善的中文生态,欢迎开发者参与贡献和完善平台功能。
* [vtxf/mcp-all-in-one](https://github.com/vtxf/mcp-all-in-one) - A powerful MCP (Model Context Protocol) service aggregator that combines multiple MCP services into a single unified MCP service with self-configuration capabilities.
* [AntigmaLabs/mcp-sdk](https://github.com/AntigmaLabs/mcp-sdk) - Minimalistic Rust Implementation Of Model Context Protocol from Anthropic
* [justjoehere/mcp_gradio_client](https://github.com/justjoehere/mcp_gradio_client) - This is a proof of concept repo on how to create a gradio UI using the Model Context Protocol Client Python SDK.
* [jmanhype/MCPhoenix](https://github.com/jmanhype/MCPhoenix) - A simplified implementation of the Model Context Protocol (MCP) server using Elixir's Phoenix Framework.
* [Neumann-Labs/mcp-cpp](https://github.com/Neumann-Labs/mcp-cpp) - A C++ SDK for the Model Context Protocol (MCP). The SDK will provide a framework for creating MCP servers and clients in C++.
* [trpc-group/trpc-mcp-go](https://github.com/trpc-group/trpc-mcp-go) - Go implementation of the Model Context Protocol (MCP) with comprehensive Streamable HTTP, STDIO, and SSE support.
* [dhanababum/supermcp](https://github.com/dhanababum/supermcp) - 🚀 SuperMCP - Create multiple isolated MCP servers using a single connector. Build powerful Model Context Protocol integrations for databases (PostgreSQL, MSSQL) with FastAPI backend, React dashboard, and token-based auth. Perfect for multi-tenant apps and AI assistants.
* [devOpifex/mcpr](https://github.com/devOpifex/mcpr) - Model Context Protocol server and client for R
* [bmorphism/ocaml-mcp-sdk](https://github.com/bmorphism/ocaml-mcp-sdk) - OCaml SDK for Model Context Protocol using Jane Street's oxcaml_effect library
* [tmattio/ocaml-mcp](https://github.com/tmattio/ocaml-mcp) - OCaml implementation of the Model Context Protocol (MCP)
* [JetBrains/mcp-kotlin-sdk](https://github.com/JetBrains/mcp-kotlin-sdk) - Kotlin implementation of the Model Context Protocol (MCP) *(archived)*
* [php-mcp/client](https://github.com/php-mcp/client) - Core PHP implementation for the Model Context Protocol (MCP) Client
* [symfony/mcp-bundle](https://github.com/symfony/mcp-bundle) - Symfony integration bundle for Model Context Protocol (via official mcp/sdk)
* [40ants/mcp](https://github.com/40ants/mcp) - 40ANTS-MCP is a framework for building Model Context Protocol servers in Common Lisp
* [boguan/create-mcp-app](https://github.com/boguan/create-mcp-app) - A CLI tool for quickly scaffolding Model Context Protocol (MCP) server applications with TypeScript support and modern development tooling
* [pro-vi/mcp-filter](https://github.com/pro-vi/mcp-filter) - A proxy MCP (Model Context Protocol) server that filters the upstream tool surface to just the tools you need.
* [JuliaSMLM/ModelContextProtocol.jl](https://github.com/JuliaSMLM/ModelContextProtocol.jl)
* [krrr/mcp-java8-sdk](https://github.com/krrr/mcp-java8-sdk) - Backported Model Context Protocol SDK for Java 8
* [ResoluteError/openai-mcp-client](https://github.com/ResoluteError/openai-mcp-client) - A rudimentary implementation of Anthropic's Model Context Protocol with OpenAIs Model
* [thedotmack/mcp-client-cli](https://github.com/thedotmack/mcp-client-cli) - Command-line interface for any Model Context Protocol (MCP) server.
* [1xn-labs/1xn-vmcp](https://github.com/1xn-labs/1xn-vmcp) - vMCP - Virtual Model Context Protocol
* [laurynas-biveinis/mcp-server-lib.el](https://github.com/laurynas-biveinis/mcp-server-lib.el) - Emacs Lisp implementation of the Model Context Protocol
* [llmcontext/gomcp](https://github.com/llmcontext/gomcp) - Unofficial Golang SDK for Anthropic Model Context Protocol
* [peppemas/mcp_server](https://github.com/peppemas/mcp_server) - A C++ implementation of a Model Context Protocol Server with a pluggable module architecture.
* [d-kimuson/modular-mcp](https://github.com/d-kimuson/modular-mcp) - A Model Context Protocol (MCP) proxy server that enables efficient management of large tool collections across multiple MCP servers by grouping them and loading tool schemas on-demand.
* [dickdavis/model-context-protocol-rb](https://github.com/dickdavis/model-context-protocol-rb) - An implementation of the Model Context Protocol in Ruby.
* [localrivet/gomcp](https://github.com/localrivet/gomcp) - gomcp provides a Go implementation of the Model Context Protocol (MCP), enabling communication between language models/agents and external tools or resources via a standardized protocol.
* [oatpp/oatpp-mcp](https://github.com/oatpp/oatpp-mcp) - Anthropic’s Model Context Protocol implementation for Oat++
* [flyfox666/mcpo_docker_use](https://github.com/flyfox666/mcpo_docker_use) - An example Docker image for mcpo（with npm,curl,nodejs,uv Pre-Built;Pre-Built MCP:amap;baidumap;server-brave-search; tavily;fetch）, a tool that exposes MCP (Model Context Protocol) servers as OpenAPI-compatible HTTP endpoints for OpenWebUI.
* [goplus/mcp](https://github.com/goplus/mcp) - A XGo implementation of the Model Context Protocol (MCP), enabling seamless integration between LLM applications and external data sources and tools.
* [guinacio/langchain-mcp-client](https://github.com/guinacio/langchain-mcp-client) - This Streamlit application provides a user interface for connecting to MCP (Model Context Protocol) servers and interacting with them using different LLM providers (OpenAI, Anthropic, Google, Ollama). *(archived)*
* [tanaikech/MCPApp](https://github.com/tanaikech/MCPApp) - This text introduces the Model Context Protocol (MCP) for AI interaction, exploring Google Apps Script (GAS) as a server option. It shows feasibility with a sample but notes the lack of a GAS SDK, aiming to encourage understanding and development.
* [kerlos/elysia-mcp](https://github.com/kerlos/elysia-mcp) - ElysiaJS plugin for Model Context Protocol with HTTP transport
* [locomotive-agency/mcp-anywhere](https://github.com/locomotive-agency/mcp-anywhere) - A unified gateway for Model Context Protocol (MCP) servers that lets you discover, configure, and access MCP tools from any GitHub repository through a single endpoint.
* [GongRzhe/APIWeaver](https://github.com/GongRzhe/APIWeaver) - A FastMCP server that dynamically creates MCP (Model Context Protocol) servers from web API configurations. This allows you to easily integrate any REST API, GraphQL endpoint, or web service into an MCP-compatible tool that can be used by AI assistants like Claude. *(archived)*
* [Elkhn/mcp-playground](https://github.com/Elkhn/mcp-playground) - A Streamlit-based chat app for LLMs with plug-and-play tool support via Model Context Protocol (MCP), powered by LangChain, LangGraph, and Docker.
* [patruff/claude-mcp-setup](https://github.com/patruff/claude-mcp-setup) - Easy setup script for Anthropic Claude Model Context Protocol (MCP) servers on Windows
* [StevenStavrakis/mcp-starter-template](https://github.com/StevenStavrakis/mcp-starter-template) - An opinionated starter template for making Model Context Protocol (MCP) servers
* [ragieai/dynamic-fastmcp](https://github.com/ragieai/dynamic-fastmcp) - Dynamic FastMCP extends the Model Context Protocol Python server with context-aware tools that adapt their behavior and descriptions based on user, tenant, and request context.
* [ztripez/mcp-sync](https://github.com/ztripez/mcp-sync) - Sync MCP (Model Context Protocol) configurations across AI tools
* [MegaGrindStone/go-mcp](https://github.com/MegaGrindStone/go-mcp) - A Go implementation of the Model Context Protocol (MCP) - an open protocol that enables seamless integration between LLM applications and external data sources and tools. *(archived)*
* [profullstack/mcp-server](https://github.com/profullstack/mcp-server) - A generic, modular server for implementing the Model Context Protocol (MCP).
* [symfony/mcp-sdk](https://github.com/symfony/mcp-sdk) - Model Context Protocol SDK for Client and Server applications in PHP *(archived)*
* [mcp-agents-ai/mcp-agents-hub](https://github.com/mcp-agents-ai/mcp-agents-hub) - The open-source ecosystem for building, discovering, and deploying Model Context Protocol servers and clients.
* [rflpazini/mcp-api-gateway](https://github.com/rflpazini/mcp-api-gateway) - A universal MCP (Model Context Protocol) server to integrate any API with Claude Desktop using only Docker configurations.
* [xuzeyu91/MCPP.Net](https://github.com/xuzeyu91/MCPP.Net) - Model Context Protocol Platform，统一管理你的MCP服务
* [muhammad-fiaz/mcp.zig](https://github.com/muhammad-fiaz/mcp.zig) - A Model Context Protocol (MCP) library for the Zig ecosystem.
* [beekmarks/mcp-wasm](https://github.com/beekmarks/mcp-wasm) - A proof-of-concept implementation of a Model Context Protocol (MCP) server that runs in WebAssembly (WASM) within a web browser. This project demonstrates the integration of MCP tools and resources in a browser environment.
* [seuros/mcp_rails_template](https://github.com/seuros/mcp_rails_template) - A minimal Rails API template for creating MCP (Model Context Protocol) servers with robust tool execution capabilities and examples.
* [theognis1002/mcp-gateway](https://github.com/theognis1002/mcp-gateway) - Model Context Protocol (MCP) Gateway & Registry - Central hub for managing tools, resources, and prompts for MCP-compatible LLMs. Translates REST APIs into MCP, builds virtual MCP servers with security and observability, and bridges multiple transports (stdio, SSE, streamable HTTP).
* [conorluddy/ContextPods](https://github.com/conorluddy/ContextPods) - Model Context Protocol management suite/factory. An MCP that can generate and manage other local MCPs in multiple languages. Uses the official SDKs for code gen.
* [Dicklesworthstone/fastmcp_rust](https://github.com/Dicklesworthstone/fastmcp_rust) - Cancel-aware Rust framework for building Model Context Protocol (MCP) servers and clients: tool, resource, and prompt abstractions over stdio, HTTP, and SSE transports, with asupersync capability contexts for cooperative cancellation.
* [fredericbarthelet/middy-mcp](https://github.com/fredericbarthelet/middy-mcp) - Middy middleware for Model Context Protocol server hosting on AWS Lambda
* [gatekit-ai/gatekit](https://github.com/gatekit-ai/gatekit) - A hackable Model Context Protocol (MCP) gateway
* [koki-develop/mmcp](https://github.com/koki-develop/mmcp) - 🛠️ Manage your MCP (Model Context Protocol) server definitions in one place and apply them to supported agents.
* [Azure/azure-functions-mcp-extension](https://github.com/Azure/azure-functions-mcp-extension) - Model Context Protocol extension for Azure Functions.
* [GongRzhe/MCP-Server-Creator](https://github.com/GongRzhe/MCP-Server-Creator) - A powerful Model Context Protocol (MCP) server that creates other MCP servers! This meta-server provides tools for dynamically generating FastMCP server configurations and Python code. *(archived)*
* [StefH/McpDotNet.Extensions.SemanticKernel](https://github.com/StefH/McpDotNet.Extensions.SemanticKernel) - Microsoft SemanticKernel integration for the Model Context Protocol (MCP). Enables seamless use of MCP tools as AI functions.
* [SamFold/Mcp.Net](https://github.com/SamFold/Mcp.Net) - A fully featured C# implementation of Anthropic's Model Context Protocol (MCP)
* [avahowell/offeryn](https://github.com/avahowell/offeryn) - Build tools for LLMs in Rust using Model Context Protocol
* [windymelt/mcp-scala](https://github.com/windymelt/mcp-scala) - Model Context Protocol server written in Scala
* [Portkey-AI/mcp-tool-filter](https://github.com/Portkey-AI/mcp-tool-filter) - Ultra-fast semantic tool filtering for MCP (Model Context Protocol) servers using embedding similarity. Reduce your tool context from 1000+ tools down to the most relevant 10-20 tools in under 10ms.

### Memory and Context

* [coddingtonbear/obsidian-local-rest-api](https://github.com/coddingtonbear/obsidian-local-rest-api) - A secure REST API and Model Context Protocol (MCP) server for your vault.
* [bitbonsai/mcpvault](https://github.com/bitbonsai/mcpvault) - A lightweight Model Context Protocol (MCP) server for safe Obsidian vault access
* [nduckmink/arkon](https://github.com/nduckmink/arkon) - Arkon: Enterprise AI Knowledge Hub & MCP Server. Self-hosted knowledge base for teams to manage RAG contexts, access policies, and AI skills. Connect Claude and other LLMs via Model Context Protocol (MCP) for automated, secure organizational knowledge integration.
* [alioshr/memory-bank-mcp](https://github.com/alioshr/memory-bank-mcp) - A Model Context Protocol (MCP) server implementation for remote memory bank management, inspired by Cline Memory Bank.
* [cyanheads/atlas-mcp-server](https://github.com/cyanheads/atlas-mcp-server) - A Model Context Protocol (MCP) server for ATLAS, a Neo4j-powered task management system for LLM Agents - implementing a three-tier architecture (Projects, Tasks, Knowledge) to manage complex workflows. Now with Deep Research.
* [aaronsb/obsidian-mcp-plugin](https://github.com/aaronsb/obsidian-mcp-plugin) - High-performance Model Context Protocol (MCP) server for Obsidian that provides AI tools with direct vault access through semantic operations and HTTP transport.
* [RafalWilinski/mcp-apple-notes](https://github.com/RafalWilinski/mcp-apple-notes) - Talk with your notes in Claude. RAG over your Apple Notes using Model Context Protocol.
* [graphlit/graphlit-mcp-server](https://github.com/graphlit/graphlit-mcp-server) - Model Context Protocol (MCP) Server for Graphlit Platform
* [iansinnott/obsidian-claude-code-mcp](https://github.com/iansinnott/obsidian-claude-code-mcp) - Connect Claude Code and other AI tools to your Obsidian notes using Model Context Protocol (MCP)
* [CheMiguel23/MemoryMesh](https://github.com/CheMiguel23/MemoryMesh) - A knowledge graph server that uses the Model Context Protocol (MCP) to provide structured memory persistence for AI models.
* [newtype-01/obsidian-mcp](https://github.com/newtype-01/obsidian-mcp) - Obsidian MCP (Model Context Protocol) Server
* [cyberchitta/llm-context.py](https://github.com/cyberchitta/llm-context.py) - Share code with LLMs via Model Context Protocol or clipboard. Rule-based customization enables easy switching between different tasks (like code review and documentation). Includes smart code outlining.
* [fellowgeek/mcp-memory](https://github.com/fellowgeek/mcp-memory) - An OKF-backed Model Context Protocol (MCP) server delivering persistent long-term memory and SQLite FTS5 search for AI agents.
* [okooo5km/memory-mcp-server](https://github.com/okooo5km/memory-mcp-server) - A Model Context Protocol server that provides knowledge graph management capabilities.
* [rawr-ai/mcp-graphiti](https://github.com/rawr-ai/mcp-graphiti) - Graphiti Model Context Protocol (MCP) Server - An MCP server for knowledge graph management via Graphiti
* [okooo5km/memory-mcp-server-go](https://github.com/okooo5km/memory-mcp-server-go) - A Model Context Protocol server that provides knowledge graph management capabilities.
* [Edlineas/aivectormemory](https://github.com/Edlineas/aivectormemory) - aivectormemory 是一款基于 Model Context Protocol (MCP) 开发的OpenClaw、OpenCode、ClaudeCodeAI记忆管理工具。它专门为 Claude、OpenCode、Cursor 和 主流IDE 编程工具设计，通过向量数据库技术解决 AI 在不同对话会话中「健忘」的问题。aivectormemory: A lightweight MCP Server enabling persistent, cross-session memory for AI-powered IDEs via vector search.
* [ragieai/ragie-mcp-server](https://github.com/ragieai/ragie-mcp-server) - Ragie Model Context Protocol Server
* [Pimzino/agentic-tools-mcp](https://github.com/Pimzino/agentic-tools-mcp) - A comprehensive Model Context Protocol (MCP) server providing AI assistants with powerful task management and agent memories capabilities with project-specific storage.
* [spences10/mcp-memory-libsql](https://github.com/spences10/mcp-memory-libsql) - 🧠 High-performance persistent memory system for Model Context Protocol (MCP) powered by libSQL. Features vector search, semantic knowledge storage, and efficient relationship management - perfect for AI agents and knowledge graph applications.
* [DeDeveloper23/codebase-mcp](https://github.com/DeDeveloper23/codebase-mcp) - Model Context Protocol implementation for retrieving codebases using RepoMix
* [yuki-20/CornMCP](https://github.com/yuki-20/CornMCP) - CornMCP is an open-source mono repo that gives AI coding agents (Antigravity, Cursor, Claude Code, Codex), token-saving access to your codebase through the Model Context Protocol (MCP).
* [Mitek99/deepview-mcp](https://github.com/Mitek99/deepview-mcp) - DeepView MCP is a Model Context Protocol server that enables IDEs like Cursor and Windsurf to analyze large codebases using Gemini 2.5 Pro's extensive context window.
* [flight505/mcp-think-tank](https://github.com/flight505/mcp-think-tank) - MCP Think Tank is a powerful Model Context Protocol (MCP) server designed to enhance the capabilities of AI assistants like Cursor and Claude. It provides a structured environment for enhanced reasoning, persistent memory, and responsible tool usage.
* [malaksedarous/context-optimizer-mcp-server](https://github.com/malaksedarous/context-optimizer-mcp-server) - A Model Context Protocol (MCP) server that provides context optimization tools for AI coding assistants including GitHub Copilot, Cursor AI, Claude Desktop, and other MCP-compatible assistants enabling them to extract targeted information rather than processing large terminal outputs and files wasting their context.
* [iikarus/Dragon-Brain](https://github.com/iikarus/Dragon-Brain) - Dragon Brain — persistent long-term memory for AI agents via MCP (Model Context Protocol). Knowledge graph (FalkorDB) + vector search (Qdrant) + CUDA GPU embeddings. Works with Claude, Gemini CLI, Cursor, Windsurf, VS Code Copilot. 30 tools, 1121 tests.
* [scanadi/mcp-ai-memory](https://github.com/scanadi/mcp-ai-memory) - A production-ready Model Context Protocol (MCP) server for semantic memory management
* [aiurda/devcontext](https://github.com/aiurda/devcontext) - DevContext is a cutting-edge Model Context Protocol (MCP) server designed to provide developers with continuous, project-centric context awareness. Unlike traditional context systems, DevContext continuously learns from and adapts to your development patterns and delivers highly relevant context providing a deeper understanding of your codebase.
* [redstone-md/Continuum](https://github.com/redstone-md/Continuum) - A persistent, multi-agent Model Context Protocol (MCP) server. Continuum gives AI coding agents — Claude Code, OpenCode, Codex, Gemini CLI — a shared, live view of a codebase and a memory that survives across agents and sessions.
* [MarceloCaporale/codex-agent-mem](https://github.com/MarceloCaporale/codex-agent-mem) - Local-first Model Context Protocol (MCP) memory layer for Codex CLI/Desktop, Claude Code, Gemini CLI, Qwen/DeepSeek/Ollama and agent workflows. SQLite + FTS5 compact context packs, token savings, read-only mode, no external memory server.

### Evaluation and Benchmarks

* [SixHq/Overture](https://github.com/SixHq/Overture) - Overture is an open-source, locally running web interface delivered as an MCP (Model Context Protocol) server that visually maps out the execution plan of any AI coding agent as an interactive flowchart/graph before the agent begins writing code.
* [comet-ml/opik-mcp](https://github.com/comet-ml/opik-mcp) - Model Context Protocol (MCP) server for Opik, the open-source LLM observability and evaluation platform, built by Comet. Read traces, log scores, and manage prompts from Claude Code, Cursor, or VS Code.
* [mcp-shark/mcp-shark](https://github.com/mcp-shark/mcp-shark) - Wireshark-like forensic analysis for Model Context Protocol communications Capture, inspect, and investigate all HTTP requests and responses between your IDE and MCP servers
* [langfuse/mcp-server-langfuse](https://github.com/langfuse/mcp-server-langfuse) - Model Context Protocol (MCP) Server for Langfuse Prompt Management. This server allows you to access and manage your Langfuse prompts through the Model Context Protocol. *(archived)*
* [mclenhard/mcp-evals](https://github.com/mclenhard/mcp-evals) - A Node.js package and GitHub Action for evaluating MCP (Model Context Protocol) tool implementations using LLM-based scoring. This helps ensure your MCP server's tools are working correctly and performing well.
* [avivsinai/langfuse-mcp](https://github.com/avivsinai/langfuse-mcp) - A Model Context Protocol (MCP) server for Langfuse, enabling AI agents to query Langfuse trace data for enhanced debugging and observability
* [bitDive/mcp-server](https://github.com/bitDive/mcp-server) - BitDive Model Context Protocol (MCP) server. The Autonomous Quality Loop for AI agents. Provides real runtime context, before/after trace comparison, and integration testing workflows.
* [andreisirbu91-lab/MCPSpend](https://github.com/andreisirbu91-lab/MCPSpend) - Real-time cost observability for Model Context Protocol (MCP) tool calls. Wraps any MCP server, attributes spend per tool/project/customer. Free tier 25K calls/mo. EU-hosted
* [mcp-tool-bench/MCPToolBenchPP](https://github.com/mcp-tool-bench/MCPToolBenchPP) - MCPToolBench++ MCP Model Context Protocol Tool Use Benchmark on AI Agent and Model Tool Use Ability

## Networking and Distributed

### Networking

* [netboxlabs/netbox-mcp-server](https://github.com/netboxlabs/netbox-mcp-server) - Model Context Protocol (MCP) server for read-only interaction with NetBox data in LLMs
* [gensecaihq/pfsense-mcp-server](https://github.com/gensecaihq/pfsense-mcp-server) - Model Context Protocol (MCP) server for pfSense firewall management. Control firewall rules, VPNs, DNS, DHCP and diagnostics in natural language from Claude Desktop, Claude Code or any MCP client — 333 wire-format-verified tools for the pfSense REST API, with safety guardrails, config backup and rollback on every change.
* [Juniper/junos-mcp-server](https://github.com/Juniper/junos-mcp-server) - This is a Junos Model Context Protocol (MCP) Server project that provides a bridge between MCP-compatible clients (like Claude Desktop) and Juniper Junos network devices.
* [AiondaDotCom/mcp-ssh](https://github.com/AiondaDotCom/mcp-ssh) - A Model Context Protocol (MCP) server for managing and controlling SSH connections.
* [xorrkaz/cml-mcp](https://github.com/xorrkaz/cml-mcp) - A Model Context Protocol (MCP) Server for Cisco Modeling Labs (CML)
* [jayimu/Wireshark_mcp](https://github.com/jayimu/Wireshark_mcp) - Wireshark MCP 是一个基于 Model Context Protocol (MCP) 的服务器，允许 AI 助手通过 tshark 命令行工具进行交互。该工具提供了丰富的网络数据分析功能，支持实时抓包和离线分析。
* [imprvhub/mcp-domain-availability](https://github.com/imprvhub/mcp-domain-availability) - A Model Context Protocol (MCP) server that enables Claude Desktop to check domain availability across 50+ TLDs. Features DNS/WHOIS verification, bulk checking, and smart suggestions. Zero-clone installation via uvx.
* [bingal/FastDomainCheck-MCP-Server](https://github.com/bingal/FastDomainCheck-MCP-Server) - A Model Context Protocol for checking domain name registration status in bulk.

### Distributed Systems

* [base/base-mcp-legacy](https://github.com/base/base-mcp-legacy) - A Model Context Protocol (MCP) server that provides onchain tools for LLMs, allowing them to interact with the Base network and Coinbase API. *(archived)*
* [sendaifun/solana-mcp](https://github.com/sendaifun/solana-mcp) - A Model Context Protocol server for interacting with the Solana blockchain, powered by the Solana Agent Kit (https://github.com/sendaifun/solana-agent-kit)
* [Scottcjn/iota-agent-mcp](https://github.com/Scottcjn/iota-agent-mcp) - MCP server for IOTA blockchain — 20 tools for AI agent integration (wallet, Move CLI, on-chain queries via Model Context Protocol)
* [blockscout/mcp-server](https://github.com/blockscout/mcp-server) - Wraps Blockscout APIs and exposes blockchain data by Model Context Protocol
* [GoPlausible/algorand-mcp](https://github.com/GoPlausible/algorand-mcp) - Algorand Local Model Context Protocol (Server & Client)
* [AustinKelsay/nostr-mcp-server](https://github.com/AustinKelsay/nostr-mcp-server) - A Model Context Protocol (MCP) server that provides Nostr capabilities to AI agents
* [solana-foundation/solana-dev-mcp](https://github.com/solana-foundation/solana-dev-mcp) - Solana Model Context Protocol (MCP) Demo

### Cloud and Infrastructure

* [containers/kubernetes-mcp-server](https://github.com/containers/kubernetes-mcp-server) - Model Context Protocol (MCP) server for Kubernetes and OpenShift
* [stackql/stackql](https://github.com/stackql/stackql) - Query, provision and operate Cloud, SaaS, API and Model Context Protocol (MCP) resources through a unified SQL-based framework for humans and AI agents.
* [argoproj-labs/mcp-for-argocd](https://github.com/argoproj-labs/mcp-for-argocd) - An implementation of Model Context Protocol (MCP) server for Argo CD.
* [e2b-dev/mcp-server](https://github.com/e2b-dev/mcp-server) - Giving Claude ability to run code with E2B via MCP (Model Context Protocol) *(archived)*
* [nwiizo/tfmcp](https://github.com/nwiizo/tfmcp) - 🌍 Terraform Model Context Protocol (MCP) Tool - An experimental CLI tool that enables AI assistants to manage and operate Terraform environments. Supports reading Terraform configurations, analyzing plans, applying configurations, and managing state with Claude Desktop integration. ⚡️
* [RafalWilinski/aws-mcp](https://github.com/RafalWilinski/aws-mcp) - Talk with your AWS using Claude. Model Context Protocol (MCP) server for AWS. Better Amazon Q alternative.
* [gannonh/firebase-mcp](https://github.com/gannonh/firebase-mcp) - 🔥 Model Context Protocol (MCP) server for Firebase.
* [alexei-led/k8s-mcp-server](https://github.com/alexei-led/k8s-mcp-server) - K8s-mcp-server is a Model Context Protocol (MCP) server that enables AI assistants like Claude to securely execute Kubernetes commands. It provides a bridge between language models and essential Kubernetes CLI tools including kubectl, helm, istioctl, and argocd, allowing AI systems to assist with cluster management, troubleshooting, and deployments *(archived)*
* [eniayomi/gcp-mcp](https://github.com/eniayomi/gcp-mcp) - A Model Context Protocol (MCP) server that enables AI assistants like Claude to interact with your Google Cloud Platform environment. This allows for natural language querying and management of your GCP resources during conversations.
* [alexei-led/cloud-mcp-server](https://github.com/alexei-led/cloud-mcp-server) - A lightweight service that enables AI assistants to execute AWS CLI commands (in safe containerized environment) through the Model Context Protocol (MCP). Bridges Claude, Cursor, and other MCP-aware AI tools with AWS CLI for enhanced cloud infrastructure management. *(archived)*
* [ravikiranvm/aws-finops-mcp-server](https://github.com/ravikiranvm/aws-finops-mcp-server) - An MCP (Model Context Protocol) server that brings powerful AWS FinOps capabilities directly into your AI assistant. Analyze cloud costs, audit for waste, and get budget insights using natural language, all while keeping your credentials secure on your local machine.
* [1Panel-dev/mcp-1panel](https://github.com/1Panel-dev/mcp-1panel) - mcp-1panel is an implementation of the Model Context Protocol (MCP) server for 1Panel.
* [lanbaoshen/mcp-jenkins](https://github.com/lanbaoshen/mcp-jenkins) - The Model Context Protocol (MCP) is an open-source implementation that bridges Jenkins with AI language models following Anthropic's MCP specification. This project enables secure, contextual AI interactions with Jenkins tools while maintaining data privacy and security.
* [dkruyt/mcp-hetzner](https://github.com/dkruyt/mcp-hetzner) - A Model Context Protocol (MCP) server for interacting with the Hetzner Cloud API. This server allows language models to manage Hetzner Cloud resources through structured functions.
* [alfonsograziano/node-code-sandbox-mcp](https://github.com/alfonsograziano/node-code-sandbox-mcp) - A Node.js–based Model Context Protocol server that spins up disposable Docker containers to execute arbitrary JavaScript.
* [aws-solutions-library-samples/guidance-for-deploying-model-context-protocol-servers-on-aws](https://github.com/aws-solutions-library-samples/guidance-for-deploying-model-context-protocol-servers-on-aws) - This Guidance demonstrates how to securely run Model Context Protocol (MCP) servers on the AWS Cloud using containerized architecture. It helps organizations implement industry-standard OAuth 2.0 authentication while protecting server deployments with multiple security layers, including content delivery networks and web application firewalls.
* [Azure/aks-mcp](https://github.com/Azure/aks-mcp) - A Model Context Protocol (MCP) server that enables AI assistants to interact with AKS clusters. It serves as a bridge between AI tools (like Claude, Cursor, and GitHub Copilot) and AKS.
* [rishikavikondala/mcp-server-aws](https://github.com/rishikavikondala/mcp-server-aws) - A Model Context Protocol server implementation for operations on AWS resources
* [pottekkat/sandbox-mcp](https://github.com/pottekkat/sandbox-mcp) - A Model Context Protocol (MCP) server that enables LLMs to run ANY code safely in isolated Docker containers.
* [danilop/MCP2Lambda](https://github.com/danilop/MCP2Lambda) - Run any AWS Lambda function as a Large Language Model (LLM) tool without code changes using Anthropic's Model Context Protocol (MCP).
* [CircleCI-Public/mcp-server-circleci](https://github.com/CircleCI-Public/mcp-server-circleci) - [DEPRECATED] This package is no longer maintained. Migrate to CircleCI's hosted MCP server or the CircleCI CLI MCP. See https://circleci.com/docs/guides/toolkit/circleci-mcp-overview/
* [manusa/podman-mcp-server](https://github.com/manusa/podman-mcp-server) - Model Context Protocol (MCP) server for container runtimes (Podman and Docker)
* [krzko/google-cloud-mcp](https://github.com/krzko/google-cloud-mcp) - 🤖 A Model Context Protocol (MCP) server for Google Cloud (GCP)
* [Vortiago/mcp-azure-devops](https://github.com/Vortiago/mcp-azure-devops) - A Model Context Protocol (MCP) server enabling AI assistants to interact with Azure DevOps services via Python SDK.
* [Azure/mcp-kubernetes](https://github.com/Azure/mcp-kubernetes) - A Model Context Protocol (MCP) server that enables AI assistants to interact with Kubernetes clusters. It serves as a bridge between AI tools (like Claude, Cursor, and GitHub Copilot) and Kubernetes
* [StacklokLabs/mkp](https://github.com/StacklokLabs/mkp) - MKP is a Model Context Protocol (MCP) server for Kubernetes
* [bjeans/homelab-mcp](https://github.com/bjeans/homelab-mcp) - Model Context Protocol (MCP) servers for managing homelab infrastructure through Claude Desktop. Monitor Docker/Podman containers, Ollama AI models, Pi-hole DNS, Unifi networks, and Ansible inventory. Includes security checks, templates, and automated pre-push validation. Production-ready for homelabs.
* [ko1ynnky/github-actions-mcp-server](https://github.com/ko1ynnky/github-actions-mcp-server) - GitHub Actions Model Context Protocol Server *(archived)*

### Monitoring and Observability

* [pab1it0/prometheus-mcp-server](https://github.com/pab1it0/prometheus-mcp-server) - A Model Context Protocol (MCP) server that enables AI agents and LLMs to query and analyze Prometheus metrics through standardized interfaces.
* [VictoriaMetrics/mcp-victoriametrics](https://github.com/VictoriaMetrics/mcp-victoriametrics) - The implementation of Model Context Protocol (MCP) server for VictoriaMetrics
* [awslabs/Log-Analyzer-with-MCP](https://github.com/awslabs/Log-Analyzer-with-MCP) - A Model Context Protocol (MCP) server that provides AI assistants access to AWS CloudWatch Logs for analysis, searching, and correlation
* [VictoriaMetrics/mcp-victorialogs](https://github.com/VictoriaMetrics/mcp-victorialogs) - The implementation of Model Context Protocol (MCP) server for VictoriaLogs.
* [seekrays/mcp-monitor](https://github.com/seekrays/mcp-monitor) - A system monitoring tool that exposes system metrics via the Model Context Protocol (MCP). This tool allows LLMs to retrieve real-time system information through an MCP-compatible interface.
* [PagerDuty/pagerduty-mcp-server](https://github.com/PagerDuty/pagerduty-mcp-server) - PagerDuty's official local MCP (Model Context Protocol) server which provides tools to interact with your PagerDuty account directly from your MCP-enabled client. *(archived)*
* [DavidFuchs/mcp-uptime-kuma](https://github.com/DavidFuchs/mcp-uptime-kuma) - A Model Context Protocol (MCP) server for Uptime Kuma version 2.
* [axiomhq/mcp-server-axiom](https://github.com/axiomhq/mcp-server-axiom) - Axiom Model Context Protocol Server *(archived)*
* [SailingCoder/grafana-mcp-analyzer](https://github.com/SailingCoder/grafana-mcp-analyzer) - 让AI助手直接分析你的Grafana监控数据 - A Model Context Protocol server for Grafana data analysis

## User Interface

### Mobile

* [mobile-next/mobile-mcp](https://github.com/mobile-next/mobile-mcp) - Mobile MCP: let AI agents drive your iOS and Android apps. MCP server for simulators, emulators and real devices. Works with Claude Code, Codex, Cursor and any MCP client.
* [hyperb1iss/droidmind](https://github.com/hyperb1iss/droidmind) - Control your Android devices with AI using Model Context Protocol
* [InditexTech/mcp-server-simulator-ios-idb](https://github.com/InditexTech/mcp-server-simulator-ios-idb) - A Model Context Protocol (MCP) server that enables LLMs to interact with iOS simulators through natural language commands.
* [Lakr233/iphone-mcp](https://github.com/Lakr233/iphone-mcp) - A Model Context Protocol (MCP) server for automating iPhone tasks with Appium. Supports app control, UI interactions, and screenshot capture via streamable HTTP.
* [AppGram/bridge4simulator](https://github.com/AppGram/bridge4simulator) - An MCP (Model Context Protocol) server that enables AI assistants to control iOS Simulator. Seamlessly integrates with Claude Desktop, Cursor, Claude Code, and other MCP-compatible clients.
* [runablehq/mobile-mcp](https://github.com/runablehq/mobile-mcp) - A Model Context Protocol (MCP) server that provides mobile automation capabilities.
* [MrNitro360/React-Native-MCP](https://github.com/MrNitro360/React-Native-MCP) - A Model Context Protocol (MCP) server providing comprehensive guidance and best practices for React Native development based on official React Native documentation.
* [Rahulec08/appium-mcp](https://github.com/Rahulec08/appium-mcp) - AI-powered mobile automation with Model Context Protocol (MCP) integration. Seamlessly control Android & iOS devices through Appium with intelligent visual element detection and recovery. Built for AI agents like Claude to perform complex mobile testing workflows.
* [nim444/mcp-android-server-python](https://github.com/nim444/mcp-android-server-python) - MCP Android agent - This project provides an *MCP (Model Context Protocol)* server for automating Android devices using uiautomator2. It's designed to be easily plugged into AI agents like GitHub Copilot Chat, Claude, or Open Interpreter to control Android devices through natural language.
* [tanbro/uiautomator2-mcp-server](https://github.com/tanbro/uiautomator2-mcp-server) - A MCP (Model Context Protocol) server that provides tools for controlling and interacting with Android devices using uiautomator2.
* [srmorete/adb-mcp](https://github.com/srmorete/adb-mcp) - An MCP (Model Context Protocol) server for interacting with Android devices through ADB in TypeScript. *(archived)*
* [atom2ueki/mcp-server-ios-simulator](https://github.com/atom2ueki/mcp-server-ios-simulator) - Model Context Protocol (MCP) implementation for iOS simulators

### Applications and End User Tools

* [nanbingxyz/5ire](https://github.com/nanbingxyz/5ire) - 5ire is a cross-platform desktop AI assistant, MCP client. It compatible with major service providers, supports local knowledge base and tools via model context protocol servers .
* [daodao97/chatmcp](https://github.com/daodao97/chatmcp) - ChatMCP is an AI chat client implementing the Model Context Protocol (MCP).
* [AI-QL/tuui](https://github.com/AI-QL/tuui) - A desktop MCP client designed as a tool unitary utility integration, accelerating AI adoption through the Model Context Protocol (MCP) and enabling cross-vendor LLM API orchestration.
* [barry-ran/QuickDesk](https://github.com/barry-ran/QuickDesk) - QuickDesk is the first AI-native remote desktop — an open-source, free application with a built-in MCP (Model Context Protocol) Server that lets any AI agent see and control remote computers.
* [AI-QL/chat-mcp](https://github.com/AI-QL/chat-mcp) - A Desktop Chat App that leverages MCP(Model Context Protocol) to interface with other LLMs.
* [Eric-Terminal/ETOS-LLM-Studio](https://github.com/Eric-Terminal/ETOS-LLM-Studio) - A native LLM client for iOS & Apple Watch. Run local GGUF models offline via llama.cpp, or connect to OpenAI/Claude/Gemini. Features local RAG, Model Context Protocol (MCP) tools, Siri Shortcuts, and cross-device sync. Built with Swift.
* [kkrishnan90/gemini-desktop](https://github.com/kkrishnan90/gemini-desktop) - The MCP Gemini Electron App is a cross-platform desktop application that creates a seamless chat interface for Google's Gemini AI models with extensible capabilities through a Model Context Protocol (MCP) framework.
* [bitshift-byte/mcp-ui](https://github.com/bitshift-byte/mcp-ui) - 基于MCP(Model Context Protocol)的智能聊天应用，支持Web和桌面环境。集成OpenAI/Anthropic API，提供MCP服务器的所有工具能力。简洁现代的UI设计，支持跨平台部署。
* [MegaGrindStone/mcp-web-ui](https://github.com/MegaGrindStone/mcp-web-ui) - MCP Web UI is a web-based user interface that serves as a Host within the Model Context Protocol (MCP) architecture. It provides a powerful and user-friendly interface for interacting with Large Language Models (LLMs) while managing context aggregation and coordination between clients and servers. *(archived)*
* [n00bvn/CanvasMCPClient](https://github.com/n00bvn/CanvasMCPClient) - Canvas MCP Client is an open-source, self-hostable dashboard application built around an infinite, zoomable, and pannable canvas. It provides a unified interface for interacting with multiple MCP (Model Context Protocol) servers through a flexible, widget-based system.
* [Dark-Kernel/tuisic](https://github.com/Dark-Kernel/tuisic) - First of its kind, A simple TUI online music streaming application written in c++ with easy vim motions, now with support for Model Context Protocol (MCP)
* [YongyanLiututu/Yan-AutoTravel-](https://github.com/YongyanLiututu/Yan-AutoTravel-) - AI Travel Planner 是一个基于 Spring Boot + Spring AI 的后端与 Vue 3 + Vite 的前端组合项目，面向智能旅游场景，提供 智能行程规划、多模态问答与个性化推荐 能力。 系统集成了 MCP (Model Context Protocol) 工具链，支持从 自然语言理解 → RAG (Retrieval-Augmented Generation) → 多 Agent 协同 → 个性化生成 的完整 AI 应用流程。同时配套 CSV 向量化预处理脚本，实现高效的数据清洗、向量化与检索。
* [robdodson/ollama-mcp-db](https://github.com/robdodson/ollama-mcp-db) - An interactive chat interface that combines Ollama's LLM capabilities with PostgreSQL database access through the Model Context Protocol (MCP).
* [grab/TalkToFigmaDesktop](https://github.com/grab/TalkToFigmaDesktop) - A powerful desktop application bridging Figma and AI tools via Model Context Protocol Seamless integration between Figma designs and AI assistants
* [lissettecarlr/kuon](https://github.com/lissettecarlr/kuon) - 久远：一个开发中的大模型语音助手，当前关注易用性，简单上手，支持对话选择性记忆和Model Context Protocol (MCP)服务。 KUON:A large language model-based voice assistant under development, currently focused on ease of use and simple onboarding. It supports selective memory in conversations and the Model Context Protocol (MCP) service.

## Graphics and Media

### Graphics and Rendering

* [lgazo/drawio-mcp-server](https://github.com/lgazo/drawio-mcp-server) - Draw.io Model Context Protocol (MCP) Server
* [jingcheng-chen/rhinomcp](https://github.com/jingcheng-chen/rhinomcp) - RhinoMCP connects Rhino 3D to AI Agent through the Model Context Protocol (MCP)
* [arinspunk/claude-talk-to-figma-mcp](https://github.com/arinspunk/claude-talk-to-figma-mcp) - A Model Context Protocol (MCP) that allows Claude Desktop and other AI tools (Claude Code, Cursor, Antigravity, etc.) to read, analyze, and modify Figma designs
* [mhyrr/sketchup-mcp](https://github.com/mhyrr/sketchup-mcp) - Sketchup Model Context Protocol
* [mastergo-design/mastergo-magic-mcp](https://github.com/mastergo-design/mastergo-magic-mcp) - MasterGo Magic MCP is a standalone MCP (Model Context Protocol) service designed to connect MasterGo design tools with AI models.
* [peng-shawn/mermaid-mcp-server](https://github.com/peng-shawn/mermaid-mcp-server) - A Model Context Protocol (MCP) server that converts Mermaid diagrams to PNG images
* [PatrickPalmer/MayaMCP](https://github.com/PatrickPalmer/MayaMCP) - Model Context Protocol (MCP) server implementation for Autodesk Maya
* [antoinebou12/uml-mcp](https://github.com/antoinebou12/uml-mcp) - UML-MCP Server is a UML diagram generation tool based on MCP (Model Context Protocol), which can help users generate various types of UML diagrams through natural language description or directly writing PlantUML and Mermaid and Kroki https://uml-mcp.vercel.app/mcp
* [CesiumGS/cesium-ai-integrations](https://github.com/CesiumGS/cesium-ai-integrations) - Cesium AI Integrations is a collection of reference integrations and experiments connecting the Cesium ecosystem with AI systems including Model Context Protocol (MCP) tools, retrieval pipelines, and agent skills.
* [oculairmedia/houdini-mcp](https://github.com/oculairmedia/houdini-mcp) - Houdini MCP Server - Control SideFX Houdini via Model Context Protocol using hrpyc
* [dcc-mcp/dcc-mcp-maya](https://github.com/dcc-mcp/dcc-mcp-maya) - Autodesk Maya MCP adapter for AI agents to inspect scenes, model geometry, edit materials, rig and animate assets, render and export through typed tools in the DCC-MCP ecosystem.
* [simonkurtz-MSFT/drawio-mcp-server](https://github.com/simonkurtz-MSFT/drawio-mcp-server) - A Model Context Protocol (MCP) server for programmatic diagram generation using Draw.io (Diagrams.net). This server generates Draw.io XML directly — no browser extension or Draw.io instance required.
* [capoom/houdini-mcp](https://github.com/capoom/houdini-mcp) - Houdini integration through the Model Context Protocol
* [rtuin/mcp-mermaid-validator](https://github.com/rtuin/mcp-mermaid-validator) - A Model Context Protocol server that validates and renders Mermaid diagrams. *(archived)*
* [always-tinkering/rhinoMcpServer](https://github.com/always-tinkering/rhinoMcpServer) - RhinoMCP connects Rhino to Claude AI through the Model Context Protocol (MCP), enabling AI-assisted 3D modeling and architectural design.
* [gregkop/sketchfab-mcp-server](https://github.com/gregkop/sketchfab-mcp-server) - This is an MCP (Model Context Protocol) Server for discovering and downloading 3D models
* [i-tozer/excalidraw-mcp](https://github.com/i-tozer/excalidraw-mcp) - Model Context Protocol (MCP) server for Excalidraw - Work in Progress
* [pasie15/meshy-ai-mcp-server](https://github.com/pasie15/meshy-ai-mcp-server) - This is a Model Context Protocol (MCP) server for interacting with the Meshy AI API. It provides tools for generating 3D models from text and images, applying textures, and remeshing models.

### Game Development

* [chongdashu/unreal-mcp](https://github.com/chongdashu/unreal-mcp) - Enable AI assistant clients like Cursor, Windsurf and Claude Desktop to control Unreal Engine through natural language using the Model Context Protocol (MCP).
* [CoderGamester/mcp-unity](https://github.com/CoderGamester/mcp-unity) - Model Context Protocol (MCP) plugin to connect with Unity Editor — designed for Cursor, Claude Code, Codex, Windsurf and other IDEs
* [ChiR24/Unreal_mcp](https://github.com/ChiR24/Unreal_mcp) - A comprehensive Model Context Protocol (MCP) server that enables AI assistants to control Unreal Engine through the native C++ Automation Bridge plugin. Built with TypeScript and C++.
* [IvanMurzak/Godot-MCP](https://github.com/IvanMurzak/Godot-MCP) - Godot-MCP — Model Context Protocol (MCP) integration for the Godot Engine. AI tools for the Godot Editor in C#, with cloud connection to ai-game.dev. Apache-2.0.
* [isuzu-shiranui/UnityMCP](https://github.com/isuzu-shiranui/UnityMCP) - Drive the Unity Editor from an AI agent or the terminal. The Editor serves MCP itself over HTTP, so there is no second process to run, and the isuzu-unity-cli command needs no Node or .NET runtime.
* [firekula/mcp-bridge](https://github.com/firekula/mcp-bridge) - Cocos Creator 2.4.x MCP 桥接插件 —— 启动本地 HTTP 服务，让 Claude 等 AI 通过 Model Context Protocol 直接操控编辑器：场景节点管理、组件增删改查、预制体离线修改、资源管理、项目构建等 30+ 工具全自动化。—— QQ群：788307395
* [pab1it0/chess-mcp](https://github.com/pab1it0/chess-mcp) - A Model Context Protocol server for Chess.com's Published Data API. This provides access to Chess.com player data, game records, and other public information through standardized MCP interfaces, allowing AI assistants to search and analyze chess information.
* [bradypp/godot-mcp](https://github.com/bradypp/godot-mcp) - A Model Context Protocol (MCP) server for interacting with the Godot game engine.
* [adambdooley/foundry-vtt-mcp](https://github.com/adambdooley/foundry-vtt-mcp) - An MCP (Model Context Protocol) server that bridges Foundry VTT data with Claude Desktop, enabling users to chat with their game world data using their own Claude subscription.
* [softdaddy-o/yes-ue-mcp](https://github.com/softdaddy-o/yes-ue-mcp) - Native C++ Model Context Protocol (MCP) plugin for Unreal Engine 5.4+
* [youichi-uda/unity-mcp-pro-plugin](https://github.com/youichi-uda/unity-mcp-pro-plugin) - 147 AI tools for Unity game development via MCP (Model Context Protocol). Connect Claude, Cursor, and AI assistants to your Unity editor.
* [nataliapc/mcp-openmsx](https://github.com/nataliapc/mcp-openmsx) - A Model Context Protocol (MCP) server for automating openMSX emulator instances. This server provides comprehensive tools for MSX software development, testing, and automation through standardized MCP protocols.
* [OGMatrix/mcmodding-mcp](https://github.com/OGMatrix/mcmodding-mcp) - mcmodding-mcp is a Model Context Protocol (MCP) server that gives AI assistants like Claude direct access to Minecraft modding documentation. Instead of relying on potentially outdated training data, your AI assistant can search real documentation, find code examples, and explain concepts accurately.
* [sawa-zen/vrchat-mcp](https://github.com/sawa-zen/vrchat-mcp) - This project is a Model Context Protocol (MCP) server for interacting with the VRChat API.
* [kkjdaniel/bgg-mcp](https://github.com/kkjdaniel/bgg-mcp) - BGG MCP provides access to BoardGameGeek and a variety of board game related data through the Model Context Protocol. Enabling retrieval and filtering of board game data, user collections, and profiles.
* [ArtisanGameworks/SpecialAgentPlugin](https://github.com/ArtisanGameworks/SpecialAgentPlugin) - SpecialAgent is an Unreal Engine 5 plugin that implements a Model Context Protocol (MCP) server, allowing Large Language Models like Claude to programmatically interact with UE5 projects. With 71+ tool endpoints across 14 service categories, LLMs gain comprehensive control for building complex 3D environments.
* [gerred/mcpmc](https://github.com/gerred/mcpmc) - Model Context Protocol Minecraft Server

### Audio

* [tiianhk/MaxMSP-MCP-Server](https://github.com/tiianhk/MaxMSP-MCP-Server) - MCP (Model Context Protocol) Server for Max (Max/MSP/Jitter)
* [uisato/ableton-mcp-extended](https://github.com/uisato/ableton-mcp-extended) - Ableton Live MCP (Model Context Protocol) server that allows control directly through AI assistants.
* [williamzujkowski/live-coding-music-mcp](https://github.com/williamzujkowski/live-coding-music-mcp) - A Model Context Protocol (MCP) server that gives Claude direct control over Strudel.cc for AI-assisted music generation and live coding.
* [bonfire-systems/reaper-mcp](https://github.com/bonfire-systems/reaper-mcp) - A comprehensive Model Context Protocol (MCP) server that enables AI agents to create fully mixed and mastered tracks in REAPER with both MIDI and audio capabilities.
* [ghchen99/mcp-musescore](https://github.com/ghchen99/mcp-musescore) - A Model Context Protocol (MCP) server that provides programmatic control over MuseScore!
* [SkyworkAI/Mureka-mcp](https://github.com/SkyworkAI/Mureka-mcp) - generate lyrics, song and background music(instrumental). Model Context Protocol (MCP) server.
* [wegitor/reaper-reapy-mcp](https://github.com/wegitor/reaper-reapy-mcp) - Reaper and MCP or AI integration A Python application for controlling REAPER Digital Audio Workstation (DAW) using the MCP(Model context protocol).
* [BilkentAudio/Wwise-MCP](https://github.com/BilkentAudio/Wwise-MCP) - Wwise-MCP is a Model Context Protocol (MCP) server that enables large language models (LLMs) to interact with the Wwise Authoring application. It exposes a set of tools built on a custom Python WAAPI library, allowing MCP clients such as Claude or Cursor to automate and compose complex, multi-step Wwise workflows.
* [allvoicelab/AllVoiceLab-MCP](https://github.com/allvoicelab/AllVoiceLab-MCP) - Official AllVoiceLab Model Context Protocol (MCP) server, supporting interaction with powerful text-to-speech and video translation APIs.
* [tubone24/midi-mcp-server](https://github.com/tubone24/midi-mcp-server) - MIDI MCP Server is a Model Context Protocol (MCP) server that enables AI models to generate MIDI files from text-based music data. This tool allows for programmatic creation of musical compositions through a standardized interface.
* [imprvhub/mcp-claude-spotify](https://github.com/imprvhub/mcp-claude-spotify) - An integration that allows Claude Desktop to interact with Spotify using the Model Context Protocol (MCP).

### Image and Video

* [MiniMax-AI/MiniMax-MCP](https://github.com/MiniMax-AI/MiniMax-MCP) - Official MiniMax Model Context Protocol (MCP) server that enables interaction with powerful Text to Speech, image generation and video generation APIs.
* [gyoridavid/short-video-maker](https://github.com/gyoridavid/short-video-maker) - Creates short videos for TikTok, Instagram Reels, and YouTube Shorts using the Model Context Protocol (MCP) and a REST API.
* [Dakkshin/after-effects-mcp](https://github.com/Dakkshin/after-effects-mcp) - MCP Server for Adobe After Effects. Enables remote control (compositions, text, shapes, solids, properties) via the Model Context Protocol using ExtendScript.
* [anaisbetts/mcp-youtube](https://github.com/anaisbetts/mcp-youtube) - A Model-Context Protocol Server for YouTube
* [joenorton/comfyui-mcp-server](https://github.com/joenorton/comfyui-mcp-server) - lightweight Python-based MCP (Model Context Protocol) server for local ComfyUI
* [barckley75/resolve-claude-mcp](https://github.com/barckley75/resolve-claude-mcp) - Connect DaVinci Resolve Studio to Claude AI through the Model Context Protocol (MCP)
* [loonghao/photoshop-python-api-mcp-server](https://github.com/loonghao/photoshop-python-api-mcp-server) - A Model Context Protocol (MCP) server that interfaces with Adobe Photoshop's Python API. Enables LLMs to execute image editing operations, automate workflows, and manage Photoshop tasks through structured commands and context-aware interactions.
* [kevinwatt/yt-dlp-mcp](https://github.com/kevinwatt/yt-dlp-mcp) - A Model Context Protocol (MCP) server that bridges Video & Audio content with Large Language Models using yt-dlp.
* [MiniMax-AI/MiniMax-MCP-JS](https://github.com/MiniMax-AI/MiniMax-MCP-JS) - Official MiniMax Model Context Protocol (MCP) JavaScript implementation that provides seamless integration with MiniMax's powerful AI capabilities including image generation, video generation, text-to-speech, and voice cloning APIs.
* [GenWaveLLC/svgmaker-mcp](https://github.com/GenWaveLLC/svgmaker-mcp) - Model Context Protocol server for SVGMaker - AI-powered SVG generation and editing. Seamlessly integrate SVG creation into AI workflows.
* [guinacio/claude-image-gen](https://github.com/guinacio/claude-image-gen) - AI-powered image generation using Google Gemini or OpenAI (gpt-image-2), integrated with Claude Code via Skills or Claude.ai via MCP (Model Context Protocol).
* [Shriinivas/inkmcp](https://github.com/Shriinivas/inkmcp) - Inkscape MCP Server - Control Inkscape through AI assistants via Model Context Protocol
* [apvlv/davinci-resolve-mcp](https://github.com/apvlv/davinci-resolve-mcp) - A Model Context Protocol (MCP) server for interacting with DaVinci Resolve and Fusion
* [apinetwork/piapi-mcp-server](https://github.com/apinetwork/piapi-mcp-server) - A TypeScript implementation of a Model Context Protocol (MCP) server that integrates with PiAPI's API. PiAPI makes user able to generate media content with Midjourney/Flux/Kling/LumaLabs/Udio/Chrip/Trellis directly from Claude or any other MCP-compatible apps.
* [savethepolarbears/google-photos-mcp](https://github.com/savethepolarbears/google-photos-mcp) - A Model Context Protocol repository for Google Photos API
* [haltakov/meme-mcp](https://github.com/haltakov/meme-mcp) - A simple Model Context Protocol (MCP) server for generating memes using the ImgFlip API
* [PixVerseAI/PixVerse-MCP](https://github.com/PixVerseAI/PixVerse-MCP) - Official PixVerse Model Context Protocol (MCP) server that enables interaction with powerful AI video generation APIs.

## Security

### Security Tools

* [cyproxio/mcp-for-security](https://github.com/cyproxio/mcp-for-security) - MCP for Security: A collection of Model Context Protocol servers for popular security tools like SQLMap, FFUF, NMAP, Masscan and more. Integrate security testing and penetration testing into AI workflows. *(archived)*
* [MorDavid/BloodHound-MCP-AI](https://github.com/MorDavid/BloodHound-MCP-AI) - BloodHound-MCP-AI is integration that connects BloodHound with AI through Model Context Protocol, allowing security professionals to analyze Active Directory attack paths using natural language instead of complex Cypher queries.
* [JordyZomer/codeql-mcp](https://github.com/JordyZomer/codeql-mcp) - This project runs a Model Context Protocol (MCP) server that wraps the CodeQL query server. It enables tools like [Cursor](https://cursor.sh/) or AI agents to interact with CodeQL through structured commands.
* [mwnickerson/bloodhound_mcp](https://github.com/mwnickerson/bloodhound_mcp) - A Model Context Protocol (MCP) server to converse with data in Bloodhound
* [SocketDev/socket-mcp](https://github.com/SocketDev/socket-mcp) - Model Context Protocol server for socket.dev integration
* [kapilduraphe/mcp-watch](https://github.com/kapilduraphe/mcp-watch) - A comprehensive security scanner for Model Context Protocol (MCP) servers that detects vulnerabilities and security issues in your MCP server implementations.
* [makalin/SecureMCP](https://github.com/makalin/SecureMCP) - SecureMCP is a security auditing tool designed to detect vulnerabilities and misconfigurations in applications using the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/introduction). It proactively identifies threats like OAuth token leakage, prompt injection vulnerabilities, rogue MCP servers, and tool poisoning attacks.
* [aira-security/mcp-armor](https://github.com/aira-security/mcp-armor) - MCP Armor continuously secures and monitors Model Context Protocol operations through static and dynamic scans, revealing hidden risks in agent-to-tool communications.
* [Zacarx/JavaSinkTracer_MCP](https://github.com/Zacarx/JavaSinkTracer_MCP) - 基于函数级污点分析的 Java 源代码漏洞审计工具JavaSinkTracer，通过 Model Context Protocol (MCP) 为 AI 助手提供安全分析能力。
* [roadwy/cve-search_mcp](https://github.com/roadwy/cve-search_mcp) - A Model Context Protocol (MCP) server for querying the CVE-Search API
* [Sentinel-One/purple-mcp](https://github.com/Sentinel-One/purple-mcp) - Access SentinelOne's Purple AI and security services through the Model Context Protocol (MCP) - query alerts, vulnerabilities, misconfigurations, and inventory
* [abluva/mcp-trust-plane](https://github.com/abluva/mcp-trust-plane) - Composable data security plane for Model Context Protocol. Pluggable layers — collect, analyze, guard — across 50+ enterprise providers. Open architecture.
* [slowmist/MasterMCP](https://github.com/slowmist/MasterMCP) - A demonstration toolkit revealing potential security vulnerabilities in MCP (Model Context Protocol) frameworks through data poisoning, JSON injection, function overriding, and cross-MCP call attacks, exposing AI security issues while providing defense recommendations. For educational and research purposes only.
* [mgreen27/mcp-velociraptor](https://github.com/mgreen27/mcp-velociraptor) - VelociraptorMCP is a Model Context Protocol bridge for exposing LLMs to MCP clients.
* [X3r0K/BurpSuite-MCP-Server](https://github.com/X3r0K/BurpSuite-MCP-Server) - BurpSuite MCP Server: A powerful Model Context Protocol (MCP) server implementation for BurpSuite, providing programmatic access to Burp's core functionalities.
* [tjnull/Ludus-FastMCP](https://github.com/tjnull/Ludus-FastMCP) - A Model Context Protocol (MCP) server for automating Ludus v1 and v2 cyber range environments through AI assistants. 190+ tools for range management, blueprints, groups, templates, scenarios, and SIEM integration.
* [zoomeye-ai/mcp_zoomeye](https://github.com/zoomeye-ai/mcp_zoomeye) - A Model Context Protocol server that provides network asset information based on query conditions. This server allows LLMs to obtain network asset information and supports querying network asset information by zoomeye dork etc.
* [groovyBugify/aws-security-mcp](https://github.com/groovyBugify/aws-security-mcp) - A Model Context Protocol server that connects AI assistants like Claude to AWS security services, allowing them to autonomously query, inspect, and analyze AWS infrastructure for security issues and misconfigurations.
* [ktol1/RedTeam-Agent](https://github.com/ktol1/RedTeam-Agent) - RedTeam-Agent: AI-Powered Autonomous Red Team Framework via Model Context Protocol. AI红队与内网渗透自动化框架，支持 gogo, fscan, httpx, nuclei, impacket, playwright 等 15+ 渗透工具，让 LLM 直接化身安全审计黑客。
* [badchars/osint-mcp-server](https://github.com/badchars/osint-mcp-server) - OSINT intelligence MCP server for AI agents — 37 tools, 12 sources. Shodan, VirusTotal, Censys, SecurityTrails, DNS reconnaissance, WHOIS, certificate transparency, BGP routing, Wayback Machine, GeoIP. Automated open source intelligence and attack surface mapping via Model Context Protocol.
* [halilkirazkaya/pentester-mcp](https://github.com/halilkirazkaya/pentester-mcp) - Elevate your AI assistants (like Claude & Cursor) into autonomous cybersecurity experts. Pentester-MCP integrates 200+ pentesting tools via the Model Context Protocol (MCP) using a secure Docker sandbox.
* [knostic/MCP-Scanner](https://github.com/knostic/MCP-Scanner) - Advanced Shodan-based scanner for discovering, verifying, and enumerating Model Context Protocol (MCP) servers and AI infrastructure tools over HTTP & SSE.
* [qianniuspace/mcp-security-audit](https://github.com/qianniuspace/mcp-security-audit) - A powerful MCP (Model Context Protocol) Server that audits npm package dependencies for security vulnerabilities. Built with remote npm registry integration for real-time security checks.
* [zscaler/zscaler-mcp-server](https://github.com/zscaler/zscaler-mcp-server) - Zscaler Integration MCP Server is a Model Context Protocol (MCP) server designed for managing Several Zscaler Products using Large Language Models (LLMs).
* [Cyreslab-AI/shodan-mcp-server](https://github.com/Cyreslab-AI/shodan-mcp-server) - MCP server for Shodan — host/network recon, CVE and exploit lookup, InternetDB, and persistent alerts (34 tools).
* [addcontent/nuclei-mcp](https://github.com/addcontent/nuclei-mcp) - An implementation of a Model Context Protocol (MCP) for the Nuclei scanner. This tool enables context-aware vulnerability scanning by intelligently providing models and context to the scanning engine, allowing for more efficient and targeted template execution
* [PhialsBasement/nmap-mcp-server](https://github.com/PhialsBasement/nmap-mcp-server) - A Model Context Protocol (MCP) server that enables AI assistants to perform network scanning operations using NMAP *(archived)*
* [stoyky/mitre-attack-mcp](https://github.com/stoyky/mitre-attack-mcp) - A Model-Context Protocol server for the MITRE ATT&CK knowledge base
* [f1tz/mcp-for-security-python](https://github.com/f1tz/mcp-for-security-python) - 一个为主流渗透测试工具打造的MCP服务器集合。 | A collection of Model Context Protocol servers for popular security tools like SQLMap, FFUF, NMAP, Masscan and more. Integrate security testing and penetration testing into AI workflows.
* [trendmicro/vision-one-mcp-server](https://github.com/trendmicro/vision-one-mcp-server) - The Trend Vision One Model Context Protocol (MCP) Server enables natural language interaction between your favourite AI tooling and the Trend Vision One web APIs. This allows users to harness the power of Large Language Models (LLM) to interpret and respond to security events.
* [vineethsai/vulnerablemcp](https://github.com/vineethsai/vulnerablemcp) - A comprehensive database of Model Context Protocol vulnerabilities, security research, and exploits
* [purpleroc/mcp-security-inspector](https://github.com/purpleroc/mcp-security-inspector) - 一个用于检测Model Context Protocol (MCP)安全性的Chrome扩展工具。

### Authentication and Authorization

* [sigbit/mcp-auth-proxy](https://github.com/sigbit/mcp-auth-proxy) - MCP Auth Proxy is a secure OAuth 2.1 authentication proxy for Model Context Protocol (MCP) servers
* [agntcy/identity](https://github.com/agntcy/identity) - AGNTCY Identity allows to onboard, create and verify identities for Agents, Model Context Protocol (MCP) Servers and Multi-Agent Systems (MASs).
* [AuthPlane/authserver](https://github.com/AuthPlane/authserver) - OAuth 2.1 Authorization Server for the Model Context Protocol (MCP)
* [atrawog/mcp-oauth-gateway](https://github.com/atrawog/mcp-oauth-gateway) - An OAuth 2.1 Authorization Server that adds authentication to any MCP (Model Context Protocol) server without code modification.
* [ruudmens/Koppla](https://github.com/ruudmens/Koppla) - A Model-Context-Protocol (MCP) Server for Active Directory
* [stainless-api/mcp-front](https://github.com/stainless-api/mcp-front) - Auth proxy for Model Context Protocol servers - adds authentication to MCP tools for Claude.ai, Claude Code, Cursor, Gemini *(archived)*
* [Azure-Samples/mcp-auth-servers](https://github.com/Azure-Samples/mcp-auth-servers) - 🔒 Reference MCP servers that demo how authentication works with the current Model Context Protocol spec.
* [ChristophEnglisch/keycloak-model-context-protocol](https://github.com/ChristophEnglisch/keycloak-model-context-protocol) - MCP server implementation for Keycloak user management. Enables AI-powered administration of Keycloak users and realms through the Model Context Protocol (MCP). Seamlessly integrates with Claude Desktop and other MCP clients for automated user operations.
* [firstorderai/authenticator_mcp](https://github.com/firstorderai/authenticator_mcp) - A secure MCP (Model Context Protocol) server that enables AI agents to interact with the Authenticator App.
* [dzhng/mcp-client-auth](https://github.com/dzhng/mcp-client-auth) - A TypeScript library providing OAuth2 authentication utilities for Model Context Protocol (MCP) clients. This library simplifies the process of adding OAuth authentication to MCP client implementations.
* [fctr-id/okta-mcp-server](https://github.com/fctr-id/okta-mcp-server) - The Okta MCP Server is a groundbreaking tool built by the team at Fctr that enables AI models to interact directly with your Okta environment using the Model Context Protocol (MCP). Built specifically for IAM engineers, security teams, and Okta administrators, it implements the MCP specification to help work with Okta enitities
* [ithena-one/mcp-governance-sdk](https://github.com/ithena-one/mcp-governance-sdk) - Enterprise Governance Layer (Identity, RBAC, Credentials, Auditing, Logging, Tracing) for the Model Context Protocol SDK

### Reverse Engineering

* [duty1g/x64dbg-mcp-server](https://github.com/duty1g/x64dbg-mcp-server) - x64dbg-MCP Server is a native MCP (Model Context Protocol) plugin for x64dbg that exposes the debugger's full functionality over HTTP. Connect any MCP-compatible AI assistant and control x64dbg programmatically: set breakpoints, step through code, read memory, dump registers, and more. Built with Zig — zero dependencies, single-binary output, cros
* [Wasdubya/x64dbgMCP](https://github.com/Wasdubya/x64dbgMCP) - Model Context Protocol for x64dbg & x32dbg
* [MxIris-Reverse-Engineering/ida-mcp-server](https://github.com/MxIris-Reverse-Engineering/ida-mcp-server) - A Model Context Protocol server for IDA *(archived)*
* [kggzs/ApkMCP-Auto](https://github.com/kggzs/ApkMCP-Auto) - 本项目是一个 Android 逆向工程工具集合，通过 MCP (Model Context Protocol) 协议将 AI 助手（如 Claude）与专业的 Android 反编译工具连接起来，实现智能化的 APK 分析与修改。
* [MxIris-Reverse-Engineering/HopperMCP](https://github.com/MxIris-Reverse-Engineering/HopperMCP) - A Model Context Protocol server for Hopper Disassembler *(archived)*
* [pardeike/DecompilerServer](https://github.com/pardeike/DecompilerServer) - A powerful MCP (Model Context Protocol) server for decompiling and analyzing .NET assemblies, with specialized support for Unity's Assembly-CSharp.dll files. DecompilerServer provides comprehensive decompilation, search, and code analysis capabilities through a rich set of tools and APIs.
* [Eruditi/CE-MCP-Plugin](https://github.com/Eruditi/CE-MCP-Plugin) - CE MCP Plugin是一个Cheat Engine插件，它实现了Model Context Protocol (MCP)，允许AI模型与Cheat Engine进行交互。通过这个插件，AI可以使用Cheat Engine的各种功能，如内存读写、进程管理等。
* [fdrechsler/mcp-server-idapro](https://github.com/fdrechsler/mcp-server-idapro) - A Model Context Protocol (MCP) server that enables AI assistants to interact with IDA Pro for reverse engineering and binary analysis tasks.
* [bethington/cheat-engine-server-python](https://github.com/bethington/cheat-engine-server-python) - MCP Cheat Engine Server — provides safe, structured read-only access to memory analysis and debugging functionality through the Model Context Protocol (MCP). For developers, security researchers, and game modders.
* [bornpresident/Volatility-MCP-Server](https://github.com/bornpresident/Volatility-MCP-Server) - A Model Context Protocol (MCP) server that integrates Volatility 3 memory forensics framework with Claude

## Utilities

### Text Processing

* [zcaceres/markdownify-mcp](https://github.com/zcaceres/markdownify-mcp) - A Model Context Protocol server for converting almost anything to Markdown
* [GongRzhe/Office-Word-MCP-Server](https://github.com/GongRzhe/Office-Word-MCP-Server) - A Model Context Protocol (MCP) server for creating, reading, and manipulating Microsoft Word documents. This server enables AI assistants to work with Word documents through a standardized interface, providing rich document editing capabilities. *(archived)*
* [mjyoo2/OverleafMCP](https://github.com/mjyoo2/OverleafMCP) - Model Context Protocol (MCP) server that lets AI assistants read Overleaf projects, parse LaTeX document structure, and push section-level edits back via Git. Compatible with Claude Desktop, Cursor, Windsurf, and any MCP client.
* [johannesbrandenburger/typst-mcp](https://github.com/johannesbrandenburger/typst-mcp) - Typst MCP Server is an MCP (Model Context Protocol) implementation that helps AI models interact with Typst, a markup-based typesetting system. The server provides tools for converting between LaTeX and Typst, validating Typst syntax, and generating images from Typst code.
* [ComPDFKit/compdf-mcp](https://github.com/ComPDFKit/compdf-mcp) - A lightweight MCP (Model Context Protocol) server for integrating ComPDF AI with Claude Desktop, enabling AI-powered intelligent document processing and data extraction from PDFs via natural language.
* [KorigamiK/markitdown_mcp_server](https://github.com/KorigamiK/markitdown_mcp_server) - A Model Context Protocol (MCP) server that converts various file formats to Markdown using the MarkItDown utility.
* [PSPDFKit/nutrient-dws-mcp-server](https://github.com/PSPDFKit/nutrient-dws-mcp-server) - No longer supported. Use the hosted Nutrient MCP at https://mcp.nutrient.io/mcp (nothing to install). *(archived)*
* [NeekChaw/mcp-server-okppt](https://github.com/NeekChaw/mcp-server-okppt) - 这个项目是一个基于MCP (Model Context Protocol) 的服务器工具，名为 "MCP OKPPT Server"。它的核心功能是允许大型语言模型（如Claude、GPT等）通过生成SVG图像来间接设计和创建PowerPoint演示文稿。工具负责将这些SVG图像高质量地插入到PPTX幻灯片中，并保留其矢量特性，确保图像在PowerPoint中可缩放且清晰。
* [PSPDFKit/nutrient-document-engine-mcp-server](https://github.com/PSPDFKit/nutrient-document-engine-mcp-server) - Nutrient Document Engine MCP Server: a Model Context Protocol (MCP) server that exposes document processing through natural language, for people and for AI agent tool calling.
* [alekspetrov/mcp-docs-service](https://github.com/alekspetrov/mcp-docs-service) - MCP Documentation Management Service - A Model Context Protocol implementation for documentation management
* [WW-AI-Lab/any2markdown](https://github.com/WW-AI-Lab/any2markdown) - 一个高性能的文档转换服务器，同时支持 Model Context Protocol (MCP) 和 RESTful API 接口。将 PDF、Word 和 Excel 文档转换为 Markdown 格式，具备图片提取、页眉页脚移除和批量处理等高级功能
* [saury1120/pdf-mcp](https://github.com/saury1120/pdf-mcp) - 一个强大的 PDF 处理 MCP（Model Context Protocol）服务，提供全面的 PDF 文档分析功能

### Files and Operating System

* [tufantunc/ssh-mcp](https://github.com/tufantunc/ssh-mcp) - MCP server exposing SSH control for Linux servers via Model Context Protocol.
* [mark3labs/mcp-filesystem-server](https://github.com/mark3labs/mcp-filesystem-server) - Go server implementing Model Context Protocol (MCP) for filesystem operations.
* [ferrislucas/iterm-mcp](https://github.com/ferrislucas/iterm-mcp) - A Model Context Protocol server that executes commands in the current iTerm session - useful for REPL and CLI assistance
* [simon-ami/win-cli-mcp-server](https://github.com/simon-ami/win-cli-mcp-server) - Model Context Protocol server for secure command-line interactions on Windows systems *(archived)*
* [atom2ueki/mcp-server-synology](https://github.com/atom2ueki/mcp-server-synology) - 💾 Model Context Protocol (MCP) server for Synology NAS - Enables AI assistants (Claude, Cursor, Continue) to manage files, downloads, and system operations through secure API integration. Features Docker deployment, auto-authentication, and comprehensive file system tools.
* [g0t4/mcp-server-commands](https://github.com/g0t4/mcp-server-commands) - Model Context Protocol server to run commands (tool: `runProcess`)
* [GongRzhe/terminal-controller-mcp](https://github.com/GongRzhe/terminal-controller-mcp) - A Model Context Protocol (MCP) server that enables secure terminal command execution, directory navigation, and file system operations through a standardized interface. *(archived)*
* [efforthye/fast-filesystem-mcp](https://github.com/efforthye/fast-filesystem-mcp) - A high-performance Model Context Protocol (MCP) server that provides secure filesystem access for Claude and other AI assistants.
* [cyanheads/filesystem-mcp-server](https://github.com/cyanheads/filesystem-mcp-server) - A Model Context Protocol (MCP) server for platform-agnostic file capabilities, including advanced search/replace and directory tree traversal
* [MarcusJellinghaus/mcp-workspace](https://github.com/MarcusJellinghaus/mcp-workspace) - MCP Workspace Server: A secure Model Context Protocol server providing file, git, and GitHub tools for AI assistants within a sandboxed project directory.
* [hdresearch/mcp-shell](https://github.com/hdresearch/mcp-shell) - Execute a secure shell in Claude Desktop using the Model Context Protocol.
* [bsmi021/mcp-file-context-server](https://github.com/bsmi021/mcp-file-context-server) - A Model Context Protocol (MCP) server that provides file system context to Large Language Models (LLMs). This server enables LLMs to read, search, and analyze code files with advanced caching and real-time file watching capabilities.
* [devizor/macOS-Notification-MCP](https://github.com/devizor/macOS-Notification-MCP) - macOS Notification MCP enables AI assistants to trigger native macOS sounds, visual notifications, and text-to-speech. Built for Claude and other AI models using the Model Context Protocol.
* [54yyyu/code-mcp](https://github.com/54yyyu/code-mcp) - Code-MCP: Connect Claude AI to your development environment through the Model Context Protocol (MCP), enabling terminal commands and file operations through the AI interface.
* [hiraishikentaro/wezterm-mcp](https://github.com/hiraishikentaro/wezterm-mcp) - About A Model Context Protocol server that executes commands in the current WezTerm session

### Automation and Scripting

* [supermemoryai/apple-mcp](https://github.com/supermemoryai/apple-mcp) - Collection of apple-native tools for the model context protocol. *(archived)*
* [makafeli/n8n-workflow-builder](https://github.com/makafeli/n8n-workflow-builder) - AI assistant integration for n8n workflow automation through Model Context Protocol (MCP). Connect Claude Desktop, ChatGPT, and other AI assistants to n8n for natural language workflow management.
* [carterlasalle/mac_messages_mcp](https://github.com/carterlasalle/mac_messages_mcp) - An MCP server that securely interfaces with your iMessage database via the Model Context Protocol (MCP), allowing LLMs to query and analyze iMessage conversations. It includes robust phone number validation, attachment processing, contact management, group chat handling, and full support for sending and receiving messages.
* [mrpulor-gh/nuphus-mcp](https://github.com/mrpulor-gh/nuphus-mcp) - Desktop automation MCP server — computer use for any AI agent: control screen, windows, mouse/keyboard, and Chrome via Model Context Protocol (stdio). Not a DSH plugin — DSH users install dsh-nuphus-mcp.
* [salacoste/mcp-n8n-workflow-builder](https://github.com/salacoste/mcp-n8n-workflow-builder) - AI-powered n8n workflow automation through natural language. MCP server enabling Claude AI & Cursor IDE to create, manage, and monitor workflows via Model Context Protocol. Multi-instance support, 17 tools, comprehensive docs. Build workflows conversationally without manual JSON editing.
* [shuyu-labs/Windows-MCP.Net](https://github.com/shuyu-labs/Windows-MCP.Net) - A .NET-based Windows desktop automation MCP (Model Context Protocol) server that provides AI assistants with the ability to interact with the Windows desktop environment.
* [mario-andreschak/mcp-windows-desktop-automation](https://github.com/mario-andreschak/mcp-windows-desktop-automation) - A Model Context Protocol (MCP) server for Windows desktop automation using AutoIt.
* [ganhammar/hass-mcp-server](https://github.com/ganhammar/hass-mcp-server) - A Home Assistant Custom Component that provides an MCP (Model Context Protocol) server using HTTP transport, allowing AI assistants like Claude to interact with your Home Assistant instance over HTTP
* [allenporter/mcp-server-home-assistant](https://github.com/allenporter/mcp-server-home-assistant) - A Model Context Protocol Server for Home Assistant *(archived)*
* [mukul975/mcp-windows-automation](https://github.com/mukul975/mcp-windows-automation) - 🚀 AI-Powered Windows Automation Server using Model Context Protocol (MCP) | Control Windows apps, automate tasks, and manage systems through natural language commands with Claude, ChatGPT & other AI assistants | 80+ automation tools
* [hekmon8/Homeassistant-server-mcp](https://github.com/hekmon8/Homeassistant-server-mcp) - A Model Context Protocol (MCP) server for interacting with Home Assistant. This server provides tools to control and monitor your Home Assistant devices through MCP-enabled applications.
* [hetaoBackend/mcp-pyautogui-server](https://github.com/hetaoBackend/mcp-pyautogui-server) - A MCP (Model Context Protocol) server that provides automated GUI testing and control capabilities through PyAutoGUI.

## Systems and Hardware

### Embedded and Firmware

* [mixelpixx/KiCAD-MCP-Server](https://github.com/mixelpixx/KiCAD-MCP-Server) - KiCAD MCP is a Model Context Protocol (MCP) implementation that enables Large Language Models (LLMs) like Claude to directly interact with KiCAD for printed circuit board design.
* [lamaalrajih/kicad-mcp](https://github.com/lamaalrajih/kicad-mcp) - Model Context Protocol server for KiCad on Mac, Windows, and Linux
* [voska/hass-mcp](https://github.com/voska/hass-mcp) - Control and query Home Assistant from Claude and other LLMs — a Model Context Protocol (MCP) server.
* [coffeenmusic/altium-mcp](https://github.com/coffeenmusic/altium-mcp) - Altium Model Context Protocol server and Altium API script
* [golioth/tinymcp](https://github.com/golioth/tinymcp) - Let LLMs control embedded devices via the Model Context Protocol.
* [johannesPettersson80/codesys-mcp-toolkit](https://github.com/johannesPettersson80/codesys-mcp-toolkit) - MCP server that lets Claude read, write, compile and simulate Structured Text in CODESYS V3.5 projects
* [ConAcademy/buttplug-mcp](https://github.com/ConAcademy/buttplug-mcp) - Buttplug.io Model Context Protocol (MCP) Server
* [NellyW8/MCP4EDA](https://github.com/NellyW8/MCP4EDA) - This is the Github Repo for the paper: MCP4EDA: LLM-Powered Model Context Protocol RTL-to-GDSII Automation with Backend Aware Synthesis Optimization. MCP server for a collection of open-source EDA tools
* [robbrad/homeassistant-mcp](https://github.com/robbrad/homeassistant-mcp) - Home Assistant MCP Server - Control your smart home with AI assistants via the Model Context Protocol
* [vishalmysore/choturobo](https://github.com/vishalmysore/choturobo) - Integrate Arduino-based robotics (using the NodeMCU ESP32 or Arduino Nano 368 board) with AI using the MCP (Model Context Protocol) framework from Claude Anthropic
* [tuya/tuya-mcp-sdk](https://github.com/tuya/tuya-mcp-sdk) - A comprehensive SDK that empowers developers to integrate their custom capabilities with Tuya Cloud through the standardized Model Context Protocol (MCP), ensuring seamless connectivity and interoperability.
* [ThingsPanel/thingspanel-mcp](https://github.com/ThingsPanel/thingspanel-mcp) - This MCP server integrates ThingsPanel IoT platform with AI models like Claude, GPT, and others that support the Model Context Protocol.

## Business and Domain

### Finance and Trading

* [ariadng/metatrader-mcp-server](https://github.com/ariadng/metatrader-mcp-server) - Model Context Protocol (MCP) to enable AI LLMs to trade using MetaTrader platform
* [innocommerce/innoshop](https://github.com/innocommerce/innoshop) - InnoShop is an AI-powered open source e-commerce system built on Laravel 13. It supports multiple AI models and native MCP (Model Context Protocol) for intelligent automation, with multi-language and multi-currency out of the box. Modular architecture and flexible plugin/theme system make it highly adaptable to diverse business needs.
* [freee/freee-mcp](https://github.com/freee/freee-mcp) - Model Context Protocol (MCP) server for freee API integration
* [okx/agent-trade-kit](https://github.com/okx/agent-trade-kit) - OKX trading MCP server — connect AI agents to spot, swap, futures, options & grid bots via the Model Context Protocol.
* [intuit/quickbooks-online-mcp-server](https://github.com/intuit/quickbooks-online-mcp-server) - The QuickBooks MCP Server lets AI assistants access QuickBooks data via a standard interface. It uses the Model Context Protocol to expose QBO features as callable tools, enabling developers to build AI apps that fetch real-time QBO data through MCP.
* [stefanoamorelli/sec-edgar-mcp](https://github.com/stefanoamorelli/sec-edgar-mcp) - A SEC EDGAR MCP (Model Context Protocol) Server
* [Alex2Yang97/yahoo-finance-mcp](https://github.com/Alex2Yang97/yahoo-finance-mcp) - This is a Model Context Protocol (MCP) server that provides comprehensive financial data from Yahoo Finance. It allows you to retrieve detailed information about stocks, including historical prices, company information, financial statements, options data, and market news.
* [ferdousbhai/investor-agent](https://github.com/ferdousbhai/investor-agent) - A Model Context Protocol server for building an investor agent
* [guangxiangdebizi/TradingAgents-MCPmode](https://github.com/guangxiangdebizi/TradingAgents-MCPmode) - TradingAgents-MCPmode 是一个创新的多智能体交易分析系统，集成了 Model Context Protocol (MCP) 工具，实现了智能化的股票分析和交易决策流程。系统通过多个专业化智能体的协作，提供全面的市场分析、投资建议和风险管理。
* [s-stefanov/actual-mcp](https://github.com/s-stefanov/actual-mcp) - Model Context Protocol for Actual Budget API
* [wshobson/mcp-trader](https://github.com/wshobson/mcp-trader) - A Model Context Protocol (MCP) server for stock traders *(archived)*
* [Qoyyuum/mcp-metatrader5-server](https://github.com/Qoyyuum/mcp-metatrader5-server) - A Model Context Protocol (MCP) server for interacting with the MetaTrader 5 trading platform. This server provides AI assistants with tools and resources to access market data, perform trading operations, and analyze trading history.
* [calebl/ynab-mcp-server](https://github.com/calebl/ynab-mcp-server) - Model Context Protocol for YNAB (you need a budget)
* [kaktusesquire6rmu/ai-polymarket-agent](https://github.com/kaktusesquire6rmu/ai-polymarket-agent) - Enable Claude, ChatGPT, and other AI agents to analyze markets, fetch real-time odds, and execute trades on Polymarket using the Model Context Protocol (MCP).
* [imbenrabi/Financial-Modeling-Prep-MCP-Server](https://github.com/imbenrabi/Financial-Modeling-Prep-MCP-Server) - A Model Context Protocol (MCP) implementation for Financial Modeling Prep, enabling AI assistants to access and analyze financial data, stock information, company fundamentals, and market insights.
* [rcontesti/IB_MCP](https://github.com/rcontesti/IB_MCP) - This project provides an Interactive Brokers (IB) API interface using the Model Context Protocol (MCP).
* [dex-original/okx-agent-trade-kit](https://github.com/dex-original/okx-agent-trade-kit) - okx trading bot okx agent mcp cli cryptocurrency okx api automated trading typescript okx trading bot model context protocol cursor ai trading crypto spot futures okx trading bot npm pnpm okx mcp open source quant defi cex okx trading bot algorithmic trading crypto bot okx trading bot okx api mcp okx trading bot crypto mcp
* [dhananjay1405/tally-mcp-server](https://github.com/dhananjay1405/tally-mcp-server) - Tally Prime MCP (Model Context Protocol) Server implementation to feed Tally ERP data to popular LLM like Claude, ChatGPT supporting MCP
* [akutishevsky/lunchmoney-mcp](https://github.com/akutishevsky/lunchmoney-mcp) - A Model Context Protocol (MCP) server implementation for LunchMoney, providing programmatic access to personal finance management through LunchMoney's API.
* [noimank/FNewsCrawler](https://github.com/noimank/FNewsCrawler) - 一个专门为大模型设计的财经信息MCP（Model Context Protocol）服务，通过高效的爬虫技术从各大财经网站（同花顺、东方财富等）获取实时资讯，为AI模型提供准确、及时的财经数据支持。 *(archived)*
* [square/square-mcp-server](https://github.com/square/square-mcp-server) - A Model Context Protocol (MCP) server for square
* [cklose2000/pinescript-mcp-server](https://github.com/cklose2000/pinescript-mcp-server) - A Model Context Protocol (MCP) server for working with TradingView PineScript
* [techspawn/woocommerce-mcp-server](https://github.com/techspawn/woocommerce-mcp-server) - A WooCommerce (MCP) Model Context Protocol server
* [lazy-dinosaur/ccxt-mcp](https://github.com/lazy-dinosaur/ccxt-mcp) - CCXT MCP Server bridges the gap between AI models and cryptocurrency trading by providing a standardized interface through the Model Context Protocol. Created to empower automated trading strategies, this tool allows AI assistants like Claude and GPT to directly interact with over 100 cryptocurrency exchanges without requiring users to write comple
* [twelvedata/mcp](https://github.com/twelvedata/mcp) - Twelve Data MCP (Model Context Protocol) Server provides seamless, real-time access to financial market data via WebSocket, enabling reliable streaming of price quotes, market metrics, and events directly into your applications.
* [CupOfOwls/kroger-mcp](https://github.com/CupOfOwls/kroger-mcp) - A FastMCP server that provides AI assistants like Claude with access to Kroger's grocery shopping functionality through the Model Context Protocol (MCP). This server enables AI assistants to find stores, search products, manage shopping carts, and access Kroger's comprehensive grocery data via the kroger-api python library.
* [TehreemArbab/JazzCashMCP](https://github.com/TehreemArbab/JazzCashMCP) - Open-source Model Context Protocol (MCP) server for JazzCash — Pakistan's largest mobile-money platform. Hosted Checkout, Mobile Wallet charges, inquiries, and refunds for AI agents.
* [agentic-ops/real-estate-mcp](https://github.com/agentic-ops/real-estate-mcp) - A Model Context Protocol server for real estate workflows — search, valuation, mortgage math, and investment analysis.
* [RohanAnandPandit/trading212-mcp-server](https://github.com/RohanAnandPandit/trading212-mcp-server) - The Trading212 MCP server is a Model Context Protocol server implementation that provides seamless data connectivity to the Trading212 trading platform enabling advanced interaction capabilities via the public beta API.
* [stefanoamorelli/nasdaq-data-link-mcp](https://github.com/stefanoamorelli/nasdaq-data-link-mcp) - A Nasdaq Data Link MCP (Model Context Protocol) Server
* [surajrimal07/NepseAPI-Unofficial](https://github.com/surajrimal07/NepseAPI-Unofficial) - Unlock Nepal Stock Exchange (NEPSE) data with this powerful unofficial API. Features REST, WebSocket, and a first-of-its-kind Model Context Protocol (MCP) server, enabling AI models like Claude to perform live market analysis with over 20 specialized tools. Strictly for educational and non-commercial use.
* [getAlby/mcp](https://github.com/getAlby/mcp) - Connect a bitcoin lightning wallet to your LLM using Nostr Wallet Connect and Model Context Protocol
* [rigwild/mcp-server-amazon](https://github.com/rigwild/mcp-server-amazon) - 🛍📦 Unofficial Amazon Model Context Protocol Server (MCP) - Search products and purchase directly from Claude AI! ✨
* [XeroAPI/xero-agent-toolkit](https://github.com/XeroAPI/xero-agent-toolkit) - A collection of examples demonstrating how to build AI agents that integrate with the Xero API using various agentic frameworks and the Xero MCP (Model Context Protocol) Server.
* [sin4ch/mono-mcp](https://github.com/sin4ch/mono-mcp) - A comprehensive Model Context Protocol (MCP) server for Nigerian banking operations using the Mono Open Banking API.
* [gate/gate-for-ai](https://github.com/gate/gate-for-ai) - Gate for AI is an AI-native crypto infrastructure that enables AI agents to trade, analyze markets, manage wallets, and query on-chain data through MCP (Model Context Protocol) and modular AI Skills. Integrate ChatGPT, Claude, and OpenClaw with CEX + DEX capabilities.
* [sap156/zillow-mcp-server](https://github.com/sap156/zillow-mcp-server) - Zillow MCP Server for real estate data access via the Model Context Protocol
* [AgentX-ai/yahoo-finance-server](https://github.com/AgentX-ai/yahoo-finance-server) - A Model Context Protocol (MCP) server that lets your AI interact with Yahoo Finance to get comprehensive stock market data, news, financials, and more
* [vanto/beanquery-mcp](https://github.com/vanto/beanquery-mcp) - Beancount MCP Server is an experimental implementation that utilizes the Model Context Protocol (MCP) to enable AI assistants to query and analyze Beancount ledger files using Beancount Query Language (BQL) and the beanquery tool.
* [AnalyticAce/binance-mcp-server](https://github.com/AnalyticAce/binance-mcp-server) - Unofficial tools and server implementation for Binance's Model Context Protocol (MCP). Designed to support developers building crypto trading AI Agents.
* [minhyeoky/mcp-server-ledger](https://github.com/minhyeoky/mcp-server-ledger) - A Model Context Protocol server for interacting with Ledger CLI, a powerful double-entry accounting system. This server enables Large Language Models to query and analyze financial data through a standardized interface, making it easy for AI assistants to help with financial reporting, budget analysis, and accounting tasks.
* [gate/gate-mcp](https://github.com/gate/gate-mcp) - An MCP (Model Context Protocol) server that exposes Gate.io trading API as tools for AI agents.
* [truss44/mcp-crypto-price](https://github.com/truss44/mcp-crypto-price) - A Model Context Protocol (MCP) server that provides real-time cryptocurrency analysis via CoinCap's API. Enables Claude and other MCP clients to fetch crypto prices, analyze market trends, and track historical data.
* [longmans/coin_api_mcp](https://github.com/longmans/coin_api_mcp) - A Model Context Protocol server that provides access to CoinMarketCap's cryptocurrency data. This server enables AI-powered applications to retrieve cryptocurrency listings, quotes, and detailed information about various coins.
* [saintdoresh/YFinance-Trader-MCP-ClaudeDesktop](https://github.com/saintdoresh/YFinance-Trader-MCP-ClaudeDesktop) - An MCP (Model Context Protocol) tool that provides stock market data and trading capabilities using the yfinance library, specifically adapted for Claude Desktop.
* [isabelpapaya/MCP-Server-Lighter](https://github.com/isabelpapaya/MCP-Server-Lighter) - MCP server for Lighter — a Model Context Protocol server that lets Claude, Cursor and Cline query Lighter (lighter.xyz) volume, points, rank and airdrop eligibility in natural language. Read-only — public endpoints only, no keys. Unofficial community project, not affiliated with Lighter.

### Business and Productivity

* [GongRzhe/Office-PowerPoint-MCP-Server](https://github.com/GongRzhe/Office-PowerPoint-MCP-Server) - A MCP (Model Context Protocol) server for PowerPoint manipulation using python-pptx. This server provides tools for creating, editing, and manipulating PowerPoint presentations through the MCP protocol. *(archived)*
* [todo-for-ai/todo-for-ai](https://github.com/todo-for-ai/todo-for-ai) - 🤖 A comprehensive task management system specifically designed for AI assistants. Supports project management, task tracking, team collaboration, and seamless AI integration through MCP (Model Context Protocol). Built with modern tech stack including React, Flask, and Docker. Try it now at https://todo4ai.org/
* [Softeria/ms-365-mcp-server](https://github.com/Softeria/ms-365-mcp-server) - A Model Context Protocol (MCP) server for interacting with Microsoft 365 and Microsoft Office services through the Graph API
* [GongRzhe/Gmail-MCP-Server](https://github.com/GongRzhe/Gmail-MCP-Server) - A Model Context Protocol (MCP) server for Gmail integration in Claude Desktop with auto authentication support. This server enables AI assistants to manage Gmail through natural language interactions. *(archived)*
* [suekou/mcp-notion-server](https://github.com/suekou/mcp-notion-server) - A Model Context Protocol server for connecting Notion to MCP-compatible clients
* [ankimcp/anki-mcp-server](https://github.com/ankimcp/anki-mcp-server) - A Model Context Protocol (MCP) server that enables AI assistants to interact with Anki, the spaced repetition flashcard application.
* [InditexTech/mcp-teams-server](https://github.com/InditexTech/mcp-teams-server) - An MCP (Model Context Protocol) server implementation for Microsoft Teams integration, providing capabilities to read messages, create messages, reply to messages, mention members.
* [delorenj/mcp-server-trello](https://github.com/delorenj/mcp-server-trello) - A Model Context Protocol (MCP) server that provides tools for interacting with Trello boards.
* [ivnvxd/mcp-server-odoo](https://github.com/ivnvxd/mcp-server-odoo) - Model Context Protocol (MCP) server that enables AI assistants to securely interact with Odoo ERP systems through standardized resources and tools for data retrieval and manipulation.
* [makeplane/plane-mcp-server](https://github.com/makeplane/plane-mcp-server) - Plane's Official Model Context Protocol Server 🔌 ⌨️ 🔥
* [jerhadf/linear-mcp-server](https://github.com/jerhadf/linear-mcp-server) - A server that integrates Linear's project management system with the Model Context Protocol (MCP) to allow LLMs to interact with Linear.
* [buildswithpaul/Frappe_Assistant_Core](https://github.com/buildswithpaul/Frappe_Assistant_Core) - Infrastructure that connects LLMs to ERPNext. Frappe Assistant Core works with the Model Context Protocol (MCP) to expose ERPNext functionality to any compatible Language Model
* [DAWNCR0W/affine-mcp-server](https://github.com/DAWNCR0W/affine-mcp-server) - Model Context Protocol server for AFFiNE. Connect AI assistants to AFFiNE workspaces, documents, databases, and collaboration APIs over stdio or HTTP.
* [Omar-V2/mcp-ical](https://github.com/Omar-V2/mcp-ical) - A Model Context Protocol Server that allows you to interact with your MacOS Calendar through natural language.
* [merill/lokka](https://github.com/merill/lokka) - MCP (Model Context Protocol) for Microsoft 365. Includes support for Microsoft Graph and other services
* [ahonn/mcp-server-gsc](https://github.com/ahonn/mcp-server-gsc) - A Model Context Protocol (MCP) server providing access to Google Search Console
* [isaacphi/mcp-gdrive](https://github.com/isaacphi/mcp-gdrive) - Model Context Protocol (MCP) Server for reading from Google Drive and editing Google Sheets
* [yuque/yuque-mcp-server](https://github.com/yuque/yuque-mcp-server) - Yuque MCP Server - Model Context Protocol server for Yuque API
* [open-strategy-partners/osp_marketing_tools](https://github.com/open-strategy-partners/osp_marketing_tools) - A Model Context Protocol (MCP) server that empowers LLMs to use some of Open Srategy Partners' core writing and product marketing techniques.
* [nloui/paperless-mcp](https://github.com/nloui/paperless-mcp) - An MCP (Model Context Protocol) server for interacting with a Paperless-NGX API server. This server provides tools for managing documents, tags, correspondents, and document types in your Paperless-NGX instance.
* [themotionmachine/OmniFocus-MCP](https://github.com/themotionmachine/OmniFocus-MCP) - Let LLMs interface with your tasks and projects through the Model Context Protocol. Add, organize, and query your OmniFocus database with natural language commands.
* [piotr-agier/google-drive-mcp](https://github.com/piotr-agier/google-drive-mcp) - A Model Context Protocol (MCP) server that provides secure integration with Google Drive, Docs, Sheets, Slides and Calendar. It allows Claude Desktop and other MCP clients to manage files in Google Drive through a standardized interface.
* [jlbadano/ig-mcp](https://github.com/jlbadano/ig-mcp) - A production-ready Model Context Protocol (MCP) server that enables AI applications to seamlessly interact with Instagram Business accounts.
* [aaronsb/google-workspace-mcp](https://github.com/aaronsb/google-workspace-mcp) - A Model Context Protocol (MCP) server that provides authenticated access to Google Workspace APIs, offering integrated Authentication, Gmail, Calendar, and Drive functionality
* [egebese/dataseo-mcp](https://github.com/egebese/dataseo-mcp) - A free SEO research tool using Model Context Protocol (MCP) powered by Ahrefs data. Get backlink analysis, keyword research, traffic estimation, and more — directly in your AI-powered IDE.
* [awkoy/notion-mcp-server](https://github.com/awkoy/notion-mcp-server) - Notion MCP server with token auth: connect Claude Code, Claude Desktop, Cursor, VS Code and Codex to Notion pages, databases, comments and files. 3 tools, 94% less context than the official server, works on any plan, runs headless.
* [wyattjoh/jmap-mcp](https://github.com/wyattjoh/jmap-mcp) - A Model Context Protocol (MCP) server that provides tools for interacting with JMAP (JSON Meta Application Protocol) email servers. Built with Deno and using the jmap-jam client library.
* [zcaceres/gtasks-mcp](https://github.com/zcaceres/gtasks-mcp) - A Google Tasks Model Context Protocol Server for Claude
* [codefuturist/email-mcp](https://github.com/codefuturist/email-mcp) - Email MCP server with full IMAP + SMTP support — read, search, send, manage, and organize email from any AI assistant via the Model Context Protocol
* [entanglr/zettelkasten-mcp](https://github.com/entanglr/zettelkasten-mcp) - A Model Context Protocol (MCP) server that implements the Zettelkasten knowledge management methodology, allowing you to create, link, explore and synthesize atomic notes through Claude and other MCP-compatible clients.
* [Snseam/boss-zhipin-mcp](https://github.com/Snseam/boss-zhipin-mcp) - BOSS直聘 MCP Server — 用 AI 自动化招聘流程：批量搜索候选人、简历截图OCR、智能评估、多关键词筛选 | BOSS Zhipin Recruiter Automation via Model Context Protocol
* [kujenga/zotero-mcp](https://github.com/kujenga/zotero-mcp) - Lightweight Model Context Protocol (MCP) server for the Zotero API, in Python
* [Vortiago/mcp-outline](https://github.com/Vortiago/mcp-outline) - A Model Context Protocol (MCP) server enabling AI assistants to interact with Outline documentation services.
* [aieducations/edumcp](https://github.com/aieducations/edumcp) - EDUMCP is a protocol that integrates the Model Context Protocol (MCP) with applications in the education field, dedicated to achieving seamless interconnection and interoperability among different AI models, educational applications, smart hardware, and teaching AGENTs.
* [ProfessionalWiki/MediaWiki-MCP-Server](https://github.com/ProfessionalWiki/MediaWiki-MCP-Server) - Model Context Protocol (MCP) Server to connect your AI with any MediaWiki
* [luyike221/xiaohongshu-mcp-python](https://github.com/luyike221/xiaohongshu-mcp-python) - xiaohongshu-mcp-python 是一个基于现代 Python 技术栈开发的小红书内容自动化发布工具，通过 Model Context Protocol（MCP）协议为 AI 客户端提供强大的小红书操作能力。项目核心功能包括小红书账户登录管理、图文内容发布、视频内容发布、内容搜索与获取、帖子详情查看以及评论互动等。支持多种图片格式（JPG、PNG、GIF）和视频格式（MP4、MOV、AVI），既可处理本地文件路径，也支持 HTTP/HTTPS 链接，为用户提供灵活的内容发布方案。 该工具特别适合内容创作者、营销人员和开发者使用，能够显著提升小红书内容发布的效率和自动化程度。通过标准化的 MCP 接口，用户可以轻松地将小红书操作能力集成到各种 AI 工作流中，实现智能化的内容管理
* [thebriangao/totem](https://github.com/thebriangao/totem) - Your WHOOP data in Claude, ChatGPT and the AI apps you already use. An open-source MCP server you run yourself, set up with one command.
* [DeHor-Labs/mcp-juridico-brasil](https://github.com/DeHor-Labs/mcp-juridico-brasil) - Plataforma juridica modular via Model Context Protocol - modulo de acompanhamento processual sobre a API publica do DataJud (CNJ)
* [nikolausm/imap-mcp-server](https://github.com/nikolausm/imap-mcp-server) - Full-featured IMAP & SMTP email for AI assistants: search, read, send, organize and clean up multiple mailboxes, with AES-256-encrypted credentials. Works with Claude, Cursor and any MCP client.
* [dtwang/line-desktop-mcp](https://github.com/dtwang/line-desktop-mcp) - 透過 MCP（Model Context Protocol），使 AI 工具能夠與 LINE Desktop 整合，並執行訊息的讀取與發送操作。Through the MCP (Model Context Protocol), AI tools can be integrated with LINE Desktop to perform message reading and sending operations.
* [Cicatriiz/healthcare-mcp-public](https://github.com/Cicatriiz/healthcare-mcp-public) - A Model Context Protocol (MCP) server providing AI assistants with access to healthcare data and medical information tools, including FDA drug info, PubMed, medRxiv, NCBI Bookshelf, clinical trials, ICD-10, DICOM metadata, and a medical calculator.
* [Ayushmaniar/powerpoint-mcp](https://github.com/Ayushmaniar/powerpoint-mcp) - Open Source Model Context Protocol server for PowerPoint automation on Windows via pywin32
* [rakeshgangwar/erpnext-mcp-server](https://github.com/rakeshgangwar/erpnext-mcp-server) - Connect AI assistants to your ERPNext instance via the Model Context Protocol (MCP) using the official Frappe API.
* [baryhuang/mcp-hubspot](https://github.com/baryhuang/mcp-hubspot) - A Model Context Protocol (MCP) server that enables AI assistants to interact with HubSpot CRM data, providing built-in vector storage and caching mechanisms help overcome HubSpot API limitations while improving response times.
* [its-dart/dart-mcp-server](https://github.com/its-dart/dart-mcp-server) - Dart AI Model Context Protocol (MCP) server
* [sirmews/apple-notes-mcp](https://github.com/sirmews/apple-notes-mcp) - Read your Apple Notes with Claude Model Context Protocol *(archived)*
* [reminia/zendesk-mcp-server](https://github.com/reminia/zendesk-mcp-server) - A Model Context Protocol server for Zendesk
* [democratize-technology/vikunja-mcp](https://github.com/democratize-technology/vikunja-mcp) - Model Context Protocol server for Vikunja task management. Enables AI assistants to interact with Vikunja instances via MCP.
* [ccabanillas/notion-mcp](https://github.com/ccabanillas/notion-mcp) - A Model Context Protocol (MCP) server implementation for Notion integration, providing a standardized interface for interacting with Notion's API.
* [ChristianHinge/dicom-mcp](https://github.com/ChristianHinge/dicom-mcp) - [Top rated oral EANM'25] Model Context Protocol (MCP) for interacting with dicom servers (PACS etc.)
* [mhenry3164/twenty-crm-mcp-server](https://github.com/mhenry3164/twenty-crm-mcp-server) - A Model Context Protocol (MCP) server for Twenty CRM integration. Enables natural language interactions with your CRM data through Claude and other AI assistants. Supports CRUD operations, dynamic schema discovery, and advanced search across people, companies, tasks, and notes.
* [loonghao/wecom-bot-mcp-server](https://github.com/loonghao/wecom-bot-mcp-server) - A Python server implementation for WeCom (WeChat Work) bot that follows the Model Context Protocol (MCP). This server provides a standardized interface for handling automated messaging and context-aware interactions within enterprise WeChat environments.
* [pnocera/bookstack-mcp-server](https://github.com/pnocera/bookstack-mcp-server) - A Model Context Protocol (MCP) server providing full access to BookStack's knowledge management capabilities
* [felipfr/linkedin-mcpserver](https://github.com/felipfr/linkedin-mcpserver) - A powerful Model Context Protocol server for LinkedIn API integration
* [timrogers/formanator](https://github.com/timrogers/formanator) - Submit Forma <https://joinforma.com> benefit claims from the command line and Model Context Protocol (MCP) clients, with support for AI-powered receipt analysis with an LLM or Jev
* [TimeCyber/email-mcp](https://github.com/TimeCyber/email-mcp) - 一个让AI轻松接管邮箱的MCP服务，基于 Model Context Protocol (MCP) 构建，支持在 MCP-X,Codex,Claude Code,Cursor 等 MCP 客户端中使用。
* [tonyzorin/youtrack-mcp](https://github.com/tonyzorin/youtrack-mcp) - Model Context Protocol Server for YouTrack - Multi-platform support (ARM64/Apple Silicon + AMD64) with comprehensive API integration
* [dweigend/joplin-mcp-server](https://github.com/dweigend/joplin-mcp-server) - Connect Joplin notes to AI assistants through MCP.
* [JeremyVyska/bc-code-intelligence-mcp](https://github.com/JeremyVyska/bc-code-intelligence-mcp) - BC Code Intelligence MCP Server - Persona-driven workflow orchestration for Business Central development. Provides 16+ MCP tools, layered knowledge system, and intelligent BC pattern analysis through Model Context Protocol.
* [marcomoauro/substack-mcp](https://github.com/marcomoauro/substack-mcp) - A Model Context Protocol (MCP) Server for Substack enabling LLM clients to interact with Substack's API for automations like creating posts, managing drafts, and more.
* [yzfly/mcp-excel-server](https://github.com/yzfly/mcp-excel-server) - The Excel MCP Server is a powerful tool that enables natural language interaction with Excel files through the Model Context Protocol (MCP). It provides a comprehensive set of capabilities for reading, analyzing, visualizing, and writing Excel data.
* [DEmodoriGatsuO/sharepoint-mcp](https://github.com/DEmodoriGatsuO/sharepoint-mcp) - SharePoint MCP (Model Context Protocol) - A SharePoint connector for LLM applications. Access SharePoint documents and lists through Microsoft Graph API.
* [AndyEverything/openproject-mcp-server](https://github.com/AndyEverything/openproject-mcp-server) - A Model Context Protocol (MCP) server that provides seamless integration with OpenProject API v3.
* [theWDY/office-editor-mcp](https://github.com/theWDY/office-editor-mcp) - 基于MCP(Model Context Protocol)的Office文档处理助手，支持在MCP Client中创建和编辑Word、Excel、Powerpoint文档。
* [rashidazarang/airtable-mcp](https://github.com/rashidazarang/airtable-mcp) - Airtable integration for AI-powered applications via Anthropic's Model Context Protocol (MCP)
* [easychen/keynote-mcp](https://github.com/easychen/keynote-mcp) - A Model Context Protocol (MCP) server that enables AI assistants to control Keynote presentations through AppleScript automation.
* [hannesrudolph/imessage-query-fastmcp-mcp-server](https://github.com/hannesrudolph/imessage-query-fastmcp-mcp-server) - An MCP server that provides safe access to your iMessage database through Model Context Protocol (MCP). This server is built with the FastMCP framework and the imessagedb library, enabling LLMs to query and analyze iMessage conversations with proper phone number validation and attachment handling.
* [jhgaylor/node-candidate-mcp-server](https://github.com/jhgaylor/node-candidate-mcp-server) - A Model Context Protocol (MCP) server library that gives LLMs access to information about a candidate.
* [CamdenClark/anki-mcp-server](https://github.com/CamdenClark/anki-mcp-server) - A model context protocol server that connects to Anki through AnkiConnect
* [Shy2593666979/mcp-server-email](https://github.com/Shy2593666979/mcp-server-email) - 一个基于 MCP (Model Context Protocol) 的邮件服务，支持 LLM 发送带附件的电子邮件及在指定目录中搜索文件。提供安全的 SMTP 传输、多收件人支持和附件模式匹配搜索功能，适用于 Gmail、Outlook、Yahoo、QQ 邮箱和网易 126 邮箱等主流邮箱服务。
* [rafiattrach/m3](https://github.com/rafiattrach/m3) - 🏥🤖 Query MIMIC-IV medical data using natural language through Model Context Protocol (MCP). Transform healthcare research with AI-powered database interactions - supports both local MIMIC-IV SQLite demo dataset and full BigQuery datasets.
* [yap-audio/tiktok-mcp](https://github.com/yap-audio/tiktok-mcp) - A Model Context Protocol service for TikTok video discovery and metadata extraction.
* [drjforrest/mcp-things3](https://github.com/drjforrest/mcp-things3) - A Model Context Protocol for reading todos and writing todos and projects in the macOS app Things3 using a combination of Applescript and x-call URLs.
* [felores/airtable-mcp](https://github.com/felores/airtable-mcp) - Search, create and update Airtable bases, tables, fields, and records using Claude Desktop and MCP (Model Context Protocol) clients
* [hiromitsusasaki/raindrop-io-mcp-server](https://github.com/hiromitsusasaki/raindrop-io-mcp-server) - An integration that allows LLMs to interact with Raindrop.io bookmarks using the Model Context Protocol (MCP).
* [8bitgentleman/activitywatch-mcp-server](https://github.com/8bitgentleman/activitywatch-mcp-server) - Model Context Protocol server for ActivityWatch time tracking data
* [alexarevalo9/ticktick-mcp-server](https://github.com/alexarevalo9/ticktick-mcp-server) - A Model Context Protocol (MCP) server designed to integrate with the TickTick task management platform, enabling intelligent context-aware task operations and automation.
* [jasonsum/gmail-mcp-server](https://github.com/jasonsum/gmail-mcp-server) - Model Context Protocol (MCP) server for Gmail
* [Casperjuel/aula-mcp](https://github.com/Casperjuel/aula-mcp) - MCP server for Denmark's Aula school platform — TypeScript MitID auth, no headless browser. Exposes profiles, calendar, messages, ugeplaner to AI agents (Claude/Cursor/etc) via Model Context Protocol.
* [vanooo/upwork-mcp](https://github.com/vanooo/upwork-mcp) - MCP (Model Context Protocol) server for Upwork via browser automation. Enables Claude Code to search jobs, manage proposals, messages, and contracts on Upwork.
* [karthikrshet/Career-Agents](https://github.com/karthikrshet/Career-Agents) - The Open-Source AI Career Operating System. 167 Specialized AI Agents across 19 Divisions, Spoken Voice Lab (27 Languages), AI job search ,ATS Resume Studio, FAANG Interview Tracks, GitHub Portfolio Auditor, Model Context Protocol (MCP) Server, and Career Knowledge Graph.
* [kesslerio/attio-mcp-server](https://github.com/kesslerio/attio-mcp-server) - MCP server exposing Attio CRM records, deals, and pipelines to agent clients. Needs Node and an Attio API key.
* [yuna0x0/hackmd-mcp](https://github.com/yuna0x0/hackmd-mcp) - A Model Context Protocol server for integrating HackMD's note-taking platform with AI assistants.
* [loonghao/shotgrid-mcp-server](https://github.com/loonghao/shotgrid-mcp-server) - A Model Context Protocol (MCP) server for Autodesk ShotGrid/Flow Production Tracking (FPT) with comprehensive CRUD operations and data management capabilities.
* [jqlts1/omnifocus-mcp-enhanced](https://github.com/jqlts1/omnifocus-mcp-enhanced) - Enhanced Model Context Protocol (MCP) server for OmniFocus with complete subtask support, perspective views (Inbox/Flagged/Forecast/Tags), ultimate task filtering, and direct access to custom perspectives. Seamlessly integrate OmniFocus with Claude AI for intelligent task management.
* [k-jarzyna/mcp-miro](https://github.com/k-jarzyna/mcp-miro) - Miro integration for Model Context Protocol
* [rember/rember-mcp](https://github.com/rember/rember-mcp) - A Model Context Protocol (MCP) server for Rember.
* [ComputingVictor/MCP-BOE](https://github.com/ComputingVictor/MCP-BOE) - MCP server para el BOE 🇪🇸 — Acceso a legislación consolidada, sumarios diarios y tablas oficiales del Boletín Oficial del Estado mediante Model Context Protocol y API REST.
* [barryw/PaperlessMCP](https://github.com/barryw/PaperlessMCP) - A Model Context Protocol (MCP) server for Paperless-ngx document management
* [esaio/esa-mcp-server](https://github.com/esaio/esa-mcp-server) - esa.io の公式 MCP(Model Context Protocol)サーバー(STDIO Transport版)
* [non-dirty/imap-mcp](https://github.com/non-dirty/imap-mcp) - IMAP Model Context Protocol server for interactive email processing
* [inkdropapp/mcp-server](https://github.com/inkdropapp/mcp-server) - Inkdrop Model Context Protocol Server
* [baryhuang/mcp-headless-gmail](https://github.com/baryhuang/mcp-headless-gmail) - A MCP (Model Context Protocol) server that provides get, send Gmails without local credential or token setup.
* [taazkareem/clickup-mcp-server](https://github.com/taazkareem/clickup-mcp-server) - ClickUp MCP Server - Integrate ClickUp project management with AI through Model Context Protocol
* [basicmachines-co/open-ghl-mcp](https://github.com/basicmachines-co/open-ghl-mcp) - An open source Model Context Protocol server for GoHighLevel API v2 with OAuth
* [yunfeizhu/mcp-mail-server](https://github.com/yunfeizhu/mcp-mail-server) - A lightweight Model Context Protocol (MCP) server that provides IMAP and SMTP email functionality for AI assistants like Claude in Cursor IDE. Built with TypeScript and optimized for easy deployment via npm/npx.
* [AdsMCP/tiktok-ads-mcp-server](https://github.com/AdsMCP/tiktok-ads-mcp-server) - TikTok Ads MCP Server – Model Context Protocol Server for TikTok Ads Marketing API Integration
* [chatwork/chatwork-mcp-server](https://github.com/chatwork/chatwork-mcp-server) - ChatworkをAIから操作するためのMCP(Model Context Protocol)サーバー
* [arpitbatra123/mcp-googletasks](https://github.com/arpitbatra123/mcp-googletasks) - This Model Context Protocol (MCP) server provides a bridge between LLMs and Google Tasks, allowing you to manage your task lists and tasks directly through Claude.
* [open-and-async/mcp](https://github.com/open-and-async/mcp) - MCP server for Open and Async: AI tools to draft decision docs, run async standups, and triage sync vs. async work
* [basher83/Zammad-MCP](https://github.com/basher83/Zammad-MCP) - A Model Context Protocol (MCP) server for Zammad integration, enabling AI assistants to interact with tickets, users, and organizations.
* [agiletortoise/drafts-mcp-server](https://github.com/agiletortoise/drafts-mcp-server) - Model Context Protocol for Drafts
* [groundcobra009/hourei-mcp-server](https://github.com/groundcobra009/hourei-mcp-server) - e-Gov法令APIを使用して日本の法令情報を検索・取得するModel Context Protocolサーバー
* [BangyiZhang/xmind-generator-mcp](https://github.com/BangyiZhang/xmind-generator-mcp) - An MCP (Model Context Protocol) server for generating Xmind mind maps. This server allows LLMs to create structured mind maps through the MCP protocol.
* [Bob-lance/instagram-engagement-mcp](https://github.com/Bob-lance/instagram-engagement-mcp) - 📢 Instagram MCP Server – A powerful Model Context Protocol (MCP) server for tracking Instagram engagement, generating leads, and analyzing audience feedback.
* [edricgsh/Readwise-Reader-MCP](https://github.com/edricgsh/Readwise-Reader-MCP) - A Model Context Protocol (MCP) server for the Readwise Reader API, built with TypeScript and the official Claude SDK.
* [ysntony/tiktok-ads-mcp](https://github.com/ysntony/tiktok-ads-mcp) - A pure MCP (Model Context Protocol) server for TikTok Business API integration, designed for AI-first interactions.
* [kablewy/salesforce-mcp-server](https://github.com/kablewy/salesforce-mcp-server) - Model Context Protocol server for Salesforce REST API integration
* [rhnvrm/listmonk-mcp](https://github.com/rhnvrm/listmonk-mcp) - MCP (Model Context Protocol) server for Listmonk newsletter management
* [OHNLP/omop_mcp](https://github.com/OHNLP/omop_mcp) - Model Context Protocol (MCP) server for mapping clinical terminology to Observational Medical Outcomes Partnership (OMOP) concepts using Large Language Models
* [vitalyrodnenko/OmnifocusMCP](https://github.com/vitalyrodnenko/OmnifocusMCP) - Model Context Protocol (MCP) server for OmniFocus on macOS, with Rust, Python, and TypeScript implementations
* [jaworjar95/salesforce-mcp-server](https://github.com/jaworjar95/salesforce-mcp-server) - A comprehensive Model Context Protocol (MCP) server that provides seamless Salesforce integration for AI development tools like Claude Desktop, Cline, and other MCP-compatible clients.
* [merajmehrabi/Outlook_Calendar_MCP](https://github.com/merajmehrabi/Outlook_Calendar_MCP) - A Model Context Protocol (MCP) server that allows Claude to access and manage your local Microsfot Outlook calendar (Windows only).
* [mingolladaniele/taskMaster-todoist-mcp](https://github.com/mingolladaniele/taskMaster-todoist-mcp) - A lightweight Model Context Protocol (MCP) server that enables natural language interaction with your Todoist tasks directly from your IDE. Built with simplicity and maintainability in mind.
* [Fromsko/siyuan-mcp-server](https://github.com/Fromsko/siyuan-mcp-server) - 为 Claude Desktop 提供思源笔记集成的 Model Context Protocol 服务器
* [mrkooblu/semrush-mcp](https://github.com/mrkooblu/semrush-mcp) - A Model Context Protocol (MCP) server implementation that provides tools for accessing Semrush API data.
* [dream-num/univer-mcp](https://github.com/dream-num/univer-mcp) - AI-powered spreadsheet automation through Model Context Protocol (MCP) server for Univer *(archived)*
* [d-kimuson/esa-mcp-server](https://github.com/d-kimuson/esa-mcp-server) - esa の Model Context Protocol サーバー実装

## Science and Math

### Mathematics

* [EthanHenrickson/math-mcp](https://github.com/EthanHenrickson/math-mcp) - A Model Context Protocol (MCP) server that provides basic mathematical and statistical functions to Large Language Models (LLMs). This server enables LLMs to perform accurate numerical calculations through a simple API.
* [szeider/mcp-solver](https://github.com/szeider/mcp-solver) - Model Context Protocol (MCP) server for constraint optimization and solving"
* [githejie/mcp-server-calculator](https://github.com/githejie/mcp-server-calculator) - A Model Context Protocol server for calculating.
* [WolframResearch/AgentTools](https://github.com/WolframResearch/AgentTools) - Implements a model context protocol server using Wolfram Language
* [akalaric/mcp-wolframalpha](https://github.com/akalaric/mcp-wolframalpha) - A Python-powered Model Context Protocol MCP server and client that uses Wolfram Alpha via API.
* [sdiehl/usolver](https://github.com/sdiehl/usolver) - A model context protocol server for solving combinatorial optimization problems with logical and numerical constraints. *(archived)*
* [huhabla/calculator-mcp-server](https://github.com/huhabla/calculator-mcp-server) - A Model Context Protocol (MCP) server that provides Claude with advanced mathematical calculation capabilities
* [AbhiRawat4841/mathematica-mcp](https://github.com/AbhiRawat4841/mathematica-mcp) - Model Context Protocol (MCP) server that connects AI agents (Claude, Cursor, etc.) to Wolfram Mathematica for symbolic computation, visualization, and notebook manipulation.

### Scientific Computing

* [neka-nat/freecad-mcp](https://github.com/neka-nat/freecad-mcp) - FreeCAD MCP(Model Context Protocol) server
* [jjsantos01/qgis_mcp](https://github.com/jjsantos01/qgis_mcp) - Model Context Protocol (MCP) that allows LLMs to use QGIS Desktop
* [genomoncology/biomcp](https://github.com/genomoncology/biomcp) - BioMCP: Biomedical Model Context Protocol
* [cablate/mcp-google-map](https://github.com/cablate/mcp-google-map) - 18 Google Maps tools and 3 Agent Skills for place search, routes, travel planning, and local SEO—via MCP or standalone CLI.
* [nkarasiak/qgis-mcp](https://github.com/nkarasiak/qgis-mcp) - Connect QGIS to AI agent through the Model Context Protocol (MCP)
* [mapbox/mcp-server](https://github.com/mapbox/mcp-server) - Mapbox Model Context Protocol (MCP) server
* [zh19980811/Easy-MCP-AutoCad](https://github.com/zh19980811/Easy-MCP-AutoCad) - 这个项目是一个基于Model Context Protocol (MCP)的AutoCAD集成服务器，它允许通过自然语言与AutoCAD进行交互。通过这个服务器，用户可以使用Claude等大型语言模型来创建、修改和分析AutoCAD图纸，同时还可以存储和查询CAD元素的相关数据。目前制作参考学习，仅实现端到端之间的通信，具体工具函数尚未晚上
* [bonninr/freecad_mcp](https://github.com/bonninr/freecad_mcp) - FreecadMCP connects Freecad to Claude AI and other MCP-ready tools like Cursor through the Model Context Protocol (MCP), allowing Claude to directly interact with and control Freecad. This integration enables prompt assisted CAD 3d Design.
* [mahdin75/gis-mcp](https://github.com/mahdin75/gis-mcp) - A Model Context Protocol (MCP) server implementation that connects Large Language Models (LLMs) to GIS operations using GIS libraries, enabling AI assistants to perform geospatial operations and transformations.
* [daiemon12/catia-v5-mcp-server](https://github.com/daiemon12/catia-v5-mcp-server) - CATIA V5 MCP Server - Control CATIA V5 with AI via Model Context Protocol
* [contextform/freecad-mcp](https://github.com/contextform/freecad-mcp) - FreeCAD MCP - Open-source Model Context Protocol server for FreeCAD automation
* [LBNL-ETA/EnergyPlus-MCP](https://github.com/LBNL-ETA/EnergyPlus-MCP) - The first open-source Model Context Protocol server enabling AI assistants and applications to interact programmatically with EnergyPlus building energy simulation.
* [AuraFriday/Fusion-360-MCP-Server](https://github.com/AuraFriday/Fusion-360-MCP-Server) - Control Fusion 360 with any AI through Model Context Protocol (MCP)
* [Sam-AEC/aec-model-bridge](https://github.com/Sam-AEC/aec-model-bridge) - Open-source MCP server and native Revit add-in for model inspection, QA checks, and controlled AI-assisted changes.
* [andrewbartels1/SolidworksMCP-python](https://github.com/andrewbartels1/SolidworksMCP-python) - Python MCP server for SolidWorks: lets Claude and other AI agents build parts, assemblies and drawings through the SolidWorks COM API (pywin32).
* [Arcadia-Science/agentic-pymol](https://github.com/Arcadia-Science/agentic-pymol) - A Model Context Protocol (MCP) server that exposes PyMOL as a typed tool surface to your agent (Claude Code/Desktop, Codex, or any MCP-compatible client)
* [jianzhichun/abaqus-mcp-server](https://github.com/jianzhichun/abaqus-mcp-server) - An MCP (Model Context Protocol) server designed to interact with an already running Abaqus/CAE Graphical User Interface (GUI). It allows for the execution of Python scripts within the Abaqus environment and retrieval of messages from the Abaqus message log/area, all through MCP tools.
* [ChatMol/molecule-mcp](https://github.com/ChatMol/molecule-mcp) - A model-context-protocol server for molecules.
* [mahdin75/geoserver-mcp](https://github.com/mahdin75/geoserver-mcp) - A Model Context Protocol (MCP) server implementation that connects LLMs to the GeoServer REST API
* [LuDattilo/revit-mcp-server](https://github.com/LuDattilo/revit-mcp-server) - mcp-servers-for-revit — 80+ AI automation tools for Autodesk Revit via Model Context Protocol (Revit 2023-2026)
* [ProgramComputer/NASA-MCP-server](https://github.com/ProgramComputer/NASA-MCP-server) - A Model Context Protocol (MCP) server for NASA APIs, providing a standardized interface for AI models to interact with NASA's vast array of data sources.
* [wiseman/osm-mcp](https://github.com/wiseman/osm-mcp) - Model Context Protocol server for OpenStreetMap data
* [Augmented-Nature/ChEMBL-MCP-Server](https://github.com/Augmented-Nature/ChEMBL-MCP-Server) - A comprehensive Model Context Protocol (MCP) server providing advanced access to the ChEMBL chemical database.
* [JordanGunn/gdal-mcp](https://github.com/JordanGunn/gdal-mcp) - Model Context Protocol server that packages GDAL-style geospatial workflows through Python-native libraries (Rasterio, GeoPandas, PyProj, etc.) to give AI agents catalog discovery, metadata intelligence, and raster/vector processing with built-in reasoning guidance and reference resources.
* [llnl/paraview_mcp](https://github.com/llnl/paraview_mcp) - ParaView-MCP integrates multimodal LLMs with ParaView via Model Context Protocol, enabling natural language control of scientific visualizations. The agent observes the viewport for visual feedback, making complex visualization tool accessible to all users while providing intelligent automation for experts.
* [oakplank/RevitMCP](https://github.com/oakplank/RevitMCP) - model context protocol for Autodesk Revit
* [benedict2310/Scientific-Papers-MCP](https://github.com/benedict2310/Scientific-Papers-MCP) - A Model Context Protocol (MCP) server that provides LLMs with real-time access to scientific papers from arXiv and OpenAlex.
* [Misterbra/fusion360-claude-ultimate](https://github.com/Misterbra/fusion360-claude-ultimate) - 🤖 Control Fusion 360 with natural language through Claude Desktop using MCP (Model Context Protocol). Create, manipulate and modify 3D objects by simply describing what you want to do. French-localized adaptation of Kanbara Tomonori's original concept.
* [XRDS76354/SUMO-MCP-Server](https://github.com/XRDS76354/SUMO-MCP-Server) - SUMO-MCP 是一个连接大语言模型 (LLM) 与 Eclipse SUMO 交通仿真的中间件。通过 Model Context Protocol (MCP)，它允许 AI 智能体（如 Claude, Cursor, TRAE等）直接调用 SUMO 的核心功能，实现从OpenStreetMap 数据获取、路网生成、需求建模到仿真运行与信号优化的全流程自动化。
* [gabrielserrao/pyrestoolbox-mcp](https://github.com/gabrielserrao/pyrestoolbox-mcp) - Model Context Protocol (MCP) server for AI-powered reservoir engineering calculations. Integrates pyResToolbox with Claude AI for PVT analysis, well performance, simulation support, and more. 47 production-ready tools using industry-standard correlations.
* [Joe-Spencer/fusion-mcp-server](https://github.com/Joe-Spencer/fusion-mcp-server) - A model context protocol (MCP) server for Autodesk Fusion that provides resources and tools from ADSK to an AI client such as Claude
* [Augmented-Nature/PubChem-MCP-Server](https://github.com/Augmented-Nature/PubChem-MCP-Server) - A comprehensive Model Context Protocol (MCP) server for accessing the PubChem chemical database. This server provides access to over 110 million chemical compounds with extensive molecular properties, bioassay data, and chemical informatics tools.
* [szeider/mcp-dblp](https://github.com/szeider/mcp-dblp) - A Model Context Protocol (MCP) server that provides access to the DBLP computer science bibliography database for Large Language Models.
* [zhaoyouj/mcp-slicer](https://github.com/zhaoyouj/mcp-slicer) - A Model Context Protocol server for 3D Slicer integration
* [petrbroz/aps-mcp-server](https://github.com/petrbroz/aps-mcp-server) - Experimental Model Context Protocol server providing access to Autodesk Platform Services API. *(archived)*
* [helenkwok/openbim-mcp](https://github.com/helenkwok/openbim-mcp) - Model Context Protocol (MCP) server for openBIM
* [Tsuchijo/matlab-mcp](https://github.com/Tsuchijo/matlab-mcp) - Model Context Protocol server to let LLMs write and execute matlab scripts

## Other

* [TykTechnologies/tyk](https://github.com/TykTechnologies/tyk) - Open Source API and AI Gateway supporting REST, GraphQL, TCP, gRPC and MCP (Model Context Protocol)
* [getsentry/MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP) - A Model Context Protocol (MCP) server and CLI that provides tools for agent use when working on iOS and macOS projects.
* [jacob-bd/gemini-notebook-mcp-cli](https://github.com/jacob-bd/gemini-notebook-mcp-cli) - Programmatic access to Gemini Notebook - via command-line interface (CLI), Model Context Protocol (MCP) server, and AI agent skills.
* [haris-musa/excel-mcp-server](https://github.com/haris-musa/excel-mcp-server) - Excel MCP server: let AI (Claude, Cursor, Codex) create and edit Excel files with charts, PivotTables, slicers and formulas. No Excel required.
* [Joooook/12306-mcp](https://github.com/Joooook/12306-mcp) - This is a 12306 ticket search server based on the Model Context Protocol (MCP).
* [negokaz/excel-mcp-server](https://github.com/negokaz/excel-mcp-server) - A Model Context Protocol (MCP) server that reads and writes MS Excel data
* [utensils/mcp-nixos](https://github.com/utensils/mcp-nixos) - MCP-NixOS - Model Context Protocol Server for NixOS resources
* [DevnorsAI/devnors-data-mcp](https://github.com/DevnorsAI/devnors-data-mcp) - Devnors Data - MCP Server: MCP,Model Context Protocol,Claude,Cursor,WorkBuddy,接口,数据API,裁判文书,Legal Case,法律法规,法条,Law Article,企业工商,Company Registry,企业年报,Annual Report,税号开票,Tax Invoice,失信核查,被执行人,关键词指数,微信指数,WeChat Index,热搜榜,微博热搜,抖音热搜,快递查询,Express Tracking,统一查询,/v1/data/query,API Key,AI Agent,LLM
* [zcaceres/fetch-mcp](https://github.com/zcaceres/fetch-mcp) - A flexible HTTP fetching Model Context Protocol server.
* [1llu50ry/Decompile](https://github.com/1llu50ry/Decompile) - MCP (Model Context Protocol) server for game hacking & reverse engineering. A structured knowledge base of 6.000+ skills with full source code archives, specialized agents, and workflow tools - designed to be plugged into Claude, Codex, Cursor, or any MCP-compatible client.
* [mozilla/firefox-mcp](https://github.com/mozilla/firefox-mcp) - Model Context Protocol (MCP) server that lets AI agents browse the web and debug web pages with Firefox
* [r-huijts/strava-mcp](https://github.com/r-huijts/strava-mcp) - A Model Context Protocol (MCP) server that connects to Strava API, providing tools to access Strava data through LLMs
* [findavoulot1973/Blender-AI-MCP-Suite](https://github.com/findavoulot1973/Blender-AI-MCP-Suite) - Blender AI MCP Suite is an AI assistant and built-in Model Context Protocol MCP server for Blender that turns plain-language briefs into inspected, approved and reversible 3D scene operations — with a visual Studio workspace, multi-agent teams, 21+ scene tools and your choice of AI models. · blender ai mcp suite · blender ai mcp · ai for blender
* [drfccv/mcp-server-12306](https://github.com/drfccv/mcp-server-12306) - 12306 MCP Server​​ 是一个基于 ​​Model Context Protocol (MCP)​​ 的高性能火车票查询后端系统。它通过标准化接口提供官方 12306 的实时数据服务，包括余票查询、车站信息、列车经停站、中转换乘方案等核心功能。
* [ErickWendel/erickwendel-contributions-mcp](https://github.com/ErickWendel/erickwendel-contributions-mcp) - A Model Context Protocol (MCP) server that provides tools to query Erick Wendel's contributions across different platforms
* [mvilanova/intervals-mcp-server](https://github.com/mvilanova/intervals-mcp-server) - Model Context Protocol (MCP) server for connecting Claude and ChatGPT with the Intervals.icu API.
* [hypothesi/mcp-server-tauri](https://github.com/hypothesi/mcp-server-tauri) - A Model Context Protocol (MCP) server and plugin for Tauri v2 development
* [deeppowers/deeppowers](https://github.com/deeppowers/deeppowers) - DEEPPOWERS is a Fully Homomorphic Encryption (FHE) framework built for MCP (Model Context Protocol), aiming to provide end-to-end privacy protection and high-efficiency computation for the upstream and downstream ecosystem of the MCP protocol.
* [ezh0v/weather-mcp-server](https://github.com/ezh0v/weather-mcp-server) - A lightweight Model Context Protocol (MCP) server that enables AI assistants like Claude to retrieve and interpret real-time weather data. Discuss on Hacker News:
* [Sagargupta16/awesome-mcp-servers](https://github.com/Sagargupta16/awesome-mcp-servers) - A curated list of MCP (Model Context Protocol) servers, tools, frameworks, and resources
* [quarkiverse/quarkus-mcp-server-examples](https://github.com/quarkiverse/quarkus-mcp-server-examples) - Model Context Protocol Servers in Quarkus
* [qcri/codebadger](https://github.com/qcri/codebadger) - 🦡 codebadger is a containerized Model Context Protocol (MCP) server that gives AI agents and LLMs deep, queryable access to a codebase's structure and data flow through Joern Code Property Graphs (CPGs).
* [RobertCoop/openscad-mcp](https://github.com/RobertCoop/openscad-mcp) - A Model Context Protocol (MCP) server for OpenSCAD 3D modeling and rendering
* [zig-wasm/zig-mcp](https://github.com/zig-wasm/zig-mcp) - Model Context Protocol (MCP) server that provides up-to-date documentation for the Zig programming language standard library and builtin functions
* [AbuZar-Ansarii/PocketStrike](https://github.com/AbuZar-Ansarii/PocketStrike) - PocketStrike is a privacy-first mobile AI workstation. It combines zero-cloud native on-device GGUF inference (ARM NEON accelerated) │ with frontier cloud LLMs, multi-step ReAct agent tools, Model Context Protocol (MCP) servers, self-evolving cross-session memory, and FLUX neural image │ generation.
* [grafana-cold-storage/loki-mcp](https://github.com/grafana-cold-storage/loki-mcp) - An MCP ( Model Context Protocol ) Server for Grafana Loki *(archived)*
* [tanaikech/ggsrun](https://github.com/tanaikech/ggsrun) - High-performance Google Drive CLI and Model Context Protocol (MCP) Server for LLM/AI agents. Natively execute Google Apps Script (GAS) under a secure whitelisted runtime sandbox, automate transfers, and manage Drive infrastructure.
* [rosasynthesiz/flstudio-mcp](https://github.com/rosasynthesiz/flstudio-mcp) - FL Studio (Fruity Loops) MCP server: control FL Studio with Claude, Cursor, Codex or any AI assistant. AI mixing (Mix Doctor, gain staging, EQ/compression), plugin control, piano roll, drum patterns, playlist, routing and undo. 90 tools, one-command setup on macOS. Windows & macOS.
* [NPGameDev/godot-mcp-toolkit](https://github.com/NPGameDev/godot-mcp-toolkit) - A Godot 4.2+ editor plugin that lets AI coding assistants work inside the editor over the Model Context Protocol. Consolidated tools cover 150+ operations across scenes, scripts, nodes, and playtests, and a GDScript extension API lets any project add its own tools. Pairs with the godot-mcp-server npm bridge; runs locally.
* [nkapila6/mcpsurfr](https://github.com/nkapila6/mcpsurfr) - Web search MCP server that does search result reranking locally on your machine, formerly known as mcp-local-rag. ✨ no API keys ✨
* [cobanov/teslamate-mcp](https://github.com/cobanov/teslamate-mcp) - A Model Context Protocol (MCP) server that provides access to your TeslaMate database, allowing AI assistants to query Tesla vehicle data and analytics.
* [microsoft/AutoGenesis](https://github.com/microsoft/AutoGenesis) - AutoGenesis is an AI-powered automated testing framework based on Model Context Protocol (MCP), supporting multiple platforms including desktop applications (Windows/macOS) and mobile applications (iOS/Android).
* [giginet/xcodeproj-mcp-server](https://github.com/giginet/xcodeproj-mcp-server) - A Model Context Protocol Server to manipulate *.xcodeproj
* [DeepL/deepl-mcp-server](https://github.com/DeepL/deepl-mcp-server) - A Model Context Protocol (MCP) server that provides translation capabilities using the DeepL API.
* [mcpHQ/awesome-mcp-servers](https://github.com/mcpHQ/awesome-mcp-servers) - A curated catalog of Model Context Protocol (MCP) servers for discovering and integrating AI tools, data sources, and services. Explore MCP servers across databases, developer tools, web automation, cloud infrastructure, productivity, AI agents, analytics, and more.
* [jfrog/mcp-jfrog](https://github.com/jfrog/mcp-jfrog) - Deprecated - Model Context Protocol (MCP) Server for the JFrog Platform API, enabling repository management, build tracking, release lifecycle management, and more.
* [TwelveTake-Studios/reaper-mcp](https://github.com/TwelveTake-Studios/reaper-mcp) - Model Context Protocol server that enables AI assistants to control REAPER for mixing, mastering, MIDI composition and music production.
* [langmail/caldav-mcp](https://github.com/langmail/caldav-mcp) - 🗓️ A CalDAV Model Context Protocol (MCP) server to expose calendar operations as tools for AI assistants.
* [IDEA-Research/DINO-X-MCP](https://github.com/IDEA-Research/DINO-X-MCP) - Official DINO-X Model Context Protocol (MCP) server that empowers LLMs with real-world visual perception through image object detection, localization, and captioning APIs.
* [MelissiaCervone94583/virtual-card-usdt-mcp-tool-use-ecosystem-billing-vcc](https://github.com/MelissiaCervone94583/virtual-card-usdt-mcp-tool-use-ecosystem-billing-vcc) - 直击 Model Context Protocol (MCP) 生态工具链（云端浏览器、沙箱代码执行器、企业数据连接器）多节点按量计费痛点，用 CoreGold 商业虚拟卡（VCC）+ USDT 实现微服务级预算硬隔离。
* [GongRzhe/opencv-mcp-server](https://github.com/GongRzhe/opencv-mcp-server) - OpenCV MCP Server provides OpenCV's image and video processing capabilities through the Model Context Protocol (MCP). Access powerful computer vision tools for tasks ranging from basic image manipulation to advanced object detection and tracking. *(archived)*
* [PerryLink/jevcore](https://github.com/PerryLink/jevcore) - TypeSafe Jev for DeepSeek Harness, the Model Context Protocol, and plain Node: typed judgments instead of prose, offline by default.
* [dx-corp/deep-code-reasoning-mcp](https://github.com/dx-corp/deep-code-reasoning-mcp) - A Model Context Protocol (MCP) server that provides advanced code analysis and reasoning capabilities powered by Google's Gemini AI
* [sapientpants/sonarqube-mcp-server](https://github.com/sapientpants/sonarqube-mcp-server) - Model Context Protocol (MCP) server for SonarQube *(archived)*
* [OWASP/OWASP-MCP-Governance-and-Risk-Project](https://github.com/OWASP/OWASP-MCP-Governance-and-Risk-Project) - A practical governance framework for organizations adopting the Model Context Protocol (MCP), the open standard that lets AI agents connect to external tools, data sources, and systems.
* [optuna/optuna-mcp](https://github.com/optuna/optuna-mcp) - The Optuna MCP Server is a Model Context Protocol (MCP) server to interact with Optuna APIs.
* [simovilab/infobus-mcp](https://github.com/simovilab/infobus-mcp) - Model Context Protocol server enabling AI assistants to access transit information through standardized interfaces
* [AIAnytime/Awesome-MCP-Servers](https://github.com/AIAnytime/Awesome-MCP-Servers) - A curated directory of Model Context Protocol (MCP) servers, plus runnable reference implementations in Python.
* [Knight60/ArcGIS-Pro-MCP](https://github.com/Knight60/ArcGIS-Pro-MCP) - ArcGIS Pro add-in that speaks the Model Context Protocol, so an AI assistant can drive your open project in plain language — 112 tools, every geoprocessing tool, and arbitrary arcpy.
* [kanapuli/mcp-kafka](https://github.com/kanapuli/mcp-kafka) - A Model Context Protocol Server to perform Kafka client operations
* [syyuan14/sh-disney-mcp](https://github.com/syyuan14/sh-disney-mcp) - sh-disney-mcp 是一个基于 Model Context Protocol (MCP) 的mcp server，旨在通过标准化的接口，帮助大模型快速获取上海迪士尼乐园的门票价格和售卖状态信息
* [tan-yong-sheng/ai-vision-mcp](https://github.com/tan-yong-sheng/ai-vision-mcp) - A Model Context Protocol (MCP) server that provides vision capabilities to analyze image and video
* [liqivbnm/WebReverseMCP](https://github.com/liqivbnm/WebReverseMCP) - 安卓网页逆向分析Model Context Protocol(MCP)工具
* [cosjef/keepa_MCP](https://github.com/cosjef/keepa_MCP) - A Model Context Protocol (MCP) server that lets Claude access Keepa's Amazon marketplace data through a conversational interface. This makes product research, sales trends, inventory insights, and competitive analysis easier without navigating Keepa's complex UI.
* [KuudoAI/amazon-ads-mcp](https://github.com/KuudoAI/amazon-ads-mcp) - Amazon Ads MCP - Model Context Protocol server for Amazon Advertising API
* [meta/mcpguard-dynamic](https://github.com/meta/mcpguard-dynamic) - Kernel-level eBPF sandbox for securing LLM agent tool calls made through the Model Context Protocol (MCP)
* [Tampermonkey/tampermonkey-mcp](https://github.com/Tampermonkey/tampermonkey-mcp) - Manage Tampermonkey userscripts via Model Context Protocol (MCP). List, read, write, patch, and delete userscripts directly from AI-powered development tools.
* [matthieuhuguet/substance-designer-mcp](https://github.com/matthieuhuguet/substance-designer-mcp) - The first MCP (Model Context Protocol) integration for Adobe Substance 3D Designer. Control SD from Claude, Cursor, or any MCP client.
* [carquiza/RoslynMCP](https://github.com/carquiza/RoslynMCP) - A Model Context Protocol (MCP) server that provides C# code analysis capabilities using Microsoft Roslyn
* [INo-xious/stockbit-mcp](https://github.com/INo-xious/stockbit-mcp) - Model Context Protocol (MCP) server for Stockbit (Indonesian / IDX market) — broker summary / bandarmology, quotes, top movers, orderbook, fundamentals, sentiment, your portfolio, and your real chart. (Repository Owners is busy with College Work, Updates might be delayed)
* [igiamronit/justbetter-mcp](https://github.com/igiamronit/justbetter-mcp) - A high-performance, token-efficient Model Context Protocol (MCP) gateway proxy. Avoids context bloat and eliminates multi-turn tool discovery latency by intercepting prompts and semantically injecting only the exact schemas the LLM needs.
* [lsd-so/lsd-mcp](https://github.com/lsd-so/lsd-mcp) - LSD Model Context Protocol
* [r-huijts/ns-mcp-server](https://github.com/r-huijts/ns-mcp-server) - A Model Context Protocol (MCP) server that provides access to NS (Dutch Railways) travel information through Claude AI. This server enables Claude to fetch real-time train travel information and disruptions using the official Dutch NS API.
* [pab1it0/tripadvisor-mcp](https://github.com/pab1it0/tripadvisor-mcp) - A Model Context Protocol (MCP) server for Tripadvisor Content API. This provides access to Tripadvisor location data, reviews, and photos through standardized MCP interfaces, allowing AI assistants to search for travel destinations and experiences.
* [Text2Go/ai-humanizer-mcp-server](https://github.com/Text2Go/ai-humanizer-mcp-server) - A powerful Model Context Protocol (MCP) server that helps refine AI-generated content to sound more natural and human-like. Built with advanced AI detection and text enhancement capabilities.
* [tomtom-international/tomtom-maps-mcp](https://github.com/tomtom-international/tomtom-maps-mcp) - A Model Context Protocol (MCP) server providing TomTom's location services, search, routing, and traffic data to AI agents.
* [nihalxkumar/arch-mcp](https://github.com/nihalxkumar/arch-mcp) - Arch Linux MCP (Model Context Protocol) Server
* [rohitsoni1010/mcp-gearbox](https://github.com/rohitsoni1010/mcp-gearbox) - A modern desktop application for managing Model Context Protocol (MCP) servers across multiple AI agents
* [isdaniel/mcp_weather_server](https://github.com/isdaniel/mcp_weather_server) - A Model Context Protocol (MCP) server that provides weather information using the Open-Meteo API.
* [donghyun-chae/mcp-amadeus](https://github.com/donghyun-chae/mcp-amadeus) - Amadeus MCP(Model Context Protocol) Server
* [loyaniu/moodle-mcp](https://github.com/loyaniu/moodle-mcp) - A Model Context Protocol (MCP) server implementation that provides capabilities to interact with Moodle LMS
* [MP-Tool/komodo-mcp-server](https://github.com/MP-Tool/komodo-mcp-server) - Model Context Protocol Server for Komodo 🦎 - Enables AI assistants to interact with Docker containers, deployments, stacks, and servers managed by Komodo.
* [fysh1010/mcp-server-fanqie](https://github.com/fysh1010/mcp-server-fanqie) - 番茄小说 MCP、独立 Skill 与 DeepSeek Harness 阅读插件，支持搜书、阅读官网可见章节，以及查看本人书架和收藏划线。
* [guillochon/mlb-api-mcp](https://github.com/guillochon/mlb-api-mcp) - A Model Context Protocol (MCP) server that provides comprehensive access to MLB statistics and baseball data through a FastMCP-based interface.
* [JustasMonkev/mcp-accessibility-scanner](https://github.com/JustasMonkev/mcp-accessibility-scanner) - An MCP (Model Context Protocol) server for performing accessibility audits on webpages using axe-core.
* [PhialsBasement/scheduler-mcp](https://github.com/PhialsBasement/scheduler-mcp) - MCP Scheduler is a task automation server that lets you schedule shell commands, API calls, AI tasks, and desktop notifications using cron expressions. Built with Model Context Protocol for seamless integration with Claude Desktop and other AI assistants.
* [daipendency/daipendency-mcp](https://github.com/daipendency/daipendency-mcp) - Model Context Protocol server for Daipendency
* [aditzeb/AssetGenie](https://github.com/aditzeb/AssetGenie) - A complete, local Model Context Protocol (MCP) server written in pure Dart to automate, audit, and optimize Flutter project assets and localization structure.
* [mmadfox/go-crx3](https://github.com/mmadfox/go-crx3) - Chrome browser extension tools with MCP integration. Pack, unpack, zip, unzip, download, and manage CRX3 extensions – now AI-compatible via Model Context Protocol.
* [nanayax3/krita-mcp](https://github.com/nanayax3/krita-mcp) - Let AI paint in Krita via the Model Context Protocol. Includes fix for the common export timeout issue.
* [Pigyon/MCPwner](https://github.com/Pigyon/MCPwner) - Model Context Protocol server for autonomous vulnerability discovery
* [tuannvm/kafka-mcp-server](https://github.com/tuannvm/kafka-mcp-server) - A Model Context Protocol (MCP) server for Apache Kafka implemented in Go, leveraging franz-go and mcp-go.
* [arjunprabhulal/mcp-gemini-search](https://github.com/arjunprabhulal/mcp-gemini-search) - Model Context Protocol (MCP) with Gemini 2.5 Pro. Convert conversational queries into flight searches using Gemini's function calling capabilities and MCP's flight search tools
* [emekaokoye/mcp-rdf-explorer](https://github.com/emekaokoye/mcp-rdf-explorer) - A Model Context Protocol (MCP) server that provides conversational interface for the exploration and analysis of RDF (Turtle) based Knowledge Graph in Local File mode or SPARQL Endpoint mode.
* [antipaster/Adobe-Premiere-Pro-MCP](https://github.com/antipaster/Adobe-Premiere-Pro-MCP) - Control Adobe Premiere Pro from Claude/Codex with 170+ editing tools via Model Context Protocol
* [LokmenoWer/best-cad-mcp](https://github.com/LokmenoWer/best-cad-mcp) - Comprehensive AutoCAD MCP server for Windows. It exposes high-level tools for drawing, editing, querying, annotation, layout, plotting, metadata, 3D solids, and CAD workflow guidance through the Model Context Protocol.
* [priyankark/a11y-mcp](https://github.com/priyankark/a11y-mcp) - An MCP (Model Context Protocol) server for performing accessibility audits on webpages using axe-core. Use the results in an agentic loop with your favorite AI assistants (Amp/Cline/Cursor/GH Copilot) and let them fix a11y issues for you!
* [sinadarbouy/mcp-nats](https://github.com/sinadarbouy/mcp-nats) - A Model Context Protocol (MCP) server for NATS messaging system integration
* [danicat/speedgrapher](https://github.com/danicat/speedgrapher) - Technical writing assistant, side-panel Markdown editor, Model Context Protocol (MCP) server, and Agent Skills suite for Antigravity: Gunning Fog readability, AI slop detection, Vale linting, and SEO/GEO.
* [abidoo22/Pixelorama-MCP](https://github.com/abidoo22/Pixelorama-MCP) - An open-source Model Context Protocol (MCP) server that connects AI models to Pixelorama, enabling automated pixel art generation, layer management, and asset creation from plain text prompts.
* [OkGoDoIt/beemcp](https://github.com/OkGoDoIt/beemcp) - BeeMCP: an unofficial Model Context Protocol (MCP) server that connects your Bee wearable lifelogger to AI via the Model Context Protocol
* [alessandro-afloarei/shadowgit-mcp](https://github.com/alessandro-afloarei/shadowgit-mcp) - A Model Context Protocol (MCP) server that provides AI assistants with secure, read-only access to your ShadowGit repositories. This enables powerful debugging and code analysis capabilities by giving AI access to your project's fine-grained git history.
* [SabaTech-dev/huawei-health-mcp](https://github.com/SabaTech-dev/huawei-health-mcp) - MCP Server for Huawei Health Kit — Connect your Huawei Watch health data to AI agents via Model Context Protocol
* [glazperle/kimai_mcp](https://github.com/glazperle/kimai_mcp) - A comprehensive Model Context Protocol (MCP) server for Kimai time-tracking integration. Provides tools for timesheet management, project tracking, team collaboration, and reporting with smart user selection and Claude Desktop integration.
* [VLab-Software/easyeda_mcp](https://github.com/VLab-Software/easyeda_mcp) - Turn EasyEDA Pro into an AI-native EDA suite. Bridge LLMs and AI agents to schematics, PCB layout, DRC/ERC rules, component libraries, and manufacturing exports via Model Context Protocol (MCP).
* [zzaebok/mcp-wikidata](https://github.com/zzaebok/mcp-wikidata) - A server implementation for Wikidata API using the Model Context Protocol (MCP).
* [caiyunapp/mcp-caiyun-weather](https://github.com/caiyunapp/mcp-caiyun-weather) - A Model Context Protocol (MCP) server for Caiyun (ColorfulClouds) Weather.
* [garan0613/voice-mcp](https://github.com/garan0613/voice-mcp) - An MCP (Model Context Protocol) server for AI voice synthesis with an inline audio player. Give your AI assistant a custom cloned voice!
* [infaton/MCP35](https://github.com/infaton/MCP35) - INFATON MCP Server — 94 tools for 1C:Enterprise ERP via Model Context Protocol (JSON-RPC 2.0). Open source, MIT. infaton.ru · chatmcp.ru
* [nasa/earthdata-mcp](https://github.com/nasa/earthdata-mcp) - An MCP (Model Context Protocol) server providing LLM agents with direct access to NASA's Common Metadata Repository (CMR).
* [PDBeurope/PDBe-MCP-Servers](https://github.com/PDBeurope/PDBe-MCP-Servers) - PDBe MCP Servers integrate Protein Data Bank Europe resources with LLMs via Model Context Protocol. Provides seamless access to protein structure data through API tools and graph database schema assistance for intelligent Cypher query generation, bridging structural biology and AI research.
* [sunsetcoder/flightradar24-mcp-server](https://github.com/sunsetcoder/flightradar24-mcp-server) - Model Context Protocol server for Flight Tracking
* [angrysky56/mcp-logic](https://github.com/angrysky56/mcp-logic) - Fully functional AI Logic Calculator utilizing Prover9/Mace4 via Python based Model Context Protocol (MCP-Server)- tool for Windows, Linux, Claude App etc
* [IlyaGulya/gradle-mcp-server](https://github.com/IlyaGulya/gradle-mcp-server) - A Model Context Protocol (MCP) server to enable AI tools to interact with Gradle projects programmatically. *(archived)*
* [HeroicSwan/after-effects-mcp](https://github.com/HeroicSwan/after-effects-mcp) - Model Context Protocol server for Adobe After Effects, motion graphics, editorial planning, QA, and rendering
* [TSavo/printify-mcp](https://github.com/TSavo/printify-mcp) - A Model Context Protocol (MCP) server for integrating AI assistants with Printify's print-on-demand platform
* [7gugu/whistle-mcp](https://github.com/7gugu/whistle-mcp) - A Whistle proxy management tool based on Model Context Protocol that allows AI assistants to directly control local Whistle proxy servers, simplifying network debugging, API testing, and proxy rule configuration through natural language interaction.
* [ironystock/agentic-obs](https://github.com/ironystock/agentic-obs) - agentic-obs: A Model Context Protocol (MCP) server that provides AI assistants with programmatic control over OBS Studio via the OBS WebSocket API. This server enables AI agents to manage scenes, sources, recording, streaming, and other OBS functionality through standardized MCP tools.
* [Kong/mcp-konnect](https://github.com/Kong/mcp-konnect) - A Model Context Protocol (MCP) server for interacting with Kong Konnect APIs, allowing AI assistants to query and analyze Kong Gateway configurations, traffic, and analytics. *(archived)*
* [worldbank/data360-mcp](https://github.com/worldbank/data360-mcp) - Model Context Protocol (MCP) server that gives LLM agents and chatbots direct access to the World Bank's Data360 Platform. Search, validate, and retrieve development indicators—from GDP and poverty to gender equality and climate—with structured metadata and time-series data, without hallucinating values.
* [arjunprabhulal/mcp-flight-search](https://github.com/arjunprabhulal/mcp-flight-search) - MCP Server implementation for the Model Context Protocol (MCP) enabling AI tool usage - Realtime Flight Search
* [collactivelabs/pinterest-mcp-server](https://github.com/collactivelabs/pinterest-mcp-server) - A Model Context Protocol (MCP) server for integrating the Pinterest API with AI agents and LLMs.
* [hkmodd/PCSX2-MCP](https://github.com/hkmodd/PCSX2-MCP) - AI-powered PCSX2 debugger bridge via Model Context Protocol (MCP). Set breakpoints, read registers, disassemble MIPS, inspect memory all from your AI coding assistant. Pre-built, plug-and-play.
* [MalloyTheDev/aseprite-mcp](https://github.com/MalloyTheDev/aseprite-mcp) - A Model Context Protocol server that drives Aseprite headlessly and measures what it drew: 165 tools to draw, shade and animate pixel art, and results that say what each call did. An agent that cannot see the screen can diff two frames, score palette conformance, and verify a loop. Exports PNG/GIF/sprite sheets, Godot and Minecraft packs.
* [cyj0920/jlink_mcp](https://github.com/cyj0920/jlink_mcp) - A powerful Model Context Protocol (MCP) server for J-Link debuggers that provides comprehensive debugging capabilities including memory operations, flash programming, and real-time data transfer through AI assistant integration.
* [langyo/minecraft-mod-mcp](https://github.com/langyo/minecraft-mod-mcp) - Multi-Version, Multi-Modloader Minecraft MCP (Model Context Protocol) Mod for building mods
* [fastly/mcp](https://github.com/fastly/mcp) - Model Context Protocol (MCP) server for AI-powered Fastly CDN management.
* [wuguirongsg/coreldraw-mcp](https://github.com/wuguirongsg/coreldraw-mcp) - Let AI drive CorelDRAW directly via the Model Context Protocol — automated design file generation at scale
* [AIS2Lab/MCPSecBench](https://github.com/AIS2Lab/MCPSecBench) - MCPSecBench: A Systematic Security Benchmark and Playground for Testing Model Context Protocols
* [eternnoir/aistudio-mcp-server](https://github.com/eternnoir/aistudio-mcp-server) - Google AI Studio MCP Server - Powerful Gemini API integration for Model Context Protocol with multi-modal file processing, PDF-to-Markdown conversion, image analysis, and audio transcription capabilities. Supports all Gemini 2.5 models with comprehensive file format support.
* [shanejonas/openrpc-mcp-server](https://github.com/shanejonas/openrpc-mcp-server) - A Model Context Protocol (MCP) server that provides JSON-RPC functionality through OpenRPC.
* [Ahmad-A0/silverbullet-mcp](https://github.com/Ahmad-A0/silverbullet-mcp) - A Model Context Protocol (MCP) server to interact with your SilverBullet notes and data.
* [cboxdk/statamic-mcp](https://github.com/cboxdk/statamic-mcp) - MCP (Model Context Protocol) server for Statamic CMS v6 — gives AI assistants structured access to content, blueprints, assets, and more.
* [everaldo/mcp-mistral-ocr](https://github.com/everaldo/mcp-mistral-ocr) - Model Context Protocol (MCP) Server for Mistral OCR API
* [kocakli/Trello-Desktop-MCP](https://github.com/kocakli/Trello-Desktop-MCP) - Trello integration for Claude Desktop via Model Context Protocol (MCP) - 19 tools for comprehensive board, card, and list management
* [nirholas/Binance-MCP](https://github.com/nirholas/Binance-MCP) - MCP server for the Binance exchange API with spot market data, orders, earn, staking, wallet and more.
* [satyajiit/aster-mcp](https://github.com/satyajiit/aster-mcp) - Control your Android device with AI via MCP (Model Context Protocol)
* [tachyonmcp/tachyon](https://github.com/tachyonmcp/tachyon) - Fast dual-era framework-agnostic Model Context Protocol (MCP) runtime for Java and Kotlin. Streamable HTTP, native Netty transports, tools, tasks, resources, prompts, completions, skills over MCP, auth, stateless and stateful with resumable session support.
* [dbankscard/jamf-mcp-server](https://github.com/dbankscard/jamf-mcp-server) - Model Context Protocol server enabling AI assistants (Claude, ChatGPT) to manage Jamf Pro through natural language. Search devices, deploy policies, execute scripts, manage profiles, and generate compliance reports using conversational queries.
* [emiryasar/mcp_code_analyzer](https://github.com/emiryasar/mcp_code_analyzer) - A Model Context Protocol (MCP) server implementation for comprehensive code analysis. This tool integrates with Claude Desktop to provide code analysis capabilities through natural language interactions.
* [pdmtt/brlaw_mcp_server](https://github.com/pdmtt/brlaw_mcp_server) - A MCP (Model Context Protocol) server for agent-driven research on Brazilian law using official sources
* [SiliCAD/Analog_MCP](https://github.com/SiliCAD/Analog_MCP) - Model Context Protocol (MCP) server bridging local AI agents to remote Linux EDA clusters (Cadence Virtuoso, Siemens Eldo) over SSH
* [tanob/mcp-desktop-automation](https://github.com/tanob/mcp-desktop-automation) - A Model Context Protocol server that provides desktop automation capabilities using RobotJS and screenshot capabilities
* [The-OpenROAD-Project/OpenROAD-MCP](https://github.com/The-OpenROAD-Project/OpenROAD-MCP) - Model Context Protocol (MCP) server for OpenROAD
* [api7/apisix-mcp](https://github.com/api7/apisix-mcp) - APISIX Model Context Protocol (MCP) server is used to bridge large language models (LLMs) with the APISIX Admin API.
* [DeanWard/HAL](https://github.com/DeanWard/HAL) - HAL (HTTP API Layer) is a Model Context Protocol (MCP) server that provides HTTP API capabilities to Large Language Models.
* [bsab/france-mcp-servers](https://github.com/bsab/france-mcp-servers) - A curated catalog of Model Context Protocol servers for French data, laws, and services.
* [bsab/sweden-mcp-servers](https://github.com/bsab/sweden-mcp-servers) - A curated catalog of Model Context Protocol servers for Swedish data, laws and services.
* [zcbacxc/mcd-party-planner](https://github.com/zcbacxc/mcd-party-planner) - 麦当劳 MCP 聚会/团餐组织助手 — 基于 Model Context Protocol 的派对预订与团餐规划 CLI/Skill
* [graygnatconsole/mcp-audit-tool](https://github.com/graygnatconsole/mcp-audit-tool) - 🛡️ Security audit CLI for Model Context Protocol (MCP) servers — scan AI agent configs for tool poisoning, rug pulls, hardcoded secrets, command injection & supply-chain risks. Pure Python, SARIF + CI ready.
* [M-Pineapple/Dev-Project-Coordinator](https://github.com/M-Pineapple/Dev-Project-Coordinator) - Swift MCP server for any MCP client (Claude, Cursor...). Tracks Xcode projects, detects frameworks, searches code
* [trinity1994/MCP-Server-Aster-DEX](https://github.com/trinity1994/MCP-Server-Aster-DEX) - MCP server for Aster DEX — a Model Context Protocol server that gives Claude, Cursor and Cline structured access to Aster DEX market data, volume, points and airdrop eligibility via natural language. Read-only tools — no trading, no keys. Unofficial community project, not affiliated with Aster.
