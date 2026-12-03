---
layout: post
title: "Building Campusly AI Into the Group Chat"
description: "How one imagined message led me to rethink the boundaries between Campusly’s Go messaging gateway, FastAPI core, and native AI agent."
tags:
  - campusly
  - building-campusly-ai
  - software-architecture
  - ai
---

![Architecture sketch on a marble background: Go Messaging owns the room, the AI agent handles the reply, and FastAPI owns the live rules.](/assets/images/building-campusly-ai-into-the-group-chat/architecture.svg)

*Building Campusly AI, Part 2. This is where my thinking is now, not a finished design or a release announcement.*

I was thinking about the Campusly messaging gateway when I caught myself treating a separate repository as proof that I’d made something independent. I had a FastAPI core, a Go messaging gateway, and a separate repo for the AI agent. It looked like three separate pieces. Then I asked myself a question that was easier to picture than the architecture diagram: **If FastAPI restarts in the middle of an activity, can two students in that activity group still talk to each other?**

If Go has to ask FastAPI before saving each message, the answer is no. Go can hold thousands of connections without that telling me anything about whether it can accept the next message on one of them. I don’t yet know that FastAPI is a performance bottleneck. What I could finally see was the dependency I’d been overlooking.

Part of what made me notice it was imagining how I want the AI to behave in the room. A student types, “@Campusly, when does registration close?” The question appears immediately. Someone else makes a joke, somebody answers it, and the conversation carries on. A few seconds later, the AI posts one complete reply. No stream of half-written words. No separate chatbot to open. The reply is labeled as coming from the Campusly assistant, but otherwise it behaves like a message from any other participant.

Once I pictured that little gap between the question and the reply, the pieces started to make more sense. Go could save the student’s message and pass the mention to the agent as a background job. The agent could ask Go for a few recent messages if it needs to figure out which workshop everyone is discussing. It could then ask FastAPI for the official deadline. The model wouldn’t have to know where anything is hosted; it would pick a tool called something like `get_registration_deadline`, and my code would know where that request belongs. When the reply is ready, the agent could send it back through Go, which would check whether the bot can still post and deliver the reply as an ordinary message.

There’s a nice consequence I didn’t see at first. If the core goes down halfway through, Go could still let the group talk, and the agent could come back with “I can’t check the deadline right now.” But there’s a catch. If someone has just lost access to the room and Go hasn’t heard about it yet, Go could be making a decision with outdated permissions. I don’t know yet how much delay is acceptable there. For an official notice sent as an organizer, I’d want a fresh permission check. The more ordinary case is exactly what I want to investigate. I can’t just draw an arrow marked “membership updates” and call that solved.

I went through a similar change of mind about the agent’s database. At first I was thinking ahead to RAG and a memory system that could learn from feedback. Then I tried asking a smaller question: **what would the agent actually own?** Go already has the group transcript. FastAPI already knows who is registered and when registration closes. The agent might need somewhere to keep the state of a pending job, its private assistant conversations, or an approved preference. A separate schema in the Postgres instance I already use seems like enough to try that. I don’t have a reason to run another database server yet.

I still like the feedback idea. Imagine an organizer points out that the bot quoted last semester’s guide. Instead of retraining anything, I could record the correction, link it to the current guide, and let the assistant retrieve that guide next time once the correction is approved. I’d want to know who approved it and which rooms it applies to. I also wouldn’t use a guide to answer something like “Am I registered?” That’s still a live question for the core, and a group reply isn’t the place to expose someone’s private registration details.

One thing I haven’t decided is whether the agent itself should stay in Go or move to Python. Go still makes sense to me for the gateway. The agent is a different question: I’m early enough that I can compare how easy it is to wire up one real tool and see what happened when the model called it. The group doesn’t care which language assembled the reply. I care because I’ll be the one trying to understand why it went wrong.

So I’m not ready to declare this the Campusly architecture. I want to read more about how people handle delayed permission updates and what happens when a message gets saved but the job isn’t queued. Then I want to try one room, one mention, and one read-only tool. I’ll slow the agent down, run the same job twice, and take FastAPI offline. Can students still chat? Does the bot reply only once? Does it admit what it can’t verify?

That’s the version I’m excited to build. It’s small enough that I can watch it break and come away knowing something I didn’t know when I drew the first diagram.
