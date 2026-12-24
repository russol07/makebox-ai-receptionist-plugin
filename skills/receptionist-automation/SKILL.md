---
name: receptionist-automation
description: Set up automatic follow-up around the AI receptionist. Use for missed-call texts, visit reminders, review requests after a visit, lead follow-up, workflows, or outgoing AI calls.
---

**No tools of the `ai-receptionist` server?** The person is not signed in. Say so in your first reply and give the step: Claude app: Customize → Connectors → ai-receptionist → Connect; Claude Code: `/mcp` → ai-receptionist → Authenticate; Codex: Settings → Plugins → MCPs → ai-receptionist → Authenticate. Then help with what needs no tools, and say that nothing in the CRM was read or changed.

## Design it in words first
What starts it, who gets it, what happens and when, what stops it, and who must never get it. Show this as a short list and agree on it before touching the CRM.

## Build
Use `list_workflows` to see what exists; changing one that works is riskier than adding a draft. Find the workflow actions with `find_crm_actions` ("create workflow", "workflow step types"). Read the step types before writing a definition, and validate the definition before saving it. Save as a draft and read it back.

If the CRM answers that the Workflow API is not enabled for this location, say so. Give the finished design to build by hand in Automation at https://portal.makebox.ai/. Do not claim it was created.

## Turning it on
Publishing is a separate yes. Say how many contacts it can reach and that messages go to real people. Test it on the person's own contact first.

## Outgoing AI calls
They run as a step inside a workflow. Before building one:
- the people called have agreed to automated or AI calls, and the person can show it: the CRM does not check this
- calls go out between 8:00 and 20:00 in the contact's time zone, within the same country
- people who opted out are excluded
- calls are charged by use

If consent is unclear, do not build it. Offer a text or email to people who allowed those, or a list for a person to call.

## Review requests
Ask every customer after a visit, not only happy ones, and do not offer a reward for a good review. Reading and answering reviews is done in the CRM under Reputation; there is no tool for it here, but you can draft the reply.
