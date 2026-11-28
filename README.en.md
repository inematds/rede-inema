# 🤝 INEMA Network — your company cited the right way

[![INEMA Network](guia/assets/banner-en.jpg)](https://inematds.github.io/rede-inema/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

Do you already use AI at work and want Google and the AIs to know it? The INEMA Network is the partners page of [inema.club](https://inema.club/parceiros/): invited community members get a page with their own story, a real AI case and a link to their website. It is a citation done in a way Google's rules accept: on merit, with no payment and no link exchange. This project shows how the Network will work and provides the invitation text, the risk list, the page template and the website checker, so that any community can do the same.

## 📖 Guide

Full guide (what it is, the 4 rules, how we are going to implement it): **https://inematds.github.io/rede-inema/guia/en/**

## To get started, paste this request into your AI

Open Claude Code or Codex in a folder of your own and paste:

```text
Read the repository https://github.com/inematds/rede-inema (the README and the modelos and verificador folders). Then ask me whether I want to (a) join a partner network like the INEMA Network or (b) set up a network like this in my community or on my website. For (a): look at my website, tell me whether it has its own address, which of the three proofs of ownership is easiest for me and how to tell my AI case with evidence. For (b): tell me, in plain language, which steps and rules I need, which risks on the list apply to me, and adapt the invitation text to my community's name. Do not install, publish or change anything before I say yes. Once I say yes: run the checker's test and check my website with it.
```

## The 4 rules

1. **You get in on merit, never by paying.** If there is ever a payment or something given in return, the link goes out with `rel="sponsored"`.
2. **Each page tells a unique story**, with a real case and evidence.
3. **The website is proven and checked again** from time to time.
4. **A link back is never a condition.**

Basis: [Google's spam policies](https://developers.google.com/search/docs/essentials/spam-policies#link-spam) and [how to mark paid links](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links) (checked on 27/11/2026).

## Schedule

- **December 2026:** test phase, with the first partners invited one by one.
- **January 2027:** the Network gains features for partners.

The [inema.club/parceiros](https://inema.club/parceiros/) page is already live in Portuguese, English and Spanish, kept out of Google until the first partner joins.

---

## Technical setup

There is nothing to install. The checker is a single file with no dependencies: it needs **Node 18 or newer**.

| Folder / file | What it is |
|---|---|
| `modelos/convite.md` (in Portuguese) | invitation text, with the form and the three proofs of ownership |
| `modelos/riscos.md` | the risks and what holds each one back, with the Google rule alongside |
| `modelos/pagina-do-parceiro.md` | what each partner's page and the list page look like, with the JSON-LD |
| `verificador/verifica-parceiro.mjs` | the proof-of-ownership checker |
| `verificador/teste.mjs` | 8 simulated cases, no internet |
| `guia/` | the guide page (PT, `en/`, `es/`) |

### The checker

```bash
# a new candidate
node verificador/verifica-parceiro.mjs fulano-contabil https://fulanocontabil.com.br/

# all partners in a list: [{"slug":"...","site":"https://..."}]
node verificador/verifica-parceiro.mjs --lista parceiros.json

# another community: changes the name of the file, the DNS record and the meta tag
node verificador/verifica-parceiro.mjs --marca minha-rede-parceiro fulano https://fulano.com/
```

It passes when the website is on its own domain and has **one** of these proofs (with the default brand `inema-parceiro`):

1. file `https://site/inema-parceiro.txt`, plain text, containing only the slug;
2. DNS TXT record `inema-parceiro=<slug>` on the domain (with or without `www`);
3. `<meta name="inema-parceiro" content="<slug>">` inside the `<head>` of the home page.

It rejects free hosting subdomains (netlify.app, github.io, vercel.app, wordpress.com, wixsite.com, blogspot, Google Sites and others, 23 in total). A home page returning 403/503 (anti-bot) becomes a warning, not a failure, if another proof passes. Exit code: `0` all ok, `1` at least one failed, `2` wrong usage.

### Test

```bash
node verificador/teste.mjs
```

The 8 cases: website behind anti-bot with the correct file (ok, with warning); free address with proof (fail); website that returns 200 for any address (fail); meta tag in the head (ok); meta tag outside the head (fail); DNS record (ok); social media profile or Linktree (fail); invalid slug (fail). Run on 27/11/2026: 8 out of 8.

## The process, start to finish

| # | Step | Who does it | How |
|---|---|---|---|
| 1 | Invitation on merit, with the slug already chosen | 🧠 the inviter | `modelos/convite.md` |
| 2 | Form + real case with evidence | 🧠 the partner | replies to the invitation |
| 3 | Proof of ownership on the website | 🧠 the partner | file, DNS or meta tag |
| 4 | Verification | ⚙️ checker + 🧠 human eye | `node verificador/verifica-parceiro.mjs <slug> <site>`; manually check company name, industry, content |
| 5 | Unique text (and EN/ES translation, if any) | 🧠 the inviter | `modelos/pagina-do-parceiro.md` |
| 6 | Written approval of the final text | 🧠 the partner | counts as authorization to use name, photo and case |
| 7 | Page goes live | ⚙️ website publishing | hub with `noindex` until the first partner |
| 8 | Periodic rechecks | ⚙️ checker (ideally: monthly timer) + 🧠 human eye | `node verificador/verifica-parceiro.mjs --lista parceiros.json`; whoever fails is notified and, if not fixed, is removed |

---

Made by [INEMA.CLUB](https://inema.club) · free, right on the web.
