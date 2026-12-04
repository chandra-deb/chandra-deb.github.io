---
layout: post
title: "Rethinking Campusly Messaging: From a Gateway to an Independent Engine"
description: "Why I am reconsidering Campusly's messaging architecture, designing for AI participants, and rebuilding the way I measure distributed systems."
tags:
  - campusly
  - building-campusly-ai
  - software-architecture
  - go
  - ai
---

*Building Campusly AI, Part 3 · December 4, 2026. A design journal and research plan, not a release announcement.*

Yesterday, I ended [the previous chapter](/building-campusly-ai-into-the-group-chat/) with a deceptively small question: if the Campusly backend restarts in the middle of an activity, can two students still talk to each other?

Today I returned to that question, and it led to a considerably larger discussion than I expected.

I already had a working messaging foundation in my local development environment. I also had an experimental comparison between a FastAPI WebSocket implementation and a Go gateway, a collection of benchmark results, architecture diagrams, and a draft of my Cloud Computing report. The report is due on December 8. It would have been quite reasonable to spend the remaining time polishing it.

Instead, I found myself considering whether to redo a significant part of the work.

Not because the previous implementation was useless. Quite the opposite: building it had finally given me enough context to see the limitations of the design. I wanted to understand those limitations rather than hide them behind a diagram with several boxes and arrows.

![Overview of the planned transition from an integrated application to an independent messaging engine and an AI service.](/assets/images/rethinking-campusly-messaging/ecosystem.svg)

## A gateway is not necessarily a service

Campusly began as a practical solution to a campus problem. Student organizers needed a better way to manage activities, registration, attendance, announcements, and eventually communication. The existing FastAPI application was a natural home for these features.

When I added real-time messaging, I separated WebSocket delivery into Go. PostgreSQL provided durable message history, and Redis Pub/Sub distributed events. This was a useful first step: managing long-lived connections and broadcasting events could happen outside the Python process.

But I had separated only part of messaging.

In the historical experimental implementation, a client still sent a message through FastAPI. FastAPI authenticated the user, checked membership, validated the request, and committed the message and its outbox record to PostgreSQL. A dispatcher published the event to Redis, and the Go gateway delivered it to connected clients. History also came from FastAPI. The gateway could deliver events without consulting the core on every broadcast, but it was not the authority that accepted and persisted new messages.

![Historical architecture: FastAPI owns writes and history, while a separate Go gateway delivers Redis events.](/assets/images/rethinking-campusly-messaging/old-path.svg)

Imagine the gateway has capacity for another thousand connections. That doesn't tell me whether the system can accept the next message. If the core is unavailable, the ordinary send path still stops at the core.

This does not prove that FastAPI is inherently slow. It establishes something more specific: there is a synchronous dependency between accepting a message and the business application. PostgreSQL contention, outbox processing, workload generation, or other factors may explain observed performance. I need experiments to establish that.

The distinction matters because otherwise I could replace Python with Go, obtain a different number, and incorrectly attribute the entire difference to architectural separation.

## The numbers that made me ask more questions

The earlier controlled local study produced 216 short trials, with 8,424 successful message writes and a little over 1.4 million expected live event receipts. In the recorded steady trials, the two tested configurations each delivered their expected events without observed duplicates or write errors. These are historical results from a synthetic workload and a particular implementation, not measurements of the current production application or the proposed new engine.

One condition was particularly interesting: 500 sockets, two rooms, 20 offered messages per second per room and a 1 KiB message body. Across three repetitions, the median of the API p95 latencies was about 4,980 ms in the integrated configuration and 3,507 ms in the Go-gateway configuration. The reported fanout p95 values for the two configurations were both around 126 ms.

I had plenty of figures. What I did not yet have was a satisfying causal explanation.

The earlier runs used three-second bursts on a shared desktop. The fanout metric measured a separate interval from the send API latency; the live event could even arrive before the HTTP acknowledgement. The events contained identifiers and sequence information rather than the complete message body. Consequently, a 1 KiB write did not imply a 1 KiB WebSocket delivery.

There was another question about resource accounting. The earlier RSS measurement included the application processes and dispatcher, but not Redis, PostgreSQL, the workload generator or the Docker virtual machine. That is useful as a narrowly defined measurement, not as a complete cost comparison.

