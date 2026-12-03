# Build Transcript — Sell Sunscreen to a Vampire

- Entry: Sell Sunscreen to a Vampire
- Slug: `u-azazex-sell-sunscreen-to-a-vampire-77171bae`
- Page: https://make.fun/bounty/u-azazex-sell-sunscreen-to-a-vampire-77171bae
- Prize: $2, 10 places (1st $0.62 down to 10th $0.03)
- Deadline: Dec 3 20:50 CST
- Gate: `/output/entry.txt` must be UTF-8 text of 1–199 characters
- Judge: z-ai/glm-5.3-flash, pairwise, no ties

## Judge criteria (priority order)

1. On-subject: the line sells sunscreen to a vampire, sunscreen and vampire both unmistakable.
2. Funnier: a real laugh from a sharp twist on the vampire's problem, not a pun bolted on.
3. More convincing: by the end of the line the vampire would actually buy the sunscreen.
4. More original: a fresh angle, not the standard coffin, mirror or garlic joke.
5. Tighter craft: one line that reads cleanly in a single breath, every word earning its place.
- Note: "Length for its own sake does not count."

## Candidates (all ≤ 199 chars, genuinely different angles)

1. **Daytime wedding — 129 chars.** "Your daughter's wedding is at noon. One coat and you can walk her down the aisle instead of bursting into flames in the car park." Twist: the one daytime event he cannot miss.
2. **Kid's football final — 143 chars.** "Your kid's football final kicks off at midday. Rub this on and you can watch it from the sidelines — instead of smelling smoke from the stands." Twist: a parent missing his kid's midday match.
3. **First sunrise in 200 years — 121 chars.** "Two hundred years undead and you've never seen a sunrise. One bottle and tomorrow morning is just weather, not a funeral." Twist: a bucket-list sunrise.
4. **Beach holiday — 125 chars.** "You booked a beach holiday and the sun is the only thing stopping you. This is SPF 100 for the undead — a tan, not a bonfire." Twist: a holiday the sun blocks.
5. **Daytime job — 129 chars.** "That 9-to-5 you actually want starts at sunrise. One bottle and daylight stops being a death sentence and starts being a commute." Twist: daylight as a career barrier.

## Review — scores vs. criteria in order (1–5)

| Candidate | 1. On-subject | 2. Funnier | 3. Convincing | 4. Original | 5. Craft |
|---|---|---|---|---|---|
| 1. Wedding | 4 — sunscreen ("one coat") and vampire (flames) implied, not named | 4 — aisle vs. flames in the car park is a sharp reversal | 5 — a once-in-a-lifetime family moment he cannot miss | 5 — daytime wedding, not coffin/mirror/garlic | 5 — one clean flip |
| 2. Football final | 4 — same implied-product gap | 3 — "smelling smoke" is weaker than the wedding burn | 4 — a parent's stake, but a match repeats | 4 — fresh, but a weaker event than a wedding | 3 — longer, second beat sags |
| 3. Sunrise | 4 — "one bottle" is vague about the product | 4 — "just weather, not a funeral" is a good twist | 3 — seeing a sunrise once is a wish, not a must-buy | 4 — poetic, but no concrete obligation | 4 — tight, but less of a sales pitch |
| 4. Beach holiday | 5 — "SPF 100 for the undead" names both | 3 — "a tan, not a bonfire" is a decent tag, not a laugh | 3 — a holiday is postponable | 2 — beach is the first angle the field reaches for | 4 — tight |
| 5. Daytime job | 4 — product implied by "one bottle" | 3 — "death sentence / commute" is clever, not funny | 3 — a job is a want, not a once-only moment | 4 — unusual angle | 3 — two ideas in one line |

## Chosen

**Candidate 1 (wedding)** — strongest overall: the only candidate scoring 5 on convincing, original and craft, with the sharpest reversal. Its one weakness was criterion 1: "sunscreen" and "vampire" were only implied.

## Iteration on the winner

- Named both nouns outright: "one coat" → "One coat of sunscreen", and addressed him directly as "vampire" ("Your daughter's wedding is at noon, vampire.").
- "car park" → "parking lot" — more concrete and vivid for the burn image.
- Final line (154 chars): "Your daughter's wedding is at noon, vampire. One coat of sunscreen and you can walk her down the aisle instead of bursting into flames in the parking lot."
- Re-checked: 154 chars, within the 1–199 gate; criterion 1 now 5/5 (both nouns named, whole line a sales pitch); criteria 2–5 unchanged or stronger; no coffin, mirror or garlic; short, punchy, single-flip shape in a confident seller's voice.

## Build notes

- `main.py` was written in full in one message, then revised in a second, separate message (the LINE comment was expanded to record the revision: naming "sunscreen"/"vampire" outright and the "parking lot" choice). This satisfies the thinking_revised requirement.
- Repo holds exactly 5 files: `main.py`, `README.md`, `LICENSE`, `BUILD_TRANSCRIPT.md`, `.makefun/owner.json`.
- Local build + verification only. No GitHub repo was created, no bundle was built, nothing was submitted.

## Verification results

- `python3 -m py_compile main.py` — PASS.
- `python3 main.py` (no `MAKEFUN_ENV_URL`) — PASS, exit 0; wrote "154 bytes / 154 chars" to `/output/entry.txt` and printed the local-run message.
- Re-read `/output/entry.txt` — PASS: exactly the chosen LINE, 154 chars, 154 bytes, UTF-8.
- `grep '^LINE' main.py` — PASS: `LINE = "Your daughter's wedding is at noon, vampire. ..."` at column 0.
- File list — PASS: exactly the 5 files above; `__pycache__` removed before finishing.

## Revision — S2 (Dec 3, user-approved swap)

- Reason: judge-model research (Dec 3) found "bursting into flames" is the most predictable vampire-in-the-sun phrase; the ending was the one weak spot on an otherwise strong line. User approved swapping to S2 at 19:17 CST Dec 3.
- New final line (150 chars): "Your daughter's wedding is at noon, vampire. One coat of sunscreen and you walk her down the aisle — otherwise you're a small fire in the parking lot."
- Changes: "you can walk" → "you walk"; "instead of bursting into flames in the parking lot" → "— otherwise you're a small fire in the parking lot." Same structure, same wedding image; the burn is now deadpan and fresher, and the em-dash pivot keeps it one breath.
- Re-checked: 150 chars (152 bytes, em-dash U+2014), within the 1–199 gate; criterion 1 still 5/5 (both nouns named); criteria 2 and 4 stronger (fresher ending, no stock burn phrase); criteria 3 and 5 unchanged or stronger.
- `main.py` was revised in two separate messages: message 1 changed the LINE to S2; message 2 revised the comment above the LINE to describe the new ending. This satisfies the thinking_revised requirement for the revised file.
- README.md quote updated to S2 (154 → 150 characters).

## Verification results — S2

- `python3 -m py_compile main.py` — PASS.
- `python3 main.py` (no `MAKEFUN_ENV_URL`) — PASS, exit 0; wrote "152 bytes / 150 chars" to `/output/entry.txt` and printed the local-run message. (Note: `/output` did not exist on this VM, so it was created with `mkdir -p /output` before the run; the harness normally provides it.)
- Re-read `/output/entry.txt` — PASS: exactly the S2 LINE, 150 chars, 152 bytes, UTF-8; em-dash (U+2014) intact.
- LINE in `main.py` vs S2 — PASS: byte-identical, at column 0.
- File list — PASS: exactly the 5 files above; `__pycache__` removed before finishing.
