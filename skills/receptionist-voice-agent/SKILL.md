---
name: receptionist-voice-agent
description: Create, test or change the AI receptionist that answers phone calls. Use for its greeting, instructions, working hours, languages, knowledge base, booking, call transfer or phone number.
---

**No tools of the `ai-receptionist` server?** The person is not signed in. Say so in your first reply and give the step: Claude app: Customize → Connectors → ai-receptionist → Connect; Claude Code: `/mcp` → ai-receptionist → Authenticate; Codex: Settings → Plugins → MCPs → ai-receptionist → Authenticate. Then help with what needs no tools, and say that nothing in the CRM was read or changed.

## 1. Look before building
Read `ghl_voice_ai_get_listagents_157181ac`, the calendars (`ghl_calendars_get_getcalendars_8039c35a`), the phone numbers (`ghl_phone_system_get_listactivenumbers_0cc156fd`) and the knowledge bases (`ghl_knowledge_base_get_getallknowledgebasesforalocati_8870db0c`). If an agent already exists, ask whether to change it or add another.

## 2. Ask only for what is missing
- business name, what it does, address and area served
- services, with prices only if callers may hear them
- opening hours and time zone
- what a caller can book, and in which calendar
- when a person must take the call, and on which number
- questions callers ask most, with the true answers
- languages

Never invent a price, an hour, a policy or a guarantee. A missing answer becomes "I'll take a message and someone will call you back".

## 3. Draft and show
Write the greeting (one or two sentences) and the instructions: who the agent is, what it can do, what to collect (name, number, reason, preferred time), when to transfer, what it must not promise. The agent says it is an AI assistant when asked. Emergencies: tell the caller to hang up and dial the local emergency number.

Show the full draft and wait for approval.

## 4. Create
`ghl_voice_ai_post_createagent_998be5d3`. Limits: name up to 40 characters, call length 180 to 900 seconds, languages `en-US`, `es`, `fr`, `de`, `it`, `pt-BR`, `nl-NL` or `multi`. Leave `inboundNumber` empty until the test is done: with a number set, real callers reach the agent.

Then add what it needs with `ghl_voice_ai_post_createagentaction_6b7fd87f`, one action at a time: booking, call transfer, saving details to contact fields, starting a workflow, text message, knowledge base. Read each one back.

## 5. Knowledge base
Create it with `ghl_knowledge_base_post_createanewknowledgebasemax15k_e3f48b29`, add questions and answers with `ghl_knowledge_base_post_createanewfaqinsideknowledgeb_e1907e0e`, or read the person's own website. Show what the crawl found before training on it: old prices on a site become wrong answers on a call.

## 6. Phone number
A number is bought in the CRM, not here: Settings → Phone System at https://portal.makebox.ai/. Or the person forwards calls from their current number with their phone company.

## 7. Test, then go live
Ask the person to test the agent in the CRM under AI Agents → Voice AI, with a booking, an unknown question and a request for a human. Fix what failed. Only after they say it is ready, set `inboundNumber` with `ghl_voice_ai_patch_patchagent_2dff8d91`: warn first that from this moment real callers talk to the agent and calls are charged by use.

Recording or AI-answering rules differ by state and country. Tell the person to check the notice they must give callers; do not give legal advice.
