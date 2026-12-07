# 🛡️ ADIN Link Shield

Paste a suspicious link and see, in simple words, whether it looks like **phishing** — and exactly why.

![ADIN Link Shield catching a fake PayPal link](screenshot.png)

## What it does

Someone sends you a link. Your stomach says "hmm…". Link Shield reads the link like a detective and gives you:

- A clear verdict — **Looks safe** / **Be careful** / **Looks like phishing** — with a risk score out of 100.
- The real destination, big and clear: *"You would really go to: `secure-login.xyz`"* — because only the end part of an address decides who owns the page.
- Every warning sign explained in kid-simple words, ranked by severity.

**Private by design:** the check runs 100% on your device. The link is never sent anywhere, never stored, and the page works fully offline.

## How to use

Open `index.html` in any browser (double-click it, or host it anywhere static). Paste a link, or tap one of the built-in examples to see it work instantly. That's it — no install, no account, no network.

## What it checks

- **The @ trick** — `https://paypal.com@evil.com/` really goes to `evil.com`; everything before the `@` is a costume.
- **Brand hiding in the subdomain** — `paypal.com.secure-login.xyz` is owned by `secure-login.xyz`, not PayPal.
- **Lookalike letters** — `paypa1.com`, `rnicrosoft.com`, `g00gle`-style swaps (`1`→`l`, `0`→`o`, `rn`→`m`, `vv`→`w`…).
- **Misspelled brands** — near-miss domains like `payapl.com` (Damerau–Levenshtein distance against a built-in brand list: PayPal, Google, Microsoft, Apple, Amazon, banks, crypto exchanges, social apps…).
- **Brand glued into a fake domain** — `secure-paypal-verify.xyz`.
- **Punycode / unicode tricks** — `xn--…` domains that hide foreign lookalike letters.
- **IP-address hosts** — `http://185.220.101.4/login` instead of a name.
- **Link shorteners** — `bit.ly`, `tinyurl.com`, … where the destination is a sealed envelope.
- **Scam-prone endings** — cheap TLDs like `.xyz`, `.top`, `.click`, `.zip` that show up again and again in phishing.
- **Subdomain chains** that push the real destination off a phone screen.
- **`http` without the s**, unusual ports, pressure words (`verify`, `suspended`, `unlock`…), very long links, random-looking path codes, messy digit/dash-stuffed domains, and hidden redirect parameters.
- **Dangerous schemes** — `javascript:`, `data:`, `file:` links that can run code.

It also recognizes the **real** domains of the brands it knows, so `https://www.paypal.com/signin` correctly comes back clean.

## Tested

Headless-Chrome smoke tests (16 cases, zero console errors), including:

| Link | Verdict |
|---|---|
| `https://www.paypal.com/signin` | ✅ Looks safe (0) |
| `https://github.com/soawarden-droid` | ✅ Looks safe (0) |
| `https://bit.ly/3xYzAbc` | ⚠️ Be careful (28) |
| `https://paypal.com.secure-login.xyz/verify` | 🚨 Phishing (86) |
| `http://paypa1.com/login` | 🚨 Phishing (74) |
| `https://paypal.com@evil-login.top/verify-account` | 🚨 Phishing (100) |
| `https://rnicrosoft.com/login` | 🚨 Phishing (56) |
| `https://payapl.com/verify` | 🚨 Phishing (51) |
| `http://185.220.101.4/paypal/login` | 🚨 Phishing (59) |
| `https://xn--pypal-4ve.com/login` | 🚨 Phishing (54) |

## Honest limits

Link Shield is a **helper, not a guarantee**. It reads the *shape* of a link — it never visits the page, checks no blocklist, and knows only the brands in its built-in list. A clean-looking link can still lead to a bad page, and a strange-looking link can be innocent. If a link asks for your password, money, or a code from your phone, stop and go to the real app or website yourself instead of tapping the link.

## Tech

One self-contained HTML file: inline CSS + vanilla JavaScript, zero dependencies, zero network calls, works offline, responsive for phone and desktop. The analysis engine is a pure function (`analyzeLink`), easy to unit-test or reuse.

---

Built by ADIN — [adin-company.netlify.app](https://adin-company.netlify.app)
