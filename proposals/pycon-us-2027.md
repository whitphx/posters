# PyCon US 2027 poster proposals

Drafts for the PyCon US 2027 poster call, based on the existing Streamlit-WebRTC and Stlite posters.

## About the call

Check these against the live page (https://us.pycon.org/2027/speaking/posters/) before submitting. They come from search summaries, because the page could not be opened here.

- Due December 19, 2026. The conference is May 12–18, 2027, in Long Beach.
- Fields: title, description (public), category, audience level, and notes (reviewers only).
- The recommended size is 48" × 36" landscape. The earlier posters are portrait, so the layout will be redrawn.
- Three proposals per person across all types.
- First-round review was anonymous in past years, so neither draft names the author.

---

## Proposal 1: Streamlit-WebRTC

### Title

**Real-time voice and video AI apps in pure Python with Streamlit-WebRTC**

Alternative: _From webcam filter to talking AI avatar: real-time media apps in pure Python_

### Category

Web Frameworks, or Machine Learning & AI

### Audience level

Beginner to intermediate

### Description

> Voice agents and live video models are everywhere, but putting one in front of users usually means a JavaScript frontend and a WebRTC stack. Streamlit-WebRTC keeps it all in Python. Streamlit turns a script into a web app, and Streamlit-WebRTC streams the browser's camera and microphone to your Python code in real time and sends your output back. This poster goes from a 20-line live object-detection app to a voice chat with an AI model, and then to a talking 3D avatar that holds a conversation. Along the way it shows how each app is put together, and what we learned about building real-time apps in Python.

### Notes for reviewers

The poster introduces Streamlit-WebRTC, an open-source library on PyPI since 2021, through a series of real apps. Earlier versions were shown at PyCon Korea, PyCon Taiwan and PyCon Hong Kong in 2026. This edition is reworked around voice and video AI, which is what most users now build with it. Its new top example is a conversational talking avatar built on the library.

Rough outline:

1. **What it is:** Streamlit and Streamlit-WebRTC in a sentence each, and how to install.
2. **Three example apps, each with its key code:** live object detection, a voice chat with an AI model, and a talking avatar driven by a speech-to-face model (ARTalk, University of Tokyo, credited).
3. **How it works:** a diagram of media flowing from the browser to Python and back.
4. **Lessons from building real-time apps in Python:** handling interruptions, keeping audio and video in sync, threads and cleanup, and deploying behind firewalls.
5. **Apps from the community:** a small gallery with credits and QR codes.
6. **Try it:** links to the repository, documentation and samples.

The simpler examples can be demoed live on a laptop. The avatar will be shown as a recorded video.

---

## Proposal 2: Stlite

### Title

**Streamlit without a server: running a Python web framework in the browser with Pyodide**

Alternative: _Stlite: the Python server moved into the browser tab_

### Category

Web Frameworks, or Python in the browser

### Audience level

Intermediate

### Description

> A Streamlit app is normally a Python server talking to a browser. Stlite moves that server into the browser itself: Pyodide, CPython compiled to WebAssembly, runs Streamlit on the visitor's device. The app is deployed as static files. It keeps working offline, processes users' files without uploading them, and needs no server to scale. This poster compares the two architectures side by side, shows where Stlite apps can run (web pages, shareable links, desktop apps and the edge), and is honest about the trade-offs, such as package support and download size.

### Notes for reviewers

Stlite is an open-source port of Streamlit to WebAssembly, published on npm. A version of this poster was shown at PyCon Korea 2026. This edition is redrawn for the landscape sheet and organized around a practical question: when should a Python app run in the browser instead of on a server?

Rough outline:

1. **The main figure:** standard Streamlit and Stlite side by side, showing what stays the same and what changes.
2. **What you get:** static hosting, offline use, local file privacy, and no server load.
3. **Where it runs:** web pages and React apps, shareable links, desktop apps, and the edge (experimental).
4. **When not to use it:** package compatibility, download size, and no secrets in the app.
5. **Try it:** a QR code that opens a live app on your phone, with no server involved.

Visitors can try it on their own phones at the poster.

---

## Before submitting

- [ ] Check the live poster page for field names, length limits and the anonymity rule.
- [ ] If the rules allow, add a line to the notes saying you maintain the library.
