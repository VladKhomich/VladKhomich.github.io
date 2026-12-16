---
layout: post
title: What I Learned Building a Work Assistant on Wippy and KickSide
excerpt: Knowledge bases, email and coding agents in one self-hosted app, and what broke on the way
post_key: squire
toc: true
toc_levels: [h1]
---

I used to work on huge projects. There was one client, one team and one backlog, and after a few months I had most of the context in my head.

Now I have a pool of small and mid-size engagements instead. Each one has its own people, email threads, calls, environments and unwritten rules. None of them is too big on its own, but together they don't fit in my head anymore. I started losing context, and with it the answers to simple questions:

- What does this client need from me, and by when?
- What do other people owe me?
- What did we agree on during the last call?

The answers existed, but they were spread across Gmail, calendars, call transcripts and Jira. A task tracker alone didn't look like a solution, because I would have to keep it up to date myself.

So this autumn I built Squire, a personal app that reads my work email and call transcripts, keeps a knowledge base per project, and tracks what I owe and what I'm waiting for. My coding agents get the context they need from it and can write back to it.

This post covers how it's set up, what it can do, and what went wrong on the way. Squire itself is not public, but most of the lessons don't depend on the stack.

This is what I see in the morning:

[![Squire dashboard](../images/squire-post/dashboard.png)](/images/squire-post/dashboard.png)

> 💡 All screenshots come from a separate demo instance. Apart from my name, the companies, people, emails, tasks and agent sessions on them are invented, and the agent's answer below is scripted.

# What Squire can do

Today it can:

- import work emails, sort them by project, mark threads that wait for my answer and help with a draft
- import call transcripts and write down the summary, decisions, risks and open questions
- find tasks in emails and calls, and track both what I owe and what others owe me
- keep a knowledge base per project with its emails, calls, documents and decisions
- prepare a brief before a call: people, open items, promises from both sides
- give project context to coding agents, save their results and show which of them wait for me
- show how much of my Claude subscriptions is used and when the limits reset
- answer questions and update tasks through an agent called "Ask Squire"