I also changed the runtime and deployment boundary together. An integrated Python service and a Python service with a separate Go gateway are legitimate configurations to compare, but they don't isolate why performance changes.

I could put all of these numbers into a report and stop. But I would rather be able to explain what happened, including why an apparently promising improvement might disappear under another workload.

That is the reason for reopening the design. The original experiments are not something I want to erase. They are preliminary evidence that helped me ask better questions.

## What if Campusly were simply a customer of its own messaging service?

During the discussion, I started thinking about Tencent Cloud Chat. When an application integrates a messaging SDK, it doesn't normally ask its own backend to store every chat message. Its backend establishes the user's identity and integrates the messaging features it needs, while the messaging platform handles the actual conversations.

What would happen if I treated Campusly in the same way?

I don't intend to create a commercial chat platform or compete with Tencent. I want a small, private messaging engine that solves my own application's problems without importing its business logic. If another application were to integrate it later, ideally the engine would not need to learn what a Campusly activity or student registration is.

That means Go would own more than WebSocket connections. It would own conversation state, membership, message persistence, ordering, read cursors, live delivery, and synchronization after a disconnect. Campusly Core would still know who a student is and whether an organizer can perform a business operation.

The two services would communicate through contracts. They would not read or write each other's tables.

![Proposed independent messaging engine with direct REST and WebSocket access, its own storage, and a separate Core integration path.](/assets/images/rethinking-campusly-messaging/new-path.svg)

For instance, creating an activity could cause Core to request a new conversation. That request should have a stable idempotency key so that retrying it does not accidentally create three conversations for the same workshop. If the messaging service is down at that moment, Core should record the pending operation and retry or reconcile it later, according to the product policy.

There is no cross-database atomic transaction simply because I own both applications. That is one of the interesting consequences of this design.

Once a conversation exists and a participant is authorized, the ordinary message path should stay inside Messaging. Sending a message should not require the availability of the activity-registration API.

This is not an argument that every feature should become a microservice. The new boundary has a specific purpose: independent operation, independent scaling, and a clear ownership model for messaging state. It also creates costs in the form of remote calls, integration failures, authorization synchronization and more operational work. Those are costs I need to investigate rather than ignore.

## An engine, a service and an SDK are different things

I kept calling the whole idea a messaging SDK during the discussion. It helped me picture how I wanted to use it, but the distinction is important.

The engine is the Go code that implements the messaging behavior. The service runs that engine and exposes network interfaces. An SDK is a library that makes those interfaces convenient to use.

A TypeScript client SDK might eventually handle authentication, WebSocket lifecycle, sending, fetching history, reconnecting and deduplicating events. A small Python integration library could let Core create conversations and perform authorized membership operations. Another server-side client could be used by the AI agent.

None of those libraries should need to know how the engine stores messages or how Redis distributes them. If I change a fanout algorithm, the application's integration should not have to change with it.

The internal service can remain private. Reusability is a property of the interface, not a promise that I will publish the source code or open it to outside customers.

I also don't need to split the new Go service into five more network services on its first day. HTTP, WebSocket handling, storage and event dispatch can start as modules in one deployable service. Separate processes or replicas should follow measured needs.

## Three repositories, three kinds of state

The next part of the discussion was about the AI agent.

Campusly AI already has a separate repository and a longer-term plan of its own. I don't want its memory, inference calls or tool execution to become part of the messaging engine. Likewise, I don't want messaging to depend on a model provider being available.

The direction I am taking is three independently deployable components:

| Component | What it owns |
| --- | --- |
| Campusly Core | Users, organizations, activities, registrations, attendance and business policies |
| Campusly Messaging | Messaging identities, conversations, memberships, messages, read cursors and delivery state |
| Campusly AI Agent | Agent workflows, task execution, model interactions, approved memory and its own job state |

Each component should own its data and migrations. Initially, separate logical databases and restricted credentials on existing database infrastructure may be sufficient. They need not run on three different physical machines just to demonstrate logical separation. Conversely, a shared database host, network or reverse proxy remains a common failure point; separate repositories do not magically eliminate it.

