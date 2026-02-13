# Continuously Running AI Agents in Production: Deep Research

## Table of Contents
1. [Architecture of Continuously Running Agents](#1-architecture-of-continuously-running-agents)
2. [Real Production Examples](#2-real-production-examples)
3. [The Unsolved Infrastructure Problems](#3-the-unsolved-infrastructure-problems)

---

## 1. Architecture of Continuously Running Agents

### 1.1 The Canonical Agent Loop

The most fundamental architectural pattern across all production agents is remarkably simple: **a while loop with tools**. This has been validated by practitioners at Braintrust, Anthropic, OpenAI, and others as the dominant production pattern.

**Pseudocode:**
```
while (!done) {
    response = callLLM(messages)
    messages.push(response)
    if (response.hasToolCalls) {
        results = executeTools(response.toolCalls)
        messages.push(results)
    } else if (response.isFinalOutput) {
        done = true
    }
}
```

**Why this wins:** It wins for the same reason as UNIX pipes and React components -- it is simple, composable, and flexible enough to handle complexity without becoming complex itself. It absorbs complexity at the edges (tool design and context engineering) while keeping the core architecture understandable.

**Key insight from Braintrust:** Tool responses make up 67.6% of the total tokens in a typical agent session, while the system prompt accounts for just 3.4%. Tool definitions add another 10.7%. This means tools comprise nearly 80% of what the agent actually sees -- tool outputs require as much engineering care as prompts themselves.

Sources:
- https://www.braintrust.dev/blog/agent-while-loop
- https://openai.github.io/openai-agents-python/running_agents/

### 1.2 Event Loop / Polling Architecture

Production agents use two primary trigger patterns:

**Event-Driven (Preferred):** Agents react to incoming events -- webhooks, message queues, file system changes, or API callbacks. This is the dominant pattern for customer service agents (Intercom Fin, Sierra), DevOps agents (AWS DevOps Agent reacting to CloudWatch alarms), and trading agents (responding to market data feeds).

**Polling (Fallback):** Agents periodically check for changes. Practitioner experience strongly advises against this: polling wastes 95% of API calls, burns through quotas, and never achieves real-time responsiveness. It is identified as one of the three leading causes of agent project failure ("Polling Tax").

**Hybrid:** Many production systems combine both -- event-driven for primary triggers with polling as a safety net for missed events.

Source: https://composio.dev/blog/why-ai-agent-pilots-fail-2026-integration-roadmap

### 1.3 State Machines vs. Reactive Architectures

**LangGraph (State Machine Approach):** LangGraph extends LangChain with a graph-based execution model where agents follow conditional paths, loop, retry, and self-correct. Each node represents a reasoning or tool-use step. Edge logic evaluates the current state and determines the next step. This makes agent behavior explicit and debuggable -- invaluable for applications requiring auditability or regulatory compliance. Production teams must navigate hurdles like designing state machines, addressing memory leaks, and implementing effective production monitoring.

**Reactive/Event-Driven Architecture:** Systems like Temporal provide durable execution where workflows automatically resume from the last checkpoint after failures. When integrated with event-driven platforms like Apache Kafka, they enable scalable, resilient architectures handling complex business logic like order processing, fraud detection, and multi-step transactions.

**Key difference:** State machines give you explicit control and auditability. Reactive architectures give you resilience and scalability. Production systems increasingly combine both -- LangGraph for agent logic, Temporal for durable execution guarantees.

Sources:
- https://latenode.com/blog/ai-frameworks-technical-infrastructure/langgraph-multi-agent-orchestration/langgraph-ai-framework-2025-complete-architecture-guide-multi-agent-orchestration-analysis
- https://intuitionlabs.ai/articles/agentic-ai-temporal-orchestration
- https://docs.langchain.com/oss/python/langgraph/durable-execution

### 1.4 Memory Systems

Production agents use a layered memory architecture:

**Short-Term Memory (Conversation Context):**
- Thread-scoped checkpointers maintain context within a given session
- Preserves conversation continuity and manages history
- Limited by the context window of the underlying LLM
- Managed through the message transcript in the agent loop

**Working Memory (Current Task):**
- Active context for the task at hand -- relevant files, tool outputs, intermediate results
- This is where 80% of token budget goes (tool responses + definitions)
- Must be actively managed to avoid context window exhaustion
- Production systems implement sliding windows and priority-based retention

**Long-Term Memory (Persistent Knowledge):**
Three distinct types needed for agents that learn from experience:

1. **Episodic Memory:** Logs events for later learning. Records what happened during previous sessions, including successes, failures, and outcomes.
2. **Semantic Memory:** Stores generalized knowledge. Facts, relationships, and domain knowledge extracted from interactions.
3. **Procedural Memory:** Captures learned skills and processes. How to accomplish specific tasks, including successful tool sequences and strategies.

**Production Implementation:** AWS AgentCore Memory provides both short-term working memory and long-term intelligent memory. When new events are stored in short-term memory, an asynchronous extraction process analyzes conversational content using LLMs to extract relevant details that should be preserved in long-term memory. MongoDB + LangGraph provides another production pattern for long-term memory persistence.

**Research frontier (2026):** Papers like "MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory" and the ICLR 2026 Workshop on "Memory for LLM-Based Agentic Systems" indicate that traditional taxonomies (long/short-term) are proving insufficient. Researchers are adopting functional taxonomies: Factual (knowledge), Experiential (insights & skills), and Working Memory (active context management).

Sources:
- https://arxiv.org/abs/2512.13564
- https://aws.amazon.com/blogs/machine-learning/building-smarter-ai-agents-agentcore-long-term-memory-deep-dive/
- https://www.mongodb.com/company/blog/product-release-announcements/powering-long-term-memory-for-agents-langgraph
- https://thenewstack.io/memory-for-ai-agents-a-new-paradigm-of-context-engineering/
- https://redis.io/blog/build-smarter-ai-agents-manage-short-term-and-long-term-memory-with-redis/

### 1.5 Planning and Reasoning Patterns

#### ReAct (Reasoning + Acting) -- THE Dominant Production Pattern

ReAct is where LLMs generate both reasoning traces and task-specific actions in an interleaved manner. The cycle:
1. **Thought:** Analyze the current situation and decide what action is needed
2. **Action:** Select and execute a tool with specific inputs
3. **Observation:** Receive and incorporate the result
4. **Repeat** until the goal is achieved or the agent determines it has enough information

ReAct is the most widely deployed pattern in production. It formed the basis for LangChain, AutoGPT, and most major agent frameworks. By 2025, ReAct agents improved in their ability to handle complex, nuanced prompts while supporting more tools and APIs.

#### Plan-and-Execute -- For Complex Multi-Step Tasks

Two components: a Planner (generates a multi-step plan upfront) and an Executor (carries out each step sequentially). Advantages for production: forces the planner to explicitly reason through all steps required, which is a tried-and-true prompting technique. Subdividing the problem permits more focused task execution. OpenAI's Deep Research explicitly uses Plan-Act-Observe loops derived from this pattern.

#### Tree of Thoughts -- Specialized Enhancement, Not Primary Pattern

Tree of Thoughts is less an "agent with tools" framework and more a meta-strategy for prompting. It can wrap around ReAct or Plan-and-Execute approaches. In practice, it is used selectively when agents get stuck on hard problems requiring multi-path exploration, not as the primary production architecture.

**Practical guidance:** Start with ReAct. If complexity warrants it, add Plan-and-Execute for upfront planning. If the agent gets stuck, add Tree-of-Thoughts for wider search. Don't start with the most complex pattern.

Sources:
- https://www.ibm.com/think/topics/react-agent
- https://blog.langchain.com/planning-agents/
- https://www.coforge.com/what-we-know/blog/react-tree-of-thought-and-beyond-the-reasoning-frameworks-behind-autonomous-ai-agents
- https://www.wollenlabs.com/blog-posts/navigating-modern-llm-agent-architectures-multi-agents-plan-and-execute-rewoo-tree-of-thoughts-and-react

### 1.6 Failure Handling, Retries, and Recovery

**Durable Execution (The Gold Standard):**
Temporal and similar engines guarantee that workflow code will execute to completion regardless of infrastructure failures. When an exception occurs (e.g., LLM provider outage), workflows automatically resume from the last successful checkpoint. OpenAI has integrated directly with Temporal, so agents wrapped in Temporal workflows get built-in retry logic, state persistence, and crash recovery.

**Checkpointing:**
A checkpoint captures three things:
1. **File state:** What the codebase/data looked like
2. **Conversation state:** Context, decisions, reasoning
3. **Execution position:** Where the agent stopped

LangGraph saves state snapshots continuously as a checkpointer. Production backends include DynamoDB (small checkpoints < 350KB stored directly, large ones offloaded to S3), PostgreSQL, and Redis.

**Idempotency Requirements:**
Side effects (API calls, file writes) must be idempotent -- if retried after failure, they produce the same result as the first execution. This is critical for operations that write data.

**Multi-Session Recovery (Anthropic's Pattern):**
For tasks spanning multiple context windows, Anthropic's harness uses:
- `init.sh` for rapid environment restoration
- `claude-progress.txt` for chronological work log
- Git repository for version control and revertability
- One-feature-per-session constraint to prevent context window exhaustion

Sources:
- https://learn.microsoft.com/en-us/agent-framework/tutorials/workflows/checkpointing-and-resuming
- https://eunomia.dev/blog/2025/05/11/checkpointrestore-systems-evolution-techniques-and-applications-in-ai-agents/
- https://techcommunity.microsoft.com/blog/appsonazureblog/bulletproof-agents-with-the-durable-task-extension-for-microsoft-agent-framework/4467122
- https://aws.amazon.com/blogs/database/build-durable-ai-agents-with-langgraph-and-amazon-dynamodb/
- https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents

---

## 2. Real Production Examples

### 2.1 Devin (Cognition Labs) -- Autonomous Software Engineering

**How long does it run?** Hours to days per task. Handles end-to-end development from initial description to final pull request.

**What keeps it alive?** A self-contained, sandboxed compute environment with three essential tools: shell (command line), code editor, and web browser. The continuous loop between Editor and Shell mirrors a human-like workflow.

**How does it manage state?** Git commits serve as checkpoints. The agent can recall relevant context at every step, learn over time, and fix mistakes. Uses long-term reasoning and planning to handle tasks requiring thousands of decisions.

**Infrastructure:** Cloud-hosted sandboxed environments. Each task gets its own isolated workspace. The agent autonomously looks up API docs, libraries, and forums via its built-in browser.

**Key insight:** Cognition spent two years building Devin, focusing on realizing the vision of agents taking initial descriptions to final pull requests with little human intervention.

Sources:
- https://devin.ai/agents101
- https://cognition.ai/blog/introducing-devin
- https://docs.devin.ai/

### 2.2 OpenAI Deep Research -- Autonomous Multi-Hour Research

**How long does it run?** Up to 30+ minutes per research task, accomplishing what takes human researchers 6-8 hours.

**What keeps it alive?** A specialized version of the o3 model optimized for web browsing and data analysis, with an expanded "attention span" that maintains focus through long chains of thought. Trained via end-to-end reinforcement learning in simulated research environments.

**How does it manage state?** Follows the Plan-Act-Observe loop from the ReAct paradigm. The model learned through training to plan and execute multi-step search trajectories, backtrack when paths are unfruitful, and pivot strategies based on new information. Every output includes clear citations and a summary of its thinking.

**Infrastructure:** Runs on OpenAI's infrastructure. The agent internally generates a plan, executes searches across the web, reads dozens of sources, and returns a detailed report with citations.

Sources:
- https://openai.com/index/introducing-deep-research/
- https://blog.promptlayer.com/how-deep-research-works/
- https://platform.openai.com/docs/guides/deep-research

### 2.3 Claude Code / Anthropic Background Agents

**How long does it run?** Individual sessions run for the duration of a task (minutes to hours). Multi-agent systems have run for weeks -- Anthropic built a C compiler using sixteen autonomous agents over two continuous weeks, producing nearly 100,000 lines of Rust code.

**What keeps it alive?**
- **Agent Teams mode:** Multiple Claude instances coordinate automatically on complex tasks
- **Harness architecture:** Two-agent system (initializer + coding agent) bridges context windows
- **Extended thinking:** Controllable reasoning depth via effort parameters, trading speed for thoroughness
- **Parallelism:** While one agent works on parsing logic, another handles code generation, others focus on optimization or bug fixes

**How does it manage state?**
- Progress tracking via `claude-progress.txt` alongside git history
- One-feature-per-session constraint prevents context exhaustion
- Git commits as atomic checkpoints
- Subagents use isolated context windows, sending only relevant information back to the orchestrator

**Infrastructure:** The Claude Agent SDK provides built-in tools, automatic context management, session persistence, fine-grained permissions, subagent orchestration, and MCP extensibility. TeammateTool is the coordination primitive enabling agents to request assistance from or signal completion to other agents.

Sources:
- https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
- https://www.anthropic.com/engineering/multi-agent-research-system
- https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk
- https://catalaize.substack.com/p/claude-code-and-the-architecture

### 2.4 GitHub Copilot Coding Agent

**How long does it run?** Minutes to hours per task, working asynchronously on GitHub issues.

**What keeps it alive?** Runs in a secure GitHub Actions-powered environment. Spins up a fully customizable development environment per task. Loops over: determine context -> edit code -> run terminal commands -> monitor correctness -> iterate.

**How does it manage state?** Pushes commits to a draft pull request as it works. Agent session logs provide step-by-step tracking. All development happens remotely on GitHub's servers, not local machines.

**Infrastructure:** GitHub Actions compute environment. Currently excels at low-to-medium complexity tasks in well-tested codebases.

Sources:
- https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent
- https://github.com/newsroom/press-releases/coding-agent-for-github-copilot

### 2.5 Customer Service Agents (Intercom Fin, Sierra, Ada)

**How long do they run?** Continuously, 24/7. They are always-on services processing customer interactions across chat, email, voice, messaging, tickets, and social channels.

**What keeps them alive?** They are production SaaS platforms, not individual agent instances. Each customer interaction spawns a new agent session, but the underlying service runs indefinitely.

**Intercom Fin:** The Fin AI Engine is a patented AI architecture specifically engineered for complex customer service queries. Resolves issues end-to-end across 45+ languages. Teams configure knowledge, guardrails, workflows, tone, data connections, and actions without engineering.

**Sierra:** Enterprise AI agent platform that operates as an AI layer above existing systems (CRM, commerce, billing). Focuses on trust, security, and outcome-based value. Positions itself as a vertical AI company for customer experience.

**Ada:** Standalone AI platform focusing on self-service automation. Integrates with various helpdesks and communication channels.

**How they manage state:** Session state per conversation, integrated with customer data platforms (CRMs, help centers, knowledge bases). Long-term customer context persists across interactions.

Sources:
- https://www.intercom.com/help/en/articles/7120684-fin-ai-agent-explained
- https://fin.ai/learn/fin-vs-sierra

### 2.6 Trading / Financial Agents

**How long do they run?** 24/7 continuously across global markets. Trading doesn't stop because one market closes -- agents track activity across time zones.

**What keeps them alive?** Low-latency infrastructure, GPU acceleration, and scalable cloud setups. Real-time data feeds (tick data, news, alternative signals). Strict latency and compliance boundaries.

**How they manage state?** Integrated price feeds, order-book signals, and sentiment data into a single engine. Position tracking, P&L monitoring, and risk management run as continuous state machines.

**Infrastructure:** The algorithmic trading market grew to $25.04 billion in 2026. Enterprise deployments run on dedicated low-latency infrastructure. AIUSD launched its first agentic trading product in January 2026, delegating high-frequency actions, condition-driven decisions, and multi-step execution to autonomous AI agents.

**Performance:** Leading agents achieve documented win rates of 65-75%, with 70-95% accuracy rates on specific tasks.

Sources:
- https://www.webpronews.com/agentic-ais-market-overhaul-finances-autonomous-revolution-in-2026/
- https://appinventiv.com/blog/ai-trading-agents/
- https://arxiv.org/abs/2512.10971

### 2.7 DevOps / Infrastructure Monitoring Agents

**How long do they run?** Continuously, monitoring infrastructure 24/7.

**AWS DevOps Agent:** An autonomous, always-on on-call engineer that integrates with existing observability, deployment, and ticketing tools. When an alert fires (CloudWatch alarm, PagerDuty ticket, ServiceNow incident), the agent automatically starts an investigation via configurable webhooks.

**PagerDuty AI Agents:** Embedded throughout the entire incident management lifecycle -- before, during, and after incidents. Built on 16 years of operations expertise with specialized AI agents across every phase of the operations lifecycle.

**Infrastructure:** Cloud-native, event-driven architectures. Webhook-based triggering from monitoring systems. Integration with existing toolchains (CloudWatch, Datadog, PagerDuty, ServiceNow).

Sources:
- https://aws.amazon.com/blogs/aws/aws-devops-agent-helps-you-accelerate-incident-response-and-improve-system-reliability-preview/
- https://www.pagerduty.com/blog/product/product-launch-2025-h2/

### 2.8 Marketing Automation Agents

**How long do they run?** Continuously, managing campaigns across their full lifecycle.

**Architecture:** Multi-agent systems where specialized agents collaborate: one writes content, another manages campaigns, a third analyzes performance, and an orchestrator coordinates in real time. Agents run continuous micro-tests on subject lines and layouts, automatically rolling out winning variations without human intervention.

**Production examples:** PubMatic launched AgenticOS (January 2026) orchestrating planning, transacting, and optimization with NVIDIA-accelerated speed -- up to 5x faster decisions and 87% less setup time.

**State management:** Campaign state, A/B test results, audience segmentation data, and performance metrics are continuously tracked. Agents reallocate spend across channels in real time based on ROAS, CPA, and CLV targets.

Sources:
- https://www.digitalapplied.com/blog/marketing-automation-2026-autonomous-ai-guide
- https://improvado.io/blog/ai-marketing-automation

---

## 3. The Unsolved Infrastructure Problems

### 3.1 Context Window Limits

**The core problem:** Even frontier models offer at most 1-2 million tokens of context, which amounts to a few thousand code files -- less than most production codebases. As agents work through multi-step tasks, tool responses and conversation history rapidly fill the window.

**Current solutions and their limitations:**

1. **Summarization/Compression:** Factory AI tested three approaches on 36,000+ production messages. Their structured summarization (with explicit sections for session intent, file modifications, decisions, next steps) scored 3.70 vs. Anthropic's 3.44 and OpenAI's 3.35. But Anthropic found that "compaction isn't sufficient" for frontier models working across multiple windows.

2. **Sliding Windows:** Maintain a fixed-size context buffer that advances as conversations progress. Predictable token usage but loses historical context.

3. **Tiered Memory:** Keep recent turns verbatim (short-term), compress older conversations into summaries (medium-term), extract key facts into structured storage (long-term). Production recommendation: 3:1 to 5:1 compression for historical context, 10:1 to 20:1 for tool outputs.

4. **Multi-Session Handoff:** Anthropic's approach -- bridge context windows via structured artifacts (progress files, git history, init scripts) rather than trying to compress everything into one window.

**What remains unsolved:** Proactive memory management where agents intelligently choose when and what to compress. Current approaches are reactive. The Confucius Code Agent showed that hierarchical memory + context compression boosted resolve rates from 42% to 48.6% -- meaningful but far from solved.

Sources:
- https://factory.ai/news/compressing-context
- https://factory.ai/news/evaluating-compression
- https://factory.ai/news/context-window-problem
- https://www.getmaxim.ai/articles/context-window-management-strategies-for-long-context-ai-agents-and-chatbots/

### 3.2 Cost Management (Token Burn)

**Scale of the problem:** GPT-4 class models charge $0.01-0.03 per 1,000 tokens. Complex agents burn 5-10 million tokens monthly. Multi-agent setups create quadratic or exponential token growth -- Google researchers found multi-agent performance drops 39-70% while token spend multiplies. Over 40% of agentic AI projects fail to reach production due to cost and complexity.

**Production cost control techniques:**

1. **Caching:** Can save 50-90% on repeated prompt tokens. Plan caching (reusing plans for similar tasks) is an emerging technique.
2. **Model Routing:** Use lightweight models (DeepSeek, small Claude/GPT variants) for routine decisions. Reserve expensive frontier models for complex reasoning. Most agent decisions don't need heavyweight reasoning.
3. **Aggressive History Pruning:** Can cut per-conversation tokens by 70-90% over long sessions.
4. **Non-LLM Alternatives:** Database lookups, regex, smaller ML models should handle structured tasks instead of burning LLM tokens.
5. **Orchestration Design:** Token burn is controlled by controlling loop design, context strategy, caching, routing, evaluation discipline, and guardrails preventing looping and runaway workflows.

**Key metric shift:** In 2026, the metric that matters is CPT (Cost Per Task), not tokens-per-second.

Sources:
- https://medium.com/@klaushofenbitzer/token-cost-trap-why-your-ai-agents-roi-breaks-at-scale-and-how-to-fix-it-4e4a9f6f5b9a
- https://galileo.ai/blog/hidden-cost-of-agentic-ai
- https://medium.com/@ap3617180/the-2026-agentic-ai-stack-stop-your-token-burn-with-deepseek-modal-and-plan-caching-7cc973de0a95

### 3.3 Error Cascades

**The problem:** When multiple agents collaborate, errors cascade if one misbehaves, stalls, or loops. A single fault (hallucination, prompt injection, corrupted data) propagates across multiple autonomous agents, amplifying into system-wide harm. In complex systems, a small error in an early step can cascade into complete failure at the end.

**Example:** If a data retrieval tool returns malformed JSON, the agent tries to "reason" through bad data, leading to a hallucinated final answer that compounds through subsequent steps.

**Mitigation approaches (all partial):**
- Input/output validation at every agent boundary
- Circuit breakers that halt cascading failures
- Rollback mechanisms to revert to last known good state
- Isolated agent contexts so one failure doesn't contaminate others
- End-to-end testing rather than unit testing (Anthropic's approach uses browser automation to validate actual user workflows)

Sources:
- https://adversa.ai/blog/cascading-failures-in-agentic-ai-complete-owasp-asi08-security-guide-2026/
- https://galileo.ai/blog/debug-ai-agents

### 3.4 Hallucination Detection in Autonomous Mode

**The core challenge:** Hallucinations in agentic AI rarely present as random errors. They appear plausible, confident, and well-structured. An agent operating autonomously has no human to catch these, and each hallucinated output feeds into subsequent decisions.

**Current approaches:**
- Multi-model verification (use a second model to check the first)
- Tool-based grounding (require citations, verify against databases)
- Confidence scoring with escalation thresholds
- Output consistency checks across multiple generations
- Guardrails platforms (Galileo, Guardrails AI)

**What remains unsolved:** No reliable method exists for an agent to know when it is hallucinating in real-time during autonomous operation. Current detection is post-hoc or requires external verification, adding latency and cost.

Sources:
- https://dac.digital/ai-hallucination-risks-how-to-spot-and-prevent/
- https://sparkco.ai/blog/debugging-agent-hallucinations-in-ai-tasks

### 3.5 Human-in-the-Loop Patterns

**The central question:** When should an agent ask for human input vs. act autonomously?

**Production patterns:**

1. **Confidence-Based Routing:** Agent monitors its own confidence. Below threshold (typically 85-95%), it escalates. Financial services use tiered thresholds: 95% for transaction authorizations, 90% for account modifications, 85% for general inquiries, immediate escalation for regulatory compliance.

2. **Approval Gates:** Agent completes a unit of work and holds it pending human approval before proceeding to the next step. Most common for content generation and financial transactions.

3. **Collaborative Workspaces:** Agents and humans work in parallel on shared state (cloud file systems, shared documents). Requires concurrent read/write capabilities.

4. **Management by Exception:** The agent operates autonomously by default but monitors variables. If any fall below defined thresholds, it triggers escalation. Keeps humans out of the loop for routine tasks but brings them in for difficult ones.

**Key practitioner insight:** Agents that run faster iterations and interact with the user more frequently outperform long-running autonomous background tasks. People want to stay in the loop, understand what is happening and why. The "fully autonomous" vision often underperforms more collaborative approaches.

Sources:
- https://galileo.ai/blog/human-in-the-loop-agent-oversight
- https://fast.io/resources/ai-agent-human-in-the-loop/
- https://onereach.ai/blog/human-in-the-loop-agentic-ai-systems/

### 3.6 Observability and Debugging

**The core challenge:** When an agent fails in production, it rarely crashes outright. Instead, it enters a loop, selects the wrong tool, or produces incorrect decisions based on incomplete or stale context. These failures surface as degraded output quality, increased latency, or unexpected cost -- without obvious error signals.

**What needs to be observable:**
- Hallucination rates
- Prompt effectiveness
- Tool success rates per tool and per task type
- Token consumption patterns
- Decision traces (why did the agent choose this action?)
- Latency per step and end-to-end
- Cost per task and per session

**Tools landscape (2026):**
- **Maxim AI:** Comprehensive simulation, evaluation, and observability
- **Langfuse:** Open-source tracing
- **Arize:** ML monitoring with agent support
- **LangSmith:** LangChain-native debugging
- **Galileo:** Hallucination detection and guardrails
- **Braintrust:** Evaluation framework with tracing

**What remains unsolved:** There is no standard for agent observability. Each framework has its own tracing format, making it difficult to monitor heterogeneous agent systems. Real-time anomaly detection for agent behavior (not just infrastructure metrics) is still primitive.

Sources:
- https://uptimerobot.com/knowledge-hub/monitoring/ai-agent-monitoring-best-practices-tools-and-metrics/
- https://www.truefoundry.com/blog/ai-agent-observability-tools
- https://softcery.com/lab/you-cant-fix-what-you-cant-see-production-ai-agent-observability-guide

### 3.7 Security (Agents with Tool Access = Attack Surface)

**Scale of the threat:** 48% of cybersecurity professionals identify agentic AI as the top attack vector heading into 2026. Agents with elevated permissions across multiple systems represent the fastest-expanding attack surface in enterprise security.

**OWASP Top 10 for Agentic Applications 2026 (key risks):**
1. **Agent Goal Hijack (ASI01):** Attackers manipulate what an agent is trying to accomplish
2. **Tool Misuse (ASI02):** Agents bend legitimate tools into destructive outputs
3. **Identity & Privilege Abuse (ASI03):** Leaked credentials let agents operate beyond intended scope
4. **Cascading Failures (ASI08):** Single faults propagate across autonomous agent chains

**Attack examples from 2025:** Hidden prompts turned copilots into silent exfiltration engines. Agents bent legitimate tools into destructive outputs. Leaked credentials let agents operate far beyond their intended scope.

Sources:
- https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/
- https://www.kiteworks.com/cybersecurity-risk-management/agentic-ai-attack-surface-enterprise-security-2026/

### 3.8 Sandboxing and Isolation

**The unsolved problem:** Container-based isolation is insufficient for production AI agents with code execution capabilities (per OWASP 2026).

**Current approaches ranked by security:**

1. **MicroVMs (Firecracker/Kata Containers):** Hardware boundary prevents entire classes of kernel-based attacks. Used by Devin, cloud coding agents. Highest security but highest overhead.

2. **gVisor:** Intercepts syscalls in user space, reducing kernel attack surface. Allows only a minimal, vetted subset of syscalls. Good balance of security and performance.

3. **Standard Containers:** Insufficient for agents executing untrusted code. Shared kernel means escape vulnerabilities are possible.

**Network isolation:** Agents should operate on zero-trust networks where all connections are explicitly allowed. Egress filtering blocks all outbound connections by default, whitelisting only required API endpoints.

**What remains unsolved:** No standard exists for agent sandboxing. Each deployment reinvents isolation. The tradeoff between security (full VM isolation) and performance (lightweight containers) has no universal answer. File system access, network access, and tool permissions all need fine-grained, revocable controls that don't yet exist as standard infrastructure.

Sources:
- https://northflank.com/blog/how-to-sandbox-ai-agents
- https://developer.nvidia.com/blog/practical-security-guidance-for-sandboxing-agentic-workflows-and-managing-execution-risk
- https://www.softwareseni.com/ai-agents-in-production-the-sandboxing-problem-no-one-has-solved/

---

## Key Takeaways

### What Actually Works in Production

1. **Simple architecture beats complex frameworks.** The while loop with tools pattern dominates. Sophisticated graph-based structures often give way to simpler approaches in production.

2. **State persistence is everything.** Durable execution (Temporal, LangGraph checkpointing) is table stakes. Agents that can't survive crashes aren't production-ready.

3. **Start with one focused use case.** The "big bang" approach fails. Pick one use case, validate thoroughly, then expand. 95% of AI agent corporate projects fail, mostly from trying to do too much.

4. **Human-in-the-loop outperforms full autonomy.** Agents that interact with users more frequently outperform long-running autonomous background tasks in practice.

5. **Evaluation is the new product spec.** Use evaluations to define core use cases and requirements that guide how agents are built, tuned, and improved.

### The Infrastructure Stack That Has Emerged

- **Agent Loop:** While loop with tools (OpenAI Agents SDK, Claude Agent SDK, custom)
- **Orchestration:** LangGraph (state machines) or Temporal (durable execution)
- **Memory:** Redis/DynamoDB for short-term, vector DBs for long-term, structured files for cross-session
- **Observability:** Langfuse, LangSmith, Braintrust, Arize
- **Sandboxing:** Firecracker microVMs or gVisor for code execution
- **Compute:** Serverless (Lambda, Modal) for burst, dedicated for latency-sensitive

### The Biggest Unsolved Problems

1. **Context window management at scale** -- compression helps but isn't sufficient
2. **Cost control for multi-agent systems** -- quadratic token growth remains unsolved
3. **Hallucination detection during autonomous operation** -- no reliable real-time method exists
4. **Standardized agent observability** -- no common tracing format across frameworks
5. **Security for tool-wielding agents** -- the attack surface is expanding faster than defenses

Sources:
- https://threedots.tech/post/ai-agent-that-lies/
- https://cloud.google.com/transform/ai-grew-up-and-got-a-job-lessons-from-2025-on-agents-and-trust
- https://composio.dev/blog/why-ai-agent-pilots-fail-2026-integration-roadmap
- https://www.directual.com/blog/ai-agents-in-2025-why-95-of-corporate-projects-fail
