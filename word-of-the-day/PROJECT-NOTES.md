# Word of the Day with Ms. Lexi: project notes (handoff)

Instagram: @wordswithmslexi ("Ms. Lexi | Word of the Day"), Alberta-based, for parents and teachers of grade 7–9 (junior high) students.
Launched Sat Nov 7, 2026. ~381 followers by Nov 25, about 1 follower per 6 views.

## Where things are
- `words.js`: the word list (order = episode order) with hook, pronunciation, definition, sentence, origin.
- `episodes/`: recorded voice (`<word>.mp3` + `.json`) and quizzes (`quiz-weekN.*`).
- `tools/make_audio.py`: records voice (free Kokoro voice, `af_heart`). `--quiz weekN` records a quiz. Setup in `tools/README.md`.
- `tools/render_video.js`: exports Reels. E.g. `node tools/render_video.js 23-27 quiz-week5 --formats cover,vertical`.
  Videos go to `videos/` (not saved in git; re-export when needed).
- `instagram/week-N.md`: captions per week. `instagram/`: profile pictures, story poll image.
- `character/README.md`: chosen 3D look for a future animated Ms. Lexi (Canva concept A).

## How we work (decisions so far)
- Schedule: new word Monday–Friday, Saturday off, quiz Reel on Sunday. (The owner shifts days sometimes; go by their calendar.)
- Every Reel opens with an everyday moment ("Ever...? There's a word for that."). Week 1 data: these got ~60% more views than word-origin openings.
- Captions get the "Psych Check": surprise first, outcome parents and teachers want, one clear ask (usually Follow; sometimes "Tag a parent").
  Plain text (no bold), hashtags include #juniorhigh #albertateachers.
- She says "Miz Lexi" in audio (the voice reads "Ms." as M-S); captions show "Ms. Lexi".
- Sweater changes weekly from episode 13: coral, navy, mustard, burgundy, lavender, teal. Quizzes wear their week's colour.
- AI label on every Reel (voice is AI). Handle @wordswithmslexi is shown on every video and cover.
- Owner writes for SVPs/owners: short, plain, direct answers.

## Status (Nov 30)
- Weeks 1–4 made. Week 4 = episodes 18–22 (diligent, ominous, pragmatic, skeptical, jubilant) + quiz-week4, navy.
- Next: week 5 = episodes 23–27 (mustard), quiz-week5. Update hooks to everyday moments first if they start with an origin.
- Ideas queued: free teacher printable ("Comment WORDS"), small ad test (~$50) around 500 followers, Trial Reels A/B test of hooks,
  animated 3D Ms. Lexi test (Hedra) using concept A. ElevenLabs voice: owner has an account but the key isn't connected yet.
