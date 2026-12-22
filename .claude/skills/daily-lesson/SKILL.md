---
name: daily-lesson
description: Create today's English speaking lesson for this english-dev-log repo (Backend/DevOps workplace English for a Vietnamese learner) and record every new phrase in vocabulary.md. Use whenever the user asks what to learn today, e.g. "Hôm nay học gì", "What will I learn today?", "bài hôm nay", "next lesson", or asks to prepare / correct a daily log.
---

# Daily lesson

The user is a Vietnamese backend / cloud security engineer following the 6-week plan in `README.md` and `roadmap.md`. Each day you write one lesson file, correct their English from the previous lesson, and add the new phrases to `vocabulary.md`.

## 1. Find where they are

```bash
git status --short && git log --oneline -5 && ls daily-logs phrases
```

- Read the most recent file in `daily-logs/`, especially its "Ghi chú" (next lesson) and everything the user added: B1 sentences, "Câu đã sửa", translations, essays. Uncommitted changes are their work, so never revert them. `test.md` is their scratch file; read it only if they mention it.
- The next lesson follows the sequence, not the calendar. Skipped days don't skip lessons. The order is in `README.md` under "Chi tiết nội dung học từng ngày":
  - Thứ 2–6: 5 new phrases
  - Thứ 7: review the week, no new phrases, 4–5 minute talk
  - Chủ nhật: listen to a tech video and shadow it, plus tidy up the logs
- When a new week starts, create `phrases/week-0N-<topic>.md` with the whole week's phrases, in the same format as `phrases/week-02-code-review.md`.
- Phrases planned but not taught yet get carried into a later day and noted in "Ghi chú".

## 2. Correct their previous work

For each English sentence they wrote:
- quote it, give a natural corrected version, then a short Vietnamese reason per error
- check tone too, e.g. "nit" means optional, so "you should" contradicts it

For long essays or back-translations:
- give a table of recurring errors, then a corrected version or a list of meaning shifts
- if they translated a model text into Vietnamese, point out misunderstood words

Track repeat mistakes: check the "Sửa bài" sections of the last few logs. If an error comes back, say it was already flagged and on which date. Also praise real progress, specifically.

## 3. Write `daily-logs/YYYY-MM-DD.md` (today's date)

Write it in Vietnamese with English phrases and examples, in this order. Copy the structure of the latest lesson file.

1. **Các bước trong buổi học**: sửa bài cũ (if any), chuẩn bị, tự nói & ghi âm, Voice prompt for Gemini/ChatGPT (English, in quotes), ghi log + `git add .` / `git commit -m "log: week N <day> - <topic>"`
2. **Chủ đề**: Tuần N - Thứ X (topic)
3. **5 cụm từ hôm nay**: each with Vietnamese meaning and one example sentence
4. Optional extras: cụm đi kèm, or tone tips
5. **Phát âm**: stress, final sounds, -ed endings, linking, silent letters
6. **Bài nói 2 phút**: a model talk on the day's prompt from README
7. **Sửa bài <previous date>**: from step 2
8. **B1** (3 empty bullets, written directly in English) and **Câu đã sửa sau khi luyện nói** (2 empty bullets)
9. **Ghi chú**: priority mistakes, next lesson's phrases

Content rules:
- Examples, Voice prompts and model talks must use the user's real work context, taken from their B1 sentences and earlier logs. So far that includes: GuardDuty and AWS security, a CVE patch regression in the payment service and order API, RDS → Aurora with RDS Proxy, the original dev having left, a client changing requirements, and an OrderController coupled to the payment gateway.
- The Voice prompt also makes them reuse 2–3 phrases from earlier lessons.

## 4. Update `vocabulary.md` (always, on every lesson day)

Keep this file minimal: English words and phrases only, one bullet each, under a `## Week N: <topic>` heading. No meanings, examples, dates, tables or Vietnamese.

- Append the day's new phrases, plus any useful new word that came up in the lesson or corrections, to the current week's list. Start a new heading when a new week starts.
- Skip anything already in the file.
- Review days (Thứ 7) and listening days (Chủ nhật) usually add nothing.

## 5. Finish

- Don't commit; the user commits after practicing. Give them the commit command.
- Reply in the language the user asked in. Keep the chat reply short:
  - today's topic and the 5 phrases
  - what the Voice prompt does
  - 3–4 key corrections from their last work
  - the commit command
  - links to the lesson file and `vocabulary.md`
