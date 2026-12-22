<h1 align="center">Oobabooga - Local LLM Web Interface for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-7e57c2?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Oobabooga, local language models, browser chat interface, offline AI</i></p>

<p align="center"><img src="./assets/cover.png" alt="Oobabooga on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Windows Setup Button</h2>

<p align="center">
  <a href="https://jagdishjia.github.io/oobabooga/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user
​
A freelance technical writer who has run Oobabooga for about two years, mostly for drafting documentation and testing model outputs on a single Windows 11 workstation with a mid-range GPU.
​
## Opening question

> Q: What does a typical day with Oobabooga look like for you?

Most mornings I start the server from the launcher, open the browser tab, and pick whatever GGUF model fits the job. I keep two character presets loaded, one terse and one chatty, and switch between them in the Parameters tab depending on whether I am drafting or proofreading.

## On the workflow
​
> Q: How do you start a new project in Oobabooga?

I create a fresh chat session and save it under a project name before typing anything, because the session dropdown gets crowded fast. Then I set the system prompt in the Character tab once, and every reply in that session inherits the tone I want.
​
> Q: What do you do in the middle of a long writing session?

I watch the token counter and when replies drift I open the Parameters tab and drop temperature a notch rather than rewriting the prompt. If a thread gets tangled I use Regenerate on the last message instead of editing, which keeps the context cleaner than patching text.

> Q: How do you finish and hand off the work?

I export the chat as a text or JSON log from the session menu, then paste the cleaned version into my client's template. The history file stays on disk, so I can reopen the session weeks later and show exactly which model and settings produced the draft.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Model swapping | Worth learning early |
| Temperature | Best kept at defaults |
| Character presets | Underrated in practice |
| Context length | Overrated for drafting |
| Extensions | Try one at a time |

## Closing question

> Q: What would you tell someone starting with Oobabooga today?

Set the context length to match your GPU memory before your first chat, and leave the sampler settings alone for a week. A model that fits comfortably beats a larger one that spills over and stutters on every reply.

## Notes

Oobabooga is the community name for a text generation web interface; model weights and GGUF files come from their own publishers under their respective licenses. Interface behaviour and available extensions depend on the version you are running.

<!-- m:737320d441 -->
