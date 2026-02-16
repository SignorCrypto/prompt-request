
<img width="1486" height="569" alt="from-pull-requests-to-prompt-requests" src="https://github.com/user-attachments/assets/62c13223-b07c-4cdc-9423-190ced959599" />

# From Pull Requests to Prompt Requests

Pull requests were designed for a world where humans wrote most of the code.  
That world is ending.

Over the last year, something subtle but profound has started to happen in fast-growing teams. AI is no longer just assisting developers. It is generating real, production-ready code. Lots of it. More than humans can comfortably review. What used to be a safety mechanism is becoming a bottleneck.

Review queues grow. Context switches multiply. Engineers spend more time scanning diffs than thinking about the product. Velocity either collapses or the process quietly breaks: reviews become superficial, approvals are automatic, and the illusion of control replaces real understanding.

This is not a temporary phase. It is a structural shift.

The problem is not that pull requests are bad. The problem is that they assume code is scarce and expensive. AI makes code abundant and cheap. The constraint has moved.

The real scarcity today is not code. It is intent.

---

## The bottleneck has moved

For decades, the cost of writing software dominated everything. Teams optimized for careful production and validation of code. That made sense when developers were the slowest part of the system.

But when AI can generate dozens of meaningful changes in minutes, reviewing each line becomes irrational. Human attention does not scale. Worse, it is often spent in the least valuable place: verifying syntax and structure rather than deciding what actually matters.

If the cost of producing software approaches zero, the most valuable activity becomes deciding what to build and what not to build. Prioritization, alignment, and validation move to the center.

This changes everything.


## AI is not just a faster developer

The mistake many teams make is thinking of AI as a faster junior engineer. It is not. It is a fundamentally different kind of collaborator. It can read, reason about, and modify the entire codebase continuously. It does not get tired. It does not forget context between tasks. It can operate in parallel.

This changes the shape of collaboration.

Instead of humans reviewing the output of machines, machines should handle the mechanical parts of the workflow: organizing work, detecting duplicates, clustering similar ideas, and maintaining a living understanding of the system.

This does not eliminate human judgment. It elevates it.

Humans should focus on strategy, product direction, and risk. Machines should handle the operational layer.

---

## The shift from code review to intent review

Pull requests ask a very specific question: Is this implementation correct?

But in an AI-native workflow, that question becomes secondary. The more important one is: Is this change worth making?

This suggests a new unit of work: the Prompt Request.

A Prompt Request is not code. It is a structured description of intent. It defines a goal, the expected outcome, and how success will be validated. It expresses constraints and acceptance criteria. It represents a decision, not an implementation.

Humans review Prompt Requests.  
Agents execute them.

The focus moves from inspecting diffs to validating direction.

## A different workflow

Imagine a system where ideas and improvements are continuously proposed. Some come from humans. Many come from agents. These requests accumulate in a shared space of intent.

Agents continuously review this space. They merge similar requests, remove duplicates, clarify ambiguous goals, and highlight trade-offs. They maintain a dynamic map of priorities.

Humans intervene where judgment matters most:
- Which problems are worth solving?
- What aligns with the product strategy?
- What risks are acceptable?
- What constraints must be respected?

Once validated, agents autonomously implement the highest-priority work. Multiple agents can operate in parallel. The system becomes both faster and more adaptive.

This is not chaos. It is structured autonomy.

## Governance instead of control

The goal is not to remove humans from the loop. It is to change where they sit.

Instead of policing every change, humans define guardrails. They monitor outcomes, audit high-risk areas, and refine constraints. Trust becomes progressive. Early systems remain supervised. Over time, autonomy increases.

Autonomy is not binary. It is a gradient.

Different parts of an organization can operate at different levels of autonomy depending on maturity and risk. A critical payment system may remain tightly controlled. Internal tooling may run almost entirely autonomously.

---

## Why this shift matters

This is not just a workflow improvement. It is an economic shift.

When code becomes cheap, decision-making becomes expensive. Organizations that win will not be those that write better code. They will be those that make better decisions faster.

Pull requests optimize for careful manual inspection. But in a world of infinite code, the limiting factor is prioritization. The process must optimize for that.

Prompt Requests put prioritization at the center of the system.

## The future role of engineers

This transformation does not make engineers obsolete. It makes them more strategic.

Engineers become:
- designers of systems,
- architects of constraints,
- curators of intent,
- and stewards of long-term quality.

They shape the space in which agents operate. They define success. They ensure resilience and coherence as the system evolves.

The work moves from writing code to shaping outcomes.

## The hard questions ahead

This model raises new challenges.

How do we ensure accountability when agents operate at scale?  
How do we prevent systemic mistakes?  
How do we maintain deep understanding in a world of automation?  
How do we avoid local optimization and short-term reasoning?

These are not implementation details. They are the next frontier of software engineering.

But one thing is already clear.

The future of development will not be defined by who writes the code.  
It will be defined by who defines the intent.

Pull requests made sense when humans were the fastest part of the system.  
In an AI-native world, they are becoming friction.

The next evolution is inevitable.

From Pull Requests to Prompt Requests.

## Let’s build this together

This is an open problem, and the best answers will come from real experiments. I’m opening a public GitHub repository to explore open-source workflows for AI-native development, propose standards and agent skills. Build shared resources to accelerate research and tooling in this space.

If this resonates with you, join the discussion, share your experiments, and contribute. Let’s figure out the transition *from Pull Requests to Prompt Requests* together.

[https://github.com/SignorCrypto/prompt-request](https://github.com/SignorCrypto/prompt-request)
