---
title: "Hello? Are You Still There? Tracing a Voice Call with OpenTelemetry"
date: 2026-12-23
draft: false
description: "Why the trace of a voice call doesn't show the silence the caller hears, tested with Gemini Live and the OpenTelemetry Demo."
tags: ["OpenTelemetry", "GenAI", "Voice"]
---

"Hello? ... Hello? Are you still there?"

We've all said that on the phone. You asked something, the other side went quiet, and now you're wondering if the call dropped.

Now let's say the one that went quiet is a voice agent, and you're the one running it. The caller says it was slow. You open the trace, and the model span is short and has no errors. So who's right?

Well, actually... both can be. Let's take a look.

## What your phone bill knows

Think about your phone bill. It has the number, when the call started and how long it took. That's enough to know that a call happened (and to charge you for it), but it knows nothing about that awkward silence in the middle.

Text messages are easier. You press send, you wait, the answer arrives. A normal LLM call works like that, and the span is simple: it starts when you send the request and it ends when you have the full answer.

A phone call has no send button. With OpenAI Realtime or Gemini Live you open one connection, audio goes in both directions at the same time, and you can talk over the model whenever you want.

So where does the span start?

The OpenTelemetry GenAI conventions got their first answer in November. [Ankit Singhal](https://github.com/singankit) wrote [the PR](https://github.com/open-telemetry/semantic-conventions-genai/pull/394), with [Liudmila Molkova](https://github.com/lmolkova) and [Dylan Russell](https://github.com/DylanRussell) reviewing. It has 273 inline comments, so no, it wasn't obvious to them either.

Let's use the OTel Demo to go through it. The Astronomy Shop has a [chatbot](https://opentelemetry.io/docs/demo/services/chatbot/) where you type your questions. Imagine it also had a phone number (it doesn't, please don't call). You call and ask: "Where is my telescope?"

## The easy part: the call

When the call connects you get an event, `gen_ai.client.realtime_session.started`. When it's over you get another one, `gen_ai.client.realtime_session.ended`. That's your phone bill, and there's no guessing in it.

But why two events, and not one big span around the call? [Ankit's answer](https://github.com/open-telemetry/semantic-conventions-genai/pull/394#discussion_r3955125951) is that a call is long, mostly idle, and has no single operation that starts and ends it. [Up to one hour on OpenAI](https://github.com/open-telemetry/semantic-conventions-genai/pull/394#discussion_r3707641182), by the way. It may still change, there's [an open issue](https://github.com/open-telemetry/semantic-conventions-genai/issues/567) for it.

What ties everything together is `gen_ai.realtime_session.id`. Same call, same id. Keep it in mind, we'll need it later.

So what do we get? We know there was a call, and if it ended with an error. The silence is still invisible.

## The shop answers

"Your telescope was shipped yesterday." That's one generation, and each generation gets a span called `realtime_inference`. It's not the same as a turn: if the model needs a tool before it answers you, that can already be two generations (it depends on the provider). Audio tokens are counted apart from text tokens, and if you cut the model off, the finish reason tells you that.

Now, when did the model start answering? With Gemini Live, nobody tells you. You stop talking, the model works on it, and the first sign of life is already a piece of the answer.

Dylan is building [the Gemini Live instrumentation](https://github.com/open-telemetry/opentelemetry-python-genai/pull/1088), and the span starts there, when that first piece arrives. That's usually [200 to 600 ms late](https://github.com/open-telemetry/semantic-conventions-genai/issues/762#issuecomment-7174701398), according to Dylan.

And that's a good part of our silence! It happened before the span started. The trace is right, the caller is right, and they're talking about different things.

An early version of the PR also had a "time to first chunk" on this span. Liudmila [noticed](https://github.com/open-telemetry/semantic-conventions-genai/pull/394#discussion_r3876936763) that if the span starts at the first chunk, the answer is always zero. Best latency in the industry 😅. It was removed.

OpenAI is different. It sends a `response.created` event, and [the open PR for OpenAI Realtime](https://github.com/open-telemetry/opentelemetry-python-genai/pull/1287) starts the span on it, without waiting for the first audio. Both PRs are fine, because the convention asks for the best effort with what the provider sends you. But please don't put the two durations on the same chart to pick a winner. The clocks don't start at the same place.

## And when does it stop?

You'd think the end is easier. It isn't.

Gemini Live says "I'm done" twice. The first one, `generationComplete`, comes when the model finished generating the audio. The second one, `turnComplete`, can wait [until the audio finishes playing](https://ai.google.dev/api/live). In the worst case there are minutes between them, and the token counts come with the second one.

If you end the span at the first, you lose the tokens. If you end it at the second, you're timing the loudspeaker.

What Dylan did is pretty cool: the code writes down the time at the first signal, keeps the span open until the second one to get the tokens, and then closes it with the time it wrote down. You get both.

Just keep in mind what that end means. The model is done, but the caller may still be listening to it.

## The caller's side

To see the silence, we also need to know when you stopped talking. For that there's a second span, `user_speech`. It's opt-in, and it goes from when you start speaking to when you stop.

Who decides that you stopped? If your app has a push-to-talk button, the button does, and that's precise. If the microphone is always open, the provider has to detect it, and it waits a bit to be sure that you're done. So its "stopped talking" comes after you really stopped. If there's no reliable way to know, the convention says to not record the span at all.

With both spans, the call looks like this (it's a sketch, not a screenshot):

```text
you talk              |==========|
user_speech            |=============|
silence you feel                 |................|
silence in the trace                 |.........|
realtime_inference                             |=====|
you hear the answer                               |==========|
```

Do you see the two silences? The one in the trace is shorter. It starts late, because the detection waits, and it ends early, because receiving the audio is not the same as hearing it.

How much shorter? There's no number for Gemini Live in the PR. But there's [a paper from November](https://arxiv.org/abs/2611.19118) that tested voice agents in Spanish and measured the wait from the listener's side. One of them was GPT-Live, an OpenAI model that listens and speaks without separate stages. By its own timestamps, it started to answer 0.8 seconds after the end of the line. The median wait for the listener? 2.4 seconds. Three times longer! Most of the difference was the audio going to OpenAI's service and back.

It's one test, with recordings of a single speaker, so don't copy the numbers to yours. And 2.4 seconds won't make anybody think the call dropped. But if your numbers say 0.8, two thirds of the wait is missing.

Ok, enough sketches and papers. The Astronomy Shop got its phone after all, with Gemini Live answering it, and this is me calling to check out. The trace is in Dash0 (I work there):

{{< figure src="img/tracing-voice-sessions/voice-call-trace.png" alt="Trace of one turn of the call in Dash0: user_speech, a very short realtime_inference, the checkout tool call, and the realtime_inference with the answer" >}}

This one was push-to-talk: I pressed a key to say that I was done, so there was no detection to wait for. The answer started to arrive 1.04 seconds later. What happened in that second? Gemini asked for the checkout, in a span of less than 1 ms, and the checkout took 0.18 seconds. And the other 0.86? No span for it. The trace has a hole exactly where the caller is waiting.

And without the button, like on a real phone call? I called again, and this time Gemini had to detect when I was done. The trace looks almost the same, with a silence of 0.7 seconds. But I waited for about 1.8! (That's an estimate, from the volume of my microphone.) The other 1.1 seconds are hidden inside `user_speech`, because that span only ended when Gemini told us that I had stopped talking.

## One trace or many?

There's one more thing to decide: which trace do these spans go to? In [Dylan's prototype](https://github.com/open-telemetry/semantic-conventions-genai/pull/394#discussion_r4445848032), if your app already has an active span, the new spans become its children, all in the same trace. If it doesn't, each one gets its own trace.

For me, the question and the answer belong in the same trace, but you may ask... What about the second question?

Hmm. In an event-driven architecture we would use span links, to avoid having a huge gap in the trace. A call is more synchronous, so maybe one single trace fits better.

*For a call of one hour? Where most of it is silence?*

Ok, no. New question, new trace.

*And "when does it arrive?", is that a new question or a follow-up? Who decides?*

Nobody! Every time the caller speaks, we start a new trace. We don't need to know what they meant, and `gen_ai.realtime_session.id` connects the whole call.

{{< figure src="img/tracing-voice-sessions/voice-call-session.png" alt="Dash0 filtered by one gen_ai.realtime_session.id, with 29 spans: a list of user_speech and realtime_inference from the same call" >}}

These 29 spans are one call. I spoke 13 times, and each time got its own trace. You won't see the checkout here, because the tool calls and the shop's services don't have the realtime session id. But open the trace where I asked for it, and there it is.

*But the agent remembers the whole call. The last answer depends on everything that was said before. Isn't it wrong to split it?*

That one got me. But then think about the cart in the OTel Demo. You add a telescope to the cart, and ten minutes later you check out. The checkout depends on what's in the cart, but we don't put both in the same trace. The cart is state, and the second request reads it.

The call history is the same. The last question reads it, but the previous question didn't trigger the last one. The caller did.

*So, no downsides?*

Of course there are. Let's say the agent gives you a wrong answer because it misheard you five minutes ago. The trace you're looking at only has the symptom. So you really need that session id, and that's also where span links help.

In my demo, the root span of each turn has a link to the root span of the previous one. That's all the code does, but Dash0 shows the link on both sides (they're the two little arrows next to `invoke_agent` in my trace above). So you can start from the wrong answer and go back, one question at a time, until you find where it misheard you.

And there's sampling. Tail sampling decides per trace, so it can keep one turn and drop the next. But with one trace for the whole call it's even worse: by default the Collector waits a fixed time (30 seconds, if you don't change it) and then decides, and by then the call has barely started. Quick parenthesis here: I learned tail sampling from Reese Lee, and this year we gave [a talk about sampling](https://jcosta.dev/talks/sample-smarter/) together at KubeCon, if you want to go deeper.

Apart from the session id, none of this is in the convention, by the way. It's just how I would do it.

## When not to use it

If your app does live translation or transcription, skip `realtime_inference`. Nobody takes turns there, so you'd get one span as long as the whole session. The convention says to not create it by default for those, and the Gemini PR skips those models and only sends the session events.

## Be careful with content capture

I wanted the transcript of my call in the trace, so I set `OTEL_INSTRUMENTATION_GENAI_CAPTURE_CONTENT=SPAN_ONLY` (you may know it by the old name, `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT`). But you don't get only the transcript. The system instructions, the tool calls and their results go in too, and with the Gemini PR, also the audio of the answer. In my call, the result of the checkout had the customer's address in it, and now it's in a model span.

It gets worse. This is from the same trace:

{{< figure src="img/tracing-voice-sessions/checkout-tool-card.png" alt="The checkout tool span in Dash0, with the customer's email, address, and full credit card number, expiration date and CVV" >}}

Yes, that's the whole credit card, CVV included. (It's a fake one from the OTel Demo, you can't buy a telescope with it.) And this one didn't come from my variable. The shop's MCP server uses another instrumentation, OpenLLMetry, and that one [records content by default](https://www.traceloop.com/docs/openllmetry/privacy/traces), until you set `TRACELOOP_TRACE_CONTENT=false`.

So please check every service that your agent talks to, not only the agent. And if you need the content, mask the sensitive parts in the Collector, before they get to your backend. My colleague Ayooluwa Isaiah [wrote about this](https://www.dash0.com/guides/scrubbing-sensitive-data-with-opentelemetry), if you want to know more.

## So, what do you do on Monday?

First, don't build anything too serious on the names. The conventions are in Development, both instrumentations are still open PRs, and there's already [a proposal](https://github.com/open-telemetry/semantic-conventions-genai/issues/878) to rename `realtime_inference` to `generate_realtime` and `user_speech` to `capture_speech`.

But if you have a voice agent running today, with any tool:

- Find out which event starts and ends each span. If the docs don't say it, open an issue and ask.
- Don't call the duration of the model span "response time". It isn't what the caller waited.
- Record when your app starts playing the answer. That's the closest you get to the caller's ear.
- Agree with your team before you turn on content capture, and check if something already turned it on for you. Here the content can be somebody's voice, or their credit card.

Thanks Ankit, Dylan and Liudmila for going through all of this so we don't have to. If you run voice agents, take a look at [#567](https://github.com/open-telemetry/semantic-conventions-genai/issues/567). Nobody has commented there yet, and they need to hear from folks with real calls.

And tell me how it went. I'll be on the line!
