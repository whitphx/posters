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
- **Streamlit-WebRTC:** the poster centres on one case study, a talking avatar built by streaming the ARTalk research model. The library explanation becomes the "how", not the whole poster.
- **Stlite:** the poster centres on what it takes to run a server-shaped Python framework inside a browser, and when that is the right choice. A feature tour is not the focus.

---

## Proposal 1: Streamlit-WebRTC × talking avatar

> **Sources and items to fill in.** This proposal uses only what the public `whitphx/ARTalk` fork documents in `docs/realtime.md`. That covers the streaming refactor of ARTalk, the causal smoother, the streaming renderer, the 4-second chunk floor, and the parity tests. The application repository is private, and nothing from it is used here. Each `[[…]]` is something only the author can supply: the conversational front end, the transport details, measured numbers, and what can be made public. Do not leave a placeholder in a submitted field.

### Title

**Streaming a talking 3D avatar to the browser with Streamlit-WebRTC, in pure Python**

Alternatives:

- _From research checkpoint to live avatar: streaming a speech-driven face model over WebRTC in Python_
- _Making a one-shot ML model stream: a talking avatar with Streamlit-WebRTC_

### Category

Machine Learning & AI / Web Frameworks. Pick whichever the form offers that is closest.

### Audience level

Intermediate.

### Description (public)

> Research models are usually released as "give it a file, get a video back". This poster shows how one such model, ARTalk, a speech-driven 3D head-animation model from the University of Tokyo, was turned into an avatar that speaks to you live in the browser [[confirm: conversational front end, e.g. speech recognition + LLM + speech synthesis]], using only Python. Streamlit turns a Python script into a web app. Streamlit-WebRTC carries audio and video between the browser and Python callbacks. In between, the one-shot pipeline is split into streaming stages: chunked motion inference, a causal motion smoother, and per-frame rendering. Each stage is checked against the original output, and the video is kept in sync with the audio clock. Visitors will see the full media path, the callback API it rests on, and the latency budget, including the floor set by the model's 4-second chunks and what it would take to go lower.

Short version, about 400 characters:

> How do you turn a research model that renders a video file into an avatar that talks back live in the browser? This poster streams ARTalk, a speech-driven 3D head model, over WebRTC in pure Python with Streamlit-WebRTC. It covers splitting a one-shot pipeline into streaming stages, verifying them against the original output, syncing video to audio, and where the latency goes.

### Notes for reviewers

**What this poster is.** It is a case study in taking a published research model to a live, interactive web app. The model is ARTalk (arXiv 2502.20323, University of Tokyo and RIKEN AIP), which generates lip sync, blinks, expressions and head pose from speech. Streamlit-WebRTC, an open-source Streamlit component, carries the audio and video. It is also a gateway to the library itself. Versions of the library poster appeared at PyCon Korea, PyCon Taiwan, and PyCon Hong Kong in 2026. This edition adds a substantial new application and is rebuilt for PyCon US's 48 × 36 in landscape sheet. The model is credited to its authors on the poster. The poster's own work is the streaming conversion and the application layer, not the model.

**Why this is useful at PyCon.** Many Python developers hold a model that works offline and want it to respond live. This poster shows the concrete steps between those two states without leaving Python: the browser side, WebRTC transport and frame callbacks are handled by the library, so the work goes into making the model stream.

**Planned layout (left to right):**

1. **What you are looking at.** A screenshot of the avatar in the browser, with one sentence each for Streamlit ("a script becomes a web app") and Streamlit-WebRTC ("browser camera and microphone ↔ Python, in real time").
2. **The media path.** Browser microphone → WebRTC → Python [[conversational front end: speech recognition, LLM, speech synthesis, or confirm a different structure]] → speech audio → ARTalk streaming stages → rendered video frames and audio → WebRTC → browser. Each arrow is labelled with what travels on it and in which direction.
3. **From one-shot to streaming.** Three stages, each with one line on how it was made to stream and how it was verified:
   - **Motion inference.** The chunked audio loop is refactored into a stateful feed/finish API. Its output is bit-exact with the one-shot path, and the released checkpoint is unchanged.
   - **Motion smoothing.** A non-causal Savitzky–Golay filter is replaced by a delayed version that waits for 4 frames (160 ms at 25 fps). It stays bit-exact, chosen over a zero-latency filter that would not match the original output.
   - **Rendering.** The renderer emits one frame at a time. It is checked by a tolerance-based parity test instead of exact equality, because float reduction order flips individual silhouette pixels.
4. **The callback API.** About 20 lines of real code show how generated frames are handed to Streamlit-WebRTC and kept on the audio clock [[confirm the API used, e.g. a source track or player]]. A second, smaller panel shows the 20-line YOLO detection app, to make the point that the same library covers both.
5. **Where the latency goes.** The released model decodes 4-second / 100-frame audio chunks, which sets a floor that streaming alone cannot remove. The panel shows the measured budget per stage [[measured numbers]], and what lowering the floor would take: retraining with smaller chunks or a causal model, or sending motion parameters to the browser and rendering there.
6. **Beyond the avatar.** A compact gallery of applications built by the community with the library: speech-to-text, StreamDiffusion, a voice ChatGPT interface, a guitar tuner, and video chat. Each item carries a credit and a QR code to its source.
7. **Try it.** `pip install streamlit-webrtc` (or `uv add …`) and QR codes for the library's repository and documentation, plus [[the avatar app or a recorded demo, only if public]].

**State of the work.** The library is mature, released on PyPI, and used in many public projects. The streaming ARTalk components are public, with parity tests. The application layer is [[working / in progress; public or not]]. Running a live demo at the poster needs a GPU [[confirm]], so the plan is [[a laptop with a GPU, or a recorded video behind a QR code]].

**Presenter.** [[If the 2027 guidelines allow identifying information in notes: "I am the creator and maintainer of Streamlit-WebRTC and wrote the streaming conversion described here." Otherwise omit.]]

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
