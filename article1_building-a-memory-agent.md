# Building a Memory Agent — from AI Index to Dataverse Entities

Over 2025 and 2026, I’ve been exploring what it would take to build intelligent CRM systems within Microsoft Dynamics 365 — not just AI layered on top, but systems that augment users and make meaningful use of what’s now possible with AI.

Currently CoPilots are being thrown at platforms like Dynamics 365, they generate text, summarise histories and assist with tasks, but they struggle with something much more fundamental: understanding how business data actually fits together, and how this operates in a wider industry context.

Bridging structured data (like Contacts and Activities in Dataverse) with unstructured context (product knowledge, industry knowledge, conversations, and intent) — in order to support real business transactions like opportunities and cases — across both short-term and long-term memory, is still an unsolved problem.

That gap is where the real opportunity lies.

The challenge? Understanding this new technology takes time, experimentation and then business sense to apply to real world CRM problems. This blog is my journey to get there.

My beginning was experimenting with building a personal AI assistant, something that can hold a conversation, remember what I say, and build up useful context over time.

The first version, simply called the MemoryAgent, did exactly that. It used an Azure AI Index to store persistent memories about conversations and responded accordingly.

The challenge came when I tried to make that assistant understand real business data — not just conversations, but people, contacts, and relationships stored in Dataverse.

I wanted structured data: Contacts stored in Microsoft Dataverse (so the assistant could reason about people in a business-sense), and an AI Index to record the unstructured bits: the stories, contexts, insights.

## The First Design: One Agent, All Responsibilities
My initial plan was simple (and optimistic): have a single agent that handled everything — from identifying who the user was talking about, to fetching Contacts, storing memories, and managing follow-up reasoning.
It would:

Look at user input, decide who was being referenced.
Query Dataverse.
Retrieve memories from the AI Index.
Reason and respond.
In principle this looked a good idea, combining the traditional RAG concept of an AI Index with Function Calls to retrieve fact-based data from Dynamics, with the Agent then using both to flow the conversation with the User.

In practice, it didn’t hold up once real data and real conversations were involved.

## When the Agent Tries to Do Everything
Because that single agent had access to both structured functions (Dataverse) and unstructured memory (AI Index), it got chaotic.
Common issues:

The agent repeatedly called Dataverse ‘get’ functions, sometimes before it should.
It started working on loops — “Do I know this person? No? Then call create. Wait — maybe update? I’ll ask again.”
It blended memory retrieval and function calls in ways that were impossible to debug.
The logic became opaque; I couldn’t reliably predict what it would do next.
I spent some time trying to get this working and I got it working better, but it felt wrong at an architectural level — the function calls and memories seemed to blur and end up calling or conflicting each other. At that point, my developer head told me to take a step back and re-assess, so I stopped trying to fix the behaviour and changed the design.

I divided the single Agent into logical layers:

Understand the User → Intent + Identity Extraction
Reasoning → the Conversation.
Memory → MemoryAgent + MemoryService
With the Orchestration controlling the flow information between these layers.

Heres how this divided into individual agents and components:

## IdentAgent
Agent to handle the Entity Extraction within the user’s question or statement — identify who, what or where the user is talking about, i.e. which person, place or event record is being referenced?

Does this person already exist in Dataverse? If so, what’s their CRM ID and RecordType? Importantly, IdentAgent does not itself call Dataverse (this then avoids the problem above where actions and memories got messy), instead the orchestration layer takes the outputs from IdentAgent, handles internally and then passes the information needed to ConversationAgent.

## IntentAgent
This is the ‘Front-of-House’ Agent figures out what the user wants.
Is this a question or a statement? Is the user asking for information, or telling the assistant something new?

## ConversationAgent
This then became the Reasoning Agent, it takes the information that the orchestration layer has compiled from the Intent and Ident to produce the conversational outcome that can be taken back to the user.
It handles natural language, dialogue flow, turns, clarifications, and (if neccessary) follow-up questions.

## MemoryAgent
Keeps track of what’s happening during the session. It gathers new information, links it to identities (via the CrmId/CrmType from IdentAgent), and at end of session summarises what was learned.

## MemoryService
In fact, I realised memory retrieval doesn’t need an ‘agent’ at all. A lightweight service class that pulls memories from the AI Index (based on CrmId/CrmType) was more dependable than having the agent reason about memory retrieval. Simpler, faster, more reliable.