All three components can communicate where their responsibilities intersect. Core can create a conversation through Messaging. Messaging can offer events to an authorized consumer. AI can ask Core for official information or ask Messaging for permitted history. Core might eventually request an AI task through its API.

The important part is the difference between communication and mandatory dependency. A service can offer another service work without waiting for that work to finish.

## The AI agent should be a participant, not a special case in the database

One of the things I am most interested in is the idea of the AI as an ordinary participant in a conversation.

Imagine a student writes, “@CampuslyAI, how many places are left in the workshop?”

The messaging engine should not need an LLM framework, a prompt template or an activity-specific tool to accept that message. It should store the message just as it would store any other authorized message.

A separate AI process can consume the relevant event, check its job state, request the permitted activity information from Core, and post a reply using its own messaging identity. If inference takes ten seconds, the other students can keep talking.

![An imagined message flow: Messaging commits the student message, AI independently processes an event, Core supplies authorized activity data, and the agent posts its reply.](/assets/images/rethinking-campusly-messaging/agent-flow.svg)

I want humans, agents and service identities to fit a common concept: an authenticated principal. A principal can be granted conversation membership and capabilities. An agent can participate in a group or a one-to-one conversation, but it is not automatically a member of every group and does not become an administrator by being an AI.

The server should derive the sender's identity and type from verified credentials rather than accepting whatever identity a client claims in a JSON body. A bot's own reply must be distinguishable from a human's message. If an agent eventually performs a confirmed operation on someone's behalf, that delegation must be recorded separately; it should not pretend to be that person.

This also makes the messaging system independent of decisions I have not yet made about the AI framework. Whether the agent eventually uses Go, Python or a particular orchestration library is irrelevant to the conversation protocol.

## A WebSocket is not a job queue

This was another detail that became clearer as I thought about an agent on a different server.

