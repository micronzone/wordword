<div align="center">

# WordWord

### Speed-Run Word Matching Arcade Game

**[English](./README.en.md)** · **[日本語](./README.ja.md)** · **[한국어](./README.md)**

[![Website](https://img.shields.io/badge/Web-wordword.micronzone.com-6366f1?style=flat-square)](https://wordword.micronzone.com/en/)

<br>

</div>

---

## What is WordWord?

A speed-run arcade learning game where you solve **15 questions in 90 seconds** across Korean, English, and Japanese with 6 language model combinations.

## Game Flow

```
Select Model → Countdown → 15-Question Speed Run → Results & Rank
                   ↕
         🦕 Defeat enemies on the arcade field as you go!
```

## Key Features

| Feature | Description |
|---------|-------------|
| **6 Language Models** | KO→EN, EN→KO, KO→JA, JA→KO, EN→JA, JA→EN |
| **7 Test Types** | Multiple choice, O/X, fill-in-the-blank, direct input, match pairs, reorder, listening |
| **Arcade Runner HUD** | Dino defeats enemies on a side-scrolling canvas field |
| **Streak & Combo** | Chain correct answers to power up attacks (Punch → Tail → Fire → Rainbow Breath) |
| **Levels & Unlocks** | Earn XP to level up and unlock 21 word categories |
| **Achievements** | 10 achievements (First Game, 10-Streak, Combo Master, and more) |
| **Mascot** | Owl / Dino character reacts via speech bubbles |
| **Dark / Light Theme** | System-aware + manual toggle |

## Speed-Run System

| Element | Details |
|---------|---------|
| **Global Timer** | 90-second limit, shown in real-time on canvas overlay |
| **Dynamic Step Timer** | Remaining time ÷ remaining questions (minimum 4 seconds) |
| **Scoring** | Base 10 pts × speed bonus × combo multiplier × type multiplier |
| **Combo Window** | Consecutive correct answers within 2 seconds: combo ×2 ~ ×5 |
| **Streak Tiers** | 0 → 1–2 → 3–4 → 5–7 → 8+ (visual effects escalate per tier) |
| **Rank** | S / A / B / C / D / F |

## Arcade Field

A canvas-based side-scrolling HUD that visually represents game state.

| Element | Description |
|---------|-------------|
| **Dino Character** | Running, attacking, hit, and victory animations |
| **7 Enemy Sprites** | Unique enemy per question type (Slime, Bat, Golem, Ghost, Spider, Dragon, Crystal) |
| **4-Tier Attacks** | Punch → Tail Whip → Fire Breath → Rainbow Breath (based on streak) |
| **Parallax Background** | Mountains (0.3x), clouds (0.1x), ground (1x) multi-layer scrolling |
| **Visual Escalation** | Aura, sky tint, screen shake, and speed lines intensify with streak |

## Learning Data

| Item | Scale |
|------|-------|
| **Words** | 500+ across 16 categories |
| **Sentences** | 130+ across 5 categories |
| **Languages** | Korean, English, Japanese (every entry includes all 3) |
| **Categories** | Basic nouns, verbs, adjectives, food, emotions, travel, nature, weather, body, home, school, shopping, health, business, technology, culture, idioms, daily/formal/travel/shopping/phone sentences |

## Highlights

- **Offline-Capable** — Runs entirely in-browser with no server communication
- **Zero Install** — Works in any modern browser
- **Multilingual UI** — Korean, English, Japanese
- **Responsive Design** — 320px mobile to desktop
- **Progress Saved** — Level, stats, achievements, and settings stored in localStorage
- **Particles & Sound** — Particle bursts and sound effects on correct/wrong/combo
- **Break Reminder** — Suggests rest after 3 consecutive games with a breathing timer

## Quick Start

1. Visit [wordword.micronzone.com](https://wordword.micronzone.com/en/)
2. Select a language model (e.g., KO→EN)
3. After the countdown, the 90-second speed run begins
4. Solve 15 questions to earn your score and rank

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | Vanilla JS (IIFE module pattern), Canvas 2D |
| **Styling** | CSS (Glassmorphism + Gradient Mesh) |
| **Font** | SUITE Variable |
| **Audio** | Web Audio API |
| **Storage** | localStorage |
| **Infrastructure** | Docker, Nginx, Traefik |

---

<div align="center">

**[Play WordWord Now →](https://wordword.micronzone.com/en/)**

</div>
