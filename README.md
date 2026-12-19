# ElevenLabs agent avatar starter

Add a talking avatar to an ElevenLabs agent in the browser: a realistic face that moves its lips with your ElevenLabs Agents voice, including cloned voices, made with [MeshLite](https://meshlite.io).

- **What it is:** one small Node.js server (no dependencies) and one web page. The page shows a MeshLite avatar. Your visitor talks to it with the microphone, and it answers with an ElevenLabs voice.
- **Where the face runs:** in the visitor's own browser. No video server and no GPU on your side.
- **Where ElevenLabs is connected:** in the MeshLite Console, with your own ElevenLabs key. You write no ElevenLabs code. MeshLite creates the agent in your ElevenLabs account from the avatar's personality, language and voice. Your key stays in the MeshLite vault and never reaches a browser; for each conversation, the browser gets a short single-use pass and talks directly to ElevenLabs.
- **What it costs:** the MeshLite Free plan needs no card; ElevenLabs bills you separately for the conversation, on your own account.

```mermaid
flowchart LR
  P[Your page<br/>public/] -- POST /api/meshlite-session --> S[Your server<br/>server.js]
  S -- secret key --> M[MeshLite API]
  M -- session token, 2 min --> S --> P
  P -- MeshLite.mount --> F[Avatar in the browser]
  F <-- voice --> E[ElevenLabs Agents<br/>your key, connected in the Console]
```

## Run it (about 5 minutes)

You need Node.js 18 or later, an ElevenLabs account and a free MeshLite account: [sign up](https://console.meshlite.io/console?plan=free#signup) (no card).

1. **Create a test project.** In the [Console](https://console.meshlite.io/console), open **Projects**, click **New project** and enter `http://localhost:3000`. It shows as a **Test site**. In the project, open **For developers** > **API keys** > **Create a key**: create a test publishable key (`ml_pk_test_...`) and a test secret key (`ml_sk_test_...`). Under **Identifiers**, copy the avatar identifier (`av-...`).
2. **Create a restricted ElevenLabs key.** In ElevenLabs, create an API key only for MeshLite, with the permissions **Agents: write** and **Voices: read**. Set a credit limit on the key, so your cost stays bounded.
3. **Connect ElevenLabs.** In the Console, open **Services**, click **Connect** next to **ElevenLabs Agents** and paste the key. In **Library**, under the brains, tick **ElevenLabs Agents**. Then choose **ElevenLabs Agents** as your avatar's **Brain** and pick the voice (your cloned voices are in the list).
4. **Add your keys.** Clone or download this repository, open a terminal in its folder, then:
   ```sh
   cp .env.example .env        # Windows: copy .env.example .env
   ```
   Open `.env` and paste your MeshLite keys and the avatar identifier. Never commit `.env`. The ElevenLabs key does not go here: it stays in the Console.
5. **Start it.**
   ```sh
   npm install
   npm start
   ```
   Open http://localhost:3000, click **Talk to the avatar** and allow the microphone.

The avatar's personality (what it knows and how it speaks) is in the Console: **Library** > **Personalities**. If you already built an agent in ElevenLabs, copy its instructions into the personality: MeshLite creates its own agent in your account.

## Files

| File | What it does |
|---|---|
| `server.js` | Serves the page. `POST /api/meshlite-session` asks MeshLite for a session token with your secret key and returns `{ sessionToken }`. `GET /api/config` gives the page the publishable key and avatar ID. `GET /api/health` lists missing settings. |
| `public/index.html` | The page. Loads the MeshLite SDK from `console.meshlite.io` with a pinned version (1.11.77). |
| `public/app.js` | Calls `MeshLite.mount(...)`, starts the conversation from a click, shows status and session events. |
| `.env.example` | The settings to copy into `.env`. |
| `test/server.test.mjs` | Tests for the server. They never call MeshLite or ElevenLabs. |

The session route is public: before you go live, rate-limit it (the server has a simple limit of 10 tokens per visitor IP address per minute) or put it behind your own sign-in. Each conversation counts toward your plan's simultaneous conversations.

## What was tested

- `npm install`, `npm run check` (syntax) and `npm test` (7 tests) pass on Node.js 22.
- With no keys, `GET /api/health` lists the missing settings, and `POST /api/meshlite-session` returns `CONFIG_MISSING`.
- On December 19, 2026, with real test keys in Chrome on macOS: the server got a session token, the face loaded (`ready`), and two spoken questions got spoken answers with captions and lip sync (`user-turn`, `response-start`, `response-complete`). The voice was the one set for that avatar in the Console; this run did not switch it to ElevenLabs.

## If something does not work

| Message | What to do |
|---|---|
| `CONFIG_MISSING` | Fill in `.env`, then restart `npm start`. |
| `ORIGIN_MISMATCH` | Open the page at the address in `MESHLITE_ORIGIN` (port included). |
| `ORIGIN_NOT_ALLOWED` | `MESHLITE_ORIGIN` is not the address of a project in your keys' environment. Check the port. |
| `ENVIRONMENT_MISMATCH` | Use two test keys, or two live keys. Do not mix them. |
| `KEY_INVALID` | The MeshLite key is wrong or revoked. Create a new one in **For developers**. |
| `AVATAR_NOT_ALLOWED` | The avatar ID is wrong or not on your plan. Copy it again from **For developers** > **Identifiers**. |
| "The avatar did not load" (after 30 s) | Set `MESHLITE_AVATAR` in `.env` to an identifier from **For developers** > **Identifiers**, then restart. |
| The Console refuses the ElevenLabs key | Check the two permissions (Agents: write, Voices: read) and that the key is not expired. |
| No voice in the list | Your ElevenLabs account has no usable voice. Add one in ElevenLabs, then reload the Console tab. |
| The avatar uses another voice | Check that **Services** shows ElevenLabs Agents as Connected, and that it is the avatar's **Brain**. |
| `TOKEN_EXPIRED` in the events, then the talk goes on | Normal after the page sat open: tokens last 2 minutes and the SDK asks your server for a new one by itself. |
| `CONCURRENCY_LIMIT` | All your plan's simultaneous conversations are in use. |

## Good to know

- One conversation lasts up to 30 minutes.
- ElevenLabs keeps the conversation transcripts in your own ElevenLabs account. MeshLite does not record them.
- The language on screen follows the agent. Conversation languages in this SDK: English (`en`), French (`fr`) and Mandarin Chinese (`zh-CN`). Change `LANGUAGE` in `server.js`.
- To stop: remove the key in **Services**. Visitors can then no longer talk with ElevenLabs.
- **No server at all?** In the Console, a project gives a code to paste into any page, with no keys.

## Going live

Keep the credit limit on the ElevenLabs key. In **Projects**, create a project with your `https://` address, create live keys, and put them and the new `MESHLITE_ORIGIN` in your server's environment. No code change is needed. The Free plan goes live on one site with the MeshLite watermark; paid plans remove it. See [plans and prices](https://meshlite.io/ai-avatar-pricing).

## Links

- [ElevenLabs Agents avatar](https://meshlite.io/elevenlabs-avatar) · [Step-by-step ElevenLabs guide](https://meshlite.io/docs#elevenlabs)
- [Developer docs](https://meshlite.io/docs) · [Guide for AI coding agents](https://meshlite.io/llms.txt)
- [Console](https://console.meshlite.io/console) · [Pricing](https://meshlite.io/ai-avatar-pricing)

## License

MIT. See [LICENSE](LICENSE).

ElevenLabs is a trademark of its owner. This project is not affiliated with ElevenLabs.