For a human reader, a live WebSocket event is useful because it makes the conversation feel immediate. If the connection breaks, the client can recover durable history using its last known conversation sequence. In the current experimental model Redis Pub/Sub is useful for distributing live events, but [its documented delivery semantics are at most once](https://redis.io/docs/latest/develop/pubsub/).

For an agent, losing a mention while its process is restarting may mean losing an entire task. The application may expect that task to be processed later.

I therefore want to distinguish two paths from the start:

- Live notification, optimized for low latency and bounded client queues.
- Durable event consumption, designed for acknowledgements, retries, replay and idempotent processing.

The first can use Redis Pub/Sub. The second could use a persistent event log or an acknowledged queue, with an explicitly defined retention and consumer-cursor policy. I have not chosen or implemented the full agent delivery mechanism yet.

A transactional outbox is a useful foundation. The message and its event record can be committed together so that an application crash after the database commit does not silently erase the intention to publish. But an outbox alone does not make a Pub/Sub delivery durable or exactly once. The consumer still needs an appropriate delivery mechanism and a way to handle repeated events.

For the first implementation, a simulated external participant that can receive an authorized event and post a deterministic reply is enough to exercise the contract. Actual model calls, memory and agent orchestration can wait for the AI milestone.

## The authentication question

At this point I had a new problem. If all three services are independent, how do they know who is calling them?

My initial answer is to keep identity issuance centralized while making authorization local to each service.

Campusly Core can remain the initial trusted issuer of short-lived, service-specific credentials. A client obtains a messaging token through its authenticated Core session. Messaging verifies the signed token locally using a trusted public key, checks the intended audience and expiration, and then evaluates its own conversation membership.

I am leaning toward asymmetric signing, so that Messaging can verify a credential without holding the issuer's private signing key. Ed25519 is a candidate; the exact key rotation, token lifetime, revocation and credential issuance contracts must be finalized during implementation. There should be no shared secret in a frontend SDK and no credential in a log or URL that can inadvertently be exposed.

Authentication answers who the caller is. Authorization answers whether that identity can carry out this operation on this resource. A signed token alone cannot establish that its holder is still allowed to write to a particular conversation.

![Proposed identity and routing architecture: Core issues scoped credentials, an edge gateway routes traffic, and each receiving service verifies identity and enforces its own permissions.](/assets/images/rethinking-campusly-messaging/identity.svg)

Core knows whether a president is authorized to manage an activity. Messaging knows whether a principal is a member of a conversation. AI knows whether an identity can invoke an agent task or access a particular memory. These are related questions, but they are not the same question.

I also want to distinguish the agent's own identity from its delegated authority. An agent might hold a credential allowing it to post replies in a room. That should not automatically let it withdraw a student's registration. A future authorized action on behalf of a user needs a separate delegation and confirmation contract, verified by Core.

The API gateway can initially be the reverse proxy I already use, with TLS termination and routing. It is a public entry point, not the sole security boundary. Each receiving service must independently authenticate and authorize requests, including direct internal requests. Internal traffic should use appropriately protected transport and workload credentials rather than assuming that a private network makes callers trustworthy.

## What I learned from existing platforms

I was curious whether the proposed approach resembled the authentication flow of Tencent's messaging SDK.

The [Tencent Cloud Chat integration documentation](https://indonesia.tencentcloud.com/document/product/1047/52717) describes an application backend generating UserSig credentials using its server-side key. A client uses its messaging identity and credential to authenticate to Chat. The service also provides group membership features, administrative APIs and webhook mechanisms. That is a useful example of the distinction between the integrating business application and the messaging platform.

The authentication mechanism is not identical to the asymmetric token model I am considering. The useful lesson is the separation of responsibility, not copying Tencent's implementation.

I also looked at [OpenAI's API credential documentation](https://developers.openai.com/api/docs/guides/api-keys) and [its plugin authentication documentation](https://developers.openai.com/plugins/build/auth). Service accounts and scoped credentials illustrate machine identity; OAuth-based external integrations illustrate user-granted access. In the latter case, the external service still enforces the permissions attached to the token.

Those public interfaces do not establish how OpenAI's internal services or gateways are implemented. I am using them as examples of documented integration patterns, not claiming that Campusly reproduces either company's internal architecture.

## Independence has a security cost

There is a subtle issue in all of this. What if someone loses access to a conversation while Core and Messaging cannot communicate?

Local authorization helps the messaging service continue during an outage, but local state may become stale. A signed token does not update itself when an account is suspended. A revocation event that was never delivered cannot invalidate a connection by magic.

The design needs authenticated, retryable membership and account updates, a defined consistency policy, and a way to reconcile missed changes. We need to decide how long an existing credential or cached permission may be trusted, how active sessions expire, and which privileged actions require a fresh business authorization check.

If the system cannot establish the required authority, sensitive operations must fail closed. For ordinary messaging, the acceptable availability window needs to be explicitly defined and tested. We should never describe continued operation during an outage as unlimited access.

I like this problem because it is a concrete example of a distributed systems trade-off. A network partition is not just a slower API request. It forces a decision about what each service is allowed to do with the information it has.

## The next bottleneck might be Redis, not the language

The historical gateway used a logical Redis subscription for each WebSocket client. That is simple to implement and easy to reason about at a small scale. But a large activity might have hundreds of users listening to the same conversation.

Do I really need to ask the broker to distribute the same event separately to every local connection?

An alternative is a local conversation hub. Each gateway process subscribes once for an active room and distributes the event to its own connected clients. When another gateway hosts members of that room, it has its own subscription and does the same work locally.

![Fanout alternatives: one logical broker subscription per connected client versus a shared room subscription and a local gateway hub.](/assets/images/rethinking-campusly-messaging/fanout.svg)

The total number of end-client deliveries does not disappear. What can change is how much repeated work reaches the broker, how much network traffic crosses the broker boundary, and how much state the application needs to maintain.

That optimization introduces its own questions. A slow client must not block everyone else. A bounded queue can overflow. Subscribing and unsubscribing need to be coordinated with membership checks, reconnects and room deletion. Multiple workers can publish events out of order, so durable conversation sequence and reconciliation remain essential.

I want to measure the simpler implementation and the aggregated one under the same conditions. If the improvement is small or the complexity is not worth it, that is a valid finding too.

## How I want to redesign the experiments

The original report was framed around an integrated FastAPI implementation and a separate Go gateway. Now I want the study to focus on the independent messaging engine and the trade-offs of moving the ownership boundary.

I have a few candidate configurations in mind:

| Configuration | Purpose |
| --- | --- |
| A0: integrated FastAPI | Historical reference architecture |
| A1: FastAPI plus Go delivery gateway | Historical partial separation |
| A2: independent Go messaging engine | Full messaging-domain separation |
| A3: Go engine with local room fanout | Controlled subscription optimization |
| A4: multiple engine replicas | Horizontal scaling and its limits |

These names describe proposed comparison configurations. The earlier experiments are not automatically interchangeable with new measurements; I need to audit the code versions, workload semantics and environment first. A0 versus A2 compares complete systems, including language and implementation differences. A2 versus A3 can isolate subscription aggregation if the rest of the implementation remains the same. A separate Python gateway control could help isolate deployment separation if that question remains important and time permits.

A benchmark has to count offered load, accepted writes and actual deliveries separately. For example, a room with 1,000 connected recipients and five new messages per second offers 5,000 deliveries per second if everyone receives each event. Ten rooms with 100 members each at the same per-room rate also offer 5,000 deliveries per second, but generate 50 writes rather than five. The load placed on storage and delivery can be quite different.

I want idle-connection measurements, sustained traffic, hot rooms, bursts and saturation tests. Longer warmups and measurement windows, repeated trials, varied trial order, comparable resource budgets and a workload generator that records its intended arrival schedule should help me avoid mistaking a short burst for stable capacity. The USENIX paper [Open Versus Closed: A Cautionary Tale](https://www.usenix.org/conference/nsdi-06/open-versus-closed-cautionary-tale) is a useful starting point for thinking about arrival models.

I also want to instrument the message lifecycle. Rather than only timing the outside of a request, I want to understand transaction delay, database lock waits, outbox lag, delivery queues and the time until a complete message is available to a recipient. CPU, memory, broker network traffic, errors, missing deliveries and client recovery should all have clear measurement boundaries.

A scalability claim should have a defined capacity criterion, such as the maximum sustained offered load that stays within a stated latency and error budget. Adding two replicas with twice the CPU and showing higher throughput is a capacity experiment; comparing replicas with the same total resources answers a different question. Both can be useful if labeled correctly.

Finally, I want to deliberately stop Core, restart Messaging, interrupt Redis, disconnect a client and simulate a stalled consumer. Can an already authorized participant send and recover history during a Core outage? Can Core still register students when Messaging is down? Can a failed agent job be retried without creating duplicate replies?

These are questions, not completed results. The new architecture has not yet been benchmarked.

## A deadline and a different way of working

There is a slightly inconvenient detail: the Cloud Computing report is due on December 8.

I have access to powerful coding agents, which makes implementation faster than it used to be. That does not make design mistakes, incorrect measurements or misunderstandings disappear. A coding agent can produce an impressive-looking service before I have decided exactly what its authorization contract should be. It can also produce a chart before I have defined what the chart's denominator means.

So the plan is to freeze the important contracts, build the smallest independent messaging path, test it under failures, and then collect evidence. I want the AI participation interface to be present in the design, but I don't need a functioning language model, a commercial SDK or a production migration to answer the Cloud Computing questions.

As the work progresses, I want each important decision recorded: the alternatives, the reasons for choosing one, the tests, the failures and the measurements. I will review the code and documents and use those records to study the system from first principles. The final report needs to be something I can defend, not just a document that exists in my repository.

If a new experiment is not ready in time, the appropriate response is to narrow the submitted claims and preserve the unfinished work for the extended report. The deadline is not permission to manufacture a result.

## Where I am now

The direction is clear enough to start designing, even though many of the details are still open.

Campusly Core should remain a business application. Campusly Messaging should become an independent, reusable infrastructure service with its own durable state. Campusly AI should be an independently authenticated participant and event consumer, with its own database and runtime.

The engine will not need an LLM to send a message. The AI agent will not need direct access to a messaging database to post a reply. A student will not need an activity API request for every ordinary message.

I still need to turn those statements into precise contracts, implement them and find out where they fail. The previous design is worth keeping as a reference, not defending at all costs.

Yesterday my question was whether a Go gateway was really independent. Today my question is a little more demanding: **can I build a messaging system that stays useful when the application around it is temporarily unavailable, and can I produce evidence that explains both the benefits and the cost of doing so?**

That feels like a worthwhile next chapter.

*To be continued — this time, with a new service boundary and experiments that can challenge it.*
