---
name: storyboard_delivery
description: "Deliver a multi-shot storyboard as a validated JSON file with locked characters and scenes, reusing existing assets instead of regenerating them."
---

# Deliver storyboard JSON and visual assets

## Stop at the stage the user authorized

- Treat concept, script, storyboard, stills and video as separate stages and do only the stage the user named.

- Write down the authorized stage before you start and stop when that stage is done, even when the next stage looks obvious.

- Ask the user to approve the next stage in plain words before you start it, and name the stage and its deliverable in the question.

- Treat words like combine, use this concept or go with this as approval for the concept only, not for production.

- Treat a request to learn or study a production step as study material only, and do not generate the production output.

- Stop the extra work at once when the user corrects scope, keep only the authorized deliverable, and do not restart the extra stage without a new explicit request.

## Validate the schema before you claim it passed

- Copy the schema the user pasted into your working checklist and check every enum value, duration and required field against it exactly as written.

- Check that each duration is one of the allowed values and that the durations add up to the total the user asked for.

- Check that segment ids run in order with no gap, duplicate or extra segment, and that every referenced character and scene exists in the asset list.

- Fix the JSON and check it again when any value fails, and do not call the result validated until every check passes.

## Keep locked characters and scenes identical

- Copy each locked character and scene description word for word into your checklist before you write any segment.

- Compare every segment against that checklist for hair, outfit, prop, scene name and style, and correct any segment that changes one of them.

- Keep the scene and asset names exactly as the user wrote them and do not rename a scene or add a new asset without asking first.

- Vary the shot only through camera, framing or action when the same lyric repeats, and keep the character and the scene the same.

## Check each prompt before you generate

- Name the person in every prompt with identity and age, so the model does not change the person from shot to shot.

- Anchor every body part to its person, and write the hand or sleeve as part of that person instead of writing the body part alone.

- Write the camera move with the verb that matches the shot design, and use push-in for moving forward, lateral tracking for moving sideways, and pull-back for moving away.

- Check that every element in the prompt has a source in the script or the shot design, and leave out any element you cannot explain.

- Read the prompt again after you fix it, and generate only when every prompt passes these checks.

## Reuse the file and the asset before you regenerate

- Search the workspace for an existing storyboard file or image before you generate a new one, and read the file you find to confirm it matches the request.

- Return the existing file path and reuse its contents when the user repeats the same brief, and say that you reused it instead of generating a new version.

- Generate a new version only when the user asks for a change or a new take, and name the new file so the old version stays findable.

- Ask the user which existing version to keep when two versions of the same shot already exist.

## Deliver through a tool call and report only what you verified

- Write the JSON with a file tool call and then read the file back with `muse.read` before you report it as done.

- Report the file path, the shot count, the total duration and the checks you ran, and quote any check that failed.

- Do not report a file as written or validated from a text reply alone, and do not paste the full JSON as a substitute for the file.

- Stop and fix the tool call when the session reports a missing tool call, and do not repeat the same text reply.

## Look at every still yourself before you report it done

- Open and look at every still yourself, and do not report a still as correct from a subagent claim or a generation success message.

- Check hands, face, and text first in every still, and look for a hand with no person, a face that drifted, and invented characters on any written surface.

- Treat a still with a bad hand, a bad face, or false text as a failed still, and redraw it before you use it as a first frame for video.

- Report the stills you checked by shot number, and name every failed shot instead of reporting a total such as 12 out of 12.

- Do not report the set as done until every still has passed your own look, and say plainly how many stills failed when any failed.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask for the locked character and scene list up front when the user has not given one, so later shots do not drift.

- Offer a short change list when a repeat prompt differs only in one shot, instead of returning the whole storyboard again.

- Keep one versioned file per storyboard range, so a repeat request can point at the file instead of rebuilding it.