## The Flow in Practice
This multi-component setup then gave us a structured flow:

User → ConversationAgent
The user speaks or types.

Download the Medium app
ConversationAgent → IntentAgent + IdentAgent
We determine what the user wants and who it’s about.

If the user is asking a question:

IdentAgent provides CrmId/CrmType.
MemoryService retrieves relevant memories.
ConversationAgent responds using both current context and retrieved memories.
If the user is telling something new:

IdentAgent gives identity details.
MemoryAgent collects the new info into its working memory.
ConversationAgent acknowledges (“Got it.”).
Session continues: memory and identities build up over time.

At end of session: MemoryAgent summarises everything learnt, links it via CrmId/CrmType, and saves into the AI Index.

Throughout, the orchestration layer manages all Dataverse calls (create, read, update) and ensures sequencing, batching, caching and governance. The agents reason — the Orchestration Layer executes.

Press enter or click to view image in full size
Architecture Diagram for how the Agents communicate through each other and then to Memory, a visual view of the Orchestration Layer at work.

## Design Decision: Autonomy vs Orchestration
In early design I asked myself: should IdentAgent call Dataverse directly (via the model’s built-in actions)? Or should I keep the agent light, and leave the orchestration layer to do the heavy lifting?

### Option 1 — Agent calls directly
Pros: Agent feels more autonomous, fewer custom APIs.
Cons: High risk of mis-ordered or redundant calls; loops; debugging nightmare.
Suited for: simple scenarios, few entity types.

### Option 2 — Agent extracts only, Orchestrator acts
Pros: Clear, deterministic flow; easier to debug; full control of Dataverse operations.
Cons: Less “free” agent; more orchestration code.
Suited for: real-world systems where reliability matters.
Given I want the agent to ultimately manage different types of information (e.g. Contacts, Clients or Tasks) and maintain a business-grade system, I chose Option 2. The agent did reasoning and parsing; the orchestration layer did execution.

### One other thing..
When memory retrieval was handled as a service instead of an agent, the entire system stabilised.

Fewer unnecessary calls
More consistent responses
Less ‘overthinking’ by the model
As not every capability benefits from being wrapped in an agent — some things should just be deterministic. Memory for AI is one of those funny thing, there are times when we want an Agent to specifically make request (i.e. an action) for memory to be injected into context, so the agent can ask questions and get the information it thinks it needs; there are other times when we should pump information into context to give the Agent the bigger picture so it can reason to the right conclusion.

And that’s one of the biggest takeaways here — memory and the distinction between different types of memory and how its used massively affects how strong or weak an AI can be to meet a use case.

## But hang on, how Agentic is this?
Its not, by the definition of agentic AI: an agent decides actions, executes them, learns, and adapts independently, our example here is not agentic.

Its fully orchestrated instead, with the Agent doing reasoning but not its own decision making yet.

Sometimes you want to the Orchestration Layer in control to result in repeatable business outcomes — this is a point we will come back to over and over in this blog, truly agentic AI vs layers of structure for a good business AI.

Wild agentic AI is fascinating but often practical AI needs orchestrated reliability grounded in knowledgeable reality.

## Practical enterprise view
For the real world of Microsoft Dynamics 365, governance, auditability and system integration matter.

So the setup I have is less free-wheeling and more controlled, but that’s the point, it’s still intelligent, it still reasons with context and ties unstructured insight to structured truth.

This setup can be more trusted and therefore more likely to succeed at scale.

reasoned + orchestrated agentic = repeatability

## Conclusion
The goal was always to build an assistant that works with you and records your entities and concepts as you do, who you interact with, why those relationships exist, what you work on and what you learn.

By combining a Dataverse-backed entity store with an AI Index for memory, and layering reasoning agents with a dedicated orchestration layer, I landed on a system that does exactly that.
It may not yet be fully ‘agentic’ (not until we equip our Reasoning Agent(s) with actions they can take beyond mere conversaion), but it’s meaningful, reliable, and grounded in business reality.

Based on my work to date, that is where enterprise AI starts working reliably and not just looking clever for a demo.

The aim for this work is then evolve in two directions — useful AI Assistants that can help focus in a business or personal context, and then potential AI embedded within D365 that would generate autonomous actions and suggested next steps without a chat interface.
