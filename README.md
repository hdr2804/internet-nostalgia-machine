# 🕰️ NOSTALGIA OS — The Internet Time Machine

**Live:** https://hdr2804.github.io/internet-nostalgia-machine/
**Bounty:** [poidh #1585 — "Build an internet nostalgia machine"](https://poidh.xyz/base/bounty/1585)

A working retro operating system that boots in your browser. Click **CONNECT**,
endure the 56k handshake, and land on a desktop that time-travels: switch eras
from the Start menu and the *whole machine* — wallpaper, window chrome, the
websites, the chat buddy's slang, the music — travels with you.

## The six eras

| Era | The web you're surfing |
| --- | --- |
| **1995** | A hand-coded GeoCities homepage: marquee, hit counter, UNDER CONSTRUCTION, Y2K-compliant (probably) |
| **1999** | A neon Area51 "Dragon Lair": Comic Sans, starfield, badges, AIM handle, peak GeoCities energy |
| **2003** | A phpBB-style forum stuck in a Top 8 drama, plus a MySpace-flavoured profile post |
| **2007** | ViewTube: a working fake video player (Keyboard Cat), 5-star ratings, and a link that is *totally* not a rickroll |
| **2012** | friendbook: PSY's billion-view post, the $1B Instagram acquisition, and the Poke Wars (like buttons work) |
| **2020** | tokfeed: lockdown dances, a Zoom call where you're always muted, and an emergency meeting button |

## Working parts (not screenshots — actual software)

- 🪟 **Window manager** — draggable windows, minimize, taskbar, live clock
- 📞 **Dial-up boot sequence** — synthesized modem handshake (WebAudio), skippable
- 💬 **Chat Buddy** — an era-native bot (xX_ModEm_Mike_Xx) with keyword replies,
  typing indicator, and a working ⚡ nudge that shakes the window
- 🎵 **TuneAmp player** — 5 original WebAudio chiptune tracks (incl. an 8-bit
  rickroll) with a live spectrum visualizer
- 🐍 **Snake!** — fully playable, persistent high score, keyboard + touch d-pad
- 📖 **Guestbook** — sign it; it persists (localStorage), pre-seeded with
  signings from every era
- 🗂️ **Era Archives** — 29 dated, sourced facts (Windows 95's launch, the
  Napster debut, the iPhone announcement, Gangnam Style's billionth view…)
  with Wikipedia links, plus sourced fact boxes inside every era page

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
