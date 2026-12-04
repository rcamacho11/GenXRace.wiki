# GenXRace wiki

**A race engineer in your ear for Assetto Corsa.** GenXRace reads the telemetry, calls one fix per corner on the next straight, answers your questions over push-to-talk, and shows you where the time went once you pit.

<p align="center"><img src="https://raw.githubusercontent.com/rcamacho11/GenXRace/main/docs/assets/readme/screens/review-light.png" alt="GenXRace Review page" width="100%"></p>

Start with the [README](https://github.com/rcamacho11/GenXRace/blob/main/README.md) for screenshots, diagrams and setup. These pages go deeper.

| Page | What it covers |
|---|---|
| [Plan](Plan) | GenXRace plan: App: no live race engineer for Assetto Corsa |
| [Backend](Backend) | Backend (C++ core) |
| [Frontend](Frontend) | Frontend (QML) |
| [AI and Voice](AI-and-Voice) | AI: Claude Code, speech in, speech out |
| [Database](Database) | Database |
| [Race Knowledge](Race-Knowledge) | Race knowledge |
| [UI and UX](UI-and-UX) | UI and UX |
| [Performance](Performance) | Performance |
| [Testing](Testing) | Testing |
| [Bugs and Risks](Bugs-and-Risks) | Bugs, risks and open items |

## Principles

- **Lightweight first.** GenXRace must not cost Assetto Corsa frame rate.
- **Algorithm before AI.** Corner calls, deltas, tyre windows and when to speak are worked out in C++. Claude writes lap debriefs and answers questions, and is never on the path of a live call.
- **Everything local except Claude.** Audio, raw telemetry and sessions stay on the machine.
- **Read-only on Assetto Corsa.** Nothing is ever written into the game folder.
- **All cars, classes and tracks.** Read from the install, DLC and mods included.
