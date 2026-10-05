# PicMe — game spec

A party game for a friend's birthday. Everyone uploads a photo from their own
phone to fit a prompt. The photos are then shown one by one on a projector,
everyone votes on who uploaded each one, and the uploader tells the story behind it.

## Current state (already working)

- Next.js (App Router, TypeScript, Tailwind) in `~/picme`
- Supabase for database, photo storage and live updates
  - Env vars: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` (in `.env.local`, never commit)
  - Tables: `players`, `rounds`, `photos`, `game_state` (single row, id = 1)
  - Storage bucket: `photos` (public)
  - Original schema: `supabase/schema.sql` if present; schema changes must be given as SQL to run in the Supabase SQL Editor
- `/` = player page (phones): join with name, see prompt, upload photo
- `/host` = projector page: start round, QR code to join, reveal photos one by one
- Deployed on Vercel at https://picme-xi.vercel.app, deploy with `npx vercel --prod`

## Game flow (target)

1. **Join.** Players scan the QR code on the projector and enter their name.
2. **Choose the prompt.** The host picks a category, or Shuffle (random prompt from all categories).
   The prompt appears on the projector and on every phone.
3. **Upload with a timer.** A countdown starts (20 seconds). Each player uploads one photo that fits
   the prompt. When the timer ends, uploads close and the upload option disappears from phones.
4. **Slideshow.** Photos are shown one by one on the projector, in random order.
   The round's prompt stays visible on top of every photo.
5. **Voting.** For each photo, every player votes on their phone for who they think uploaded it.
   - A player can't vote on their own photo.
   - Votes stay hidden: nobody sees who voted for what.
6. **Discussion and reveal.** After voting, the group discusses out loud. The host then reveals
   who uploaded the photo, and that person tells the story behind it.
7. **Scoring.** One point per correct guess. Scores are not shown during the game,
   only as a final scoreboard at the end.

## Prompts and categories

- Prompts are grouped into categories that fit different moods (e.g. camera roll chaos,
  food, throwbacks, travel, friends, embarrassing, about the birthday person).
- Host can pick a category or Shuffle across all categories.
- Later (not now): host can create a custom category with their own prompts.

## Design

- Light pink as the main color. Rest of the visual direction still open.
- Projector page must be readable from across a room (big type, high contrast).
- Player page is mobile-first.

## Open questions

- Is 20 seconds enough to find a photo, or should the host be able to set the time?
- Does the uploader get points if nobody guesses them?
- Is there a fixed number of rounds, or does the host end the game manually?
- Final list of categories and prompts.
