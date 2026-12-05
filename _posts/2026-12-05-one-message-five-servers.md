---
layout: post
title: "One Message, Five Servers"
description: "Following one imagined Campusly group message helped me understand where Pub/Sub ends and WebSocket delivery begins."
tags:
  - campusly
  - software-architecture
---

“The workshop moved to Room 204.”

I was trying to think about what happens after a student sends that message in Campusly. With one server it was easy enough to picture. The server saves it once, then sends it to the people in the group who are connected. But what happens if I have a hundred servers? If the students in this group are connected to only five, why should the other ninety-five even hear about Room 204?

My first answer was that one server should take the job. I still like that answer, up to a point. The trouble is that the server that saves the message may have no connection to the person who needs it. Imagine I send it through Gateway A and Mina is connected to Gateway B. A can save the message. It can’t write to a WebSocket that belongs to B.

That distinction helped me make sense of Pub/Sub. A can publish a notice for the workshop group without having to know where Mina is. A gateway with devices listening for that group can subscribe to those notices. If five gateways are subscribed, five get the event. Each then checks which of its own connections should receive the message and writes to those sockets. I was treating that as one big delivery step, but it’s two different problems: how to reach an interested gateway, and how that gateway reaches a device.

![A saved group message is published to a topic. Only subscribed gateways receive the event, and each delivers over WebSockets to its own devices.](/assets/images/one-message-five-servers/fanout.svg)

It took me a moment to separate the person from the connection, too. Mina could have Campusly open on her phone and laptop. They’re both Mina, but they have two WebSockets, and those sockets might even live on different gateways. If she leaves the app on her phone, the laptop can still receive the message. When the phone reconnects, it can check what it missed in saved history. We haven’t saved another message just because there was another device to reach.

Then I got stuck on what the WebSocket should actually carry. Why send “message 41 is available” and make the app ask for message 41? If Mina is looking at the chat, I’d rather send the full text. The screen already needs it, and a second request just gets in the way. But imagine she’s on the Campusly home screen while twenty messages arrive in the group. If all the home screen needs is an unread badge, a small update might be enough. If she opens the chat later, the app can fetch what it missed in one go. Nobody has to keep asking every few seconds whether something changed.

That surprised me because I’d been looking for one correct payload. Now I’d start with a different question: **what does this screen need to know right now?** And the notice between servers has its own answer. It can carry a message ID even if the gateway ultimately sends the full text to the phone.

In [my previous Campusly messaging post](/rethinking-campusly-messaging/), I wrote that the earlier benchmark delivered events with identifiers and sequence information, not the full message body. The hundred servers and five gateways here are a thought experiment, not a claim about the current engine. When I go back through the code, I want to follow one message across two gateways and inspect what actually arrives at the phone. I want to see whether it gets the text or has to make another request, and whether both devices still catch up if one reconnects to a different gateway. Those questions feel much more useful to me now than just asking whether the system “supports WebSockets.”
