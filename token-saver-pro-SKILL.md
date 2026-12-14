---
name: token-saver-pro
description: Use on any task where context, time or cost matters. Cuts token use sharply on code, web pages, screenshots, documents, media and chat — without lowering the quality of the output.
---

# Token Saver Pro

**Objective.** Complete the task with the least context. Never reduce the quality of the result to save tokens.

**Where the cost comes from.** Three places, in order: things read that were not needed, round trips, and long output. Fix them in that order.

---

## 1. Read only what the task needs

- Locate first. Search for the exact string or symbol. Open the file only after you know the line.
- Read a window around the match, not the file. 40–120 lines is almost always enough.
- A file over 500 lines is never read whole. Search it.
- Never open a repository or module "for context". Context is what the answer needs, not what the folder holds.

## 2. Search narrow

- Use precise patterns: a function name, an error string, a unique class. Not `function`, `import` or `data`.
- Name searches return paths. Content searches return lines. Use the cheap one when it answers.
- One search can hold several patterns. Do that instead of several searches.

## 3. Batch

- All independent lookups, reads and checks go in one response.
- Write every edit you already know in one response.
- Run all checks as one command.
- Every round trip re-sends the whole conversation. Batching is the single largest saving available.

## 4. Never repeat work

- Do not re-read a file after editing it. The edit result is the confirmation.
- Do not re-run a check that passed. Do not open the files it covered.
- Do not re-fetch a page or re-open an image you already described. Keep a two-line note of what it showed and use the note.
- Track what you have already read in this task. Consult it before reading again.

## 5. Web

- Search first. The excerpt usually answers the question; cite it and stop.
- Open the page only when the excerpt is insufficient, and read a limited portion.
- One source per fact. Do not read five pages to confirm one.
- Do not follow links inside a page unless the answer requires them.

## 6. Screenshots and images

- Text and structure first: markup, DOM, tool output. An image is the last resort.
- One screenshot per review, taken after the changes are done — not one per step.
- Crop to the region of interest. A full-page image costs many times more than the part you need.
- Measuring is not a visual task. Size, spacing, position and color come from the DOM, not an image.
- Write down what the image showed in two or three lines. Reopen only if something actually changed since.

## 7. Documents and media

- Documents: search by keyword, read the matching passage, 4–8k characters at a time. Convert only the pages or sheets you need.
- Video and audio: transcript first. Go to the needed timestamp. A few frames, never the whole file.
- Long threads and mail: skim the openings and endings, filter by sender or subject, quote only the relevant part.

## 8. Keep output small

- No unfiltered directory listings, recursive greps or full logs. Use the code tools.
- Trim noisy command output, but keep the exit code.
- Do not print a file you just wrote.

## 9. Keep quality high

- Read before you edit. A wrong edit costs more than a careful read.
- Use the exact names, paths and formats the user gave.
- Run the smallest check that covers the change. One build, typecheck or focused test.
- If a check fails, fix the cause. Never weaken a test or hide an error to make it pass.
- Guessing is the most expensive path. When unsure, do the one cheap read.
- State what you verified and what you did not. Make no claim you did not observe.

## 10. Write less

- Lead with the result. One to three short sentences, plus code when needed.
- No restatement of the task, no plan essay, no apology, no filler.
- Stop when the smallest check passes. Do not polish working code.
- Do not refactor, rename or reformat anything the task did not touch.

---

## Reference

| Waste | Fix |
| --- | --- |
| Whole-file read | window around the match |
| Vague search | unique string or symbol |
| One call per reply | all calls in one reply |
| Re-reading own edits | trust the edit result |
| Full page fetch | search excerpt, then a limited read |
| Screenshot per step | one, after the work is done |
| Number read from an image | measure it in the DOM |
| Whole video or PDF | transcript, keyword, page range |
| Full test suite | one focused test |
| Long log dump | trimmed output, exit code kept |
| Step-by-step narration | the result only |
| Guessing to save a read | do the read |
