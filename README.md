### Kristjan Sillmann

I build software with coding agents, and I design the checks that decide what ships.

**Start here:** [A safe, repeatable way to deliver with coding agents](https://kristjanhs.github.io/notes/delivery-process/), the loop I run and what each guardrail catches.

<a href="https://kristjanhs.github.io/talks/agentic-delivery-meetup/"><img src="https://raw.githubusercontent.com/KristjanHS/talks/main/agentic-delivery-meetup/slides/slide-01.png" alt="Title slide: Agents do the typing; I decide how it is checked" width="400"></a>

**▶ Talk:** [If I don't read the code my agents write, what makes it trustworthy?](https://kristjanhs.github.io/talks/agentic-delivery-meetup/) (22 slides)

I was a software engineer twenty years ago. Then I moved away from code, and today I'm an R&D team lead.
In 2025 I came back to coding in a different way. Agents do most of the typing now. My part is deciding how their work gets checked.

- How I work: agents write most of the code. Nothing ships until it passes the tests and a second agent's review.
- What came out of it: an offline tool that people can install, a live web app, and new features in a large codebase.
- Tools: Claude Code, Python, TypeScript and Next.js, Go, Docker, GitHub Actions.

## Featured

| Project | What it shows |
|---|---|
| [**claudeconf**](https://github.com/KristjanHS/claudeconf) | My Claude Code rules, hooks and review loop for long sessions, in pieces you can copy. |
| [**crash-dash**](https://github.com/KristjanHS/crash-dash) | A daily check of market-stress indicators that sends one phone notification about which risk level to hold. It runs in production with a [live app](https://crash-dash-pearl.vercel.app). It only notifies and never trades. |
| [**transcribe-offline**](https://github.com/KristjanHS/transcribe-offline) | Offline Estonian and English transcription: a Windows (GUI) app installed through winget or scoop, and a Linux (CLI). |
| [**my-vector**](https://github.com/KristjanHS/my-vector) | Estonian and English LLM answers for the Anki Vector robot, built with agents inside wire-pod, a big Go codebase I didn't start. |

## More projects

| Project | Notes |
|---|---|
| [kri-local-rag](https://github.com/KristjanHS/kri-local-rag) | Questions over your local PDFs with Ollama and Weaviate, offline after the first model download, from before I settled on one coding agent. |
| [stt-faster](https://github.com/KristjanHS/stt-faster) | Offline Estonian and English speech-to-text with speaker labels, and the predecessor of transcribe-offline. |
| [dewpoint-ts](https://github.com/KristjanHS/dewpoint-ts) | Compares indoor and outdoor dew points to tell you when to turn your heat-recovery ventilation on or off, with a [live demo](https://dewpoint-ts.vercel.app). |
| [budget-planner](https://github.com/KristjanHS/budget-planner) | Generates an Excel workbook that plans staff time and spend for a grant project. |
| [sweethome3d-tools](https://github.com/KristjanHS/sweethome3d-tools) | Turns scanned floor plans into Sweet Home 3D models and keeps the edits in git. |
| [slide-pipeline](https://github.com/KristjanHS/slide-pipeline) | Builds PowerPoint decks from a directory of Markdown and JSON content. |

## For engineering teams

If your team is adopting coding agents, the part worth copying is the checking, not the prompting.
[A safe, repeatable way to deliver with coding agents](https://kristjanhs.github.io/notes/delivery-process/) walks through the loop I run, what each guardrail catches and what a team would copy first.

More short write-ups, with numbers: [Notes](https://kristjanhs.github.io/notes/)

## Contact

kristjan.h.s@gmail.com
