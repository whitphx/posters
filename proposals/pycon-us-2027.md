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
- **Streamlit-WebRTC:** the poster is reorganized around voice and video AI. It climbs from the existing YOLO example to a talking avatar, and ends with the real-time Python lessons that work produced.
- **Stlite:** the poster centres on what it takes to run a server-shaped Python framework inside a browser, and when that is the right choice. A feature tour is not the focus.

---

## Proposal 1: Streamlit-WebRTC for real-time voice and video AI

> **Focus and sources.** The library is the subject and the talking avatar is its showcase, because visitors can install the library but not the avatar app, which is private. Every fact here comes from public sources: the Streamlit-WebRTC changelog and docs, and the public `whitphx/ARTalk` fork's `docs/realtime.md`. Each `[[…]]` marks something to add only if the author approves publishing it.

### Title

**Real-time voice and video AI apps in pure Python with Streamlit-WebRTC**

Alternatives:

- _From webcam filter to talking AI avatar: real-time media apps in pure Python_
- _Your Python model, live in the browser: real-time audio and video with Streamlit-WebRTC_

### Category

Web Frameworks / Machine Learning & AI. Pick whichever the form offers that is closest.

### Audience level

Beginner to intermediate. The first half needs only basic Python. The lessons panel is aimed at people who have built a real-time or threaded app.

### Description (public)

> Voice agents and live video models are everywhere, but putting one in front of a user usually means writing a JavaScript frontend and handling WebRTC yourself. Streamlit-WebRTC keeps all of it in Python: Streamlit turns a script into a web app, and Streamlit-WebRTC streams the browser's camera and microphone to your Python callbacks over WebRTC and sends your output back. This poster climbs from a 20-line live object-detection app to a talking 3D avatar that holds a spoken conversation. It shows the building blocks each step adds: frame callbacks, tracks your code pushes generated audio and video into, clearing playback when the user interrupts, keeping video on the audio clock, and relaying media through TURN when deployed. It closes with the Python pitfalls real-time work exposed, from stray threads that block shutdown to sessions that never get freed.

Short version, about 400 characters:

> Streamlit-WebRTC streams the browser's camera and microphone to Python callbacks over WebRTC and plays your output back, so real-time AI apps need no JavaScript. This poster goes from a 20-line live object-detection app to a talking 3D avatar that holds a conversation. It shows the API for each step, and the Python pitfalls that real-time work exposed.

### Notes for reviewers

**What this poster is.** It introduces an open-source library, Streamlit-WebRTC, through a progression of real applications. The library has been on PyPI since 2021 and is used in many public projects. Versions of the library poster appeared at PyCon Korea, PyCon Taiwan, and PyCon Hong Kong in 2026. This edition is new in two ways. It is organized around voice and video AI, which is what most current users build. Its top example is a talking avatar driven by a speech-to-speech model, which pushed the library's API for generated media. It is also rebuilt for PyCon US's 48 × 36 in landscape sheet.

**What a visitor takes away.** A visitor learns how to put a model that processes or generates audio or video in front of users from a single Python script. They learn which API to use for each of the three shapes: analyse input, transform a stream, or generate output. They also see a short list of real-time Python pitfalls that apply beyond this library.

**Planned layout (left to right):**

1. **The idea.** One sentence each for Streamlit ("a script becomes a web app") and Streamlit-WebRTC ("browser camera and microphone ↔ your Python, in real time"), and `pip install streamlit-webrtc`.
2. **Three steps up, each with its code and a screenshot:**
   - **Transform a stream.** About 20 lines of live YOLO object detection with a frame callback. This is the existing hero, kept.
   - **Talk to a voice model.** Microphone audio goes to a speech-to-speech model, and its reply audio is pushed into a source track (`create_pcm_audio_source_track`, `push()`). `clear()` stops the reply when the user starts talking. This is based on the library's public realtime audio chat sample.
   - **Give it a face.** The reply audio also drives a speech-to-3D-face model (ARTalk, University of Tokyo, credited). Rendered frames go into a video source track paced by the audio clock, so lips stay in sync.
3. **Where things run.** One diagram: browser capture → WebRTC → Python callbacks and tracks → WebRTC → browser playback. It also shows the TURN relay that deployments behind a proxy need (built-in Cloudflare TURN credentials), with each arrow labelled with what travels on it.
4. **What real-time Python taught us.** Each pitfall has its symptom, cause and fix in two or three lines, all from fixes released in the library:
   - Worker threads that are not daemons keep the interpreter alive on Ctrl-C.
   - A polling thread that holds a strong reference keeps every disconnected session in memory.
   - Pacing frames against a cumulative wall-clock target turns one hiccup into permanent lag.
   - [[If the author approves: a collection pass that runs after every Streamlit script run, adding regular stop-the-world pauses to a GPU pipeline, and the configuration flag that turns it off]]
5. **Applications from the community.** A compact gallery: speech-to-text, StreamDiffusion, a voice ChatGPT interface, a guitar tuner, and video chat. Each carries a credit and a QR code to its source.
6. **Try it.** QR codes for the repository, the documentation and the sample apps. [[A recorded avatar demo only if the author approves publishing one.]]

**Live demo.** The object-detection and voice examples run on a laptop. The avatar needs a server GPU, so it is shown as a recording [[confirm]].

**Presenter.** [[If the 2027 guidelines allow identifying information in notes: "I am the creator and maintainer of Streamlit-WebRTC." Otherwise omit.]]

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
