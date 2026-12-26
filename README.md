# n8n AI Chatbot

A basic conversational chatbot built as an n8n workflow, using a Groq-hosted LLM with session memory.

## Workflow

Chat Trigger → AI Agent, with:

- **Model:** Groq Chat Model (`openai/gpt-oss-20b`)
- **Memory:** Simple Memory (keeps recent messages in the session)

![Chatbot output](automation%20screenshot.png)

## How to run

1. Install and start n8n (self-hosted).
2. Create a new workflow, then **⋯ → Import from file** and select `workflow.json`.
3. Get an API key from [Groq](https://console.groq.com/keys) and add it as a credential in the Groq Chat Model node.
4. Click **Open chat** and send a message.
