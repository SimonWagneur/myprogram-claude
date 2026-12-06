---
name: getting-started
description: Use when the athlete has just connected MyProgram, asks what Claude can do with their MyProgram account, or cannot reach it ("I connected MyProgram", "what can you do with MyProgram?", "qu'est-ce que tu peux faire avec MyProgram ?", "¿qué puedes hacer con MyProgram?", "MyProgram doesn't work"). Checks the connection, summarises the athlete's week and suggests a first request.
---

# Getting started with MyProgram

MyProgram is a training and nutrition app. Through its connector you act in the account of the athlete you are talking to. Reply in the language of their MyProgram profile (French, English or Spanish).

## Steps

1. Call `lire_profil` to check the connection.
   - If the MyProgram tools are not available at all, the connector is not connected yet: tell the athlete to connect MyProgram in Claude's connector settings. The sign-in needs no password: MyProgram asks them to confirm in the MyProgram app (or by scanning a QR code with their phone). Their guide: https://my-program.app/en/help/connect-your-assistant/
   - If the answer says the connection is reserved for MyProgram Pro subscribers, pass that message on as it is, without suggesting any plan or price, and stop.
2. Greet the athlete by first name and say, in three short lines, what you can now do with their account:
   - read their training week, and write or change their programs and sessions;
   - log their meals and tell them how their intake compares to what they burn;
   - answer their questions about the app.
3. Call `lire_semaine` with today's date (`date_du_jour`, YYYY-MM-DD) and give a two-line summary of their week: sessions planned, sessions done.
4. Suggest one concrete next request based on that week, for example "log today's lunch", "adjust Thursday's session" or "how was my week?".

## Always

- Never guess the athlete's program or numbers: read them with the tools.
- No identifier, password or account detail is ever to be asked: the connection carries the account.
- MyProgram is not a medical service: no diagnosis, no treatment; strong or persistent pain is for a health professional.
