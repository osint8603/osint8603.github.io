---
title: "The Post-Quantum Pile-On: Swap the Locks, Skip the Panic"
date: 2026-12-03 08:15:00 -0500
description: "The NSA, eight tech giants, and Cloudflare's CEO all said the same thing overnight: move to post-quantum encryption. Bitcoin dropped hard. Here's what was actually said, and what it means for the rest of us."
image: /assets/img/post-quantum-pile-on.jpg
---

<img src="https://osint8603.github.io/assets/img/post-quantum-pile-on.jpg" alt="A gray padlock labeled RSA plus ECC with an arrow pointing to a green padlock labeled ML-KEM and ML-DSA, next to the words SWAP THE LOCKS, not the panic button" style="width:100%;border-radius:8px;margin-bottom:1.5rem;">

Four days ago I wrote [Did AI Break RSA? Panic Less, Patch More](https://osint8603.github.io/2026/11/29/rsa-rumors-panic-less.html). This morning my X feed was full of the same subject again, with official statements this time. So here's the follow-up, footnotes included.

## What happened, in order

**December 2, the NSA.** The National Security Agency told owners of national security systems to "immediately accelerate the transition to post-quantum cryptography." The reason: "Frontier SI companies have engaged with the U.S. government to responsibly disclose recent discoveries that impact the security of some cryptographic systems currently in use." (SI is the government's term for "Super Intelligence"; here it means the big AI labs.) The NSA added: "Adversaries are already collecting encrypted information to decrypt once the capabilities become available."

**Same day, three agencies together.** The White House Office of the National Cyber Director, the NSA, and the Cybersecurity and Infrastructure Security Agency (CISA) put out a joint statement. Its key line, the one most threads skipped: these advances "do not present an immediate and widespread threat to that cryptography."

**That night, eight companies.** Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle signed a joint statement. Here's the whole thing, both sentences:

> "We strongly support the guidance issued by the U.S. government urging organizations to move to the algorithms in the National Institute of Standards and Technology (NIST) Post-Quantum Cryptography (PQC) standards and to accelerate the migration as soon as possible. We are working to support organizations and governments in implementing this change across the internet."

No dates. No algorithm named as broken. No product announcements. It's an endorsement, not a confession.

One wrinkle: an early Cloudflare post listed SpaceX as a ninth signer. The later version, and the copies on Anthropic's and OpenAI's sites, list eight. Elon Musk wrote that he'd "missed the request to include SpaceX."

**Cloudflare's CEO weighs in.** Matthew Prince quoted the statement on X: "Do not ignore this. Do not underestimate it. Yes, we were briefed on something. Yes, it's a big deal. No, we can't give you all the details yet." He also suggested "post-quantum" might be "more appropriately called post-AI."

That's a CEO's post, not a government notice. But it's not nothing either.

**December 3, Cloudflare moves its deadline.** In a blog post called Project Quantum Leap, Cloudflare said it's moving its target to be fully post-quantum "from 2029 to 2027." The headline says "in 2027," and the plan runs through the end of that year: certificates first (Q1 2027), then logins and SSH (Q2), then everything. About 73% of human traffic to Cloudflare already uses post-quantum encryption. What's still old-school is authentication, the part that proves a site is who it says it is.

## The fallout on X and in the markets

**Bitcoin had a bad morning.** Reuters reported bitcoin dropped almost 12% to about $52,200, its lowest since September 2024. CoinGlass data showed $1.86 billion in leveraged positions liquidated in 24 hours, almost all of them bets on prices going up. Rate-hike worries ahead of the Federal Reserve's December 9 meeting didn't help.

**Old coins woke up.** CoinDesk reported four wallets dormant since around 2010 each moved 50 bitcoin, about $11 million in all, to newer addresses that keep the public key hidden until the coins are spent. Cointelegraph counted at least 13 such 50-bitcoin addresses waking up Thursday. "Satoshi-era" means early miners, not necessarily Satoshi. And moving coins isn't selling them. Nobody knows the owners' motives.

**The "they know something" posts.** Some people were briefed, by their own account, and they aren't saying on what. The NSA didn't name the discoveries, the companies, or the algorithms. Neither did anyone else.

## What changed since my last post

Last week the story was rumor plus a couple of papers. Now it's official, at least the "move faster" part. Two things I said then still hold, and one needs a footnote:

- **Still true:** nobody has published a working break of RSA-2048 or the elliptic-curve math behind most of the web and crypto wallets. The government says no immediate, widespread threat.
- **Still true:** the fix is the same boring one. Update your stuff.
- **Footnote:** I wrote that bitcoin doesn't use RSA. Still true. But the migration covers elliptic-curve cryptography too, and that is what bitcoin uses. So "RSA only" talk doesn't get bitcoin off the hook.

## Harvest now, decrypt later

This is the part that's real and not new. The NSA says adversaries are already hoarding encrypted traffic to crack later. That's why encryption moved to post-quantum first and authentication second: a stolen secret can be unlocked years from now, while a faked login only works in the moment. Cloudflare said that order was deliberate, and the AI research is what made it hurry up on the second half.

## What I'd actually do this week

Same list as last time, because the advice didn't change. Only the volume did.

1. **Update everything.** Browser, phone, operating system, router. The post-quantum switch shows up as updates, not as something you buy.
2. **Use a password manager and unique passwords.** Still the biggest win for most people.
3. **Turn on passkeys or app-based two-factor** for your bank and email.
4. **If you run servers,** inventory where RSA and elliptic-curve keys live, prefer TLS 1.3 with hybrid post-quantum key exchange, and watch your vendors' timelines.
5. **Ignore anyone selling urgency.** A "quantum-safe wallet" pitched in your replies today is the scam, not the solution.

## If you run a small business

Short version: you mostly don't fix this yourself. Your vendors do. Your job is making sure they are.

1. **Make a simple list.** The NSA's December 1 advisory, "Immediate Actions to Push Toward Post-Quantum," starts with an inventory: "a simple list of products (make/model/patch level), owners." For a small shop, that's your website host, email, point-of-sale, payment processor, VPN (virtual private network), Wi-Fi router, and the cloud software you log into.
2. **Ask your vendors.** In November, CISA, the NSA, and Australia's cyber agency published "Post-Quantum Questions to Ask Your Vendors," tagged for small and medium businesses. CISA's summary: "effective PQC transition depends on vendor readiness." Ask each vendor for its post-quantum plan and dates. Ask before signing anything long: the guidance flags "long-term contracts or cloud service agreements, where cryptographic choices may be difficult to change."
3. **Install the updates.** From the NSA: "Many immediate implementations depend on features already available in vendor or product updates." That includes router, firewall, and point-of-sale firmware.
4. **If you run your own website or server,** the NSA's quick win is TLS 1.3 (TLS is the protocol behind the padlock in your browser), with post-quantum settings turned on "where available." If your host or Cloudflare handles that, check that it's on.
5. **List what can't be updated.** Old gear that won't take updates gets replaced or walled off. The NSA suggests "segmenting the system or restricting the traffic path."
6. **Mind long-lived data.** Harvest-now-decrypt-later matters most for records that must stay private for years, like client files and financial or medical records. The 2023 CISA, NSA, and NIST (National Institute of Standards and Technology) readiness factsheet says to note how long each dataset needs protecting.

## The post-mortem

The signal: the government and eight competitors just said the same thing in public. The noise: threads reading that as proof something is already broken, which none of the statements say.

Swap the locks. Skip the panic. And read the statement, not the thread about the statement. It's only two sentences.

---

**Sources**

- NSA press release (Dec 2, 2026): <https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/>
- ONCD, NSA, and CISA joint statement (Dec 2, 2026): <https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities>
- Joint statement from the eight companies (Anthropic's copy): <https://www.anthropic.com/news/joint-statement-post-quantum-cryptography>
- Reuters, "'Do not ignore this'" (Dec 3, 2026): <https://www.investing.com/news/stock-market-news/us-tech-companies-tell-organizations-to-migrate-to-advanced-encryption-as-soon-as-possible-5063298>
- Cloudflare, "Project Quantum Leap" (Dec 3, 2026): <https://blog.cloudflare.com/project-quantum-leap/>
- techAU on the SpaceX edit and Musk's reply (Dec 3, 2026): <https://techau.com.au/current-cryptography-has-a-flaw-joint-statement-from-8-tech-ai-companies-follows-nsa-warning-to-move-to-post-quantum-now>
- Reuters, crypto market below $2 trillion (Dec 3, 2026): <https://www.investing.com/news/stock-market-news/crypto-prices-sink-as-us-tech-companies-sound-quantumsecurity-alarm-5063609>
- CoinDesk, Satoshi-era wallets (Dec 3, 2026): <https://www.coindesk.com/markets/2026/12/03/four-satoshi-era-wallets-move-50-btc-each-after-nearly-17-years>
- Cointelegraph, dormant wallets (Dec 3, 2026): <https://cointelegraph.com/news/bitcoin-miner-moves-300-btc-17-years-of-dormancy-cryptographic-concerns>
- NSA, "Immediate Actions to Push Toward Post-Quantum" (Dec 1, 2026): <https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF>
- CISA, "Post-Quantum Questions to Ask Your Vendors" (Nov 5, 2026): <https://www.cisa.gov/resources-tools/resources/post-quantum-questions-ask-your-vendors>
- CISA, NSA, and NIST, "Quantum-Readiness: Migration to Post-Quantum Cryptography" (Aug 21, 2023): <https://www.cisa.gov/resources-tools/resources/quantum-readiness-migration-post-quantum-cryptography>
