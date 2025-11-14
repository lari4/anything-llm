# AnythingLLM - Agent Pipelines & Workflows

This document provides a comprehensive overview of all agent execution pipelines and workflows in AnythingLLM. Each pipeline is documented with ASCII diagrams, data flow details, and prompt usage at each stage.

**Last Updated:** 2025-11-14

---

## Table of Contents

1. [RAG Chat Pipeline (Non-Agent Mode)](#1-rag-chat-pipeline-non-agent-mode)
2. [Agent Tool Execution Pipeline](#2-agent-tool-execution-pipeline)
3. [Agent Flow Pipeline](#3-agent-flow-pipeline)
4. [Query Mode Pipeline](#4-query-mode-pipeline)
5. [Message Compression Pipeline](#5-message-compression-pipeline)

---

## 1. RAG Chat Pipeline (Non-Agent Mode)

### Overview

The RAG (Retrieval Augmented Generation) Chat Pipeline is the primary workflow for standard chat interactions. It retrieves relevant documents from the vector database, builds context, and generates responses using the configured LLM.

**Entry Point:** `server/utils/chats/stream.js:streamChatWithWorkspace()`

**When Used:**
- Standard chat mode (not agent mode)
- User sends a message to a workspace
- Workspace has `chatMode: "chat"`
- Agent mode is disabled or not triggered

---

### Pipeline Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    User Message Input                           │
│                 "What is AnythingLLM?"                          │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│  Step 1: Command Processing & Slash Command Expansion          │
│  - Check for slash commands (/reset, /forget, /help)           │
│  - Expand slash command presets                                 │
│  - Apply variable substitution to expanded commands             │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│  Step 2: Agent Check                                            │
│  - Check if workspace has agent mode enabled                    │
│  - If agent mode → EXIT to Agent Pipeline                       │
│  - If not → Continue to RAG pipeline                            │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│  Step 3: Vector Database Check                                  │
│  - Check if workspace has embeddings                            │
│  - Get embedding count in namespace                             │
│  - If query mode + no embeddings → Return refusal response      │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│  Step 4: Chat History Retrieval                                 │
│  - Load last N messages (default: 20)                           │
│  - Format as conversation history                               │
│  - Prepare for context window                                   │
│                                                                  │
│  Data: workspace.openAiHistory (default: 20)                    │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│  Step 5: Document Context Collection (Priority Order)           │
│                                                                  │
│  5a. Pinned Documents (Highest Priority)                        │
│      - Load documents pinned to workspace                       │
│      - Can use up to 80% of context window                      │
│      - Added to contextTexts[]                                  │
│                                                                  │
│  5b. Parsed Files (Attached Context)                            │
│      - Load files attached to workspace/thread/user             │
│      - Added to contextTexts[]                                  │
│                                                                  │
│  5c. Vector Similarity Search                                   │
│      - Embed user query                                         │
│      - Search vector DB for similar documents                   │
│      - Filter out already-included pinned docs                  │
│      - Apply similarity threshold (default: 0.25)               │
│      - Get topN results (default: 4)                            │
│      - Optional: Apply reranking if enabled                     │
│                                                                  │
│  Data Collected:                                                │
│  - contextTexts: Array of document text chunks                  │
│  - sources: Array of source metadata for citations              │
│  - pinnedDocIdentifiers: IDs of pinned docs (to avoid dupes)    │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│  Step 6: Query Mode Check                                       │
│  - If chatMode === "query" AND contextTexts.length === 0        │
│  - Return refusal response (no hallucination)                   │
│  - Exit pipeline                                                │
│                                                                  │
│  Prompt Used: workspace.queryRefusalResponse or default         │
│  "There is no relevant information in this workspace..."        │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│  Step 7: System Prompt Construction                             │
│  - Load workspace.openAiPrompt or use default                   │
│  - Apply variable expansion ({user.name}, {date}, etc.)         │
│  - Result: Fully expanded system prompt                         │
│                                                                  │
│  Prompts Used:                                                  │
│  - workspace.openAiPrompt (custom) OR                           │
│  - Default: "Given the following conversation, relevant         │
│    context, and a follow up question, reply with an answer..."  │
│                                                                  │
│  Variables Expanded: {time}, {date}, {user.name}, etc.          │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│  Step 8: Context Formatting                                     │
│  - Format contextTexts into numbered blocks                     │
│  - Template: "[CONTEXT 0]:\n{text}\n[END CONTEXT 0]\n\n"        │
│  - Prepend with "\nContext:\n"                                  │
│                                                                  │
│  Example Output:                                                │
│  Context:                                                       │
│  [CONTEXT 0]:                                                   │
│  AnythingLLM is an AI application...                            │
│  [END CONTEXT 0]                                                │
│                                                                  │
│  [CONTEXT 1]:                                                   │
│  It supports multiple LLM providers...                          │
│  [END CONTEXT 1]                                                │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│  Step 9: Message Compression                                    │
│  - Assemble full prompt (system + context + history + user)     │
│  - Count tokens using tiktoken                                  │
│  - If exceeds context window → Apply compression                │
│                                                                  │
│  Token Budget Allocation:                                       │
│  - System Prompt: 15% of context window                         │
│  - Chat History: 15% of context window                          │
│  - User Prompt + Context: 70% of context window                 │
│                                                                  │
│  Compression Strategy (Cannonball):                             │
│  - Preserve last 3 message pairs                                │
│  - Remove messages from middle outward                           │
│  - Never truncate current user message                          │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│  Step 10: LLM Provider Construction                             │
│  - Format messages for specific provider (OpenAI, Anthropic)    │
│  - Apply provider-specific formatting                           │
│  - Prepare streaming or non-streaming request                   │
│                                                                  │
│  Provider Formats:                                              │
│  - OpenAI: [{role: "system", content: "..."}, ...]              │
│  - Anthropic: {system: "...", messages: [...]}                  │
│  - Other providers follow similar patterns                       │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│  Step 11: LLM Invocation                                        │
│  - Send request to LLM provider                                 │
│  - Stream response chunks to client (if streaming enabled)      │
│  - Or wait for full response (non-streaming)                    │
│                                                                  │
│  Settings Applied:                                              │
│  - workspace.openAiTemp (temperature)                           │
│  - Model-specific context limits                                │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│  Step 12: Response Processing & Storage                         │
│  - Collect full response text                                   │
│  - Format citations from sources[]                              │
│  - Save to WorkspaceChats table                                 │
│  - Return to client with metadata                               │
│                                                                  │
│  Response Data:                                                 │
│  {                                                              │
│    textResponse: "AnythingLLM is...",                           │
│    sources: [{title, text, ...}, ...],                          │
│    type: "chat",                                                │
│    attachments: [],                                             │
│    metrics: {duration, tokens}                                  │
│  }                                                              │
└─────────────────────────────────────────────────────────────────┘
```

---

### Data Flow Summary

**Input Data:**
- User message (string)
- Workspace configuration (prompts, settings)
- User context (user ID, bio, preferences)
- Thread context (if threaded conversation)

**Prompts Used:**
1. **System Prompt** - `workspace.openAiPrompt` (expanded with variables)
2. **Context Format** - `[CONTEXT N]: ... [END CONTEXT N]`
3. **Refusal Response** - `workspace.queryRefusalResponse` (query mode only)

**Data Transformations:**
1. User message → Command processing → Expanded message
2. Workspace embeddings → Vector search → Context documents
3. Pinned docs + Parsed files + Vector results → contextTexts[]
4. contextTexts[] → Formatted context blocks → Context string
5. System prompt + Context + History + User message → Compressed messages
6. Compressed messages → Provider format → LLM request
7. LLM response → Formatted response with sources → Saved chat

**Key Decision Points:**
1. Is agent mode enabled? → Exit to agent pipeline
2. Is this query mode with no embeddings? → Return refusal
3. Is this query mode with no context found? → Return refusal
4. Does prompt exceed token limit? → Apply compression
5. Is streaming enabled? → Stream or batch response

---

### Configuration Impact

**workspace.openAiPrompt:**
- Determines the system instructions for the LLM
- Can include variable placeholders
- Defaults to standard RAG prompt if not set

**workspace.openAiHistory:**
- Controls how many previous messages are included
- Default: 20 messages
- Set to 0 to disable history

**workspace.topN:**
- Number of vector search results to retrieve
- Default: 4 documents
- Higher values provide more context but use more tokens

**workspace.similarityThreshold:**
- Minimum similarity score (0-1) for vector results
- Default: 0.25
- Lower = more permissive, higher = stricter matching

**workspace.chatMode:**
- "chat": Use general knowledge + context (permissive)
- "query": Only answer from available context (strict)

**workspace.vectorSearchMode:**
- "default": Standard similarity search
- "rerank": Apply reranking algorithm to improve results

---

## 2. Agent Tool Execution Pipeline

### Overview

The Agent Tool Execution Pipeline handles interactions when agent mode is enabled. The agent can invoke tools (plugins/skills) to perform tasks like searching documents, browsing the web, executing SQL queries, or creating charts. This is a multi-turn loop where the LLM decides which tools to call and how to use their results.

**Entry Point:** `server/utils/agents/aibitat/index.js:start()` and `chat()`

**When Used:**
- Workspace has `agentProvider` and `agentModel` configured
- Agent invoked via @agent mention in message
- Agent mode explicitly enabled for the workspace

---

### Pipeline Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    User Message Input                           │
│               "@agent What is AnythingLLM?"                     │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│  Step 1: Agent Detection & Invocation Creation                  │
│  - Parse message for @agent mentions                            │
│  - Create WorkspaceAgentInvocation record                       │
│  - Generate unique UUID for websocket connection                │
│  - Notify client to switch to agent websocket                   │
│                                                                  │
│  Location: server/utils/chats/agents.js:grepAgents()            │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│  Step 2: AIbitat Initialization                                 │
│  - Create AIbitat instance (agent orchestrator)                 │
│  - Load agent provider (OpenAI, Anthropic, etc.)                │
│  - Set max rounds (default: 100 iterations)                     │
│  - Initialize event emitters for messaging                      │
│                                                                  │
│  Configuration:                                                 │
│  - provider: workspace.agentProvider                            │
│  - model: workspace.agentModel                                  │
│  - maxRounds: 100 (prevents infinite loops)                     │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│  Step 3: Agent Definition Loading                               │
│  - Get USER_AGENT definition (human oversight)                  │
│  - Get WORKSPACE_AGENT definition with tools                    │
│                                                                  │
│  WORKSPACE_AGENT includes:                                      │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │ role: Expanded system prompt with variables               │ │
│  │       (from Provider.systemPrompt())                       │ │
│  │                                                            │ │
│  │ functions: [                                               │ │
│  │   - Default skills: rag-memory, document-summarizer,       │ │
│  │                     web-scraping                           │ │
│  │   - Optional skills: web-browsing, sql-query, charts, etc. │ │
│  │   - Imported custom plugins                                │ │
│  │   - Agent flows (multi-step workflows)                     │ │
│  │   - MCP servers (external tool integrations)               │ │
│  │ ]                                                          │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                  │
│  Prompts Used:                                                  │
│  - workspace.openAiPrompt (with variable expansion) OR          │
│  - Default agent prompt: "You are a helpful ai assistant..."    │
│  - Each tool's description prompt (plugin.description)          │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│  Step 4: Initial Message Processing                             │
│  - Register user message in chat history                        │
│  - Emit "start" event                                           │
│  - Trigger first agent response                                 │
│                                                                  │
│  Message Format:                                                │
│  {                                                              │
│    from: "USER",                                                │
│    to: "@agent",                                                │
│    content: "What is AnythingLLM?",                             │
│    state: "success"                                             │
│  }                                                              │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│         ╔═══════════════════════════════════════╗               │
│         ║   AGENT EXECUTION LOOP (max 100)     ║               │
│         ╚═══════════════════════════════════════╝               │
│                                                                  │
│  Step 5: LLM Reasoning & Tool Selection                         │
│  ┌────────────────────────────────────────────────────────┐    │
│  │ Input to LLM:                                          │    │
│  │ - System prompt (agent role with tool descriptions)    │    │
│  │ - Chat history (previous messages and tool results)    │    │
│  │ - Current user query                                   │    │
│  │                                                         │    │
│  │ LLM Decides:                                           │    │
│  │ a) Call a tool (function call)                         │    │
│  │ b) Respond to user (final answer)                      │    │
│  │ c) Ask for clarification                               │    │
│  └────────────────────────────────────────────────────────┘    │
│                     │                                            │
│                     ▼                                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ Decision A: Tool Call Required                          │   │
│  └─────────────────┬───────────────────────────────────────┘   │
│                    │                                             │
│  Step 6: Tool Execution                                         │
│  ┌────────────────────────────────────────────────────────┐    │
│  │ Parse tool call from LLM response:                     │    │
│  │ {                                                      │    │
│  │   name: "rag-memory",                                  │    │
│  │   arguments: {                                         │    │
│  │     action: "search",                                  │    │
│  │     content: "What is AnythingLLM?"                    │    │
│  │   }                                                    │    │
│  │ }                                                      │    │
│  │                                                        │    │
│  │ Execute tool logic:                                    │    │
│  │ - rag-memory: Search vector database                  │    │
│  │ - web-browsing: Call search engine API                │    │
│  │ - web-scraping: Fetch and parse URL                   │    │
│  │ - document-summarizer: Load and summarize file        │    │
│  │ - sql-query: Execute SELECT query                     │    │
│  │ - create-chart: Generate chart JSON                   │    │
│  └────────────────┬───────────────────────────────────────┘    │
│                   │                                              │
│                   ▼                                              │
│  Step 7: Tool Result Processing                                 │
│  ┌────────────────────────────────────────────────────────┐    │
│  │ Tool returns result to agent:                          │    │
│  │ {                                                      │    │
│  │   success: true,                                       │    │
│  │   result: "AnythingLLM is a full-stack application..." │    │
│  │   metadata: { sources: [...], tokens: 1234 }          │    │
│  │ }                                                      │    │
│  │                                                        │    │
│  │ Register in chat history:                              │    │
│  │ - Tool call message (from @agent)                      │    │
│  │ - Tool result message (from tool)                      │    │
│  └────────────────┬───────────────────────────────────────┘    │
│                   │                                              │
│                   ▼                                              │
│  Step 8: Loop Back to LLM                                       │
│  - Add tool result to conversation history                      │
│  - Send updated context back to LLM                             │
│  - LLM processes tool result                                    │
│  - May call another tool or provide final answer                │
│  - Repeat until LLM provides final response                     │
│                   │                                              │
│                   └─────────────────────┐                        │
│                                         │                        │
│  ┌─────────────────────────────────────┘                        │
│  │ Decision B: Final Response Ready                             │
│  └─────────────────┬────────────────────────────────────────┐   │
│                    │                                         │   │
│  Step 9: Final Response Generation                          │   │
│  ┌────────────────────────────────────────────────────────┐│   │
│  │ LLM provides final answer synthesizing tool results:   ││   │
│  │                                                         ││   │
│  │ "Based on the documentation I found, AnythingLLM is a  ││   │
│  │  full-stack application that enables you to turn any   ││   │
│  │  document into a chatbot with RAG capabilities..."     ││   │
│  │                                                         ││   │
│  │ No further tool calls indicated                        ││   │
│  └────────────────────────────────────────────────────────┘│   │
│                                                             │   │
│         ╚════════════════════════════════════════════════════   │
│                     END OF LOOP                                 │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│  Step 10: Response Storage & Delivery                           │
│  - Save agent invocation with full history                      │
│  - Store all tool calls and results                             │
│  - Save final response to WorkspaceChats                        │
│  - Send response to client via websocket                        │
│  - Close websocket connection                                   │
│                                                                  │
│  Telemetry Recorded:                                            │
│  - Number of tool calls                                         │
│  - Total tokens used                                            │
│  - Execution time                                               │
│  - Tools invoked                                                │
└─────────────────────────────────────────────────────────────────┘
```

---

### Multi-Tool Chaining Example

**User Query:** "Search for information about RAG, then create a bar chart showing its benefits"

```
Round 1:
  LLM → Tool Call: rag-memory.search("RAG benefits")
  Tool → Result: "RAG provides: 1) Reduced hallucination 2) Up-to-date info 3) Source citations"

Round 2:
  LLM → Tool Call: create-chart({
           type: "bar",
           data: [{name: "Reduced Hallucination", value: 95}, ...]
         })
  Tool → Result: { chartConfig: {...}, success: true }

Round 3:
  LLM → Final Response: "I found information about RAG and created a chart showing its key benefits:
                         [CHART RENDERED]
                         The main advantages are reduced hallucination, current information, and citations."
```

**Total Rounds:** 3
**Tools Used:** 2 (rag-memory, create-chart)
**Final Result:** Text response + chart visualization

---

### Prompts Flow Through Agent Pipeline

1. **System Prompt (Agent Role)**
   - Source: `workspace.openAiPrompt` (expanded) or default agent prompt
   - Sent to LLM on every round
   - Includes tool descriptions in function call format

2. **Tool Description Prompts**
   - Each enabled tool has a `description` field
   - Formatted as function definitions for the LLM
   - Examples included to guide usage
   - Sent as available functions in each LLM request

3. **Chat History**
   - Previous user messages
   - Previous agent responses
   - Previous tool calls and results
   - Formatted as conversation context

4. **Current User Message**
   - Latest query from user
   - Processed and added to context

**Example System Message to LLM:**
```javascript
{
  role: "system",
  content: "You are a helpful ai assistant who can assist the user and use tools available..."
}

// Plus available functions:
functions: [
  {
    name: "rag-memory",
    description: "Search against local documents for context...",
    parameters: { action: "search|store", content: "..." }
  },
  {
    name: "web-browsing",
    description: "Searches for a given query using a search engine...",
    parameters: { query: "..." }
  }
]
```

---

### Data Flow Summary

**Input:**
- User message with @agent mention
- Workspace configuration (agent provider, model, enabled tools)
- Chat history

**Prompts Involved:**
1. Agent system prompt (workspace or default)
2. Tool description prompts (for each enabled tool)
3. Tool examples (embedded in descriptions)

**Execution Flow:**
1. Message → Agent detection → Create invocation
2. Initialize AIbitat → Load agent definition → Load tools
3. **Loop Start:**
   - Send context + tools to LLM
   - LLM decides: tool call or final answer
   - If tool call: Execute → Add result to history → Loop
   - If final answer: Exit loop
4. Save results → Send to client

**Output:**
- Agent responses (text/charts/data)
- Tool execution results
- Citations and sources
- Execution metadata (tokens, time, tools used)

---

### Configuration Impact

**workspace.agentProvider & agentModel:**
- Determines which LLM is used for agent reasoning
- Different models have different tool-calling capabilities
- Some providers (like LMStudio) have special prompts

**System Settings - default_agent_skills:**
- Controls which tools are available globally
- Array of tool names to enable

**System Settings - disabled_agent_skills:**
- Overrides DEFAULT_SKILLS to disable specific tools
- Takes precedence over defaults

**maxRounds (hardcoded: 100):**
- Prevents infinite loops
- Stops execution if agent doesn't converge
- Can be hit if agent keeps calling tools without providing answer

**Tool-Specific Settings:**
- Search engine choice (web-browsing plugin)
- SQL database connections (sql-query plugin)
- Vector DB configuration (rag-memory plugin)

---

