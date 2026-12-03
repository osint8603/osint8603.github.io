---
title: "Is RSA Broken? Not Publicly. Read the NSA's Checklist, Not the Thread"
date: 2026-12-03 12:55:00 -0500
description: "My feed says RSA is dead again. Five days after my first RSA post, here's what's been confirmed, what hasn't, and what the NSA's own to-do list actually names."
image: /assets/img/rsa-still-standing.jpg
---

<img src="https://osint8603.github.io/assets/img/rsa-still-standing.jpg" alt="A gray padlock labeled RSA 2048 with a green stamp reading NOT PUBLICLY BROKEN, next to a list of what the NSA's December checklist flags: elliptic curves other than P-384 and P-521, EdDSA, DSA, old Diffie-Hellman; roots of trust at RSA 3072 or P-384 still accepted; goal post-quantum ML-KEM and ML-DSA" style="width:100%;border-radius:8px;margin-bottom:1.5rem;">

On November 29 I wrote [Did AI Break RSA? Panic Less, Patch More](https://osint8603.github.io/2026/11/29/rsa-rumors-panic-less.html). This morning I wrote about [the post-quantum pile-on](https://osint8603.github.io/2026/12/03/post-quantum-pile-on.html). And this afternoon my feed is full of "RSA has been broken 💔" posts quoting the tech companies' joint statement.

So one more round of footnotes, just on RSA.

## The short answer

As of December 3, 2026, nobody has publicly shown that RSA-2048 is broken. No paper, no method, no factored key.

The joint statement from Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle doesn't say RSA was broken either. It's two sentences backing the US government's call to move to the National Institute of Standards and Technology (NIST) post-quantum standards "as soon as possible." It names no broken algorithm.

## How the RSA rumor went, in order

**November 28 to 30, the rumor.** Posts claimed a frontier AI lab had cracked RSA-2048. Elon Musk replied that he'd "heard this from a few people." No lab made that claim in public.

**November 30, Germany checks.** Germany's Federal Office for Information Security (BSI) told Reuters: "The cryptography experts at the BSI are reviewing the matter intensively." It said it wouldn't give more until the review was done. Felix Kuhlenkamp of Bitkom, Germany's digital industry group, pointed out that a real breakthrough could be proven by solving one of the public RSA challenges, and no such proof had shown up. "There is therefore no cause for panic," he said.

**November 30, the actual paper.** The "breakthrough" Anthropic published was about lattices, the math under the new post-quantum standards ML-KEM and ML-DSA. As The Register put it, that math underpins the post-quantum standards "but not traditional public-key algorithms such as RSA and ECC." The attack also needs a quantum computer far beyond anything that exists. Anthropic said the results "do not have practical, real-world consequences for today's security systems."

**December 2, the US government.** The National Security Agency (NSA) said AI companies had disclosed "recent discoveries that impact the security of some cryptographic systems currently in use." It didn't say which ones. The same day, the NSA, the Cybersecurity and Infrastructure Security Agency (CISA), and the White House Office of the National Cyber Director said these advances "do not present an immediate and widespread threat to that cryptography."

**December 3, Germany and the UK.** The BSI's verdict, in my translation of its German statement: based on the information it has, there is "no immediate and large-scale threat" to the cryptography in standard use today. Its president, Claudia Plattner, added that a final assessment of the real risk is "hardly possible at present," and the BSI repeated its advice to move to quantum-safe cryptography quickly.

The UK's National Cyber Security Centre (NCSC) went a step further. Its chief technology officer, Ollie Whitehouse, told reporters: "There has been a discovery, and that discovery is new, and that discovery is valid." He also said there's no immediate threat, and he wouldn't say which algorithms are affected.

So: something real was found. Nobody official has said it's RSA.

## What the NSA's own checklist names

Here's the part most threads skip. Alongside its warning, the NSA published a short advisory, "Immediate Actions to Push Toward Post-Quantum." Step one is an inventory, and it tells you which algorithms to look for. The examples it lists:

> "DSA, elliptic curves other than P-384 or P-521 for ECDH or ECDSA, EdDSA, deprecated Diffie-Hellman groups, pairing-based cryptography"

RSA isn't on that list. Smaller elliptic curves are.

And in step three, for setting up roots of trust (the master certificates everything else hangs from), the NSA says: "Verify the use of RSA 3K or P-384 as the base size for roots." A footnote adds that 2048-bit RSA "may be required for legacy support in certain instances." The 3072-bit RSA minimum isn't new. It's been in the NSA's approved list since 2016. But it's still there this week.

That doesn't prove RSA is fine. The NSA is moving everyone to post-quantum regardless, and the end goal replaces RSA too. It just means the agency's own paperwork, written this week, doesn't read like RSA fell over.

## Where the real worry points

Cryptography engineer Filippo Valsorda read the same checklist and inferred that 256-bit curves like P-256 and X25519 "are likely broken or significantly weaker than we thought." That's his inference. The NSA hasn't confirmed it.

Cryptographer Nadim Kobeissi put it more carefully: "None of this precludes the possibility of an undisclosed advance against 256-bit curves. But nothing published today substantiates that conclusion."

Cloudflare CEO Matthew Prince told people to "assume anything that uses RSA or Elliptic Curve cryptography." That's a planning instruction from a CEO who says he was briefed. It isn't a published result.

## The quantum part hasn't changed

RSA's known weak spot is still the one it's had since 1994: Peter Shor's algorithm for quantum computers. Science magazine notes that breaking RSA "could require as few as 10,000 qubits." Quantum computers that powerful don't exist yet. That old risk is exactly why the post-quantum standards exist, and why "harvest now, decrypt later" matters for anything that needs to stay secret for years.

## One correction to my last RSA post

On November 29 I suggested that people running servers swap RSA SSH keys for Ed25519. Ed25519 is a form of EdDSA, and EdDSA is on the NSA's new list of algorithms to flag. That list is written for national security systems, and nothing public shows Ed25519 broken. But it's on the list, so I'm saying so here instead of quietly editing.

## What I'd actually do

The same boring list. It hasn't changed, and that's the point.

1. **Update everything.** Phone, browser, operating system, router. The post-quantum switch arrives as updates.
2. **Password manager, unique passwords, passkeys or app-based two-factor** for bank and email.
3. **If you run servers,** inventory where RSA and elliptic-curve keys live, use TLS 1.3 with post-quantum settings where available, and follow your vendors' timelines.
4. **Ignore anyone selling urgency.** "RSA is broken, move your coins to my safe wallet" is the scam.

## The post-mortem

The signal: the US and UK governments now say something real was found, and they, along with Germany, want everyone off old public-key crypto faster.

The noise: "RSA has been broken." Not publicly. If it ever is, the proof is easy to show: factor one of the public RSA challenge numbers. Until then, read the checklist, not the thread about the checklist.

---

**Sources**

- Joint statement from the eight companies (Anthropic's copy): <https://www.anthropic.com/news/joint-statement-post-quantum-cryptography>
- Reuters via CNA, BSI reviewing the RSA-2048 claim (Nov 30, 2026): <https://www.channelnewsasia.com/business/german-cybersecurity-agency-examines-claim-rsa-2048-encryption-was-cracked-6593351>
- NSA press release (Dec 2, 2026): <https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/>
- ONCD, NSA, and CISA joint statement (Dec 2, 2026): <https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities>
- NSA, "Immediate Actions to Push Toward Post-Quantum" (Dec 2026): <https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF>
- heise online on the BSI statement, in German (Dec 3, 2026): <https://www.heise.de/news/NSA-warnt-vor-KI-Entdeckungen-Militaer-soll-sofort-auf-Post-Quanten-umsteigen-11547147.html>
- The Register, NCSC's Ollie Whitehouse and the lattice papers (Dec 3, 2026): <https://www.theregister.com/security/2026/12/03/cto-at-uk-cyber-agency-there-is-an-undisclosed-issue-with-current-cryptography-but-no-immediate-threat/5314346>
- VentureBeat on Filippo Valsorda's reading (Dec 2, 2026): <https://venturebeat.com/security/nsa-cites-ai-discoveries-in-encryption-warning-as-a-cryptographer-says-the-threat-may-not-require-quantum-computers>
- CoinDesk, Kobeissi and Prince quotes (Dec 3, 2026): <https://www.coindesk.com/business/2026/12/03/bitcoin-slid-on-a-cryptography-warning-that-never-said-which-systems-were-at-risk>
- Science, "Does AI threaten cryptography?" (Dec 1, 2026): <https://www.science.org/content/article/does-ai-threaten-cryptography-here-s-what-you-need-know>
