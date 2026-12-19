---
title: "Battle of Dawnford"
date: 2026-12-19
tags: [games, ai]
description: "A 3D real-time strategy game built in a single HTML file—play solo against AI or duel a friend live over peer-to-peer multiplayer."
---

I built a 3D real-time strategy game inspired by *The Battle for Middle-earth* that runs in a single self-contained HTML file. Play solo against the AI or click the QR icon in the top-right to invite a friend for a live 2-player duel—no account or server setup required.

<div style="margin: 1.5rem 0;">
  <iframe
    id="dawnford-frame"
    src="{{ '/assets/battle-of-dawnford.html' | relative_url }}"
    title="Battle of Dawnford — 3D real-time strategy game"
    width="960"
    height="640"
    allow="clipboard-write; fullscreen"
    allowfullscreen
    style="display: block; width: 100%; height: min(640px, 80svh); border: 0; border-radius: 12px; background: #0d1a21;"
  ></iframe>
</div>

<script>
  (function () {
    var join = new URLSearchParams(location.search).get("join");
    if (join) {
      var frame = document.getElementById("dawnford-frame");
      if (frame) {
        var url = new URL(frame.src, location.href);
        url.searchParams.set("join", join);
        frame.src = url.toString();
      }
    }
  })();
</script>

[Open Battle of Dawnford full screen]({{ '/assets/battle-of-dawnford.html' | relative_url }}){: target="_blank" rel="noopener"}.

## How to play

- **Select & move:** Click or drag a box to select squads (double-click to select all of one type, or press `A` for all). Click the ground to move or an enemy squad/keep to attack.
- **Counters:** Swordsmen beat pikemen, pikemen impale charging cavalry, cavalry trample swordsmen and archers, and archers fire from range.
- **Economy & spells:** Recruit with `1`–`4`, station a squad near a gold crystal on the outer bridges for `+4/s` gold, and cast Meteor (`Q`) or Heal (`E`).
- **Menu:** Press `Space` or click Pause to switch factions (Suncrest or Duskfang) or change AI difficulty.
- **2-player duels:** Click the QR icon in the top-right (or **Play a friend** in the Pause menu) to open a room, then share the link or scan the QR code to battle live on the same Wi-Fi or across the internet.
