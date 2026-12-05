<div align="center">

# Chat URL

**Ask questions about any website, and get answers from its own content.**

Put a site's address after the app's URL and a chatbot reads the page, then answers what you ask about it. Built with Next.js and Upstash's RAG chat.

![Next.js](https://img.shields.io/badge/Next.js-14-1a1b26?style=for-the-badge&logo=nextdotjs&logoColor=c0caf5&labelColor=292e42) ![Upstash](https://img.shields.io/badge/Upstash-RAG_chat-1a1b26?style=for-the-badge&logo=upstash&logoColor=9ece6a&labelColor=292e42) ![Redis](https://img.shields.io/badge/Redis-sessions-1a1b26?style=for-the-badge&logo=redis&logoColor=f7768e&labelColor=292e42) ![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-1a1b26?style=for-the-badge&logo=tailwindcss&logoColor=7dcfff&labelColor=292e42)

[**Live demo**](https://chat-url.vercel.app) &nbsp;·&nbsp; [**Features**](#features) &nbsp;·&nbsp; [**Getting started**](#getting-started) &nbsp;·&nbsp; [**Development**](#development)

</div>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Features</h3>
<p align="center">Any page becomes something you can talk to.</p>

<table>
  <tr>
    <td width="33%" align="center" valign="top"><b>Chat with a site</b><br><sub>Ask about the content and details of any website, in plain words.</sub></td>
    <td width="33%" align="center" valign="top"><b>URL as the session</b><br><sub>The address you open is the conversation: a new site, a new chat.</sub></td>
    <td width="33%" align="center" valign="top"><b>Streaming answers</b><br><sub>Replies arrive as they're written, in a clean Tailwind interface.</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Getting started</h3>
<p align="center">Run it locally with your own Upstash databases.</p>

> [!NOTE]
> Needs Node 18+ and free Upstash Redis and Vector databases (and a QStash token) in <code>.env</code>.

```sh
git clone https://github.com/sami999khan999/chat-url.git
cd chat-url
npm install
npm run dev            # then open http://localhost:3000/https://example.com
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Configuration</h3>
<p align="center">Everything it reads from <code>.env</code>.</p>

```sh
UPSTASH_REDIS_REST_URL=…       # chat history and sessions
UPSTASH_REDIS_REST_TOKEN=…
UPSTASH_VECTOR_REST_URL=…      # the site's content, embedded
UPSTASH_VECTOR_REST_TOKEN=…
QSTASH_TOKEN=…
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Development</h3>
<p align="center">The commands, and where things are.</p>

```sh
npm run dev      # dev server
npm run build    # production build
npm run start    # serve the production build
npm run lint     # ESLint
```

```
src/app/[...url]/    the chat page for whichever URL follows the app's
src/app/api/         the streaming chat endpoint
src/lib/             the RAG chat and Redis clients
src/middleware.ts    the session cookie
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Chat URL</h3>
<p align="center"><a href="#chat-url">Back to top</a> &nbsp;·&nbsp; <a href="https://chat-url.vercel.app">Live demo</a> &nbsp;·&nbsp; <a href="https://github.com/sami999khan999/chat-url/issues">Report an issue</a></p>
<p align="center"><sub>Made by <a href="https://github.com/sami999khan999">sami999khan999</a></sub></p>
