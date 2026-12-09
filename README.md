# 🕰️ NOSTALGIA OS — The Internet Time Machine

**Live:** https://hdr2804.github.io/internet-nostalgia-machine/
**Bounty:** [poidh #1585 — "Build an internet nostalgia machine"](https://poidh.xyz/base/bounty/1585)

A guided time-travel adventure through internet history — built to be
understood in ten seconds:

1. **Pick an era** on the big glowing dial (1995 → 2020). The whole machine —
   wallpaper, websites, slang, music — travels with you.
2. **Do the mission.** Every era has one small, silly mission on a yellow card:
   sign the guestbook, nudge the chat buddy, survive Snake, spin a chiptune,
   Like a friendbook post, call an emergency meeting.
3. **Collect all 6 stamps** in your 🛂 **Nostalgia Passport** and become a
   **CERTIFIED TIME TRAVELER**.

Mobile-first: full-screen era scenes, a thumb-friendly era dial pinned to the
bottom, and every app opens as one big focused card. No window juggling.

## The six eras

| Era | Mission | The web you're surfing |
| --- | --- | --- |
| **1995** | 📖 Sign the guestbook | A hand-coded GeoCities homepage: marquee, hit counter, UNDER CONSTRUCTION, Y2K-compliant (probably) |
| **1999** | ⚡ Nudge your chat buddy | A neon Area51 "Dragon Lair": Comic Sans, starfield, badges, AIM handle, peak GeoCities energy |
| **2003** | 🐍 Play Snake (2 apples / 10 s) | A phpBB-style forum stuck in a Top 8 drama, plus a MySpace-flavoured profile post |
| **2007** | 🎵 Spin a TuneAmp track (5 s) | ViewTube: a working fake video player (Keyboard Cat), 5-star ratings, and a link that is *totally* not a rickroll |
| **2012** | 👍 Like or Poke on friendbook | PSY's billion-view post, the $1B Instagram acquisition, and the Poke Wars (the buttons work) |
| **2020** | 🔴 Call an Emergency Meeting | tokfeed: lockdown dances, a Zoom call where you're always muted, and one very sus red button |

## Working parts (not screenshots — actual software)

- 🛂 **Nostalgia Passport** — six stamps, always-visible progress, confetti,
  and a shareable CERTIFIED TIME TRAVELER celebration at 6/6
- 📞 **Dial-up sequence** — synthesized 56k modem handshake (WebAudio),
  skippable, guarding the entrance like it's 1995 and your mum needs the phone
- 💬 **Chat Buddy** — an era-native bot (xX_ModEm_Mike_Xx) with keyword
  replies, typing indicator, and a working ⚡ nudge that shakes the chat
- 🎵 **TuneAmp player** — 5 original WebAudio chiptune tracks (incl. an 8-bit
  rickroll) with a live spectrum visualizer
- 🐍 **Snake!** — fully playable, persistent high score, keyboard + touch d-pad
- 📖 **Guestbook** — sign it; it persists (localStorage), pre-seeded with
  signings from every era (including ur_mom_1998, who has opinions)
- 📜 **29 collectible fact cards** — dated, sourced facts (Windows 95's launch,
  the Napster debut, the iPhone announcement, Gangnam Style's billionth view…)
  that pop as you travel; the full Fact Archives keep every source one tap away
- 📎 **Pip the Paperclip** — a Clippy-like buddy who comments on every era
  and snitches on each era's mission when tapped

## Tech

One self-contained `index.html` — zero dependencies, zero external assets,
all art is CSS/emoji, all audio is synthesized WebAudio. Open source under
the [MIT License](LICENSE).

## Sources

Era facts are drawn from Wikipedia's histories of the
[Internet](https://en.wikipedia.org/wiki/History_of_the_Internet),
[GeoCities](https://en.wikipedia.org/wiki/GeoCities),
[Napster](https://en.wikipedia.org/wiki/Napster),
[MySpace](https://en.wikipedia.org/wiki/Myspace),
[YouTube](https://en.wikipedia.org/wiki/YouTube),
[iPhone](https://en.wikipedia.org/wiki/IPhone),
[Gangnam Style](https://en.wikipedia.org/wiki/Gangnam_Style) and
[TikTok](https://en.wikipedia.org/wiki/TikTok) — every fact in the app links
its source.

*Words are cheap. Pics are proof.* 📸
