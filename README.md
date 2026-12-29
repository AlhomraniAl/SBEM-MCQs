# SBEM MCQs

An interactive question bank of **1,208 emergency medicine multiple-choice questions** with 230 clinical figures (ECGs, X-rays, CTs, ultrasounds, photos). The questions were compiled from 25 SBEM assessment recall files (2019–2026) and the 2026-27 Quiz 1, with duplicates across years merged.

## Using it

Open `index.html` through a web server, or turn on GitHub Pages (Settings → Pages → Deploy from branch → `main` / root) and open the site.

- **Study mode:** answer, then see the correct option, how the source marked it, an explanation where the source had one, and every exam it appeared in.
- **Timed exam:** countdown, a question grid, a score by section, and one click to redo the ones you missed.
- **Filters:** section, exam or year, answer-key reliability, unseen questions, your mistakes, flagged questions.
- **Browse:** full-text search across all questions.
- **Progress:** done and accuracy per section, flags and personal notes. Outside Claude, progress is saved in your browser only.

Keyboard: A–E or 1–5 to answer, ← → to move, F to flag, Enter for next.

## Answer reliability

Each answer shows how it was marked in the source:

- **Typed, corrected, highlighted or handwritten:** marked by the source author.
- **Selected:** only the option a resident chose during the exam. Not a verified key.
- **Claude:** no answer was marked in the source (mostly the 3rd and 5th Assessments 2026), so Claude answered it and gave its confidence.

Every question has a short explanation: written by Claude, except for the 2026-27 Quiz 1, whose explanations come from the quiz file itself. Any note from the source file is shown separately. In 33 questions Claude's reading differs from the answer the source marked. Those show a "Claude's note" with the option it favours and why.

Where different files marked different answers, the question shows a warning listing each one. These are recalls, not an official answer key. Check doubtful items against Rosen or Tintinalli.

## Sections

| Section | Questions |
|---|---|
| Cardiology + Arrhythmia | 133 |
| Resuscitation | 104 |
| Pulmonary + Critical respiratory care | 45 |
| Neurology + Neurosurgical | 50 |
| Gastrointestinal + Hepatobiliary | 42 |
| Infectious diseases + Sepsis | 69 |
| Trauma | 119 |
| Orthopedics | 82 |
| Toxicology | 73 |
| Environmental | 28 |
| Endocrine + Electrolytes | 59 |
| Nephrology | 17 |
| Hematology and Oncology | 58 |
| Dermatology | 15 |
| ENT | 51 |
| Ophthalmology | 29 |
| Urology | 14 |
| Psychiatry | 25 |
| OB/GYN | 70 |
| Pediatrics | 125 |

## Files

- `index.html`: the app (plain HTML, CSS and JavaScript, no build step)
- `questions.json`: all questions, one record per line (`s` section index, `stem`, `o` options, `a` answer, `b` answer basis, `e` explanation, `x` source note, `d`/`bb` Claude's disagreement note and favoured option, `cf` Claude's confidence, `fig` figures, `c` source conflict, `r` review note, `src` sources)
- `figs/`: question figures
