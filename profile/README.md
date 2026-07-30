<div align="center">

<img src="https://avatars.githubusercontent.com/u/310489621?s=200&v=4" width="120" height="120" alt="FansFollow.me" />

# FansFollow.me

### where fans become friends

**Global fitness & martial arts creator platform** — subscriptions, coaching, direct fan access, and live creator discovery.

[Website](https://fansfollow.me/) · [Petdex](https://petdex.dev) · [Hermes Pets](https://hermes-agent.nousresearch.com/docs/user-guide/features/pets)

<br/>

![GitHub org](https://img.shields.io/badge/GitHub-FansFollow--me-181717?style=for-the-badge&logo=github)
![Petdex](https://img.shields.io/badge/Petdex-Mascots-7c3aed?style=for-the-badge)
![Hermes](https://img.shields.io/badge/Hermes-Agent-0ea5e9?style=for-the-badge)
![Codex](https://img.shields.io/badge/OpenAI-Codex-10a37f?style=for-the-badge)

</div>

---

## What we ship

Open sprite packs and tooling that plug into **[Petdex](https://petdex.dev)**, **[Hermes Agent](https://hermes-agent.nousresearch.com/)**, and **Codex** — animated desk companions that react while your agent thinks, runs tools, and finishes work.

| Pet | Vibe | Install |
|:----|:-----|:--------|
| **[VikingSamurai](https://github.com/FansFollow-me/vikingsamurai)** | Shirtless warrior · katana · crimson sash | `npx petdex install vikingsamurai` |
| **[VikingSamurai Armor](https://github.com/FansFollow-me/vikingsamurai-armor)** | Layered hybrid armor · same ronin spirit | `npx petdex install vikingsamurai-armor` |

```bash
# Hermes
hermes pets install vikingsamurai --select
hermes pets install vikingsamurai-armor --select

# Petdex / Codex
npx petdex install vikingsamurai
npx petdex install vikingsamurai-armor
```

After gallery publish:

- https://petdex.dev/pets/vikingsamurai  
- https://petdex.dev/pets/vikingsamurai-armor  

---

## VikingSamurai line

Hybrid **Viking × samurai** mascots built as coding-agent companions — warm brown hair & beard, crimson sash, martial energy at your terminal.

```text
FansFollow-me/
├── vikingsamurai/          # base form — athletic, katana
└── vikingsamurai-armor/    # armored form — plates & sash
```

Each package is Petdex-ready:

```text
<slug>/
├── pet.json           # id === brand slug
└── spritesheet.webp   # atlas for idle / tool / think / done / fail
```

---

## Platform

| | |
|:--|:--|
| **Product** | [fansfollow.me](https://fansfollow.me/) — fitness & martial arts creators |
| **Tagline** | *where fans become friends* |
| **HQ** | United Kingdom |
| **Focus** | Creators · community · agent-era polish |

---

## Contributing & licensing

- Issues and PRs welcome on the pet repos (sprites, `pet.json`, docs).
- Prefer brand-named packages when submitting to Petdex — never bare `spritesheet.webp` uploads (slug becomes `spritesheet-*`).
- Pets are cosmetic; respect [Petdex](https://github.com/crafter-station/petdex) and Hermes gallery guidelines when forking or resubmitting.

---

<div align="center">

**Train hard. Ship clean. Keep a warrior on the desk.**

<sub>© FansFollow.me · open mascots for the agent stack</sub>

</div>
