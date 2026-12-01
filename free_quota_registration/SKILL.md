---
name: free_quota_registration
description: "Register and claim free model quotas across many platforms in one run, verifying each offer in its console and handing over only the steps that need the user."
---

# Claim free model quotas across platforms

## Verify the offer in the console

- Start each platform from its billing, quota or usage page rather than its marketing page.

- Record the offer only after you see the quota, the expiry date and any usage limit in the console.

- Treat a list made before registration as a draft and correct it after each platform check.

- Mark a platform as unusable when its console shows restricted, paid only or no free balance, and say what would unlock it.

## Sign in without asking for passwords again

- Try Google one click sign in first when the platform offers it and the user already signed in to Google in the browser.

- Use a saved login or the browser secure card before you ask the user to type anything.

- Switch to phone SMS sign in when a platform has no Google sign in or rejects a saved password.

- Ask the user for a code only when the code arrives, and pass it to the browser at once.

- Never ask the user to repeat a password the browser already saved for that platform.

- Never write a password, code, key or token into chat or a file.

## Claim each platform and capture the result

- Work through platforms one at a time and keep a running status for each one.

- Create the API key only after the free quota is confirmed, and capture it at once when the platform shows it only once.

- Warn the user at once when a key is shown only once, and tell the user to save it before the window closes.

- Record the key suffix, the quota, the expiry date and the limit for each platform in your summary.

- Stop before any step that binds a card, starts a paid trial or upgrades a plan, and ask the user first.

- Leave a platform in its own account when SMS sign in creates a new phone account, and note which account holds the quota.

## Stop retrying a blocked step

- Stop after the same error appears twice and change the route instead of repeating it.

- Try a different sign in route, a different account or a fresh browser window before you try the same click again.

- Stop human verification attempts after two or three failures and hand the browser to the user with the exact step to click.

- Hand over phone taps, real name checks and human verification at once, with the exact number or step the user must complete.

- Report a blocked platform with what you tried, where it stopped and what remains, then move to the next platform.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask at the start which Google account and phone number to use, so you do not switch accounts midway.

- Sort platforms by permanent free offers first, then one time newcomer offers, so a blocked platform does not stall the rest.

- Re-check expiry dates before the user relies on a quota, because free offers change quickly.
