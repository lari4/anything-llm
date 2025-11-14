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

