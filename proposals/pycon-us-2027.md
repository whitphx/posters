# PyCon US 2027 poster proposals

Drafts for the PyCon US 2027 poster call, built from the Streamlit-WebRTC and Stlite posters in this repository.

## What the call asks for

The call page (https://us.pycon.org/2027/speaking/posters/) could not be opened from this session. Everything below comes from search-engine summaries of that page and of the Proposal Guidelines page. **Check each point against the live page before you submit.**

- **Deadline:** December 19, 2026, the day these drafts were written. Notifications go out in February 2027. The conference is May 12–18, 2027, in Long Beach.
- **Fields:** title, description, category, audience level, and notes for reviewers. Supporting material is optional.
- **The title and description are public.** Attendees use them to choose which posters to visit, so they should say plainly what a visitor will learn.
- **Notes are for reviewers only.** Use them for the poster outline, its layout, and evidence that the work is real and finished.
- **Format:** the recommended size is 48" wide × 36" high (landscape, about 1219 × 914 mm), printed for about USD 70. Posters hang during Expo Hall hours and at a plenary poster session held during the Job Fair.
- **Limits:** three proposals per person across all types (talks, tutorials, posters, Charlas), and at most two presenters per proposal.
- **First-round review is anonymous.** That was the rule for 2025 and 2026; I could not confirm it for 2027. Both drafts are therefore written with no name, no handle, and no "I created X" in any field. Before submitting, check whether the 2027 guidelines let you name yourself in the notes. If they do, add one line saying you maintain the library.
- No character limit was found for 2027. The descriptions below are about 650–900 characters; if the form enforces a lower limit, use the short version supplied with each.

## Changes from the earlier posters

- **New sheet shape.** The earlier posters are A0/A1 **portrait**. PyCon US recommends 48 × 36 in **landscape**. The notes say the layout will be rebuilt for this sheet rather than scaled.
- **New audience.** PyCon US visitors include many people who have never used Streamlit. The PyCon HK edition already opens by explaining Streamlit. Both proposals keep that opening.
- **Streamlit-WebRTC:** the poster centres on one case study, the conversational avatar. The library explanation becomes the "how", not the whole poster.
- **Stlite:** the poster centres on what it takes to run a server-shaped Python framework inside a browser, and when that is the right choice. A feature tour is not the focus.

---

## Proposal 1: Streamlit-WebRTC × conversational avatar

> **Items to fill in.** I don't know the avatar system's details. Every `[[…]]` below marks something you need to supply or confirm, such as the components, the measured latency, or whether the system is public. Delete any claim that does not hold. Do not leave a placeholder in a submitted field.

### Title

**A real-time talking AI avatar in pure Python with Streamlit-WebRTC**

Alternatives:

- _Talk to an AI face: real-time audio and video AI apps in pure Python_
- _From webcam filter to talking avatar: real-time media apps with Streamlit-WebRTC_

### Category

Web Frameworks / Machine Learning & AI. Pick whichever the form offers that is closest.

### Audience level

Intermediate. Beginners can still follow the core idea, and the latency material is aimed at experienced developers.

### Description (public)

> You speak to an avatar in the browser, and it listens, thinks, and answers out loud with a moving face, in real time. This poster shows how such a system is built in Python only. Streamlit turns a Python script into a web app. Streamlit-WebRTC carries microphone audio from the browser to Python callbacks over WebRTC. It carries the avatar's generated voice and video back the same way. Between them sits an ordinary Python pipeline: speech recognition, an LLM, speech synthesis, and face animation [[confirm components]]. Visitors will see the full media path, the small callback API it rests on, and the practical issues of conversational latency: streaming each stage, handling interruptions, and keeping lips in sync with audio. A short code panel also shows a 20-line live object-detection app built the same way. The point is that this pattern scales from a webcam demo to a conversational agent.

Short version, about 400 characters:

> Speak to an avatar in the browser and it answers aloud with a moving face, in real time, built only in Python. This poster shows the media path: Streamlit-WebRTC carries browser audio to Python callbacks over WebRTC and streams generated voice and video back. Between them, a Python pipeline runs speech recognition, an LLM, speech synthesis, and face animation. The poster also covers how to keep a conversation feeling live.

### Notes for reviewers

**What this poster is.** It is a case study of a real-time conversational avatar. Streamlit-WebRTC, an open-source Streamlit component, carries the system's video and audio. It is also a gateway to the library itself. Versions of the library poster appeared at PyCon Korea, PyCon Taiwan, and PyCon Hong Kong in 2026. This edition adds a substantial new application, and it is rebuilt for PyCon US's 48 × 36 in landscape sheet.

**Why this is useful at PyCon.** Voice and video agents are a fast-growing kind of AI application. Most guides to building them assume a JavaScript frontend and a hosted media service. This poster shows a Python developer how to stay in Python: the browser side, the WebRTC transport, and the frame callbacks are all handled, so the work goes into the AI pipeline itself.

**Planned layout (left to right):**

1. **What you are looking at.** A screenshot of the avatar mid-conversation, with one sentence each for Streamlit ("a script becomes a web app") and Streamlit-WebRTC ("browser camera and microphone ↔ Python, in real time").
2. **The media path.** The browser microphone feeds WebRTC, which feeds an audio callback in Python. That passes through [[ASR, e.g. …]], [[LLM]], [[TTS]], and [[face animation / lip-sync model]]. The output becomes a generated audio track plus video frames, which travel over WebRTC back to the browser. Each arrow is labelled with what travels on it and in which direction.
3. **The callback API.** About 20 lines of real code show the input and output contract: what the callback receives, what it returns, and how a generated track is registered. A second, smaller panel shows the 20-line YOLO detection app, to make the point that the same pattern covers both. The code is runnable and taken from the repository.
4. **Making it feel live.** These are the engineering lessons. Each gets one or two sentences and, where available, a measured number:
   - [[streaming each stage so the avatar starts speaking before the full reply exists]]
   - [[barge-in: detecting the user speaking and cancelling playback]]
   - [[keeping generated audio and video frames in sync]]
   - [[where the latency goes: measured end-to-end time per stage]]
5. **Beyond the avatar.** A compact gallery of applications built by the community with the library: speech-to-text, StreamDiffusion, a voice ChatGPT interface, a guitar tuner, and video chat. These show the range of input-only, transform, and generate-only apps. Each item carries a credit and a QR code to its source.
6. **Try it.** `pip install streamlit-webrtc` (or `uv add …`) and QR codes for the repository, documentation, and [[the avatar demo or write-up, if public]].

**State of the work.** The library is mature, released on PyPI, and used in many public projects. The avatar system is [[working / deployed at … / open source at … — fill in]]. A live demo [[can / cannot]] be run on a laptop at the poster, given conference Wi-Fi. If it can, a printed QR code leads to a recorded video as a fallback.

**Presenter.** [[If the 2027 guidelines allow identifying information in notes: "I am the creator and maintainer of Streamlit-WebRTC and built the avatar system described here." Otherwise omit.]]

---

## Proposal 2: Stlite

### Title

**Streamlit without a server: running a Python web framework inside the browser with Pyodide**

Alternatives:

- _Stlite: the Python server moved into the browser tab_
- _Moving the Python server into the browser: Stlite, Streamlit on WebAssembly_

### Category

Web Frameworks / Python in the browser (WebAssembly). Pick whichever is closest.

### Audience level

Intermediate.

### Description (public)

> A Streamlit app is normally a Python server talking to a browser. Stlite moves that server into the browser itself: Pyodide, CPython compiled to WebAssembly, runs the actual Streamlit server in a Web Worker on the visitor's device. The result is a Streamlit app that deploys as static files. It keeps working offline once loaded, processes user files without uploading them, and runs on visitors' CPUs instead of yours. This poster puts the two architectures side by side, layer by layer. It shows what stays the same, what is replaced, and how HTTP and WebSocket traffic becomes messages between the page and a worker. It then maps the deployment targets this enables, including static web pages, React embedding, URL-shareable apps, desktop apps via Electron, and an experimental Cloudflare Workers runtime. The trade-offs are covered plainly: package compatibility, start-up payload, and the fact that every line of source ships to the visitor.

Short version, about 400 characters:

> Stlite runs a real Streamlit server inside the browser on Pyodide, CPython compiled to WebAssembly. Apps deploy as static files, work offline, and process user files locally. This poster compares the standard and in-browser architectures layer by layer. It maps the resulting deployment targets: static sites, React, shareable URLs, desktop, and edge. It also covers trade-offs such as package compatibility and payload size.

### Notes for reviewers

**What this poster is.** Stlite is an open-source port of Streamlit to WebAssembly, published on npm as `@stlite/browser`, `@stlite/react`, `@stlite/desktop`, and an experimental `@stlite/cloudflare`. A version of this poster appeared at PyCon Korea 2026. This edition is rebuilt for the 48 × 36 in landscape sheet and reorganized around a question a PyCon US visitor can act on: when should my Python app run in the visitor's browser instead of on a server?

**Why this is useful at PyCon.** Python in the browser through Pyodide and PyScript is moving from demos to real deployments. Stlite is a concrete example of taking an existing server-architecture Python framework, with its threads, an event loop, a web server, and WebSockets, and running it unmodified at the application layer inside a browser. The poster shows the concrete adaptations involved. These lessons apply to anyone porting a Python service to WebAssembly.

**Planned layout (left to right):**

1. **The move.** Two stacks, aligned side by side. On the left, standard Streamlit: app script, Streamlit server, CPython, HTTP + WebSocket, browser frontend. On the right, Stlite: the same app script and Streamlit server, Pyodide in a Web Worker in place of CPython, worker messages in place of the network, and the same browser frontend. Centre labels mark each layer as _same_, _replaced_, or _adapted_. This is the main figure and takes about half the sheet.
2. **Consequences.** Each is attached to the layer that causes it: static hosting, offline operation, local file privacy, distributed compute, and instant live editing through the virtual file system and Streamlit's rerun-on-change.
3. **Where Python runs: deployment targets.** Browser SPA (`@stlite/browser`, `@stlite/react`, Stlite Sharing with app source in the URL fragment). Desktop (`@stlite/desktop`, Electron). Edge, experimental (`@stlite/cloudflare` on Cloudflare Python Workers, where the normal frontend talks to an edge-hosted server over WebSocket).
4. **When not to use it.** Native-extension packages need Pyodide builds. The initial download includes a Python runtime. Browser networking rules (CORS) apply. Source and data are delivered to the visitor, so the app can hold no secrets. Browser memory, threading, and API limits also apply.
5. **Try it.** A minimal HTML snippet that mounts a Streamlit app from a `<streamlit-app>` element. QR codes for Stlite Sharing (try it now on your phone), the repository, and the documentation.

**Live demo.** Stlite Sharing runs entirely in the browser, so visitors can open an app from a QR code on their own phone with no server involved. This doubles as the proof of the poster's claim. A laptop at the poster will run the demo offline, which avoids dependence on conference Wi-Fi.

**Presenter.** [[If allowed: "I am the creator and maintainer of Stlite." Otherwise omit.]]

---

## Before submitting

- [ ] Open the live poster page and the Proposal Guidelines page and check the field names, any character limits, the categories, and the anonymity rule.
- [ ] Fill in or delete every `[[…]]` in Proposal 1.
- [ ] Decide whether both proposals count against your three-proposal limit alongside any talk or tutorial proposals.
- [ ] Pick a title from each set of options.
