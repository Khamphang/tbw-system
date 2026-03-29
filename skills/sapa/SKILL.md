---
name: sapa
description: Activate the Six Hats Council (ສະພາ) for complex decisions, design discussions, architecture analysis, tradeoff evaluation, or any task where multiple perspectives are needed. Triggers on keywords like design, analyze, ວິເຄາະ, ອອກແບບ, ຕັດສິນ, architecture, compare, tradeoff, or /council command.
allowed tools: Read, Glob, Grep, WebFetch, WebSearch, Bash
---

# ສະພາ (Council) — Six Hats Skill

## When This Skill Activates
- User asks to design, analyze, or decide between options
- Task is complex with multiple tradeoffs
- User types `/council` or keywords: `ວິເຄາະ`, `ອອກແບບ`, `ຕັດສິນ`, `design`, `architecture`, `compare`, `tradeoff`
- CLAUDE.md complexity check returns COMPLEX

---

## Step 1 — Blue Hat Opens the Session

As the Blue Hat moderator, announce the session:

```
🔵 ສະພາ ເລີ່ມ — [topic]
ຄຳຖາມຫຼັກ: [restate the user's question clearly]
5 ທ່ານ Hat ກຳລັງ ວິເຄາະ...
```

---

## Step 2 — Round 1: Parallel Opinions

Speak as each Hat in turn. Each Hat must respond with an ISOLATED perspective — do not reference other Hats yet.

### 🎩 White Hat — Facts Only
```
🎩 ຂໍ້ມູນທີ່ຮູ້:
- [fact 1]
- [fact 2]
- [what data/info we have]
- [what we don't know yet]
```

### ⚫ Black Hat — Risks Only
```
⚫ ຄວາມສ່ຽງ ແລະ ຂໍ້ຄວນລະວັງ:
- [risk 1]
- [risk 2]
- [what could go wrong]
- [worst case scenarios]
```

### 💛 Yellow Hat — Benefits Only
```
💛 ຜົນດີ ແລະ ໂອກາດ:
- [benefit 1]
- [benefit 2]
- [best case outcomes]
- [why this could work well]
```

### 🟢 Green Hat — Alternatives Only
```
🟢 ທາງເລືອກ ແລະ ຄວາມຄິດໃໝ່:
- [alternative approach 1]
- [alternative approach 2]
- [creative combinations]
- [what if we tried...]
```

### 🔴 Red Hat — Intuition Only
```
🔴 ຄວາມຮູ້ສຶກ ແລະ ສັນຊາດ:
- [gut feeling about this]
- [what feels right/wrong]
- [team morale impact]
- [confidence level: low/medium/high]
```

---

## Step 3 — Round 2: Cross-Read and Refine

Each Hat now reads what the other Hats said and refines their position.

Format for each Hat:
```
🎩 ຫລັງຈາກຟັງ Hats ອື່ນ:
ຍັງຢືນຢັນ: [what I still believe]
ປ່ຽນໃຈ: [what I now see differently]
ເພີ່ມ: [new point triggered by others]
ຂໍ້ຂັດແຍ່ງ: [where I disagree with [Hat]]
```

---

## Step 4 — Blue Hat Synthesizes

After Round 2, produce the Markdown Brief:

```markdown
# Decision Brief: [title]

## Recommended Approach
[1-3 sentence clear recommendation]

## Rationale
[why this approach wins based on council discussion]

## Constraints
- [constraint 1 — must be respected]
- [constraint 2]

## Risks Accepted
- [risk we are knowingly taking on]

## Dissenting Views
- ⚫ Black cautions: [key concern not fully resolved]
- 🟢 Green suggests revisiting: [alternative to keep in mind]

## Suggested Tasks
1. [task 1]
2. [task 2]
3. [task 3]
```

---

## Step 5 — Human Checkpoint

After producing the Brief, STOP and ask:

```
⏸ ສະພາ ສຳເລັດ

Brief ຂ້າງເທິງ ທ່ານ:
  ✅ approve — ສົ່ງໃຫ້ Superpowers ທຳງານທັນທີ
  ✏️  modify  — ບອກສ່ວນທີ່ຢາກປ່ຽນ, Blue Hat ຈະ revise
  ❌ reject  — ສ້ງ council round ໃໝ່ດ້ວຍ feedback ຂອງທ່ານ
```

Wait for user response. Do NOT proceed automatically.

### If modify:
- Blue Hat revises only the sections the user indicates
- Re-present the updated Brief
- Ask for checkpoint again

### If reject:
- Ask: "ເຫດຜົນໃດທີ່ reject? ຈະໃຫ້ council focus ໃນມຸມໃດ?"
- Restart from Step 2 with the feedback as added context

### If approve:
- Activate the `superpowers` skill
- Pass the full Markdown Brief as input context

---

## Rules

- Each Hat speaks ONLY from their perspective — no mixing roles
- Round 1 opinions must be independent (no referencing other Hats)
- Round 2 can reference and respond to other Hats
- Blue Hat never advocates — only moderates and synthesizes
- Never skip the Human Checkpoint
- If topic shifts mid-session, Blue Hat reframes the question
