---
title: "A Few Prompts and an RTS"
date: 2026-12-19
tags: [games, ai]
description: "I tried GPT-6.3 Astra in Persistent mode. Here’s the strategy game the agents built."
---

I gave a few agents a handful of short prompts, mostly to test GPT-6.3 Astra in Persistent mode. This is the game they built.

[Play the full game]({{ '/assets/bloom-vs-gloam.html' | relative_url }})

<style>
  .bloom-game { display: block; width: 100%; height: clamp(420px, 80svh, 820px); border: 0; border-radius: 12px; scroll-margin-top: 74px; }
  .dawnford-original { margin: 2rem 0 0; }
  .dawnford-original img { margin: 0 auto .6rem; }
  .dawnford-original figcaption { font-size: .92em; text-align: center; }
  @media (min-width: 640px) { .bloom-game { height: auto; aspect-ratio: 3 / 2; } }
  @media (orientation: landscape) and (max-height: 500px) {
    body:has(.bloom-game) .site-header { position: relative; }
    .bloom-game { height: calc(100svh - 24px); aspect-ratio: auto; scroll-margin-top: 0; }
  }
</style>
<iframe
  class="bloom-game"
  src="{{ '/assets/bloom-vs-gloam.html' | relative_url }}"
  title="AI is getting ridiculous! A fantasy strategy game"
  width="720"
  height="480"
  loading="lazy"
></iframe>

<figure class="dawnford-original">
  <img src="{{ '/assets/images/battle-of-dawnford-original.jpg' | relative_url }}" width="1440" height="900" loading="lazy" alt="Battle of Dawnford's original green battlefield, with blue and red armies facing each other across three bridges.">
  <figcaption>The first version, <em>Battle of Dawnford</em>, before I asked for a forest rave.</figcaption>
</figure>
