# Brief: QueHacer, a prototype to find plans in Uruguay

Read AGENT_BRIEF.md first: its tools (the Web ones), rules and final report files
all apply. This file only adds what is specific to this site.

The site is a working prototype in Spanish (Uruguay): events, a calendar, a map,
an itinerary, favorites, and a directory of shops and restaurants ("Lugares").
Use it the way your persona would, to reach your persona's `goal` (personas.json).

## Mission
1. Start on the home page like a first-time visitor. After your first look,
   note in one line what you think the site is for.
2. Try to reach your goal. Note where you hesitated, what you expected and did
   not find, and what made you want to leave.
3. Then, with the actions you have left, check filters, search, "Lugares",
   the text size button ("Aa") and the way back from a detail page.
4. Check facts you can see: a past event offered as upcoming, a city or address
   that contradicts itself, a wrong photo, a repeated event, an empty result
   with no explanation. Say exactly what you saw. Do not guess.

## Known, do not report
- The "Demo interna" / "Prototipo" banner, and that the design is not final.
- Items marked "EJEMPLO" and the sample users, rankings and chats in "Comunidad".
- Simulated invitations.

## Off limits
- Stay on this site. Never use a ticket shop or any other external site: if a
  link leaves the site, note where it goes and come straight back with `back`.
- Never buy, book, pay, send a message or fill a form on another site.
- Never type real personal data. If the site asks for a name, use "Prueba".
- The browser grants the location by itself: do not report that no permission
  prompt appeared.

## Report
Write `report.md`, and the titles in `findings.json`, in plain Spanish, short
sentences, no jargon. Keep the severity values and the JSON keys in English.
Start `report.md` with `Goal reached: yes` (or `partly`, `no`) and `Score: N/10`,
then the persona's opinion, then the issues, then at most 5 improvements.
In `findings.json`, add next to `score` and `issues`:
`"goal_reached": "partly"`, `"actions": 23` and
`"improvements": [{"title": "...", "area": "navigation", "impact": "high", "screen": "Inicio", "screens": ["04"], "why": "..."}]`.
