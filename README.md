# TBW System 1
### Think-Build-Watch System v1

> ລະບົບ AI workflow ທີ່ໃຊ້ multi-agent pipeline ໃນການພັດທະນາ software
> ປະກອບດ້ວຍ: **ສະພາ Six Hats Council** + **Superpowers Pipeline** + **Council Review** + **Claude Office Visualizer** + **Hooks**

---

## ລະບົບເຮັດວຽກແນວໃດ

```
Human ອະທິບາຍ task
       ↓
🔵 ສະພາ (Six Hats Council) — Think
   6 AI roles ວິເຄາະ requirements ຮ່ວມກັນ
   → ສ້າງ Markdown Brief
       ↓
Human approve Brief
       ↓
⚡ Superpowers Pipeline — Build
   7 ຂັ້ນຕອນ: Clarify → Tasks → Parallel Agents → TDD → Self-review
   → Code ທີ່ຜ່ານ tests
       ↓
🔍 Council Review — Watch
   3-Hat check: Black (risk) + Yellow (value) + White (completeness)
   → APPROVED ຫຼື ກັບໄປ Superpowers
       ↓
👁️ Claude Office Visualizer
   Real-time pixel art ສະແດງ agent activity ຜ່ານ Hooks
```

---

## ອົງປະກອບ (Components)

| Component | ໄຟລ໌ | ໜ້າທີ່ |
|---|---|---|
| ສະພາ Six Hats Council | `skills/sapa/SKILL.md` | ວິເຄາະ + ອອກແບບ + ສ້າງ Brief |
| Superpowers Pipeline | `skills/superpowers/SKILL.md` | ລັນ 7-stage TDD pipeline |
| Council Review | `skills/council-review/SKILL.md` | ກວດ output ຫຼັງ execution |
| Claude Office Hooks | `hooks/settings-hooks.json` | ເຊື່ອມ Claude events → Visualizer |

---

## ການຕິດຕັ້ງ (Install Guide)

### ສິ່ງທີ່ຕ້ອງມີກ່ອນ
- [Claude Code](https://claude.ai/claude-code) ຕິດຕັ້ງແລ້ວ
- Claude API key (Pro ຫຼື higher)
- Node.js 18+

### ຂັ້ນຕອນທີ 1 — Clone repo

```bash
git clone https://github.com/Khamphang/tbw-system.git
cd tbw-system
```

### ຂັ້ນຕອນທີ 2 — Copy skills

**Windows:**
```bash
mkdir -p ~/.claude/skills
cp -r skills/sapa ~/.claude/skills/
cp -r skills/superpowers ~/.claude/skills/
cp -r skills/council-review ~/.claude/skills/
```

**Mac / Linux:**
```bash
mkdir -p ~/.claude/skills
cp -r skills/sapa ~/.claude/skills/
cp -r skills/superpowers ~/.claude/skills/
cp -r skills/council-review ~/.claude/skills/
```

### ຂັ້ນຕອນທີ 3 — ຕັ້ງ Hooks (ສຳລັບ Claude Office)

ເປີດ (ຫຼືສ້າງ) `~/.claude/settings.json` ແລ້ວ merge hooks ຈາກ `hooks/settings-hooks.json` ເຂົ້າໄປ.

ປ່ຽນ `/path/to/claude-office-hook` ໃຫ້ເປັນ path ຈິງຂອງ `claude-office-hook` ໃນເຄື່ອງທ່ານ.

> Claude Office Visualizer ຕ້ອງ setup ແຍກຕ່າງຫາກ — ເບິ່ງ [Claude Office repo](https://github.com/claude-office/claude-office)

### ຂັ້ນຕອນທີ 4 — ທົດສອບ

ເປີດ Claude Code ແລ້ວພິມ:

```
/council
```

ຖ້າ ສະພາ ຕອບສະໜອງ — ລະບົບພ້ອມໃຊ້ງານ.

---

## ວິທີໃຊ້ງານ

### ເລີ່ມ session ໃໝ່

```
ຂ້ອຍຢາກ [ອະທິບາຍ task]
```

Claude ຈະ activate ສະພາ ອັດຕະໂນມັດ ຖ້າ task ຊັບຊ້ອນ.

### ບັງຄັບໃຊ້ Council

```
/council — ເປີດ ສະພາ Six Hats ທັນທີ
```

### ບັງຄັບໃຊ້ Superpowers

```
/superpowers — ລັນ pipeline ທັນທີ (ສຳລັບ task ງ່າຍ)
```

### ກວດ output

```
/review — ລັນ Council Review ທັນທີ
```

---

## Flow ໂດຍຫຍໍ້

```
/council → approve → (Superpowers ລັນອັດຕະໂນມັດ) → /review
```

---

## ສິ່ງທີ່ລະບົບນີ້ບໍ່ໄດ້ເຮັດ

- ບໍ່ replace human judgment — Human ຍັງຕ້ອງ approve ທຸກ Brief
- ບໍ່ deploy ໂດຍບໍ່ຖາມ — ທຸກ destructive action ຖາມກ່ອນ
- ບໍ່ guarantee bug-free code — ຍັງຕ້ອງ test ໃນ device ຈິງ

---

## Roadmap (TBW System 2+)

- [ ] Memory-aware Council (ໃຊ້ project memory ໃນ Six Hats)
- [ ] Auto skill-selection based on task type
- [ ] Claude Office v2 — 3D visualization
- [ ] Multi-project Council sessions

---

*TBW System 1 — Built by [Khamphang](https://github.com/Khamphang) using Claude Code*
*ລະບົບສ້າງຈາກ AI, ໂດຍ AI, ເພື່ອ AI-assisted development*
