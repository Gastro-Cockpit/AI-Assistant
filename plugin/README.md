# Gastro Cockpit AI Assistant

[Gastro Cockpit](https://gastro-cockpit.de) is staff scheduling, time tracking and payroll preparation for restaurants.
This plugin connects an AI assistant, such as Claude or ChatGPT, to Gastro Cockpit: the assistant reads the
schedule, the team, hours, requests and labor cost of your locations and, after your yes in the chat, plans shifts,
publishes the week and records your decisions on requests. The MCP server itself is not part of this repository.

## Use it

The quickest way: paste this line into your AI assistant. An assistant that can change its own setup adds the server
itself; any other shows you where to add it in its settings.

<!-- Same line as connect_assistant.setup_line in frontend/locales/de.json of the app repository; change both. -->

```text
Richte mir den MCP-Server von Gastro Cockpit ein: Er heißt gastro-cockpit, läuft unter https://mcp.gastro-cockpit.de/mcp über Streamable HTTP und meldet mich per OAuth an. Kannst du ihn nicht selbst eintragen, führe mich Schritt für Schritt durch deine Einstellungen.
```

Or install the plugin and connect its Gastro Cockpit connector (`https://mcp.gastro-cockpit.de/mcp`). You sign in with
your Gastro Cockpit account, with a code sent to your email or with your password, and choose the locations the
assistant may reach. Every owner of a location can connect; a manager can connect when the owner allows it in the
app.

Then ask in your own words. Five skills cover the everyday jobs:

- **tagesbriefing**: "Was ist heute los?" Who works, open shifts, absences, waiting requests, labor cost.
- **woche-planen**: "Plan mir die nächste Woche." Fills the week and asks once before it enters anything.
- **krankmeldung-bearbeiten**: "Anna hat sich krank gemeldet." Shows the affected shifts and proposes a replacement.
- **monatsabschluss**: "Was fehlt noch für die Lohnabrechnung?" Lists what is open before the payroll.
- **einrichten**: "Was fehlt noch bis zum ersten Dienstplan?" Takes a new business through its setup, one step at a time.

## What it can do in your name

Before every change the assistant shows you what will happen and waits for your yes in the chat. A change runs with
your own rights in Gastro Cockpit, and your staff see it as if you had made it in the app. The tools of the server can:

- **Publish**: make days of the schedule visible to your staff, or turn them back into a draft.
- **Send**: notify your staff in the app and by push, for example when you publish days, put someone on a published
  shift, decide a request or correct recorded time. Write a message to an employee on a request, in your name. Switch
  the monthly email with the working times to the owner on or off (owners only).
- **Delete**: single shifts, all shifts of a day, areas, skills and the revenue of a day. A deleted skill also
  disappears from every employee and shift.
- **Create and change**: shifts and who works them, shift templates, areas, skills, revenue, recorded working time and
  the settings of the location, for example breaks, clock-in rules and the labor cost target.
- **Approve or reject requests**, as you decide: vacation, time off, time corrections, spontaneous shifts, shift
  requests, shift swaps and, only when an owner shares health data, sick leave. This books vacation days and hours,
  which count in the payroll preparation.
- **Change what staff can see**: one setting shows or hides the shifts of colleagues.

The tools cannot pay anyone or move money. They cannot invite or remove people, change roles or give anyone access to
an account.

## Data

The plugin stores nothing itself. Your questions go to your AI provider, and the assistant exchanges the data it
needs with your Gastro Cockpit account through `mcp.gastro-cockpit.de`. It sees no wages per person, no contact,
tax, bank or social security data and no content of sick notes. Details are in the
[privacy policy](https://gastro-cockpit.de/datenschutz-app/), section 13.

## Maintenance

The skills restate the prompts the server offers (`PROMPTS` in the app's
`backend/apps/assistant/mcp/instructions.py`); change both together.

## License

The files in this repository are licensed under the [EUPL-1.2](LICENSE). All language versions of the EUPL are equally
valid. The name "Gastro Cockpit" and its logo are not covered by this license: Gastro Cockpit GmbH keeps all rights to
them.
