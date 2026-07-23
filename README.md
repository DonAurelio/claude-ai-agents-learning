# Claude AI Agents Learning Path

## Goal

Learn how to design and build AI agents with Claude from the ground up.

## Repository Structure

``` text
claude-ai-agents-learning/
│
├── README.md
├── notes/
│   ├── 01-llm-basics.md
│   ├── 02-claude-api.md
│   ├── 03-prompt-engineering.md
│   ├── 04-tool-calling.md
│   ├── 05-memory.md
│   ├── 06-mcp.md
│   └── 07-agent-frameworks.md
├── examples/
│   ├── hello_claude.py
│   ├── tool_calling.py
│   ├── weather_agent.py
│   └── research_agent.py
├── projects/
│   ├── project1-chatbot/
│   ├── project2-research-agent/
│   ├── project3-pdf-agent/
│   └── project4-code-assistant/
├── prompts/
│   ├── system_prompts.md
│   └── useful_prompts.md
├── resources/
│   ├── papers.md
│   ├── books.md
│   └── videos.md
└── progress.md
```

# Phase 1 -- AI Fundamentals (2--3 days)

## Objectives

-   Understand what an LLM is.
-   Understand the difference between an LLM, chatbot, and AI agent.
-   Learn the Think → Act → Observe loop.

### Deliverables

-   Notes on AI agents.
-   Diagram of the agent loop.

------------------------------------------------------------------------

# Phase 2 -- Claude API (2--4 days)

## Learn

-   Create an Anthropic account.
-   Generate an API key.
-   Send your first request.
-   Read responses.
-   Count tokens.
-   Understand model parameters.

### Practice

-   Build a Hello Claude script.
-   Create a multi-turn chat.

------------------------------------------------------------------------

# Phase 3 -- Prompt Engineering (2 days)

## Learn

-   Clear instructions
-   Few-shot prompting
-   Role prompting
-   JSON outputs
-   Prompt evaluation

### Practice

-   Convert prompts into structured JSON.
-   Compare prompt quality.

------------------------------------------------------------------------

# Phase 4 -- Tool Calling (1 week)

## Learn

-   Function calling
-   Tool schemas
-   Handling tool responses
-   Multiple tools

### Practice

-   Calculator tool
-   Weather tool
-   Local file reader

------------------------------------------------------------------------

# Phase 5 -- First AI Agent

## Build

A research assistant that: 1. Receives a topic. 2. Searches for
information. 3. Decides whether another search is needed. 4. Produces a
final summary.

------------------------------------------------------------------------

# Phase 6 -- Memory

## Learn

-   Conversation memory
-   Long-term memory
-   External storage

### Practice

-   Remember user preferences.
-   Save and retrieve notes.

------------------------------------------------------------------------

# Phase 7 -- Model Context Protocol (MCP)

## Learn

-   MCP concepts
-   MCP servers
-   Connecting Claude to external systems

### Practice

-   Connect to a local filesystem.
-   Connect to GitHub.

------------------------------------------------------------------------

# Phase 8 -- Build Real Projects

Projects: 1. Research assistant 2. PDF summarizer 3. Email assistant 4.
Meeting notes assistant 5. File organizer 6. GitHub code reviewer 7.
Literature review assistant

------------------------------------------------------------------------

# Phase 9 -- Agent Frameworks

After understanding the fundamentals, learn: - LangGraph - CrewAI -
OpenAI Agents SDK - Claude Managed Agents

Focus on understanding what each framework automates.

------------------------------------------------------------------------

# Suggested Timeline

  Week   Focus
  ------ ---------------------------------
  1      Python (if needed) + Claude API
  2      Prompt engineering
  3      Tool calling
  4      Research agent
  5      Memory
  6      MCP
  7      Real-world projects
  8      Frameworks

------------------------------------------------------------------------

# Recommended Resources

## Official

-   Anthropic Documentation
-   Claude API Documentation
-   Claude Managed Agents Quickstart
-   Anthropic Academy

## Books

-   Designing Machine Learning Systems
-   Building LLM Applications for Production

## Papers

-   ReAct
-   Toolformer
-   MRKL Systems

------------------------------------------------------------------------

# Progress Checklist

-   [ ] Understand AI agents
-   [ ] Learn Claude API
-   [ ] Master prompt engineering
-   [ ] Build tool-calling examples
-   [ ] Build first research agent
-   [ ] Add memory
-   [ ] Learn MCP
-   [ ] Build four production-style agents
-   [ ] Learn LangGraph
-   [ ] Learn Claude Managed Agents
