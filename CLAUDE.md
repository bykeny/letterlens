# CLAUDE.md — LetterLens

Project: LetterLens, a Chrome web app for the #BuildHybridAI 2026 hackathon (Firebase AI Logic hybrid inference).
Deadline: Nov 30, 2026, 14:00 PST (Dec 1, 00:00 Tallinn).

## Before coding
- Read `docs/BLUEPRINT.md` fully at the start of every session. It is a LOCAL-ONLY file listed in `.gitignore`: never stage it, never suggest `git add` for it, never link to it from the README or any committed file, and never quote it verbatim in committed docs. The Hybrid Inference Routing Matrix in it is law.
- Where the blueprint's code disagrees with the real SDK types (`node_modules/@firebase/ai`), trust the types, tell me the difference, and propose a fix to the blueprint.

## Git rules (strict)
- NEVER run `git commit`, `git push`, `git merge`, `git rebase`, `git reset`, `git tag`, or anything else that creates commits or changes history/remotes.
- NEVER add yourself as author or co-author, and never add "Co-Authored-By" or "Generated with Claude" lines anywhere.
- You MAY run read-only/local git commands: `git status`, `git diff`, `git log`, `git branch`, `git show`, `git remote -v`.
- You MAY run `git add` only if I ask. Otherwise leave staging to me.
- At the end of every task, give me the exact commands to run myself, in a code block, for example:
  ```
  git add <files>
  git commit -m "<short conventional message>"
  git push
  ```
  Use conventional commit messages (feat:, fix:, chore:, docs:, test:). Keep them short and in plain English.
- Before suggesting `git add`, check that `.env`, debug tokens, and real letters are not included.

## Privacy invariants (never break)
- Raw letter text/images may only go to a model created with `InferenceMode.ONLY_ON_DEVICE`. Enforce this with a runtime assert in `src/lib/router.ts`.
- Every model call goes through `router.runTask()`. Never call `generateContent` anywhere else.
- Firestore stores only redacted data. Raw text and the token map stay in IndexedDB.
- Never fall back silently to the cloud with raw content. Show the consent screen instead.

## Code rules
- TypeScript strict. Small, single-purpose files. Follow the folder structure in the blueprint.
- Only fictional sample data in `samples/`. Never use real personal data.
- Never commit or print `.env` values or App Check debug tokens. Read config only through `import.meta.env`.
- After each task run `npm run typecheck && npm test` (and `npm run build` when UI changes) and report the result.
- Do one block/step at a time, then stop and summarize: what changed, how to test it, and the git commands for me.
- If something needs the Firebase console or Chrome settings, tell me the exact steps instead of guessing.
