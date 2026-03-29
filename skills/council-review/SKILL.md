---
name: council-review
description: Activate a lightweight 3-Hat council review after Superpowers completes execution. Checks output quality, risk, and alignment with the original decision. Triggers automatically after Superpowers Stage 7, or manually with /review command.
allowed tools: Read, Glob, Grep, Bash
---

# Council Review — Lightweight Post-Execution Check

## When This Skill Activates
- Automatically after Superpowers Stage 7 completes
- User types `/review` or asks for a review of completed work

---

## Input

Receives the Superpowers completion summary:
- What was built
- Files modified
- Tests added/passing
- Original Brief or task description

---

## Step 1 — Three Hats Review

Run 3 focused Hats (not a full 5-Hat council — keep this fast):

### ⚫ Black Hat — Risk Check
```
⚫ ຄວາມສ່ຽງຫລັງ execution:
- [Does output match the Brief?]
- [Any regressions or broken adjacent code?]
- [Security concerns introduced?]
- [Edge cases not handled?]
Verdict: PASS / FAIL
```

### 💛 Yellow Hat — Value Check
```
💛 ຄຸນຄ່າທີ່ໄດ້ຮັບ:
- [Does the output deliver what was promised?]
- [Is it better than before?]
- [Does it solve the original problem?]
Verdict: PASS / FAIL
```

### 🎩 White Hat — Completeness Check
```
🎩 ຄວາມຄົບຖ້ວນ:
- [Are all tasks from the Brief completed?]
- [Are tests present for new logic?]
- [Are there TODOs or stubs left behind?]
Verdict: PASS / FAIL
```

---

## Step 2 — Tally Results

```
📊 Review Results:
⚫ Black:  [PASS / FAIL]
💛 Yellow: [PASS / FAIL]
🎩 White:  [PASS / FAIL]
```

---

## Step 3 — Decision

### If ALL 3 PASS:
```
✅ Council Review: APPROVED

ງານສຳເລັດ. ທຸກ Hat ຜ່ານ.
[Optional: 1-line observation about quality]
```
→ Done. No further action needed.

### If ANY FAIL:
```
⚠️ Council Review: NEEDS REVISION

Hat(s) that failed: [list]
Issues:
- [specific issue 1 from failing Hat]
- [specific issue 2]

Returning to Superpowers with these notes...
```
→ Activate `superpowers` skill again, passing the specific issues as input context.

---

## Rules

- This is a fast check — not a full ສະພາ session
- Only 3 Hats: Black, Yellow, White
- Each Hat gives a single PASS or FAIL verdict with brief notes
- If any Hat fails, return to Superpowers with specific actionable notes
- Never approve if tests are missing for non-trivial logic
- Never approve if the output doesn't match the original Brief
