<div align="center">

# Playora
### A voice-first game library for blind and low-vision players

[Game library](#five-games-one-library) · [How it works](#how-a-command-becomes-a-move) · [Validation](#what-we-verified) · [Run locally](#run-locally)

<img src="GAME/dashboard-fixed.png" width="920" alt="Playora game picker with a carousel of game cards, Audio Settings, Help, and voice and typed command controls.">

</div>

> **Problem.** A visual game board shows whose turn it is, what just changed, and which actions are available. How can a player get that same information and make a move by listening or typing?
>
> **Answer.** Playora reads game state aloud, accepts commands through the companion, and sends actions to each game's own rules. A player can type `e2 to e4` or speak it with live voice enabled. In either case, Chess checks the move against the same board state and announces the result.

## Five games, one library

| Game | What you can do | What drives it |
| --- | --- | --- |
| **Chess** | Play either color against the computer, name a move, or ask what is on a square. | `chess.js` validates moves. A Stockfish Web Worker supplies computer moves with a local search fallback. |
| **Loups-Garous** | Investigate, join the village discussion, vote, or ask the private guide about the current phase. | A server-side phase engine supplies player-scoped views and runs NPCs. |
| **Ludo** | Roll, hear which numbered tokens are legal, and race the computer home. | Local two-player rules and a computer policy. |
| **The Intercept** | Listen to an authored mystery, choose a numbered option, and resume a saved branch. | The pinned Ink story and InkJS runtime. |
| **Tic-Tac-Toe** | Name a square, review the board, and play repeated rounds. | Local rules and difficulty-based computer play. |

The browser library is available without an account. Live provider voice requires a configured server and microphone permission. Typed controls remain available for the browser games, and Loups-Garous can use browser speech services where supported. [Game catalog](GAME/src/components/PlayByVoice/gameCatalog.ts) · [Player and voice guide](GAME/README.md)

## How a command becomes a move

```mermaid
flowchart LR
    Player["Typed command or board input"] --> Shell["React game library"]
    Mic["Microphone with permission"] --> Voice["WebRTC or browser transcription"]
    Voice --> Shell
    Voice -.->|Session setup| Broker["Nitro voice endpoint"]
    Shell --> Browser["Browser rules · Chess, Ludo, Intercept, Tic-Tac-Toe"]
    Shell --> Server["Nitro game API · Loups-Garous"]
    Browser --> Save["Versioned local saves"]
    Server --> State["Player-scoped view · in-memory sessions"]
    Browser --> Feedback["Board, captions, and ordered narration"]
    State --> Feedback

    classDef input fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef engine fill:#ecfccb,stroke:#65a30d,color:#1a2e05
    classDef output fill:#ffedd5,stroke:#c2410c,color:#431407
    class Player,Mic,Voice,Shell input
    class Broker,Browser,Server engine
    class Save,State,Feedback output
```

The server brokers live voice with its own provider key. Voice tools request actions through the game controllers. Loups-Garous runs actions through a session-protected route, checks a request ID for safe retries, and commits a valid transition. Its guide receives the player's visible state and has no action interface. [Shared shell](GAME/src/shell/AppShell.tsx) · [Voice endpoint](GAME/server/api/voice/session.post.ts) · [Server module registry](GAME/server/game/registry.ts)

## What we verified

| Check | Evidence |
| --- | --- |
| **Game picker** | The five launch cards match the supported navigation destinations in the reviewed revision. |
| **Seeded Ludo playthroughs** | 100 runs completed with all four winning tokens at the finish. |
| **Hard Tic-Tac-Toe** | The computer avoided a loss across 569 terminal paths obtained by enumerating legal human continuations against its policy. |
| **The Intercept** | 20 seeded choice paths reached an authored ending and produced a transcript. |
| **Browser and voice** | The historical validation records 22 browser scenarios and simulated voice transport. Its broader local suite used four updated assertions, so its counts should be read as a record of that local run. |

The catalog and three rule checks above were rerun with the source files matched to revision `dd75d64`. The current review covers game behavior and the documented test history. Real microphone recognition, provider audio, and usability with blind and low-vision players need hands-on validation. [Playthrough checks](GAME/qa/playthroughs.test.ts) · [Historical validation](GAME/FINAL-VALIDATION.md) · [Chess desktop screenshot](GAME/qa/final-chess-production.png)

## Run locally

Install Node.js `^22.18.0`, `^24.11.0`, or `>=26.0.0`, plus Bun `1.4.4`.

```sh
cd GAME
bun install --frozen-lockfile
bun run dev
```

Use the URL printed by Vite+. The landing page is at `/` and the picker is at `/dashboard/`. You can start with typed commands and visual controls. To enable provider voice, set `OPENAI_API_KEY` in a local `GAME/.env` file and restart the server. Keep that key server-side. Live voice also needs model access, network connectivity, a compatible browser, and microphone permission. [Runtime settings](GAME/package.json) · [Voice configuration](GAME/README.md)

Run these from `GAME/` to check and build the application.

```sh
bun run check
bun run typecheck
bun run lint
bun run test
bun run build
bun run start
```

With a server running, `bun run smoke http://127.0.0.1:3000` checks the landing and dashboard pages, health route, Stockfish assets, and voice endpoint behavior without calling a provider. The repository includes a Netlify build configuration. Loups-Garous game state, session tokens, locks, and retry receipts are process-local. [Smoke script](GAME/scripts/smoke.mjs) · [Netlify configuration](GAME/netlify.toml)

## Repository and credits

| Path | Purpose |
| --- | --- |
| [`GAME/`](GAME/) | Integrated game library and Nitro server. Start here for development or deployment. |
| [`prototype/chess-companion/`](prototype/chess-companion/) | Earlier implementation with its own setup, accessibility test plan, and upstream notices. |

The prototype credits Chess by Sparsh. The game library also uses Stockfish, the InkJS runtime, and inkle's authored story, with additional adaptation credits in the notices. [Prototype attribution](prototype/chess-companion/UPSTREAM.md) · [Game library notices](GAME/THIRD_PARTY_NOTICES.md) · [Stockfish license](GAME/public/stockfish/Copying.txt)
