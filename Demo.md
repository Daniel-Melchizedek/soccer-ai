# Agent-a-thon Demo

## Links

- [Demo video](https://youtu.be/SWlWU0XK1p4)
- Live Azure deployment: unavailable because the earlier resource group was deleted
- [Project overview](README.md)
- [Architecture](ARCHITECTURE.md)

## Product In One Minute

**Submission status:** demonstrate the project locally or from the repository, and do not claim that the deleted Azure endpoint is currently live.

Voice of the Game is a multilingual football listening experience for people who want to follow a match through sound and accessible text. A deterministic simulator creates fictional matches. Scheduled commentary describes the action through nine live language/mode channels, while language-specific Microsoft Foundry companions answer questions using live match data from read-only MCP tools.

The match is real-time and shared: the first listener starts the seeded match, and later listeners join the current match state. Azure Speech renders audio, SignalR carries commentary and captions to the browser, and Voice Live powers spoken and typed companion conversations.

## Three-Minute Demo

1. **Open the app locally or after redeployment and start listening.** Select a language and mode, then choose **Start listening**. English, Spanish and Tamil each have AudioDescription, Commentary and Calm channels.
2. **Show the pitch and personalization.** Point out synchronized pitch movement, captions, accessible event cues and independent volume controls. Change caption size or pitch appearance and explain that preferences stay on the device.
3. **Ask the match companion.** Use a typed or spoken question such as “What is the score?”, “Where is the ball?” or “What happened recently?”. Explain that the companion receives grounded match facts rather than an unrestricted chat context.
4. **Change languages.** Switch between English, Spanish and Tamil to show that the same match can be followed through separate listener channels.
5. **Open match insights.** Show deterministic recaps and the Analyst chart. Distinguish these factual counts and source events from the probabilistic agent answer path.
6. **Show the separate history page.** Explain that its real international football aggregates use CC0 data, but they never feed the fictional match simulator or companion.

For a local presentation, run the gateway and replay tools from the repository root:

```powershell
dotnet run --project src/Vog.Gateway
dotnet run --project tools/Vog.Replay -- listen --seconds 30
dotnet run --project tools/Vog.Replay -- ask --url http://localhost:5080
```

Open `http://localhost:5080`. Azure configuration and microphone permissions are required for the full hosted experience.

## Hackathon Highlights

- **Agent grounding:** agents use six read-only MCP match tools instead of inventing match state.
- **Multilingual experience:** separate Foundry agents and phrase banks support English, Spanish and Tamil.
- **Azure-native delivery:** Foundry, Azure Speech, Voice Live, Container Apps, Blob Storage and Application Insights are combined in repeatable infrastructure.
- **Deterministic core:** commentary and match insights use reviewed templates and match facts, not an LLM-generated play-by-play path.
- **Accessible interaction:** listening channels, spatial sounds, haptics, captions and text catch-up support more ways to follow the match.
- **Operational evidence:** provisioning registers agents and submits quality and red-team evaluations with trace capture.

## Scope To State Clearly

- The live competition match is simulated, not a broadcast of a real fixture.
- Spanish and Tamil phrase banks have draft metadata and require additional native-speaker validation.
- Match state is in memory in one gateway replica; restarting the gateway starts a fresh match.
- The demo is a functional application, not a claim of full assistive-technology or WCAG certification.
- Real historical data appears only on the separate history page and does not affect live matches or recaps.
