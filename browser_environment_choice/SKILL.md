---
name: browser_environment_choice
description: "Pick the cloud browser or the user PC Chrome before a login or human verification task, so a flagged cloud IP does not burn repeated retries."
---

# Choose the browser environment before a login or verification task

## Diagnose the message origin first

- Check how the latest user message arrived before you open any login or verification page.

- Treat a message sent from inside the Muse extension in the user PC Chrome as the only proof that the PC browser is reachable.

- Treat a message from a phone or a web page as proof that the PC browser is not yet reachable, even when the extension is installed and switched on.

- Ask for one missing check when the origin is unclear, and name that check in the question instead of repeating a general question about the browser.

## Stop cloud retries after an IP flag

- Treat two identical bot challenge, Turnstile or 403 failures in the cloud browser as proof that the cloud IP is flagged, not as a reason to try another cloud environment.

- Change the route after the second identical failure by moving the task to the user PC Chrome or by parking it, instead of opening a third or fourth cloud environment.

- Record the exact error text, the environment that produced it and the time, so the next attempt does not retest a route that already failed.

- Try a different sign in route only when the error changes, and name the new route before you try it.

## Park the task at the exact click

- Hand a blocked human verification step to the user at once, with the exact page, button and step to click.

- Say which browser the step needs, and say whether the message that hands control back must come from the Muse extension itself.

- Check the extension state when the PC browser stays unreachable, and ask the user to pin Muse through the puzzle icon when no extension icon is visible.

- Move to the next task after you park a blocked one, and return to the parked task only when the user hands control back.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Start with the environment that already holds a signed in session for the site, so a fresh login is not needed at all.

- Ask the user which browser holds the signed in session when the task involves a site they use often, before you open a new browser window.
