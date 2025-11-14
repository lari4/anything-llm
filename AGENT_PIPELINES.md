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

