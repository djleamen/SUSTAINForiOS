# 🌱 SUSTAIN: The Environmentally-Friendly AI 🌱
SUSTAIN app for iOS, built using Swift

<div align="center">
  <picture>
    <source srcset="images/SUSTAINForiOS_Logo_White.png" media="(prefers-color-scheme: dark)">
    <img src="images/SUSTAINForiOS_Logo_Black.png" alt="SUSTAIN logo">
  </picture>
</div>

## Overview
SUSTAIN is an environmentally-friendly, token-optimized AI wrapper designed to reduce compute costs and increase productivity. By filtering out irrelevant words and phrases from prompts, SUSTAIN aims to minimize the number of tokens sent to and received from the AI, saving energy and boosting performance.

Our mission is to deliver a sustainable, high-efficiency alternative to major large language models (LLMs) while maintaining powerful AI-driven results.🔋

---

## Why SUSTAIN?

### **Environmental Sustainability**
- Traditional AI systems expend significant energy processing large amounts of token data, much of which is redundant or irrelevant (e.g., greetings, fillers, politeness).
- SUSTAIN significantly reduces token usage, minimizing the carbon footprint of AI queries.
- By promoting shorter, optimized inputs and outputs, SUSTAIN contributes to a greener AI ecosystem.

### **Enhanced Productivity**
- Get results faster with condensed, actionable responses.
- Eliminate unnecessary verbose outputs by default, with the option to expand details when needed.

SUSTAIN is a powerful, straight-to-the-point professional AI assistant.

---

## Status

This app is an early prototype. It's a working chat interface, but **the token optimization, local math and eco-feedback described above aren't in it yet**. Those features are in the [desktop](https://github.com/djleamen/SUSTAIN) and [web](https://github.com/djleamen/SUSTAINWebApp) apps.

What it does today:

1. The SwiftUI app sends your message to a Cloudflare Worker.
2. The Worker adds the OpenAI API key, so the key never ships inside the app, and forwards the message to `gpt-3.5-turbo`.
3. The app shows the reply. Each message is sent on its own, without the earlier conversation.

## Run it

You need Xcode with the iOS 18.2 SDK or newer, Node.js, and a Cloudflare account.

1. Deploy the Worker:

   ```bash
   cd my-chatbot
   npm install
   npx wrangler secret put OPENAI_API_KEY
   npm run deploy
   ```

2. In `SUSTAINForiOS/ChatController.swift`, set `apiURL` to your Worker's address.
3. Open `SUSTAINForiOS.xcodeproj` in Xcode and run it.

| Path | What it is |
|---|---|
| `SUSTAINForiOS/` | The SwiftUI app |
| `my-chatbot/` | The Cloudflare Worker, with request checks |
| `src/index.ts` | An older, simpler copy of the Worker |

## Next steps

- [ ] Send messages through the SUSTAIN backend, for token optimization and local math
- [ ] Show token, power and CO₂ savings
- [ ] Send the earlier conversation with each message

---

## Contributing
To contribute:
1. Fork the repository.
2. Create a new branch for your feature or fix.
3. Submit a pull request.

---

## Contact
For questions or suggestions, feel free to reach out to us:
- **Project Team:**
   - Klein Cafa kleinlester.cafa@ontariotechu.net
   - Tomasz Puzio tomasz.puzio@ontariotechu.net
   - DJ Leamen dj.leamen@ontariotechu.net
   - Juliana Losada Prieto juliana.losadaprieto@ontariotechu.net

---

## Links

[GitHub (Desktop)](https://github.com/djleamen/SUSTAIN)

[GitHub (Web)](https://github.com/Tomasz0720/SUSTAINWebApp)

[GitHub iOS](https://github.com/cafakleinn/SUSTAINForiOS)

[GitHub Android](https://github.com/Tomasz0720/SUSTAINForAndroid)


Let’s build a more sustainable AI future together!

