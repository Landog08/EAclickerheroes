# EAclickerheroes

Audit Idle: an idle clicker game for IRS Special Enrollment Examination (EA) prep.

Hire tax-office heroes for passive damage. Only correct answers break boss seals, release offline earnings from escrow, and earn ascension credits, so idling alone stalls at the first boss.

## Play
Open `index.html` in a browser, or enable GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root).

## Load your question bank
Click **Load question bank** and upload or paste CSV, TSV, or JSON. Columns are matched by name:

| Field | Accepted column names |
|---|---|
| Question | `question`, `prompt`, `stem` |
| Choices | `A`–`F`, `Option A`, `choice1`…, or one `choices` column split by `\|` |
| Answer | `answer`, `correct`, `key` (letter, number, or exact choice text) |
| Topic (optional) | `topic`, `domain`, `section`, `category` |
| Explanation (optional) | `explanation`, `rationale`, `citation` |

The bundled demo questions are samples only. Progress is saved in the browser's localStorage.

## Mechanics
- **Bosses** (every 5th zone): 3+ seals and a 120-second timer. A correct answer breaks a seal, a wrong answer restores one, and heroes can't damage bosses.
- **Correct answer:** instantly kills a normal monster for a 15× gold bounty, with a streak bonus up to ×3.
- **Wrong answer:** −10% gold, and heroes deal half damage for 20 seconds.
- **Offline earnings** (up to 8 hours): claim 25%, or answer 3 previously missed questions correctly to release 100%.
- **Ascend:** requires zone 10 or higher and 80%+ on your last 20 answers. Credits come from your best zone and newly mastered questions, and each credit adds +10% to all damage and bounties.
