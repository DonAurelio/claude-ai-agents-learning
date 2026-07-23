# Claude AI Agents Learning Path

A structured roadmap for learning how to build AI agents with Claude, from beginner to advanced. This repository serves as both a learning journal and a portfolio of working agent implementations.

---

# Repository Structure

```text
claude-ai-agents-learning/
│
├── README.md                         # Learning roadmap (this file)
│
├── notes/
│   ├── 01-llm-basics.md
│   ├── 02-claude-api.md
│   ├── 03-prompt-engineering.md
│   ├── 04-tool-calling.md
│   ├── 05-memory.md
│   ├── 06-model-context-protocol.md
│   ├── 07-agent-design-patterns.md
│   └── 08-agent-frameworks.md
│
├── examples/
│   ├── hello_claude.py
│   ├── chat.py
│   ├── tool_calling.py
│   ├── calculator_agent.py
│   ├── weather_agent.py
│   ├── file_reader_agent.py
│   └── research_agent.py
│
├── projects/
│   ├── project1-chatbot/
│   ├── project2-research-agent/
│   ├── project3-pdf-summarizer/
│   ├── project4-email-assistant/
│   ├── project5-meeting-assistant/
│   └── project6-code-reviewer/
│
├── prompts/
│   ├── system_prompts.md
│   ├── useful_prompts.md
│   └── prompt_patterns.md
│
├── resources/
│   ├── books.md
│   ├── papers.md
│   ├── blogs.md
│   └── videos.md
│
├── diagrams/
│
├── progress.md
│
└── requirements.txt
```

---

# Learning Roadmap

## Phase 1 – Learn the Fundamentals (2–3 days)

### Objective

Understand what an AI agent actually is before writing any code.

### Learn

Before writing any code, understand the difference between:

- **LLM**
  - Answers a single question.

- **Chatbot**
  - Maintains conversation history.

- **AI Agent**
  - Has a goal.
  - Uses tools.
  - Makes decisions.
  - Repeats actions until the goal is completed.

Think of an agent as:

```text
Goal
   ↓
Think
   ↓
Use a Tool?
   ↓
Observe Result
   ↓
Need more work?
   ↓
Repeat
```

This **Think → Act → Observe** loop is the foundation of almost every modern AI agent framework.

### Deliverables

- Notes explaining the differences between:
  - LLMs
  - Chatbots
  - AI Agents
- Diagram of the agent loop.

---

## Phase 2 – Learn the Claude API (2–4 days)

**Do not build agents yet.**

### Learn

- Create an Anthropic account.
- Generate an API key.
- Make your first API request.
- Send messages.
- Read responses.
- Track token usage.
- Understand:
  - temperature
  - max_tokens
  - system prompts
  - conversation history

### Practice

- Hello Claude script.
- Multi-turn conversation.
- JSON output.

### Deliverables

```
examples/
    hello_claude.py
    chat.py
```

---

## Phase 3 – Learn Prompt Engineering (2 days)

Before building agents, become comfortable writing prompts.

### Learn

- Clear instructions
- Role prompting
- Few-shot prompting
- Chain-of-thought (when appropriate)
- Structured JSON output
- Prompt evaluation

### Practice

Create prompts that:

- Summarize text
- Extract information
- Generate JSON
- Compare alternatives

### Deliverables

```
prompts/
    useful_prompts.md
    system_prompts.md
```

---

## Phase 4 – Learn Tool Calling (1 week)

This is where agents begin.

An AI agent becomes useful when it can call tools such as:

- Web search
- Calculator
- File reader
- Weather API
- Database
- Python functions

Start with one simple tool.

Example:

```text
User:
What's 57 × 834?

↓

Claude decides:

Call calculator()

↓

Tool returns:
47538

↓

Claude answers.
```

### Practice

Build:

- Calculator tool
- Weather tool
- Local file reader

### Deliverables

```
examples/
    calculator_agent.py
    weather_agent.py
    file_reader_agent.py
```

---

## Phase 5 – Build Your First Agent

Your first project should be intentionally small.

### Project

Research Agent

Input

```text
Research quantum computing.
```

Workflow

```text
Search Web
      ↓
Read Results
      ↓
Need More Information?
      ↓
Yes
      ↓
Search Again
      ↓
Summarize
```

This teaches the complete agent loop.

### Deliverables

```
projects/
    project2-research-agent/
```

---

## Phase 6 – Add Memory

Learn the different types of memory.

### Learn

- Conversation memory
- Long-term memory
- External storage
- User preferences

### Practice

Build an agent that remembers:

- Previous questions
- User preferences
- Notes stored in files

---

## Phase 7 – Learn Model Context Protocol (MCP)

Once you understand tools, learn **Model Context Protocol (MCP).**

MCP allows Claude to connect to external systems such as:

- GitHub
- Databases
- Google Drive
- Slack
- Local files

### Practice

Connect Claude to:

- Local filesystem
- GitHub
- SQLite

### Deliverables

```
notes/
    06-model-context-protocol.md
```

---

## Phase 8 – Build Real Projects

Now start building practical assistants.

Recommended projects

1. Research Assistant
2. PDF Summarizer
3. Email Assistant
4. Meeting Notes Assistant
5. File Organizer
6. GitHub Code Reviewer
7. Literature Review Assistant

Each project should introduce one new capability.

---

## Phase 9 – Learn Agent Frameworks

Only after understanding the fundamentals should you learn frameworks.

Recommended order

- LangGraph
- CrewAI
- OpenAI Agents SDK
- Claude Managed Agents

At this point you'll understand what each framework is actually automating.

---

# Suggested Timeline

| Week | Goal |
|-------|------|
| 1 | Python (if needed) + Claude API |
| 2 | Prompt Engineering |
| 3 | Tool Calling |
| 4 | Research Agent |
| 5 | Memory |
| 6 | MCP |
| 7 | Build 3–5 Real Agents |
| 8 | Learn Agent Frameworks |

---

# Recommended Resources

## Official Documentation

- Anthropic Documentation
- Claude API Documentation
- Claude Managed Agents Quickstart
- Anthropic Academy

---

## Books

- *Designing Machine Learning Systems* — Chip Huyen
- *Building LLM Applications for Production*

---

## Research Papers

- ReAct
- Toolformer
- MRKL Systems

---

## YouTube

- Anthropic
- DeepLearning.AI
- LangChain

---

# Progress Checklist

## Fundamentals

- [ ] Understand LLMs
- [ ] Understand Chatbots
- [ ] Understand AI Agents
- [ ] Understand the Think → Act → Observe loop

## Claude API

- [ ] First API request
- [ ] Multi-turn conversations
- [ ] JSON outputs
- [ ] System prompts

## Prompt Engineering

- [ ] Few-shot prompting
- [ ] Structured outputs
- [ ] Prompt evaluation

## Tool Calling

- [ ] Calculator
- [ ] Weather
- [ ] File reader

## AI Agents

- [ ] Research Agent
- [ ] Memory
- [ ] MCP

## Projects

- [ ] PDF Summarizer
- [ ] Email Assistant
- [ ] Meeting Assistant
- [ ] GitHub Code Reviewer

## Advanced

- [ ] LangGraph
- [ ] CrewAI
- [ ] OpenAI Agents SDK
- [ ] Claude Managed Agents

---

# Final Goal

By the end of this roadmap you should be able to:

- Understand how modern AI agents work.
- Build agents from scratch using the Claude API.
- Implement tool calling and memory.
- Integrate external systems using MCP.
- Build production-ready assistants.
- Confidently use frameworks such as LangGraph, CrewAI, and Claude Managed Agents because you understand the underlying concepts rather than relying on abstraction.
