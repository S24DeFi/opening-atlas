# Case study: Opening Atlas

**A lamplit 3D chessboard that names every opening as you play it.**

[Play it](https://claude.ai/artifact/RJ23SmkZ6K1orkKPHZCvCv) · [Source](index.html) · [Demo video](demo.mp4) · Andre Spencer, December 2026

![Opening Atlas: the Sicilian Defense with glowing routes to its named continuations](thumb.jpg)

## Summary

| | |
|---|---|
| **Problem** | Chess opening theory is taught as move lists and three-character codes, which are hard to picture and harder to remember. |
| **Who it is for** | Club players, learners, and anyone curious about chess. |
| **What I shipped** | A single-file web app that maps 3,177 named openings onto one board and shows where you are as you move. |
| **My role** | Product direction, design and every decision. Claude wrote the code in conversation with me. |
| **Stack** | three.js r128, chess.js 0.10.3, plain HTML, CSS and JavaScript. No build step, no server. |
| **Status** | Live as a public Claude artifact, open source under MIT, submitted to Anthropic's community showcase. |

## The idea

Every chess game starts on a road someone has already named. An atlas is the right picture for that: you are somewhere, there are roads out, and some are better travelled than others.

So the board is the map. From any position, glowing arcs run from each piece to every named continuation. The most mapped road is lit in vermilion as a suggestion, and you still choose the move. Leave the named lines and the atlas tells you where you left them.

## Decisions that shaped it

| Decision | Why | Trade-off |
|---|---|---|
| One self-contained file | It runs as a Claude artifact and opens from a double-click. Nothing to install or host. | The 440 KB opening map lives inside the page. |
| Look positions up by a hash of the board, not by move order | The same position reached by a different move order still gets its name. | The data had to be precomputed as 8,059 positions rather than stored as move lists. |
| Suggest, never autoplay | The point is to explore. A board that plays itself teaches nothing. | "Famous roads" are one tap away for people who want a tour. |
| A postcard instead of a download button | A published artifact cannot hand a file to outside viewers. An image you can save, copy or screenshot works everywhere. | No one-click save. |
| No analytics or trackers | The page makes no network calls of its own, and I wanted to keep it that way. | I cannot see how many people use it. |
| MIT license | The Claude artifact is already remixable. The repo should say the same thing. | Anyone can reuse the code commercially. |

## What went wrong

The board shipped with its colours inverted: a1 was light and h1 was dark. Every chess player learns "light on right", and the Atlas had it backwards.

The cause was one comparison in the code that decides each square's colour. It was in the public launch, the postcard, the thumbnail, the demo video, my LinkedIn post and the showcase submission before I spotted it, about ninety minutes after going live.

What I did about it:

1. Fixed the comparison and republished the same morning.
2. Added a **compass** to the board. The pale end of the needle always points to White's side, and pressing it brings the view home. The bug showed me that a freely rotating board needs a fixed reference.
3. Re-filmed the demo and regenerated the thumbnail and README preview.
4. Posted a correction under the original post rather than deleting it.

What I could not fix: the video attached to the showcase form, which cannot be edited after submission.

**The lesson:** review against the rules of the domain, not only against the design. "Is h1 light?" is a one-line check, and it belongs in the release checklist for anything with a chessboard in it.

## How it was built

I built Opening Atlas in conversation with Claude. I set the concept, the look and how it should play. Claude wrote the three.js scene, the opening map, the postcard and the compass, and tested each change at desktop and phone sizes before I approved it.

Launch day ran through five pull requests:

| # | Change |
|---|---|
| 1 | Postcard of the current opening, and a byline |
| 2 | README, demo video and gallery thumbnail |
| 3 | Board colour fix and the compass |
| 4 | New demo video with the corrected board |
| 5 | MIT license and third-party notices |

Two details I would reuse:

- **Filming the demo from the page itself.** Screen recording kept capturing the recorder's own controls. Instead, the page's clock was replaced with one that advances a thirtieth of a second per frame, and each frame was captured in turn. The result is identical every run and has nothing in it but the product.
- **Designing around the platform's limits.** Artifacts block downloads and sharing for outside viewers. Treating that as a brief rather than a blocker is what produced the postcard.

## Results so far

As of 11 December 2026:

- Published on my public Claude profile, [@andrespencer](https://claude.ai/u/andrespencer).
- Submitted to Anthropic's "Share what you built" showcase.
- Source, demo and this write-up public under MIT.

There are no usage numbers. That is the cost of the no-tracking decision above, and I would make it again for a project like this one.

## What I would do next

- Add an automated check for board invariants, starting with square colours.
- Let people share a link that opens on their position, not only an image of it.
- Add opening names in other languages, since the names are the whole point.

![Demo: the Najdorf Sicilian plays out, the board turns, the compass brings it home, and a postcard is made](demo.gif)
