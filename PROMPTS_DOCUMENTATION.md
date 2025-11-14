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