The last one, Ask Squire, was easy to build. In Wippy an agent is one registry entry (more about entries below) with a prompt, a model and a list of tools. The [wippy/agent](https://hub.wippy.ai/wippy/agent) module runs it, and KickSide already has the chat window. I can open it from a project, a task or an email, and it knows what I'm looking at. Here I ask about a client:

![Asking Squire what I owe a client](../images/squire-post/ask-squire.png)

# Wippy and KickSide in two minutes

The app has three layers, and I wrote only the top one. Disclosure: the other two are built by Spiral Scout, where I work.

[Wippy](https://wippy.ai) is an open-source runtime, a single Go binary. You don't write Go to use it. An application is a set of registry entries in YAML, and some of them point to Lua or WASM code. In an app that already has a router, these two entries and a few lines of Lua make an HTTP endpoint:

```text
- name: hello
  kind: function.lua
  source: file://hello.lua
  method: handler
  modules:
    - http

- name: hello.endpoint
  kind: http.endpoint
  meta:
    router: app:api
  method: GET
  path: /hello
  func: app:hello
```

The `modules` list is important. Lua code is sandboxed and can load only what its entry declares. Access to everything else is denied by default, and I like that in an app that reads my inbox. Long-running work lives in supervised processes that exchange messages, like in Erlang.

[KickSide](https://kickside.ai) is a source-available application platform built from Wippy entries. It brings the things I didn't want to write again: users and login, a web shell, OAuth connections, knowledge bases, scheduling, an agent runtime and an MCP server (MCP is the protocol that coding agents use to call external tools).

KickSide and the Wippy libraries come as modules from the [Wippy Hub](https://hub.wippy.ai/), and you add only the ones you need. My instance has about 40 KickSide modules, and most of them are there because other modules need them. These are the ones Squire relies on most:

- [kickside/google](https://hub.wippy.ai/kickside/google) connects Gmail and Calendar
- [kickside/fireflies](https://hub.wippy.ai/kickside/fireflies) connects Fireflies, where my call transcripts come from
- [kickside/knowledge](https://hub.wippy.ai/kickside/knowledge) and [kickside/kb10](https://hub.wippy.ai/kickside/kb10) are the knowledge bases and the engine under them
- [kickside/mcp](https://hub.wippy.ai/kickside/mcp) is the MCP server
- [wippy/agent](https://hub.wippy.ai/wippy/agent) and [wippy/llm](https://hub.wippy.ai/wippy/llm) run agents and call models from different providers

Squire is my code on top: around 33,000 lines of Lua plus a Vue UI. It decides which email belongs to which project, what counts as a task, and what context an agent gets.

```mermaid
---
config:
  theme: base
  themeVariables:
    fontFamily: Arial
    lineColor: "#94a3b8"
    primaryTextColor: "#1f2937"
    edgeLabelBackground: "#ffffff"
  flowchart:
    curve: basis
    nodeSpacing: 45
    rankSpacing: 50
---
flowchart TD
    G("Gmail, Calendar"):::ext <-->|"mail in,<br/>drafts out"| S("Squire<br/>on KickSide and Wippy"):::main
    F("Call transcripts"):::ext -->|"every 30 min"| S
    CC("Coding agents"):::ext <-->|"&nbsp;MCP&nbsp;"| S
    S <--> PG[("Postgres")]:::step
    S <--> L("LLMs"):::ext

    classDef main fill:#1fa955,stroke:#15803d,color:#ffffff,font-weight:bold
    classDef step fill:#e8f6ee,stroke:#1fa955,color:#14532d
    classDef ext fill:#ffffff,stroke:#94a3b8,color:#1f2937
    classDef ask fill:#fff4e0,stroke:#f0a43a,color:#7c4a03
    classDef off fill:#f1f5f9,stroke:#cbd5e1,color:#64748b,stroke-dasharray:4 3
```

Squire and its database run on my PC. The LLMs, email, calendar and call services are outside.

# Email: most of the work happens before the LLM

I could send every email to a model and ask what to do with it. Instead, most of the pipeline is ordinary code:

```mermaid
---
config:
  theme: base
  themeVariables:
    fontFamily: Arial
    lineColor: "#94a3b8"
    primaryTextColor: "#1f2937"
    edgeLabelBackground: "#ffffff"
  flowchart:
    curve: basis
    nodeSpacing: 45
    rankSpacing: 50
---
flowchart TD
    A("New thread"):::ext --> B{"Which<br/>project?"}:::ask
    B -->|"clear match"| E("Clean up,<br/>convert to markdown"):::main
    B -->|"not sure"| R("Review queue"):::ask
    B -->|"noise"| X("Filtered out"):::off
    R -->|"I pick a project"| E
    E --> K("Project<br/>knowledge base"):::step
    E --> T("Task proposals"):::step
    E --> P("Needs my reply?"):::step

    classDef main fill:#1fa955,stroke:#15803d,color:#ffffff,font-weight:bold
    classDef step fill:#e8f6ee,stroke:#1fa955,color:#14532d
    classDef ext fill:#ffffff,stroke:#94a3b8,color:#1f2937
    classDef ask fill:#fff4e0,stroke:#f0a43a,color:#7c4a03
    classDef off fill:#f1f5f9,stroke:#cbd5e1,color:#64748b,stroke-dasharray:4 3
```

A thread goes to a project by explicit rules: a Gmail label, a sender address or a client domain. Promotions and senders I ignore are filtered out. If nothing matches, it waits in the review queue, with a suggestion if Squire has one. A wrong guess here is expensive, because one client's email would end up in another client's knowledge base.

![Review queue for emails without a clear project](../images/squire-post/review-queue.png)

Before indexing, Squire removes quoted replies, legal disclaimers and repeated signatures. It's boring code, but without it a ten-message thread contains the same text ten times, and search returns the footer.

Squire also marks threads that need my answer and helps with the draft. It has no code that sends email. It can only save a Gmail draft, and I press the button.

> 💡 The Google permission for creating drafts also allows sending, so the limit here is only in my code. If you build something similar, check what your token allows.

# One knowledge base per project

Emails, call transcripts, documents, decisions and task records all go to the knowledge base of their project. When an email thread grows, the new version replaces the old one, so search doesn't return three copies of the same conversation.

I didn't build the knowledge base from scratch. Storage, chunking, embeddings and search come from [kickside/knowledge](https://hub.wippy.ai/kickside/knowledge) and its engine, [kickside/kb10](https://hub.wippy.ai/kickside/kb10). I choose the embedding model (a Qwen3 one), hand over clean markdown, and decide what goes in and when it's outdated.

![Search in a project knowledge base](../images/squire-post/knowledge-base.png)

Why not a single big knowledge base with a project filter? KickSide's search didn't have one when I built this, and I'm glad, because a filter is something you can forget. Anything that writes to a client, like a reply draft or a status update, can query only the knowledge base of that client's project. This is set in code, and the model can't change it.

Ask Squire and the coding agents are different. They can search all projects and are only instructed to keep them apart. For a tool with one user I accept that.

Squire also uses these knowledge bases to write a status digest for each project and a brief before a call. Claude Sonnet 5.5 writes both through the API, and it summarizes calls too.

![Brief for an upcoming call](../images/squire-post/brief.png)

# What went wrong with tasks

Squire extracts tasks from emails and calls. In the first two months it extracted 201 of them, and I dismissed 139.

I went through the history and found several problems:

- The model decided what counted as my work. It raised questions I had asked other people, things already answered, and promises made by someone else.
- The same request came back again and again. One sentence was raised as a task in 6 of 14 runs on the same thread.
- Extraction wasn't even the main source of tasks. At one point 94 of 113 active tasks had been created by coding agents. I had given them a "create task" tool with no limits, and they created a lot of tasks.

I also checked if a better model would help. Squire extracts tasks from emails with Gemma 4 26B, a self-hosted open model on a remote server. I ran the extraction on 83 threads with Gemma, Claude Haiku 5.5 and Claude Sonnet 5.5, and the two Claude models did no better than Gemma. The test set is small, so this doesn't prove much, but I stopped comparing models and looked at the rules.

# How a task is decided now

Now the model doesn't decide what becomes a task. It reads the email and describes what it found: who asks, who should act, and where exactly the email says so. Ordinary code makes the decision, and most of its rules have unit tests that don't need a model.

Two more things helped. Every rejected candidate is logged with a reason, so when a task is missing, I can see why. And each extracted task keeps a quote from the email or the call, so I can check it in a few seconds without opening Gmail.

What passes is still a proposal. I accept or dismiss it.

![A task with the quote it came from](../images/squire-post/task-detail.png)

> 💡 For risky automations I now add a report mode between off and on. In this mode the automation only writes down what it would have done, so I can check its decisions before I trust it with them.

# Coding agents

The same knowledge is useful to coding agents, so Squire has an MCP server. It's based on the [kickside/mcp](https://hub.wippy.ai/kickside/mcp) module, which handles the protocol, the tokens and the list of tools each token can call. The tools themselves are mine. There are a few dozen of them, and Ask Squire and Claude Code use the same ones. An agent can load a task with its emails and decisions, ask the project's knowledge base, and leave a note with the result. I don't have to paste the background into every prompt.

This is also where most of the extra tasks came from, so agents need a limit. I added a small daily allowance of new tasks per project. Anything above it should arrive as a proposal. For now the limit runs in report mode.

> 💡 If you give agents a tool that creates things, decide what they may create and how much before you connect them.

People sometimes paste passwords into emails and notes, and search would return them to an agent. So everything Squire's own tools return goes through a filter that masks text that looks like a credential. It works by patterns, so it can miss some.

When several sessions run at once, it's easy to miss the one that waits for my answer. Squire has a board for them, where sessions are linked to their tasks and I can see which ones are working and which are waiting for me.

![Agents board](../images/squire-post/agents-board.png)

When I open a session, I see its transcript and, next to it, what came out of it: email drafts, Jira updates, logged time, pull or merge requests and linked tasks. I don't have to read the whole conversation to find out what it changed.

![Session transcript with its email draft, Jira updates and tasks](../images/squire-post/agent-session.png)

The page with the board also shows how much of my Claude subscriptions is already used:

![Claude subscription usage](../images/squire-post/agents-usage.png)

# Access from my phone

Squire runs on my PC, but I want to check a brief or answer an agent when I'm away from it. I didn't want to open a port on my router for this, so I use [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/):

```mermaid
---
config:
  theme: base
  themeVariables:
    fontFamily: Arial
    lineColor: "#94a3b8"
    primaryTextColor: "#1f2937"
    edgeLabelBackground: "#ffffff"
  flowchart:
    curve: basis
    nodeSpacing: 45
    rankSpacing: 50
---
flowchart TD
    P("My phone"):::ext --> A{"Cloudflare Access:<br/>is it me?"}:::ask
    A -->|"&nbsp;no&nbsp;"| X("Login page"):::off
    A -->|"&nbsp;yes&nbsp;"| T("Cloudflare Tunnel"):::ext
    T --> N("nginx on my PC"):::step
    N --> S("Squire"):::main

    classDef main fill:#1fa955,stroke:#15803d,color:#ffffff,font-weight:bold
    classDef step fill:#e8f6ee,stroke:#1fa955,color:#14532d
    classDef ext fill:#ffffff,stroke:#94a3b8,color:#1f2937
    classDef ask fill:#fff4e0,stroke:#f0a43a,color:#7c4a03
    classDef off fill:#f1f5f9,stroke:#cbd5e1,color:#64748b,stroke-dasharray:4 3
```

A small `cloudflared` container on my PC opens an outgoing connection to Cloudflare, so there are no open ports at home. Cloudflare Access asks for a login before a request gets into the tunnel, and only my email is allowed. Squire has its own login after that.

Between the tunnel and Squire there is an nginx container. It replaces local addresses with the public one, so I didn't have to change Squire itself. It also blocks the admin tools and a few endpoints that only scripts on my PC need.

If you do the same, create the login rule first and the public address last. Otherwise anyone can reach your app while you are still configuring it.

# What it still can't do

Squire is a tool for one person, and it has limits:

- It runs on one PC, and I start it by hand. When it's down, nothing is synced.
- One DNS error disabled the job that imports calls, and it took me about two weeks to notice. Scheduled jobs now record an error and keep their schedule, but there is still no alert on my phone.
- Email is untrusted input, and agents read it. The email pipeline can only prepare drafts and propose tasks, and I approve both. Ask Squire and the coding agents can search every project and change tasks directly. That part still needs the defences from [my previous post](/prompt-injection-in-rag-agentic-systems/).
- My evaluation set is too small to prove that extraction became better. Labelling a proper one by hand is the next thing on my list.

# Summary

Wippy and KickSide saved me from writing the platform (login, OAuth, search, the agent runtime), so I only had to write the part about my own work. Squire is far from finished, but the answers to the three questions from the beginning are now in one place.

If you want to build something similar, start with the review queue and the log of rejected items, and don't give agents a "create task" tool without a limit, like I did in the first iteration.

# References

- [Wippy](https://wippy.ai) and [its runtime on GitHub](https://github.com/wippyai/runtime)
- [KickSide](https://kickside.ai) and [its source on GitHub](https://github.com/kicksideai/kickside)
- [Wippy Hub](https://hub.wippy.ai/), the module registry
