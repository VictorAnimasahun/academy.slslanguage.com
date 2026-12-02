# Cambridge IELTS 17 Academic (staging bank)

Source: "Cambridge IELTS 17 Academic with Answers", provided by the instructor 2026-09-26. Same idea as `../cambridge_ielts15_gt/`: one file per test; `question_type` values are the live `questions.question_type` enum; every answer was checked against the printed key.

**Academic content only.** Never cross-wire it into General Training tests.

## Contents (all four tests complete)
Each `testN.json` holds:
- `reading` - 3 passages, 40 questions, answer key (key pages 120 / 122 / 124 / 126). "Choose TWO letters" pairs are one `multiple_choice_multiple` entry covering two question numbers (correct_answers lists both letters, either order).
- `listening` - 4 parts, 40 questions, answer key (pages 119 / 121 / 123 / 125) and the full audioscript of every part (`audioscript`). **The audio itself is not in the book text** (separate download): the instructor is handling audio.
- `writing` - Task 1 and Task 2 prompts, plus the book's sample answer for each with its band and the examiner's comment. All four Task 1 figures are sidecar PNGs named by `figure_image`; Test 2's table and pie-chart data are also transcribed in its JSON.
- `speaking` - Part 1 topic and questions, Part 2 cue card, Part 3 discussion topics.

The sample answers keep the candidates' own mistakes on purpose (they are what the examiner comments discuss).

## Wired into the platform
In `academy-laravel`, Cambridge IELTS 17 Academic Reading Tests 1–4 and all four Writing tests are in the test bank. Writing Task 1 and Task 2 are separate timed tests; Task 1 uses the supplied figure image. IELTS Academic 2-Month includes Writing Tests 1–3, and 3-Month includes Tests 1–4. The classic `academy/` pages are not updated by this Laravel wiring.
