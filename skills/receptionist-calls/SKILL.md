---
name: receptionist-calls
description: Review calls answered by the AI receptionist. Use when the person asks who called, what callers wanted, what the agent answered, which calls were missed or what to do next.
---

**No tools of the `ai-receptionist` server?** The person is not signed in. Say so in your first reply and give the step: Claude app: Customize → Connectors → ai-receptionist → Connect; Claude Code: `/mcp` → ai-receptionist → Authenticate; Codex: Settings → Plugins → MCPs → ai-receptionist → Authenticate. Then help with what needs no tools, and say that nothing in the CRM was read or changed.

1. `ghl_voice_ai_get_listcalllogs_aab7ed94`. Give both `startDate` and `endDate` as Unix time in the location's time zone, or neither. Use `callType` `LIVE` for real callers; `TRIAL` are tests. Up to 50 per page: say how many you read and whether more remain.
2. `ghl_voice_ai_get_getcalllog_5ed5b5ca` for the calls that matter.

## Answer in this order
- **Needs a person now:** a complaint, an urgent request, a promised call back, a failed booking
- **Booked:** who, when, for what. Check the calendar before saying a visit is booked: the transcript alone is not proof
- **Asked and left:** what the agent could not answer
- **Nothing to do**

Give name, time and one line for each. Quote a caller only when the wording matters. If a name or number is unclear in the transcript, say so.

## Then offer
- a reply or a task for each open item (`receptionist-crm`)
- a better answer in the knowledge base for questions the agent missed (`receptionist-voice-agent`)

Do not guess why someone called when the log does not say. Do not count revenue from calls unless the CRM holds the deal.
