---
title: "A Few Prompts and an RTS"
date: 2026-12-19
tags: [games, ai]
description: "I tried GPT-6.3 Astra in Persistent mode. Here’s the strategy game the agents built."
---

I gave a few agents a handful of short prompts, mostly to test GPT-6.3 Astra in Persistent mode. This is the game they built.

[Open Bloom vs. Gloam on its own]({{ '/assets/bloom-vs-gloam.html' | relative_url }})

<style>
  .bloom-game { display: block; width: 100%; height: clamp(480px, 80svh, 820px); border: 0; border-radius: 12px; }
  @media (min-width: 640px) { .bloom-game { height: auto; aspect-ratio: 3 / 2; } }
</style>
<iframe
  class="bloom-game"
  src="{{ '/assets/bloom-vs-gloam.html' | relative_url }}"
  title="Bloom vs. Gloam, a fantasy strategy game"
  width="720"
  height="480"
  loading="lazy"
></iframe>
