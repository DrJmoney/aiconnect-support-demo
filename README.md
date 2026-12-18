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

## Hosting

Hosted on GitHub Pages from this repository (branch `main`, root folder):
https://drjmoney.github.io/aiconnect-support-demo/

## Support notes (first-time-visitor experience)

Tested end to end on the live page on 18 December 2026.

- **The connect flow, step by step:** It felt smooth and fast. I opened the
  chat, connected through AI Wallet, and was asking questions straight away —
  no long setup and no point where I got stuck.
- **Answer quality:** Responses came back in less than 2 seconds, and they were
  honest answers that stayed true to the shop facts on the page — prices,
  delivery and policies as written, nothing invented.
- **Visitor without AI Wallet:** The chat panel explains the next step clearly:
  add AI Wallet to Chrome and connect your own AI account, or sign in with
  OpenRouter. The suggested questions also help a first-time visitor know what
  to ask.
- **Explaining it to a shop owner:** "Your customers can ask your website
  questions and get instant answers from your own shop information. It runs on
  each visitor's own AI account, so you pay nothing per answer and need no
  API key."
- **One improvement I would suggest:** Make it even clearer, before the connect
  step, that a free AI account is enough — a first-time visitor may assume they
  need a paid plan.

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
