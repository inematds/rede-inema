# 🤝 INEMA Network — your company mentioned the right way

[![INEMA Network](guia/assets/banner-en.jpg)](https://inematds.github.io/rede-inema/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

Do you already use AI at work and want Google and the AIs to know about it? The INEMA Network is the partner page of [inema.club](https://inema.club/parceiros/): community members apply through INEMA.PRO and, once approved on the merit of their case, get a page with their own story, a real AI case and the link to their site. It is a mention made in a way Google's rules accept: on merit, with no payment and no link exchange. This project shows how the Network will work and provides the invitation text, the list of risks, the page template and the site checker, so that any community can do the same.

## 📖 Guide

Full guide (what it is, the 4 rules, how we are going to implement it): **https://inematds.github.io/rede-inema/guia/en/**

## To get started, paste this request into your AI

Open Claude Code or Codex in a folder of yours and paste:

```text
Read the repository https://github.com/inematds/rede-inema (the README and the modelos and verificador folders). Then ask me whether I want (a) to join a partner network like the INEMA Network or (b) to set up a network like this in my community or on my website. For (a): look at my site, tell me whether it has its own address, which of the three proofs of ownership is easiest for me and how to tell my AI case with evidence. For (b): tell me, in plain language, which steps and rules I need, which risks on the list apply to me, and adapt the invitation text to my community's name. Do not install, publish or change anything before I say yes. Once I say yes: run the checker's test and check my site with it.
```

## The 4 rules

1. **You get in on merit, never by paying.** If there is ever a payment or something given in return, the link goes out with `rel="sponsored"`.
2. **Each page tells a unique story**, with a real case and evidence.
3. **The site is proven and checked again** from time to time.
4. **A link back is never a condition.**

Basis: [Google's spam policies](https://developers.google.com/search/docs/essentials/spam-policies#link-spam) and [how to mark paid links](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links) (checked on 27/11/2026).

## How much it costs

The guide, the kit and the page on the Network are free: nobody pays to join. To apply, you need to be an INEMA member and already have a site with its own domain. To use the ready-made request, you need Claude Code or Codex. Check the prices on the official sites. The kit doesn't charge for use.

- **🧠 AI:** Reads the kit, looks at your site, helps tell your case and adapts the invitation to your community. This uses up the limit of the AI plan you're on.
- **⚙️ Software, no AI:** The checker looks for the proof on the site and rejects free addresses. The test runs 8 simulated cases, with no internet. Both use Node and don't use any AI.

## What’s in the kit

This kit helps you set up a merit-based partner network in your community, with a ready-made invitation, mapped-out risks and a check that each site really belongs to the partner. Here’s what you get:

**The main pieces**

- **[Invitation text (in Portuguese)](modelos/convite.md)**: gives you the ready-made message to invite a partner, with the details to ask for and the three ways to prove the site is theirs.
- **[List of risks (in Portuguese)](modelos/riscos.md)**: shows what can go wrong, such as a paid link, someone else's site or a made-up result, and the safeguard for each case.
- **[Partner page template (in Portuguese)](modelos/pagina-do-parceiro.md)**: explains what each partner's page and the network list should include, with an example of the data that search engines read.
- **[Site checker](verificador/verifica-parceiro.mjs)**: looks for the proof of ownership on the site, rejects free addresses and social media profiles, and tells you whether it passed or what failed.

**What comes with it**

- **[Full list check](verificador/verifica-parceiro.mjs)**: checks all the partners on the list you put together at once and accepts your community's name in the proof.
- **[Checker test](verificador/teste.mjs)**: runs 8 simulated cases, with no internet, and shows in which of them the checker got it right.

## At INEMA, the process is automatic

At INEMA, members whose registration is up to date apply through the Rede (Network) menu of INEMA.PRO. An agent runs every hour: it checks the registration, the site and the proof of ownership, assesses the case on its merit, replies with the reason and how to improve when it declines, writes the page text and, after the member approves the text, publishes it. Being a member only gives you the right to apply; the page stays on merit and is not removed just because the subscription has ended.

## Schedule

- **December 2026:** test phase, with the first applications through the Rede menu of INEMA.PRO, assessed one by one.
- **January 2027:** the Network gains features for partners.

The page [inema.club/parceiros](https://inema.club/parceiros/) is already live in Portuguese, English and Spanish, kept out of Google until the first partner joins.

---

## Technical setup

There is nothing to install. The checker is a single file with no dependencies: it needs **Node 18 or newer**.

| Folder / file | What it is |
|---|---|
| `modelos/convite.md` (the modelos folder is in Portuguese) | invitation text, with the form and the three proofs of ownership |
| `modelos/riscos.md` | the risks and what keeps each one in check, with the Google rule alongside |
| `modelos/pagina-do-parceiro.md` | what each partner's page and the list page look like, with the JSON-LD |
| `verificador/verifica-parceiro.mjs` | the proof-of-ownership checker |
| `verificador/teste.mjs` | 8 simulated cases, no internet |
| `guia/` | the guide page (PT, `en/`, `es/`) |

### The checker

```bash
# a new candidate
node verificador/verifica-parceiro.mjs fulano-contabil https://fulanocontabil.com.br/

# all the partners in a list: [{"slug":"...","site":"https://..."}]
node verificador/verifica-parceiro.mjs --lista parceiros.json

# another community: changes the name of the file, the DNS record and the meta tag
node verificador/verifica-parceiro.mjs --marca minha-rede-parceiro fulano https://fulano.com/
```

It passes when the site is on its own domain and has **one** of these proofs (with the default brand `inema-parceiro`):

1. a file `https://site/inema-parceiro.txt`, plain text, containing only the slug;
2. a DNS TXT record `inema-parceiro=<slug>` on the domain (with or without `www`);
3. `<meta name="inema-parceiro" content="<slug>">` inside the `<head>` of the home page.

It rejects free hosting subdomains (netlify.app, github.io, vercel.app, wordpress.com, wixsite.com, blogspot, Google Sites and others, 23 in total). A home page returning 403/503 (anti-bot) becomes a warning, not a failure, if another proof passes. Exit code: `0` all ok, `1` some failed, `2` wrong usage.

### Test

```bash
node verificador/teste.mjs
```

The 8 cases: site behind anti-bot with the correct file (ok, with a warning); free address with proof (fails); site that answers 200 to any address (fails); meta tag in the head (ok); meta tag outside the head (fails); DNS record (ok); social network profile or Linktree (fails); invalid slug (fails). Run on 27/11/2026: 8 out of 8.

## The process, start to finish

| # | Step | Who does it | How |
|---|---|---|---|
| 1 | Application through the Rede menu of INEMA.PRO (at INEMA) or invitation (another community: `modelos/convite.md`) | 🧠 the member | the code (slug) is issued right away |
| 2 | Form + real case with evidence | 🧠 the partner | in the application itself |
| 3 | Proof of ownership on the site | 🧠 the partner | file, DNS or meta tag |
| 4 | Verification | ⚙️ checker + 🧠 human eye | `node verificador/verifica-parceiro.mjs <slug> <site>`; check the company name, industry and content by hand |
| 5 | Merit assessment + unique text | 🤖 agent (at INEMA) or 🧠 whoever looks after the community | `modelos/pagina-do-parceiro.md` |
| 6 | Written approval of the final text | 🧠 the partner | counts as authorization to use name, photo and case |
| 7 | Page goes live | ⚙️ site publishing | hub with `noindex` until the first partner |
| 8 | Periodic rechecking | ⚙️ checker (ideally: monthly timer) + 🧠 human eye | `node verificador/verifica-parceiro.mjs --lista parceiros.json`; whoever fails is notified and, if not fixed, is removed |

---

Made by [INEMA.CLUB](https://inema.club) · free, right on the web.
