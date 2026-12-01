---
title: "One Text, Seventeen Years Gone: Google's Account Blast Radius"
date: 2026-11-29 17:35:00 -0500
description: "A weekend of Google account freezes, from fried chicken to Gemini, and why one company holding your phone, mail and money with no help desk is the real problem."
image: /assets/img/de-google.jpg
---

<img src="https://osint8603.github.io/assets/img/de-google.jpg" alt="The word DE-GOOGLE with its colors peeling off, and a moving box of email, keys and files" style="width:100%;border-radius:8px;margin-bottom:1.5rem;">

This weekend a lot of people found out what I already knew: when Google turns off your account, it turns off your life.

## Mine

An AI agent sent one text message from my Google Voice number, to one person, one time. Google froze the account. That took my voicemail and seventeen years of calls and text messages with it.

I appealed. There's no customer service to call. No person, no case number you can follow up on, no one to explain which rule I broke or how to fix it.

So I'm done using Google products. But I'm not the story here. I'm one of a pile.

## The weekend pile-up

It started on November 28, when a developer, Noah (@itsnoahd), posted a screenshot of Google's full "your account has been disabled" page. The post passed 3 million views. His first read was that it was tied to Google's Antigravity coding tool.

He was unbanned the next day. In his own words, the cause was "account inactivity and using a trial," and it was "Not an AI related violation." Google's Logan Kilpatrick said Antigravity "doesn't trigger any automated Google account enforcement," and Google's Rody Davis said misusing Antigravity would "just disable access just for Antigravity."

Fair enough. But by then the bigger question had already escaped the room.

Developer Ed Andersen wrote that trying to pay for fried chicken at a Family Mart with his Android phone froze his Google Payments account, "which stopped my AdSense, which suspended my YT channel." His conclusion: "There should be zero AI or automated banning of peoples entire google accounts, just block individual services if there is an issue."

Epic Games CEO Tim Sweeney quoted him: "Google needs to fix this ASAP... It's cancer for developer trust." Elon Musk quoted Sweeney: "If people can't buy food, because their Google account randomly got suspended, it's a four-alarm fire!"

Newsletter writer Gergely Orosz put it plainest: his mortgage, his bank and his business all run through his Google account, "And yet Google can ban this account in a whim. No warning. No due process."

Veteran engineer Steve Yegge said it will be "months before I consider using a Google model again," and that he's "looking into reducing my dependency on Google in general."

And when Robin Ebers posted what he got after a suspension from Google's AI coding tools, the appeal was a Google Form.

## What Google's own rules say

This isn't me reading tea leaves. Google's help page, "Your account is disabled," says a disabled account means "your entire Google Account has been disabled," and you "can't sign in to Google services or use Sign in with Google."

You can appeal. "For some policy violations, Google will review up to 2 appeals." If the appeal isn't approved, the account is "permanently disabled and considered for deletion."

That's the process. A form, up to two reviews, and then gone.

## Blast radius

In security work, "blast radius" is how much breaks when one thing fails. Good systems keep it small. You lose the one service, not the house.

Google's account system does the opposite. One flag, from one product, can take down email, phone, photos, payments, YouTube income and every site you log into with "Sign in with Google." That's not a product decision. That's a single point of failure wearing a utility's clothes.

Here's the part that should bother everyone: the systems doing the flagging are automated, and now AI agents are doing more of our routine work through these same accounts. My account didn't get frozen for something I typed. It got frozen for something an agent sent. That's going to happen to a lot more people.

## What I'd ask for

Nothing radical. The same things we expect from the power company:

1. **Block the service, not the account.** If one product is misused, suspend that product. Leave the email, phone and photos alone. Ed Andersen said it first and best.
2. **Warn before you pull the plug.** Tell people what triggered it and give them a window to fix it.
3. **Let people export their data.** Seventeen years of messages shouldn't hang on one appeal.
4. **Put humans on the other end.** A form isn't due process when someone's bills, phone and income are on the line.

## How to de-Google, step by step

You don't have to do it in a weekend. Move the things that would hurt most first, and keep the old account alive until everything has landed.

**1. Export everything first.** Go to Google Takeout (takeout.google.com) and download Mail, Drive, Photos, Contacts, Calendar and Voice. Google says a Voice export includes call logs, text messages, voicemails and voicemail greetings. If your account is already disabled, the disabled-account page offers "Download your data." Use it.

**2. Move your email.**
- **Proton Mail:** its Easy Switch tool connects to Gmail for an automatic import and ongoing sync, so new Gmail keeps arriving in Proton and you can reply from your Gmail address while you change your address everywhere. Disconnect Gmail when you're done.
- **Fastmail:** go to Settings → Migration → Import, pick Gmail / Google Workspace, sign in with Google, choose mail, contacts and calendars, and tick the option to keep fetching new mail. Fastmail can import your Gmail filters too.
- Either way, change your email address at the bank, the mortgage company and anything that pays you first. Those are the ones you can't afford to lose.

**3. Move your files.** Take the Drive export from Takeout and upload it to Dropbox, Proton Drive or whatever you choose. Spot-check a few folders before you delete anything.

**4. Move your phone number.** Google Voice lets you port your number to a carrier. In Voice on a computer, go to Settings → Account → Unlock. It costs $3, or nothing if you originally ported the number in. Give the new carrier your 10-digit Voice number as the account number and your Voice voicemail PIN as the PIN. Your texts, calls and voicemails don't come with the number, so export them first.

**5. Untangle "Sign in with Google."** Every site you log into with that button dies with the account. Go through them one by one and switch each to an email address and password, kept in a password manager.

**6. Keep AI agents off the account your life depends on.** If you try agents, give them their own accounts and their own number.

One honest footnote: no provider is immune to court orders. Swiss and German services answer legal requests too. The point isn't finding a perfect company. It's not letting one company's robot hold your whole life.

## The post-mortem

Google is the closest thing most of us have to a digital utility. It doesn't act like one. Utilities have help desks, warnings and appeals with names attached. Until Google does, treat your Google account like what it is: a convenience you can lose overnight, not a foundation to build on.

---

**Sources**

- FourWeekMBA, "Musk Calls Google Account Suspensions a 'Four-Alarm Fire'" (Nov 29, 2026), with the posts by Noah, Ed Andersen, Tim Sweeney, Elon Musk, Logan Kilpatrick and Rody Davis: <https://fourweekmba.com/ai-musk-calls-google-account-suspensions-a-four-alarm-fire/>
- Google Account Help, "Your account is disabled": <https://support.google.com/accounts/answer/40695?hl=en>
- Google Voice Help, "Port your Google Voice number": <https://support.google.com/voice/answer/1065667?hl=en>
- Google Voice Help, "Export your data from Voice": <https://support.google.com/voice/answer/10130510?hl=en>
- Proton Easy Switch: <https://proton.me/easyswitch>
- Fastmail, "Migrate to Fastmail from Gmail": <https://www.fastmail.help/hc/en-us/articles/360058752414-Migrate-to-Fastmail-from-Gmail>
- Ed Andersen on X: <https://x.com/edandersen/status/2127012038471987306>
- Elon Musk on X: <https://x.com/elonmusk/status/2127100782973702443>
- Robin Ebers on X (appeal form screenshot): <https://x.com/robinebers/status/2126931887478505861>
