---
name: receptionist-crm
description: Work with people in the CRM. Use to find or update a contact, read or answer a message, check free times, book or move a visit, add a note or task, or move a deal.
---

**No tools of the `ai-receptionist` server?** The person is not signed in. Say so in your first reply and give the step: Claude app: Customize → Connectors → ai-receptionist → Connect; Claude Code: `/mcp` → ai-receptionist → Authenticate; Codex: Settings → Plugins → MCPs → ai-receptionist → Authenticate. Then help with what needs no tools, and say that nothing in the CRM was read or changed.

## Contacts
Search first with `ghl_contacts_post_searchcontacts_421bca85` by phone, email or name. Several matches: show them and ask. Create a new contact only when nothing matches, so there are no duplicates.

## Messages
Read the conversation before answering. Show the exact text, the channel (text, email or other) and the person it goes to, then wait for a yes. `ghl_conversations_post_sendanewmessage_87590caf` reaches a real customer at once and cannot be taken back. Do not message someone who asked not to be contacted.

## Visits
1. Take the calendar and its time zone.
2. Read `ghl_calendars_get_getfreeslots_b6bc53e2` for the requested days. Offer only times it returned.
3. Stop and show what you found: the person with their phone number, service, calendar, date, time with time zone, and the exact text if a message goes with it. Ask "Book it?" and end your reply there. Do this even when the request already named the person and the time: the CRM may hold another Maria, and the person has not seen your match yet.
4. After the yes, book or move, then read the visit back. Ask whether the customer should get a message; do not assume one was sent.

## Notes, tasks and deals
Notes hold facts from the call or message, not guesses. A task has an owner and a date. For a deal name the pipeline and stage before and after the move.

## Many at once
For more than one record show the list and the count first. Work in small groups, stop on the first unexpected error and report exactly which records changed.

If the CRM plan does not include an area, the tool says so. Pass on that answer and the link to the account page.
