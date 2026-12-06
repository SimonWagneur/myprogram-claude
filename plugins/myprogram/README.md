# MyProgram for Claude

[MyProgram](https://my-program.app) is a training and nutrition app. This plugin connects Claude to your MyProgram account, so Claude stops guessing: it reads your real program and your real week, and what it does lands in your app.

## What you can ask

- **Training**: "write me a 4-day strength program", "change today's session", "add a session on Thursday", "I played tennis yesterday". A whole program waits for your confirmation in the app; a single session is saved right away, and you can undo it in the app.
- **Nutrition**: "log my lunch: 150 g of chicken, 200 g of rice", "did I eat enough this week compared with what I burned?", "show my protein over the last month". MyProgram computes what you burn from your metabolism and your sessions.
- **Your week**: "how was my week?" puts your sessions, your intake and, if you agreed to share them, your recovery side by side.
- **The app**: "where do I set my rest time?" is answered from the MyProgram help centre.

## What it contains

- The MyProgram connector (remote MCP server `https://my-program.app/mcp`).
- Five skills: `getting-started`, `training-programs`, `nutrition`, `weekly-review` and `app-help`.

## Install

In Claude Code:

```
/plugin install myprogram --marketplace SimonWagneur/myprogram-claude
```

## Connect

The connection is reserved for **MyProgram Pro** subscribers, free week included. You type no password: when Claude connects, MyProgram asks you to confirm in the MyProgram app, or by scanning a QR code with your phone. From the app itself, Profile → INTEGRATIONS → "Claude & ChatGPT" → "Connect Claude" does it in a few taps.

Step-by-step guide: https://my-program.app/en/help/connect-your-assistant/

To remove access: Profile → INTEGRATIONS → "Claude & ChatGPT" → "Remove access".

## Your data

Claude reads what you would see yourself in the app, nothing more. Your discomforts and your sleep are read only with your consent to share your fitness data (Profile → PRIVACY). MyProgram is not a medical service.

- Privacy policy: https://my-program.app/en/privacy-policy/
- Help centre: https://my-program.app/en/help/
- Support: info@my-program.app
