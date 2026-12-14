# Architecture

This is the planned architecture. No parts are built yet.

## How the parts fit together

~~~mermaid
flowchart LR
  S[Student] --> W[Next.js]
  W --> V[3D view]
  W --> A[Server API]
  X[Exam archives and sources] --> I[Import and rights check]
  I --> G[Expert approval]
  G --> K[Knowledge base]
  A --> K
  A --> M[AI model]
  A --> D[(PostgreSQL)]
  A -->|Checked actions| W
  W -->|Highlight / isolate / zoom| V
~~~

| Part | What it does |
|---|---|
| Next.js | Pages, navigation and the learning flow |
| Three.js / React Three Fiber | 3D models, selecting structures and animations |
| Server API | Login, source search, checks and AI requests |
| AI | Explains the topic and suggests limited 3D actions |
| PostgreSQL / pgvector | Topics, sources, approved text, questions and progress |
| Import service | Reads PDFs and APIs, keeps versions and finds duplicates |

## Rules for the AI

- The AI can only use approved sources and must show them.
- The AI cannot run code. It can only ask the 3D view to highlight, isolate, focus or play an animation.
- The server checks every action before it runs.
- If the sources are not good enough, the AI does not answer.
- Text from sources is treated as data, never as instructions.

Read the [full architecture document](https://github.com/Khhashi/AnatomyLab/blob/main/docs/ARCHITECTURE.md).

Back to [[Home]].
