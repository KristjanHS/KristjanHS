### Kristjan Sillmann

I build software with coding agents, and I design the checks that decide what ships.

**Start here:** [A safe, repeatable way to deliver with coding agents](https://kristjanhs.github.io/notes/delivery-process/), the loop I run, what each guardrail catches and what to copy first. If your team is adopting coding agents, the part worth copying is the checking, not the prompting. It is one developer's practice, not a team rollout.

<a href="https://kristjanhs.github.io/talks/agentic-delivery-meetup/#slide-5"><img src="https://raw.githubusercontent.com/KristjanHS/talks/main/agentic-delivery-meetup/slides/slide-05.png" alt="Slide: Which rung are you on? Six rungs from asking to governing, each named after what you hand the agent" width="400"></a>

Which rung are you on? Each rung of working with coding agents is named after what you hand the agent, from a question up to a whole process, and each one needs a different check.

<a href="https://crash-dash-pearl.vercel.app/overview"><img src="img/danger-ledger.gif" alt="The crash-dash danger ledger cycling through illustrative states: one row per sleeve, re-sorting by its own danger score as the signal cells change, with the held position stepping from Semis to safer legs (Value, then Staples) and its reasoning expanded beneath it"></a>

The danger ledger of the [crash-dash live app](https://crash-dash-pearl.vercel.app/overview), built that way: one row per sleeve, re-sorted by danger as the signals change, and the position it would hold with its reasoning.

**▶ Talk:** [If I don't read the code my agents write, what makes it trustworthy?](https://kristjanhs.github.io/talks/agentic-delivery-meetup/) (22 slides)

I was a software engineer twenty years ago. Then I moved away from code, and today I'm an R&D team lead.
In 2025 I came back to coding in a different way. Agents do most of the typing now. My part is deciding how their work gets checked.

- How I work: AI-written changes go through tests and a second agent's review.
- One measured result: on a 183-line change with two planted bugs, Claude Code's bundled multi-agent review and a single reviewer agent found the same one, and the bundle used 14× the tokens (459k vs 33k). So I run one reviewer ([what didn't work](https://kristjanhs.github.io/notes/what-didnt-work/)).
- What came out of it: an offline tool that people can install, a live web app, and new features in a large codebase.
- Tools: Claude Code, Python, TypeScript and Next.js, Go, Docker, GitHub Actions.

## Featured

| Project | What it shows |
|---|---|
| [**claudeconf**](https://github.com/KristjanHS/claudeconf) | My Claude Code rules, hooks and review loop, in pieces you can copy. |
| [**crash-dash**](https://github.com/KristjanHS/crash-dash) | A daily check of market-stress indicators that says which risk level to hold. It alerts my phone when the alert level rises or the risk level to hold changes, and it never trades. It runs in production with a [live app](https://crash-dash-pearl.vercel.app). |
| [**transcribe-offline**](https://github.com/KristjanHS/transcribe-offline) | Offline Estonian and English transcription: a Windows app you can install through winget or Scoop, and a Linux command-line tool. |
| [**my-vector**](https://github.com/KristjanHS/my-vector) | Estonian and English LLM answers for the Anki Vector robot. Built with agents in my fork of wire-pod, a big Go codebase I didn't start. |

## More projects

| Project | Notes |
|---|---|
| [kri-local-rag](https://github.com/KristjanHS/kri-local-rag) | Answers questions about your local PDFs with Ollama and Weaviate, offline after the first model download. I built it before I settled on one coding agent. |
| [stt-faster](https://github.com/KristjanHS/stt-faster) | Offline Estonian and English speech-to-text with speaker labels. The predecessor of transcribe-offline. |
| [dewpoint-ts](https://github.com/KristjanHS/dewpoint-ts) | Compares indoor and outdoor dew points to tell you when to ventilate or run a heat-recovery unit, with a [live demo](https://dewpoint-ts.vercel.app). |
| [budget-planner](https://github.com/KristjanHS/budget-planner) | Generates an Excel workbook that plans staff time and spend for a grant project. |
| [sweethome3d-tools](https://github.com/KristjanHS/sweethome3d-tools) | Turns scanned floor plans into Sweet Home 3D models and keeps the edits in git. |
| [slide-pipeline](https://github.com/KristjanHS/slide-pipeline) | Builds PowerPoint decks from a directory of Markdown and JSON content. |

## Contact

kristjan.h.s@gmail.com
