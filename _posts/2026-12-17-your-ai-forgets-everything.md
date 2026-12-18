---
layout: post
title: "Your AI forgets everything you tell it. Here's the 2-minute fix"
description: "Why plain AI chat starts from zero every time, how Projects in GitHub Copilot and Claude act as a harness of your context, and a three-step setup."
tags: [Copilot, Claude, Prompting]
reel: https://www.instagram.com/reel/Dg-RH_XhTqc/
reel_slug: copilot-projects-vs-chat
---
Plain chat starts from zero every time. So you copy, paste, explain your stack, restate your rules, and repeat yourself, in every conversation.

The fix is a **project**. It wraps your instructions, files and memory around the model, so every prompt starts with your context. Both GitHub Copilot and Claude have them, and setup takes about two minutes.

![Plain chat starts empty every time so you re-paste context; a project wraps instructions, files and memory around the model so every chat starts with your context]({{ '/assets/blog/your-ai-forgets-everything/chat-vs-project.svg' | relative_url }})

## Why chat forgets

A chat model only sees what's in the current conversation. Start a new chat and everything you explained last time is gone: your tech stack, your conventions, the doc you pasted. You become the memory, and you pay for it in time and in worse answers whenever you forget to re-explain something.

## A project is a harness

Engineers use the word **harness** for the software layer that wraps around a model and supplies its context, tools, memory and guardrails.[^harness] A project is a simple, user-friendly version of that idea, built for a goal:

- **Instructions** you write once: tone, role, stack, what "done" means
- **Knowledge**: files, docs, code and repositories the model can read
- **Memory and history** that stay inside the project

## Same idea, two tools

**GitHub Copilot app: Projects** (public preview since October 28, 2026). A project is "one home" for multi-repo or non-code work, "with its context, agents, and results together". You add repositories, design mocks, Slack threads and meeting notes, and choose the models and tools. Copilot then runs agents for the work and returns results such as pull requests for your review.[^copilot]

**Claude: Projects.** Projects are "self-contained workspaces with their own chat histories and knowledge bases". You upload documents, text or code as project knowledge and set project instructions, and that knowledge gives every chat in the project its background.[^claude] Projects are available on every plan, including free accounts (up to five projects).[^claude]

| | Plain chat | Project |
|---|---|---|
| Context at the start | Empty | Your instructions and files |
| Who carries the context | You | The project |
| Works across many chats | No | Yes |
| Best for | One-off questions | Ongoing work: a product, client, course |

## The part most people miss

Use one project for the **whole job**, not just one question: plan, build, test and refactor in the same place. Each step starts with everything the earlier steps established, so the context never drops between them.

## Set one up today

1. **One project per goal.** A product, a client, a course. Not one giant "everything" project, because unrelated files dilute the context.
2. **Add your repos and docs.** The model reads them instead of you pasting them.
3. **Write your instructions once.** Tone, stack, conventions, what "done" means. Every chat in the project inherits them.

**A starter instruction you can adapt:**

```text
You are a senior engineer on <project>. Stack: <languages, frameworks>.
Follow the conventions in the attached docs. Prefer small, tested changes.
When something is ambiguous, ask one question before writing code.
"Done" means: code, tests passing, and a short summary of what changed.
```

Two minutes of setup, and you stop re-explaining yourself.

## References

[^harness]: Google Cloud, what an agent harness is. <https://cloud.google.com/discover/agent-harness>. See also Microsoft Agent Framework: <https://learn.microsoft.com/agent-framework/agents/harness>
[^copilot]: GitHub Changelog, GitHub Copilot app releases at Universe, October 28, 2026. <https://blog.github.com/changelog/2026-10-28-github-copilot-app-universe-releases/>
[^claude]: Claude Help Center, what are projects. <https://support.claude.com/en/articles/9517075-what-are-projects>
