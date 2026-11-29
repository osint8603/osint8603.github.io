---
title: "Did AI Break RSA? Panic Less, Patch More"
date: 2026-11-29 15:55:00 -0500
description: "A week of rumors says AI labs cracked the math behind internet encryption. Here's what's confirmed, what isn't, and what's actually worth doing about your passwords and keys."
---

For about a week now my feed has been one long fire alarm. AI labs broke RSA. Your bank is toast. Bitcoin is next. Change everything, right now, before it's too late.

So I did what I always do. I went and read the footnotes.

## What's actually confirmed

Not much, and that's the story.

The rumor traces back to Scott Aaronson, a computer scientist at UT Austin. On November 25 he wrote on his blog that he's "virtually certain, from multiple reliable sources," that the AI labs are "sitting on one or more bombshells" in cryptography. In the same breath he said the parts he's sure about "fall well short of Factoring in P," meaning a fast way to crack RSA.

Two days later he got more specific: the labs will soon release "a major breakthrough in theoretical cryptanalysis," which "will not lead to imminent danger for any currently deployed cryptosystems." The scarier stuff, he said, is rumor he can't verify.

Read that twice. The guy everyone is quoting is the one telling you to slow down.

Here's what has actually been published:

- **Google DeepMind (Nov 6):** two working papers. AI agents reran an old signature-forgery attack on a retired 1024-bit RSA key, faster than humans did. Both papers say modern 2048-bit keys aren't affected.
- **Google (Nov 25):** a claimed proof of a faster factoring bound. Still subexponential, not the "polynomial time" that would end RSA. Not yet independently verified.
- **Nobody** has published code, a paper, or a demo breaking RSA-2048 or the elliptic-curve math that guards most of the web and crypto wallets. Nature, the Guardian, and CoinDesk all say the same thing: unconfirmed.

## Why the grown-ups are still preparing

None of that means "nothing to see here."

On November 28, 21 cryptographers, including Dan Boneh (Stanford), Matthew Green (Johns Hopkins), and Nadia Heninger (UC San Diego), launched the [Cryptography Incident Review Group](https://cirg.org/). Its job: advise on "how to disclose a break, communicate with those affected, and plan for cryptographic resilience." Its only statement so far is a placeholder marked "forthcoming."

That's not an announcement of a break. It's a fire drill. But you don't see people like that organize a fire drill for fun.

And Aaronson made a fair point: it would be "astonishing good luck" if every crypto system we have survives AI mathematicians without a scratch. The industry already set the clock. The US National Institute of Standards and Technology (NIST) plans to phase out the vulnerable public-key methods after 2030 and ban them after 2035, quantum computers or not. The replacements, ML-KEM and ML-DSA, are already standardized.

## Bitcoin, banks, and your passwords

**Bitcoin doesn't use RSA.** It uses elliptic-curve signatures and SHA-256 hashing. An RSA break alone wouldn't touch it, as CoinDesk and Coinbase both pointed out. Coinbase says it sees no "immediate and practical threat."

**Your passwords are mostly a different animal.** Password storage and the AES encryption that scrambles your data use symmetric math, not RSA. The weak spot is usually the public-key layer that hands those keys around, which is why the migration targets that layer first.

**Modern web traffic has a cushion.** TLS 1.3, the current standard for secure websites, uses fresh keys for each session. An RSA break would mostly let someone impersonate a site, not decrypt your old traffic. Chrome, Firefox, and Cloudflare already use a hybrid that mixes in post-quantum ML-KEM.

## What I'd actually do this week

Nothing dramatic. Boring beats panicked every time.

1. **Update everything.** Browser, phone, operating system. If a real break lands, the fix arrives as an update. Be the person who installs it on day one.
2. **Use a password manager and unique passwords.** Still the biggest win for almost everyone, rumor or no rumor.
3. **Turn on passkeys or app-based two-factor** where your bank and email offer it.
4. **If you run servers,** swap RSA SSH keys for Ed25519, prefer TLS 1.3, and start an inventory of where RSA lives in your stack. That's homework you owed anyway.
5. **Ignore anyone selling urgency.** If the fix someone's pitching involves sending them money or moving your coins to their "safe" wallet, that's the scam, not the solution.

## The post-mortem

The signal this week is real: serious people think AI is about to shake up cryptography, and they're getting organized. The noise is everything else: screenshots of a blog comment, cropped quotes, and threads promising doom by Tuesday.

Panic less. Patch more. And when the papers drop, read the paper, not the thread about the paper.

---

**Sources**

- Scott Aaronson, Shtetl-Optimized, November 2026 posts: <https://scottaaronson.blog/?m=202611>
- Nature, "Has AI just cracked Internet encryption?" (Nov 26, 2026): <https://www.nature.com/articles/d41586-026-03875-6>
- Cryptography Incident Review Group: <https://cirg.org/>
- CoinDesk (Nov 29, 2026): <https://www.coindesk.com/tech/2026/11/29/top-cryptographers-form-review-group-as-rumors-swirl-over-ai-breakthroughs-in-encryption>
- Coinbase, "AI and cryptography: What we know": <https://www.coinbase.com/blog/ai-and-cryptography-what-we-know-and-how-we-protect-client-assets>
- The Guardian (Nov 28, 2026): <https://www.theguardian.com/technology/2026/nov/28/ai-artificial-intelligence-encryption-global-chaos>
- K&L Gates on NIST IR 8547 timelines: <https://www.klgates.com/thought-leadership/Quantum-Readiness-Is-a-Boardroom-Issue-A-Post-Quantum-Cryptography-PQC-Migration-Roadmap-for-Industry-11-24-2026>
- Leslie Li, fact check on the DeepMind papers: <https://leslieli.dev/notes/rsa-factoring-rumor-fact-check/>
