# AnythingLLM - AI Prompts Documentation

This document provides a comprehensive catalog of all AI prompts used throughout the AnythingLLM application. Each prompt is categorized by its purpose, with detailed descriptions of when and how it's used in the system.

**Last Updated:** 2025-11-14

---

## Table of Contents

1. [Core System Prompts](#1-core-system-prompts)
2. [Agent System Prompts](#2-agent-system-prompts)
3. [Agent Plugin/Tool Prompts](#3-agent-plugintool-prompts)
4. [Document Processing Prompts](#4-document-processing-prompts)
5. [Context Building & RAG Prompts](#5-context-building--rag-prompts)
6. [Prompt Variables & Customization](#6-prompt-variables--customization)
7. [Provider-Specific Prompts](#7-provider-specific-prompts)

---

## 1. Core System Prompts

### 1.1 Default Workspace Chat Prompt

**Location:** `server/models/workspace.js:35-36`

**Purpose:** This is the default system prompt used for all workspace chats when no custom prompt is configured. It provides the foundation for how the AI assistant interprets user queries and generates responses in a conversational context with retrieval augmented generation (RAG).

**When Used:**
- When a workspace is created without a custom `openAiPrompt` setting
- As fallback when workspace's custom prompt is null or undefined
- Applied to all chat interactions within that workspace

**Key Characteristics:**
- Instructs the AI to use conversation history and retrieved context
- Emphasizes answering the current/follow-up question
- Focuses on returning only the response (no meta-commentary)
- Allows following user instructions as needed

**The Prompt:**
```
Given the following conversation, relevant context, and a follow up question, reply with an answer to the current question the user is asking. Return only your response to the question given the above information following the users instructions as needed.
```

**Related Settings:**
- `workspace.openAiPrompt` (string) - Custom override for this prompt
- `workspace.openAiHistory` (number, default: 20) - Number of historical messages included
- `workspace.openAiTemp` (float) - Temperature setting for response generation

---

### 1.2 Default Query Refusal Response

**Location:** `server/models/workspace.js` (workspace property), `server/utils/chats/stream.js:67-68, 202-203`

**Purpose:** The message returned to users when operating in "query mode" and the vector database search finds no relevant documents matching their query. This prevents the AI from hallucinating answers when it lacks relevant context.

**When Used:**
- Workspace is in `chatMode: "query"` (vs "chat")
- Vector similarity search returns no results above the `similarityThreshold`
- No pinned documents are available
- No attached files for the current context

**Key Characteristics:**
- Prevents hallucination by refusing to answer without context
- Can be customized per workspace via `queryRefusalResponse` setting
- Triggers immediate response without LLM invocation (saves tokens/cost)

**Default Response:**
```
There is no relevant information in this workspace to answer your query.
```

**Customization:**
Users can set a custom refusal message through the workspace settings `queryRefusalResponse` field.

---

## 2. Agent System Prompts

### 2.1 Default Agent Workspace Prompt

**Location:** `server/utils/agents/aibitat/providers/ai-provider.js:26-27`

**Purpose:** This is the default system prompt for agent-mode interactions when no custom workspace prompt is configured. It defines the agent's role and capabilities, emphasizing tool usage to assist users.

**When Used:**
- Agent mode is enabled for a workspace (`workspace.agentProvider` is set)
- No custom `openAiPrompt` is configured for the workspace
- Agent needs to understand its role and available capabilities

**Key Characteristics:**
- Identifies the AI as a "helpful assistant"
- Explicitly mentions tool availability
- Emphasizes helping answer prompts and questions
- Generic enough to work across all agent providers

**The Prompt:**
```
You are a helpful ai assistant who can assist the user and use tools available to help answer the users prompts and questions.
```

**Related Configuration:**
- `workspace.agentProvider` (string) - LLM provider for agent mode (e.g., "openai", "anthropic")
- `workspace.agentModel` (string) - Specific model to use for agent interactions
- Available tools are dynamically loaded based on system settings and workspace configuration

---

### 2.2 LMStudio Provider-Specific Agent Prompt

**Location:** `server/utils/agents/aibitat/providers/ai-provider.js:294-301`

**Purpose:** A specialized version of the agent prompt for LMStudio provider. This prompt acknowledges that tool handling is managed by a separate assistant, which is how LMStudio's architecture works.

**When Used:**
- `workspace.agentProvider` is set to "lmstudio"
- No custom workspace prompt is configured
- LMStudio's tool-calling mechanism requires awareness that tools are handled externally

**Key Characteristics:**
- Explains that tools are handled by another assistant
- Instructs the agent it will receive tool responses (not execute them directly)
- Emphasizes answering with available context and general knowledge
- Adapts to LMStudio's unique tool-calling architecture

**The Prompt:**
```
You are a helpful ai assistant who can assist the user and use tools available to help answer the users prompts and questions. Tools will be handled by another assistant and you will simply receive their responses to help answer the user prompt - always try to answer the user's prompt the best you can with the context available to you and your general knowledge.
```

---

### 2.3 User Agent Definition

**Location:** `server/utils/agents/defaults.js:17-24`

**Purpose:** Defines the "USER" agent's role in the multi-agent system. This represents the human in the loop who has final authority over decisions and actions.

**When Used:**
- Multi-agent conversations where human oversight is required
- Agent needs to escalate decisions or ask for approval
- Interrupt-based workflows where human input is needed

**Key Characteristics:**
- Defines interrupt policy: "ALWAYS"
- Establishes the human as the monitor/overseer
- Routes questions about actions or decisions to the human

**The Role Definition:**
```javascript
{
  interrupt: "ALWAYS",
  role: "I am the human monitor and oversee this chat. Any questions on action or decision making should be directed to me."
}
```

**Usage Context:**
This is part of the USER_AGENT configuration used in agent orchestration to ensure human oversight when needed.

---

### 2.4 Workspace Agent Definition (Dynamic)

**Location:** `server/utils/agents/defaults.js:27-46`

**Purpose:** Dynamically constructs the workspace agent's complete definition including its system prompt (with variable expansion) and available tools/functions.

**When Used:**
- Every agent interaction within a workspace
- Agent initialization and configuration
- Tool/function loading based on system settings

**Key Characteristics:**
- Loads system prompt via `Provider.systemPrompt()` with variable expansion
- Dynamically assembles available functions from multiple sources:
  - Built-in agent skills (from `agentSkillsFromSystemSettings()`)
  - Imported custom plugins (`ImportedPlugin.activeImportedPlugins()`)
  - Agent flows (`AgentFlows.activeFlowPlugins()`)
  - MCP servers (`MCPCompatibilityLayer.activeMCPServers()`)
- User and workspace context is passed for prompt personalization

**Function Signature:**
```javascript
async getDefinition(provider, workspace, user) {
  return {
    role: await Provider.systemPrompt({ provider, workspace, user }),
    functions: [
      ...(await agentSkillsFromSystemSettings()),
      ...ImportedPlugin.activeImportedPlugins(),
      ...AgentFlows.activeFlowPlugins(),
      ...(await new MCPCompatibilityLayer().activeMCPServers()),
    ]
  }
}
```

**Related Systems:**
- System settings for default agent skills
- Disabled skills list
- Custom imported plugins
- Agent flows
- MCP server integrations

---

## 3. Agent Plugin/Tool Prompts

Agent plugins (also called "skills" or "tools") are functions that the AI agent can invoke to perform specific tasks. Each plugin has a description that serves as a prompt to the LLM, explaining when and how to use the tool.

### 3.1 RAG Memory Plugin

**Location:** `server/utils/agents/aibitat/plugins/memory.js:18-19`

**Purpose:** Enables the agent to search the workspace's vector database for relevant documents or store information for later retrieval. This is the core RAG (Retrieval Augmented Generation) capability.

**When Used:**
- Automatically enabled by default for all agent workspaces
- Part of the `DEFAULT_SKILLS` array
- Before searching the internet for information
- When user explicitly asks to "remember" or "store" information

**Key Characteristics:**
- Two primary actions: `search` and `store`
- Searches against local embedded documents
- Stores text snippets to long-term memory
- Should be used before web search (local knowledge first)
- Only stores when user explicitly requests it

**The Plugin Description:**
```
Search against local documents for context that is relevant to the query or store a snippet of text into memory for retrieval later. Storing information should only be done when the user specifically requests for information to be remembered or saved to long-term memory. You should use this tool before search the internet for information. Do not use this tool unless you are explicitly told to 'remember' or 'store' information.
```

**Example Tool Calls:**
```json
// Search action
{
  "action": "search",
  "content": "What is AnythingLLM?"
}

// Store action
{
  "action": "store",
  "content": "I am a robot, the user told me that i am."
}
```

---

### 3.2 Web Browsing Plugin

**Location:** `server/utils/agents/aibitat/plugins/web-browsing.js:22-23`

**Purpose:** Allows the agent to search the internet using various search engines to find current information beyond what's in the workspace documents.

**When Used:**
- Enabled via system settings (`default_agent_skills`)
- When current/live information is needed
- After checking local documents (RAG memory should be tried first)
- For queries about recent events, news, prices, etc.

**Key Characteristics:**
- Supports multiple search providers: Google, SearchAPI, Serper, Bing, SearXNG, Tavily, DuckDuckGo, Exa
- Returns search results with snippets
- Configured via system settings for search provider choice
- Token-limited results to stay within context window

**The Plugin Description:**
```
Searches for a given query using a search engine to get better results for the user query.
```

**Example Tool Calls:**
```json
{ "query": "Winner of today's world series" }
{ "query": "AAPL stock price today" }
{ "query": "AnythingLLM" }
```

---

### 3.3 Document Summarizer Plugin

**Location:** `server/utils/agents/aibitat/plugins/summarize.js:19-20`

**Purpose:** Allows the agent to list available documents in the workspace and summarize specific files in detail.

**When Used:**
- Automatically enabled by default for all agent workspaces
- Part of the `DEFAULT_SKILLS` array
- When user asks about available files
- When detailed summary of a specific document is needed

**Key Characteristics:**
- Two actions: `list` (show available files) and `summarize` (summarize a specific file)
- Uses map-reduce summarization for large documents
- Returns file descriptions and content summaries
- Works with document metadata from vector database

**The Plugin Description:**
```
Can get the list of files available to search with descriptions and can select a single file to open and summarize.
```

**Example Tool Calls:**
```json
// List available documents
{ "action": "list", "document_filename": null }

// Summarize a specific file
{
  "action": "summarize",
  "document_filename": "readme.md"
}
```

---

### 3.4 Web Scraping Plugin

**Location:** `server/utils/agents/aibitat/plugins/web-scraping.js:18-19`

**Purpose:** Scrapes and extracts the full content of a specific webpage, then optionally summarizes it if the content is too large.

**When Used:**
- Automatically enabled by default for all agent workspaces
- Part of the `DEFAULT_SKILLS` array
- When user provides a specific URL to analyze
- When detailed content extraction from a webpage is needed

**Key Characteristics:**
- Fetches and parses HTML content
- Automatically summarizes if content exceeds token limits
- Returns cleaned, readable text content
- Handles URL normalization

**The Plugin Description:**
```
Scrapes the content of a webpage or online resource from a provided URL.
```

**Example Tool Calls:**
```json
{ "url": "https://anythingllm.com" }
{ "url": "https://example.com" }
```

---

### 3.5 SQL Query Plugin

**Location:** `server/utils/agents/aibitat/plugins/sql-agent/query.js:15-16`

**Purpose:** Enables the agent to execute read-only SQL SELECT queries against configured database connections.

**When Used:**
- Enabled via system settings when SQL connections are configured
- When user asks questions about database content
- For data analysis and reporting queries
- Only for reading data (no modifications allowed)

**Key Characteristics:**
- Read-only: Only SELECT statements permitted
- Requires `database_id` to target specific connection
- Should include reasonable LIMIT clauses
- Prevents long-running or crash-inducing queries
- Supports multiple database types via connectors

**The Plugin Description:**
```
Run a read-only SQL query on a `database_id` which will return up rows of data related to the query. The query must only be SELECT statements which do not modify the table data. There should be a reasonable LIMIT on the return quantity to prevent long-running or queries which crash the db.
```

**Example Tool Calls:**
```json
{
  "database_id": "dvd-rentals",
  "sql_query": "SELECT * FROM customers"
}

{
  "database_id": "sales-db",
  "sql_query": "SELECT SUM(sale_amount) AS total_sales FROM sales WHERE sale_date >= DATEADD(month, -1, GETDATE())"
}
```

---

### 3.6 Chart Creation Plugin

**Location:** `server/utils/agents/aibitat/plugins/rechart.js:18-19`

**Purpose:** Generates RechartJS-compatible JSON configuration to render various types of charts and visualizations based on data and user requirements.

**When Used:**
- Enabled via system settings
- When user requests data visualization
- For presenting analytical results graphically
- After data has been collected (e.g., from SQL queries or web searches)

**Key Characteristics:**
- Supports 11 chart types: area, bar, line, composed, scatter, pie, radar, radialBar, treemap, funnel
- Generates complete chart configuration JSON
- Includes data, labels, styling, and layout
- Frontend renders the chart using RechartJS library

**The Plugin Description:**
```
Generates the JSON data required to generate a RechartJS chart to the user based on their prompt and available data.
```

**Supported Chart Types:**
- Area charts
- Bar charts (vertical/horizontal)
- Line charts
- Composed (multi-type) charts
- Scatter plots
- Pie charts
- Radar charts
- Radial bar charts
- Treemaps
- Funnel charts

---

### 3.7 Default Agent Skills Configuration

**Location:** `server/utils/agents/defaults.js:11-15`

**Purpose:** Defines which plugins are enabled by default for all new workspaces.

**Default Skills (Always Enabled Unless Disabled):**
1. `rag-memory` - RAG memory/search plugin
2. `document-summarizer` - Document listing and summarization
3. `web-scraping` - Webpage content extraction

**Configuration Methods:**
- **System Settings:** `default_agent_skills` - Additional skills to enable globally
- **System Settings:** `disabled_agent_skills` - Skills to disable from defaults
- **Workspace Level:** Skills can be toggled per workspace
- **Imported Plugins:** Custom user-created plugins
- **Agent Flows:** Custom multi-step agent workflows
- **MCP Servers:** Model Context Protocol server integrations

**Plugin Naming Convention:**
- Simple plugins: Use the plugin name directly (e.g., `"web-browsing"`)
- Multi-plugin modules: Use `parent#child` format (e.g., `"sql-agent#sql-query"`)

---

## 4. Document Processing Prompts

### 4.1 Document Summarization Prompt (Map-Reduce)

**Location:** `server/utils/agents/aibitat/utils/summarize.js:36-40`

**Purpose:** This prompt is used when summarizing large documents that exceed the model's context window. It employs a map-reduce pattern where the document is split into chunks, each chunk is summarized independently, and then the summaries are combined.

**When Used:**
- Document content exceeds the LLM's context limit
- Web scraping returns very large pages
- Document summarizer plugin processes large files
- Agent flows need to summarize extensive text

**Key Characteristics:**
- Uses LangChain's `loadSummarizationChain` with map-reduce strategy
- Documents split into 10,000 character chunks with 500 character overlap
- Both map and combine phases use the same prompt template
- Focuses on detailed summaries for research purposes

**Chunking Configuration:**
```javascript
{
  separators: ["\n\n", "\n"],
  chunkSize: 10000,
  chunkOverlap: 500
}
```

**The Prompt:**
```
Write a detailed summary of the following text for a research purpose:
"{text}"
SUMMARY:
```

**Process Flow:**
1. Document is split into overlapping chunks (10KB each, 500 byte overlap)
2. Each chunk is summarized independently using the prompt above
3. All chunk summaries are combined using the same prompt
4. Final summary is returned to the user or agent

**Use Cases:**
- Summarizing long research papers
- Processing entire web pages or articles
- Condensing large code documentation
- Creating executive summaries of lengthy reports

---

## 5. Context Building & RAG Prompts

### 5.1 Context Formatting Template

**Location:** `server/utils/AiProviders/anthropic/index.js:246-256` (and similar in other providers)

**Purpose:** Formats retrieved documents from the vector database into structured context blocks that are injected into the user's prompt. This is a core component of RAG (Retrieval Augmented Generation).

**When Used:**
- Every chat message in non-agent mode
- Vector similarity search returns relevant documents
- Pinned documents are attached to workspace
- Files are attached to the current thread/user context

**Key Characteristics:**
- Each document is wrapped in numbered context blocks
- Clear start and end markers for each context piece
- Numbered sequentially starting from 0
- Appended to the prompt before sending to LLM
- Multiple contexts are concatenated with blank lines

**The Context Format:**
```
\nContext:\n
[CONTEXT 0]:
{document text}
[END CONTEXT 0]

[CONTEXT 1]:
{document text}
[END CONTEXT 1]

...
```

**Implementation:**
```javascript
#appendContext(contextTexts = []) {
  if (!contextTexts || !contextTexts.length) return "";
  return (
    "\nContext:\n" +
    contextTexts
      .map((text, i) => {
        return `[CONTEXT ${i}]:\n${text}\n[END CONTEXT ${i}]\n\n`;
      })
      .join("")
  );
}
```

**Context Sources (in priority order):**
1. **Pinned Documents** - Highest priority, can use up to 80% of context window
2. **Attached Files** - Files explicitly attached to workspace, thread, or user
3. **Vector Search Results** - Documents from similarity search (default: top 4, configurable via `topN`)

**Related Settings:**
- `workspace.topN` (number, default: 4) - Number of vector search results to include
- `workspace.similarityThreshold` (float, 0-1, default: 0.25) - Minimum similarity score
- `workspace.vectorSearchMode` (string) - "default" or "rerank" for result ordering

---

### 5.2 Chat History Formatting

**Location:** `server/utils/helpers/chat/convertTo.js`

**Purpose:** Formats conversation history into a structured prompt format that the LLM can understand, maintaining context across multiple turns.

**When Used:**
- Every chat interaction (unless history is disabled)
- Limited by `workspace.openAiHistory` setting (default: 20 messages)
- Compressed using "cannonball" technique when exceeding token limits

**Key Characteristics:**
- Formatted as alternating User/Assistant messages
- Recent messages prioritized (aggressive middle-truncation)
- Token budget allocation:
  - System prompt: max 15% of context window
  - History: max 15% of context window
  - User prompt: max 70% of context window
- Last 3 message pairs always preserved when possible

**Chat History Format:**
```
User: [user message]
Assistant: [assistant response]
User: [user message]
Assistant: [assistant response]
...
```

**Compression Strategy (Cannonball Algorithm):**
1. Start from the middle of the message array
2. Remove messages alternating outward from center
3. Preserve most recent messages (last 3 pairs minimum)
4. Continue until under token limit
5. System prompt and current user message are never truncated

---

### 5.3 Message Array Compressor

**Location:** `server/utils/helpers/chat/index.js:49-190`

**Purpose:** Intelligently compresses the full chat prompt (system prompt + history + context + user message) to fit within the model's context window while preserving the most important information.

**When Used:**
- Models that support message array format (e.g., OpenAI, Anthropic)
- Every chat interaction where context management is needed
- Automatically triggered when assembled prompt exceeds token limits

**Token Budget Allocation:**
```javascript
{
  systemPrompt: contextLimit * 0.15,    // 15% - System instructions
  history: contextLimit * 0.15,          // 15% - Conversation history
  userPrompt: contextLimit * 0.70        // 70% - Current query + context
}
```

**Compression Priorities:**
1. **Never Truncate:** Current user message core content
2. **Preserve When Possible:** Last 3 message pairs, system prompt
3. **Truncate First:** Middle portions of chat history
4. **Fallback:** Reduce system prompt and context if necessary

**Key Features:**
- Respects token limits for each model/provider
- Uses tiktoken for accurate token counting
- Applies "cannonball" middle-out truncation
- Returns warnings when aggressive truncation occurs

---

### 5.4 Query Mode vs Chat Mode

**Location:** `server/utils/chats/stream.js:67-68, 202-203`

**Purpose:** Two different operational modes that determine how the system responds when no relevant context is found.

**Chat Mode (Default):**
- `workspace.chatMode = "chat"`
- Proceeds with chat even if no context found
- Uses general knowledge to answer questions
- Full conversational capability

**Query Mode:**
- `workspace.chatMode = "query"`
- Strict RAG mode - only answers with available context
- Returns refusal message if no relevant documents found
- Prevents hallucination by refusing to answer without evidence

**No Context Refusal Logic:**
```javascript
if (chatMode === "query" && !hasContext) {
  return queryRefusalResponse || "There is no relevant information in this workspace to answer your query.";
}
```

**When Query Mode Triggers Refusal:**
- Vector search returns no results above `similarityThreshold`
- No pinned documents available
- No attached files in current context
- Workspace explicitly configured as query-only

**Use Cases:**
- **Chat Mode:** General assistance, brainstorming, coding help, mixed knowledge
- **Query Mode:** Compliance documentation, legal research, strict fact-checking, enterprise knowledge bases

---

