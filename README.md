# Ask My Shop — a small AI Connect demo

**Live demo:** https://drjmoney.github.io/aiconnect-support-demo/
**Built by:** Jeremiah Adindu (Nigeria), Support Specialist applicant

A plain HTML/CSS/JavaScript page for a small fictional phone-accessories shop in
Arepo, Ogun State, with an AI chat popup powered by
[TensorPass AI Connect](https://tensorpass.app). The chat answers questions about
prices, delivery, returns and opening hours using only the shop information on the
page — and it runs on the visitor's own AI account through AI Wallet, so the shop
pays nothing per answer and holds no API key.

## Honest scope

I built this as a Support Specialist applicant testing the first-time-visitor
experience, following TensorPass's suggestion to build a small project with the
AI Connect SDK. It is deliberately simple: one static page, no framework, no build
step, no server, no MCP tools. The shop is fictional and the prices are examples.
What I wanted to prove is that I can install the SDK, explain it in plain English,
and spot where a new visitor might get stuck.

## How it works

The whole integration is two lines at the bottom of `index.html`:

```html
<script src="https://cdn.jsdelivr.net/npm/@tensorpass/aiconnect-elements@0.1/dist/aiconnect-elements.js" defer></script>
<aiconnect-chat variant="popup" system="You are the support assistant for ArepoPhones…"></aiconnect-chat>
```

- `@tensorpass/aiconnect-elements` is the Web Components package: one script defines
  `<aiconnect-chat>` and `<aiconnect-search>` for sites without React.
- `variant="popup"` gives a floating chat button that opens a popup.
- `system` holds the instructions the visitor's model gets before the first question.
  Because this demo has no MCP server, the shop facts (products, prices, delivery,
  returns, hours) are written into the system prompt, with an instruction to answer
  only from those facts and to say "I don't know" otherwise. On a real shop site,
  those facts would come from the site's own tools over MCP instead.
- `heading`, `intro`, `placeholder` and `suggestions` set the chat's greeting and
  starter questions.
- No developer account or API key is needed for this path. When a visitor opens the
  chat, AI Connect connects to AI Wallet (browser extension or TensorPass app),
  the visitor approves the site once, and answers run on the visitor's own
  ChatGPT / Claude / Gemini / Grok / OpenRouter account. A free ChatGPT or Muse
  account works.

Docs: https://tensorpass.app/docs · Web Components:
https://tensorpass.app/docs/modules/web-components · SDK repo:
https://github.com/tensorpass/aiconnect

## Run it locally

AI Wallet serves pages on HTTPS and on `http://localhost`, so serve the folder
rather than opening the file directly:

```bash
cd tensorpass-demo
python3 -m http.server 8000
# then open http://localhost:8000
```

Install AI Wallet (Chrome/Edge/Brave/Opera from the Chrome Web Store, or Firefox
Add-ons; on a phone, the TensorPass app), connect a free AI account, open the
page, tap the chat button, approve the site, and ask a question.

## Host it on GitHub Pages

1. Create a new **public** repository on GitHub, e.g. `aiconnect-support-demo`.
   Leave it empty (no README, no .gitignore) so uploading is clean.
2. Upload `index.html` and this `README.md` to the repository root
   (GitHub → your repo → **Add file → Upload files**, drag both files in, commit).
3. Go to **Settings → Pages**. Under "Build and deployment", choose
   **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. Wait a minute, then open the Pages link GitHub shows
   (`https://<your-username>.github.io/aiconnect-support-demo/`).
5. Paste that live link at the top of this README and commit again.

## Screenshots

<!-- TODO after testing: add 2–3 screenshots here, e.g.
![Chat button on the shop page](screenshots/chat-button.png)
![Connect flow in AI Wallet](screenshots/connect-flow.png)
![First answer about delivery](screenshots/first-answer.png)
-->

_Screenshots to be added after end-to-end testing._

## Support notes (first-time-visitor experience)

<!-- TODO: replace these prompts with real observations after testing.
     This section is the point of the demo: what a new visitor hits,
     and how I would explain it to a customer. -->

- **The connect flow, step by step:** _What did it ask me to do? Where did I hesitate?_
- **Visitor without AI Wallet:** _What do they see? Is the next step obvious on phone and desktop?_
- **Answer quality:** _Did it answer only from the shop facts? Any invented prices or policies?_
- **Explaining it to a shop owner:** _My two-sentence plain-English version._
- **One improvement I would suggest:** _The friction point, and how I would fix or document it._

## About me

I'm Jeremiah Adindu, based in Arepo, Ogun State, Nigeria. I've worked in IT
support and operations since 2022, currently as Software Manager at Quints
Marketing Solutions in Lagos, where I manage company software and IT operations,
troubleshoot technical issues, and support and train staff. Before that I was a
Web Designer/Developer at Greenmouse Technologies. My skills include HTML, CSS,
JavaScript, Python, Figma and Canva. I'm pursuing a BSc in Software Engineering
at Babcock University (in progress).

- Email: jerryadindu13@gmail.com
- LinkedIn: https://www.linkedin.com/in/jerry-adindu-713903322
- GitHub: https://github.com/DrJmoney
