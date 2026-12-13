# Cold Email Generator

A lightweight AI-powered utility for drafting personalized cold outreach emails using the Groq API.

## Features

- Generate three cold email templates from sender email, target company, product and preferred tone.
- Prompt the model to keep each draft under 150 words.
- Return generated text through a simple JSON API for integration with other applications.

## Stack

Node.js · Express · Groq API · dotenv · CORS

## Getting started

Requires Node.js 18+ and a Groq API key.

```bash
git clone https://github.com/Vinay0825/cold-email-generator.git
cd cold-email-generator
npm install
```

Create a local `.env` file containing `GROQ_API_KEY=your_api_key`. Never commit your real key.

```bash
node server.js
```

## API

`POST http://localhost:3000/generate`

```json
{
  "userEmail": "sender@example.com",
  "company": "Example Company",
  "product": "Inventory software",
  "tone": "Professional"
}
```

The response contains an `email` field with the generated drafts.

## How it works

Client request → Express endpoint → prompt construction → Groq chat completions API → generated email text.

The current implementation requests `llama-3.3-70b-versatile`; model availability depends on Groq. Request content is sent to Groq for inference. Review generated drafts before using them.

## Status

Personal prototype. It generates drafts rather than sending emails. Input validation, upstream error handling, authentication, rate limiting and automated tests are areas for future improvement. The current server logs model responses; avoid sending sensitive data.
