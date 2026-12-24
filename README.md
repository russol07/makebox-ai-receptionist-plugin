# AI Receptionist by MakeBox

Set up a receptionist that answers your phone, and run the CRM behind it from Claude.

**You can ask:**
- "Set up my receptionist. We are open 9 to 6 and book visits online."
- "Who called today, and what is left to do?"
- "Text Maria and offer her Friday at 10."

## What it does
- Creates and changes the voice AI agent, its hours, answers and booking
- Shows calls, summaries and transcripts
- Finds contacts, answers messages, books and moves visits, moves deals
- Builds follow-ups, campaigns, posts, ads and invoices, when your CRM plan includes them

## What the tools can change
Some tools **send** messages and emails to real people, **publish** posts, **start or stop** ads and automations, **create and update** CRM records, and **delete** them. Putting a phone number on the agent makes it answer real callers. The assistant is told to show each change and wait for your approval, and the server refuses a change that arrives without a confirmation. Taking payments, refunds, account credentials and deleting a whole CRM location are not available here.

## What you need
A MakeBox account with a CRM location and the AI chat connector. Both are paid and billed separately; calls, texts and phone numbers are charged by use. Current plans: https://receptionist.makebox.ai/

## Connect
1. Install the plugin. In Claude Code:
   ```
   /plugin install ai-receptionist-by-makebox --marketplace russol07/makebox-ai-receptionist-plugin
   ```
2. Claude app: Customize → Connectors → ai-receptionist → Connect. Claude Code: `/mcp` → ai-receptionist → Authenticate.
3. Sign in, pick your CRM and allow access.

Your account, connected CRMs and billing: https://receptionist.makebox.ai/start

## Your data
The connector reads the CRM location you choose, only when you ask. Your CRM key is stored encrypted and is never shown to the assistant. [Privacy](https://ai-crm.makebox.ai/account/ai-crm/privacy.html) · [Terms](https://ai-crm.makebox.ai/account/ai-crm/terms.html) · [Support](mailto:sales@makebox.ai)

MakeBox CRM runs on the HighLevel platform. MakeBox is independent and is not endorsed by HighLevel, Anthropic or OpenAI.
