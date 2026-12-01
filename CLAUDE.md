# Dansk — notes for Claude

Danish learning web app, live at https://isolatedroutes.github.io/broen.
Owner is not a coder: explain things in short, plain English.

## Release workflow (owner's standing instructions)
1. Make and test the change.
2. Send the owner the updated project (zip, without `node_modules`) to
   download first, so they have it even when away from their computer.
3. Ask whether to push. Push to GitHub **only** when the owner says so.
4. After pushing, remind them `git pull` keeps their computer's folder in sync.
5. Standing rule: whenever the owner needs to type something in Terminal, give the exact commands to paste, in one code block (never just "run git pull"). After a push to be tested on the phone: `git checkout -- ios/App/CapApp-SPM/Package.swift`, `git pull`, `npm install`, `npm run cap:sync`, `npx cap open ios`.

## Never lose saved progress
Progress = known / starred / hidden marks, notes, the owner's own cards and
categories, and study settings (verbForms, nounOptions, studySettings: the
Study screen's category, levels, Unknown / Starred filters and direction). Every
update — and any future App Store or desktop version — must keep it.

- Never delete or overwrite a saved card in a migration. Renaming a built-in
  word goes through `VOCAB_CORRECTIONS` / `VOCAB_TRANSLATION_CORRECTIONS`
  (old text → new), which merges progress; a renamed grammar lesson lists its
  old name in `was`.
- Words dropped from the built-in list are left in place on devices that
  already have them, except retired starter cards the person never touched
  (not known/starred/hidden/noted/practised), which are purged quietly
  (`purgeRetiredStarters`). Translation changes to starter cards apply only
  if the person hasn't edited the back (`migrateStarterTranslations`).
- One-time migrations are guarded by a version key in storage
  (`categoryLayout`, `grammarVersion`) that is only written after the
  migrated data saved successfully. Bump the version to re-run one.
- `snapshotProgress` / `restoreProgress` wrap all startup migrations and put
  back any mark, note or own card a migration loses. Keep them last in the
  pipeline.
- Built-in cards the owner deletes are remembered in `deletedStarterCards`
  so they aren't re-added.
- Unreadable saved data is moved to `cards_unreadable_<time>`, never
  overwritten.
- Saved data lives in IndexedDB (database `dansk`, store `kv`). On first
  run everything in localStorage is copied over, read back and compared;
  only then is `__legacyCopied` set. The localStorage copy is left in place
  as a backup. If IndexedDB is unavailable, saves fall back to
  localStorage, then memory. A failed IndexedDB write is reported, never
  redirected elsewhere. The deck is read with `storeGetStrict` at startup:
  if it can't be read, the app shows "couldn't be opened" and changes
  nothing. A native wrapper should store data in the
  platform's persistent storage behind `storeGet` / `storeSet`.
- Saves are queued in order; a change saved in another tab reloads this one
  (BroadcastChannel).
- Backups include settings; restoring an old backup resets the migration
  keys and restarts, so it is upgraded like any old deck.
- A native app wrapper (App Store / desktop) has its own storage: carry data
  over with the backup file (or read the old storage on first launch), and
  use the platform's persistent storage, not a plain WebView localStorage.

**Before every release run** `python3 tests/upgrade_test.py` (compares
against `origin/main`) and `python3 tests/smoke_test.py`, `python3 tests/e2e_test.py`
(edit, backup, wipe, restore, offline) `python3 tests/secrets_test.py` (AI keys) and `python3 tests/voice_test.py` (spoken-Danish message) `python3 tests/settings_test.py` (Study choices survive a restart) `python3 tests/fresh_test.py` (new own cards come back soon) `python3 tests/sentence_test.py` (lightbulb "In a sentence", Add as card, Sentences & phrases) and `python3 tests/lightbulb_test.py` (ready-made lightbulb answers) and `python3 tests/icloud_test.py` (iCloud sync, with a pretend iCloud) and `python3 tests/share_test.py` (Share to Broen, with a pretend share folder) and `python3 tests/addcard_test.py` (one-box Add a card) and `python3 tests/analyze_test.py` (Analyze sentence, shorter Backup) and `node tests/json_loose_check.mjs` (a cut-off AI answer still parses) and `node tests/srs_check.mjs` and `node tests/sync_check.mjs` (smart review, word order, sync); only ship when all print ALL PASSED.

## Page layout (Add, Assistant, Library)
Shared pieces in `src/components/layout.jsx`: `PickMenu` (a dropdown like Study's), `Stage` (centres the
group between header and tab bar), `BigCard`, `PillButton` (terracotta = main action, white = secondary),
`ActionRow`. No page titles; the dropdowns say where you are. Add: "Word or sentence / Grammar lesson"
dropdown, one card: Danish and English boxes on ONE screen, a short "Categorize" button that opens "Sort this card", "Look up" and "Add card". Assistant: three mode pills (Chat, Text, Photo); Text is one big box with three side-by-side buttons in their own colours (Translate green, Analyze sentence purple, Extract text rust), all in ONE `TextExtractPanel` and one box of text. ChatView uses one wrapper for all modes so switching never remounts a panel (that would wipe typed text and shared text). Library: Study-style
Filters / A–Z buttons above one cream list card (search inside it). Ask (entry field inside the card), Text and Photo are all one 340px card with the pills centred above and a reserved row below, so nothing jumps. Not yet restyled: the pop-ups (Backup, AI settings) — planned next, to one fixed size.

## Add a card (one screen)
One screen for words and sentences (`src/views/AddCardView.jsx`, logic in `src/lib/addLookup.js`): a Danish box, an English box, a short "Categorize" button, and two pills "Look up" and "Add card". Fill both sides by hand and Add card needs no AI. "Look up" is ONE AI call (only when tapped) that fills whichever side is empty (sides already typed stay as typed), plus topic, word type, level and level-up forms; it is hidden once the AI has filled the card. "Categorize" opens "Sort this card" (a centred overlay of single-tap pills: word / phrase or sentence, word type, level, topic, "New topic", "+ Add a note"). Word vs sentence is worked out (`cardTypeFor`: ends with . ? ! or 4+ words after a leading en/et/at = sentence); the learner's own pick in the panel wins (`kind`). A hand-typed card has no level-up forms. The existing "Clear" link (reserved row, visibility toggled) replaces any
The reserved "Clear" link (visibility toggled) empties the screen. Things the learner picked by hand are never overwritten by the AI. No dropdown
menus on this screen except the top "Word or sentence / Grammar lesson". Grammar lessons (first dropdown) are ONE card that looks the same empty or filled: a lesson name box, an explanation box, an optional "+ Add a note". Two pills: "Generate lesson" (AI icon; ONE AI call that uses the name box as what the learner wants to learn and fills in the name and explanation; the AI's 3 example sentences are saved with the lesson but not shown or edited) and "Add lesson" (works by hand, no AI). Test: `tests/addcard_test.py`.

## Smart learning (level-up)
Owner wants smart learning without new features, buttons or gamification.
- A word marked known never comes back as itself. It returns once in each
  other form, one level above the word: verbs past + perfect (from the
  tense columns), nouns "the …" + plural, adjectives comparative +
  superlative (WORD_DATA columns 10–11, `upDa` / `upEn`, forms checked
  against the Stavekontrolden dictionary). 3 days after known, then 7.
  Seeing a form counts; nothing takes "known" away. Card fields: `upStage`,
  `upDue`. At most 12 per session, about 1 card in 5, placed early.
- Phrases built on a known word come earlier in a session.
- Cards the owner adds (typed, from a photo, or from the Assistant) come back
  soon and often while new (`src/lib/fresh.js`): the 10 newest from the last
  3 days are placed 3 times in the first ~30 cards, spaced out; cards from the
  last 2 weeks are twice as likely; then ordinary. Known cards still never
  return as themselves.
- AI examples are built from the learner's known words (`knownWordsHint`).
- The lightbulb popup starts with "In a sentence": the AI's example (part of the
  word-insight reply) or the card's first saved example (works offline), with
  "Add as card" making it the learner's own sentence card. Phrases, sentences
  and lessons don't get one. The AI is told the word's level so the sentence
  is as simple as the word. Sentence cards are found in Study's and Library's
  "Sentences & phrases" entry (`SENTENCES_FILTER`, a filter, not a stored
  category) and also stay in their topic. Rule (`src/data/sentenceCards.js`):
  every card of type "sentence", plus any word card of more than one word
  after dropping a leading en/et/at. Short "at + verb" phrases ("at gå glip
  af") stay with the verbs; "at" phrases with 4+ words after it (idioms) count.
  Nothing saved changes.

## Smart review (no buttons, one endless stream)
There are no sessions. In Unknown mode Study is one stream that carries on after
the app closes. Nothing to press: what the learner does decides when a card returns.
- Card fields (`src/lib/srs.js`): `srsN` looks, `srsLvl` step on the ladder (20 min,
  1, 3, 7, 16, 35, 80, 180 days), `srsDue`, `srsAt`, `srsSkips`.
- Signals: swipe past without flipping = skipped (back in 1 to 7 days, more each time);
  flip within 2.5 s = easy (jumps two steps); 2.5 to 8 s = normal (one step);
  8 to 30 s = effort (same step; if new, back in the stream a few cards later);
  lightbulb or Ask = wants it (two steps back, soon). Over 30 s is ignored. Starred
  cards come back sooner. Known cards leave the stream (level-up forms as before).
  Going Back to a card and level-up/welcome/lesson cards are not recorded.
- `planBatch`: about 1 card in 3 is a new word, always; reviews fill the rest (most
  overdue first; a big backlog is capped at half). After 3+ days away: at most 8
  reviews, starting with two new words. The stream extends itself when 6 cards are left.
- Order of new words (`src/lib/learningOrderCore.js`, wired in `learningOrder.js`):
  Basic first with the next level mixing in; topics interleaved; hej / ja / tak etc.
  held back; the learner's own cards first; a compound moves up when the learner
  knows either part (`COMPOUND_PARTS`, detected from the word list); phrases built on
  a known word move up. The compound card just shows its translation.
- Marks are saved in small batches (`updateCards` in App.jsx, no `progressAt`), and on
  leaving the app. They travel in iCloud sync (`s` array; the newest look wins) and
  survive migrations (`mergeProgress`). With Unknown off, Study keeps the old shuffle.
- Own cards: `upForms` ([{da,en}], `src/lib/ownFormsCore.js`) come back inside the SAME AI answer
  that makes the card (photo extract and translate, text vocabulary and translate of 1-2 words,
  Assistant cards and "Save as card"); `FORMS_RULE` is added to those prompts, `formsField`
  cleans the answer. Never an extra AI call. A card typed in by hand has no forms, so no
  level-up. They give own words level-up forms like built-in ones. The lightbulb answer of an
  own card is saved on it (`insight`) the first time it is opened (instant and offline
  after); it is not synced (each phone keeps its own); it and `upForms` are dropped if the
  front or back is edited. With Unknown off, known cards appear at about 1 in 4 of their normal rate.
- Tests: `node tests/srs_check.mjs`.

## Ready-made lightbulb answers
Built-in words can carry a ready-made lightbulb answer (forms, explanation,
related words, level-matched sentence) so no AI call or key is needed. They are
files `lightbulb/<first letter>.json` (leading en/et/at ignored; æ ø å = ae oe aa),
keyed by `frontKey`, fetched only when a lightbulb opens (`src/lib/lightbulb.js`).
Words with no entry, and the learner's own cards, use the live AI call as before.
`scripts/prepare-www.mjs` copies `lightbulb/` into the iPhone app. Written to the
same quality as the live answer; do not shorten. Covered: all words at every level (Basic, Intermediate, Advanced, Expert; 8,002 entries), each written then independently reviewed (about 4 in 10 cards were corrected by the reviewer) and all following the quality bar below; only the learner's own cards and words with no entry use the live AI call. Checked by
`tests/lightbulb_check.mjs` (keys, files, shape).

### Lightbulb answer quality bar (owner's rules; the model card is "hvad")
Gold standard: `lightbulb/h.json` → "hvad". Every example makes sense and adds
something; nothing is repeated; right length. New and live-AI answers must match it:
- Correct, clear English: comma after an opening phrase ("For the sport, you leave out en"), none inside a clause ("To say what you are, use…"); American spelling; one idea per sentence.
- Opens `"X" means "meaning".` (en/et kept: `"En dukke" means "a doll"`).
- Every other Danish word/phrase has its English right beside it.
- Quotation marks around the opening word, the English meanings after "means", EVERY Danish phrase or sentence (with the English in (brackets) right after: "Vi sidder ved bordet" (We sit at the table)) and any Danish word talked about as a word (a look-alike or alternative: "en vante" (a mitten); both sides when saying what it means: "over" means "past"). Only the parts a word is built from stay unquoted (from sol (sun) and briller (glasses)). (Nov 14: the earlier "examples unquoted" rule is gone.)
- Teaches with short translated example contrasts ("hvad" vs "hvem"), never abstract descriptions.
- Only facts about the word itself: no trivia, no usage fluff, no "learn it as…", no vague
  contrasts with English, no ending mechanics (-t/-e/doubling), no grammar jargon.
- Nothing already in the forms list or the related list is repeated; other words are mentioned
  only to prevent a real mix-up, show how a word is built, or show a usage contrast.
- Related words must be truly related: same word family, a real look-alike/mix-up, a true opposite or synonym, or a linked partner in a small set. Never a word that only appears in the sentence or shares a topic, and never a piece of the card's own phrase (not 'at tage' or 'medicin' on 'at tage medicin'); the test enforces this. A related word must also not already appear in the explanation (the list must add new words; test enforced). Always 3 or 4 items (the test enforces it): if the word family is small, use a true opposite/synonym, a look-alike, or members of the same small set. All Basic and Intermediate lists follow this rule (test enforced).
- Every claim agrees with the card's own forms/related/sentence; uncertain rules are softened or left out.
- The explanation must tell something real about the word (what it is or does, where it is used, a mix-up, how it is built); example sentences only support that and never replace it. The "In a sentence" box holds the best defining context (what it is made of or used for, where found, what it contrasts with), never an incidental action: "Hvert stykke i gulvet er en planke" (Each piece in the floor is a plank), not "carrying a plank into the house". A defining example never sits in the explanation and the box at once. All Basic and Intermediate cards were audited against this; new and live-AI answers must follow it (`WORD_INSIGHT_SYSTEM_PROMPT`).
- No second example sentence in the explanation unless it adds something new that the forms list and the "In a sentence" box do not show (a real contrast, a different use, a surprise). A repeat of the same meaning ("I forgot my bike lock") is cut. Better: explain how a small part works so it helps with other words (for "at runde op", how op works, with at skrive op / at ringe op), or say nothing more. Short explanations are fine.
- Saying only what a word is built from is not enough ("En cykellås" means "a bike lock". It is built from cykel and lås.). The explanation must also teach something real: what it is used for, a mix-up with a look-alike, how a part works and where else it appears, a nuance with a short example. The composition may stay only as support. No filler.
- Never leave a usage claim unexplained. "It is also a polite ending on a request" must come with how and an example (Kan du sende filen? Tak på forhånd! = Can you send the file? Thanks in advance!), or be removed. Same for "formal", "informal", "also means".
- Example sentence length follows the word's level: Basic = at most 8 words and one clause (no ", så …" / ", for …"), everyday words, adding at most ONE small new thing so the learner levels up a little. Intermediate = at most 12 words, up to one clause (og/men/fordi/når), one or two small new things; checker limit 14 words for levels 2-4.
- Example sentence: the marked word is exactly the card's word (no en/et/at, no "the"/plural form),
  and the rest of the sentence makes its meaning guessable (not "I need a ___").
`tests/lightbulb_check.mjs` enforces the form rule; the rest is enforced by the AI prompt
(`WORD_INSIGHT_SYSTEM_PROMPT`, src/lib/ai/prompts.js) and review.

## iCloud sync (iPhone app only, opt-in)
Shares progress between the owner's own Apple devices through their own iCloud
key-value store (about 1 MB total, so the snapshot is gzipped and chunked).
- `plugins/icloud-sync/`: tiny local Capacitor plugin (Swift). `package.json`
  depends on it by `file:`; `cap sync` adds it to the iOS project.
  Xcode needs Signing & Capabilities → + Capability → iCloud → tick
  "Key-value storage" (one time, needs the paid developer team).
- `src/lib/sync.js`: pure logic. Everything except the AI key travels; when
  the same thing changed on two devices the NEWEST change wins.
  Snapshot = per built-in card: marks, notes, level-up, plus content if edited
  (keyed by stable id, `k` = canonicalKey fallback); every added card whole;
  own topics; deleted built-in words and deleted own cards (tombstones);
  `keys` = settings and chat.
  Cards carry `progressAt` (known/starred/hidden/notes changed) and `editedAt`
  (front/back/topic/examples/pattern changed), stamped ONLY in `updateCard`
  (App.jsx), so migrations never count as changes. Newer stamp wins per group;
  with no stamps (older cards) marks are combined (OR, notes by line) so
  nothing is lost. Level-up (`upStage`, `upDue`) takes the larger. Un-marking
  a card on the newer device reaches the others. Repeating a merge changes
  nothing. Deleting an added card deletes it everywhere unless made again.
- Settings: `SYNCED_KEYS` in `src/lib/storage.js` (studySettings, verbForms,
  nounOptions, aiEngine, aiConsent, autoBackupEnabled, welcomeSeen,
  chatHistory). `storeSet` stamps the time (`keyStamps`) when the value really
  changes; the very first save of a key is not stamped (usually a default), so a
  new device never overrules real choices. `storeSetFromSync` stores what
  arrives and fires `dansk-settings-changed` (Study, AI choice and chat reload).
  The chat is the first thing left out if iCloud's ~1 MB runs short.
  NOT synced: AI keys (secrets.js / Keychain), web-only options
  (ollamaConfig, chromeTranslatorEnabled), per-device facts (backup times,
  review prompt, deviceId, install marker, sync's own counters).
- `src/lib/icloud.js` (phone bridge, `syncOnce`), `src/lib/useICloudSync.js`
  (on/off, sync at start / on return / when another device saves / 4 s after a
  change), `src/components/SyncOffer.jsx` (offer once after ~15 changes or the
  2nd opening, once more after 25 known words, then never; counters in
  `syncPrompt`), switch + "Go back to an earlier version" in BackupPanel.
  The copy taken when sync is turned on is `preSyncBackup`.
- iCloud does not reach the website (Apple gives websites no access); the website syncs through Google Drive or Dropbox (see Cloud sync). Restoring a backup while
  sync is on gets re-merged.

## Share to Broen (iPhone app only)
Text or a photo shared from other apps lands in the Assistant: text in the Translate box (added below what is there), a photo in Photo; a bare web link is turned down with a note (select the text instead).
- `ios/ShareExtension/`: the Share extension source (`ShareViewController.swift`, `Info.plist`, entitlements). It is NOT in the Xcode project until the owner adds the target (steps in CAPACITOR.md; needs the paid team for the App Group `group.com.isolatedroutes.broen`). It saves the item in the App Group folder `share-inbox` and tries to open `broen://share` (URL scheme added in the app's Info.plist).
- `plugins/share-inbox/` (Swift, like icloud-sync): `take()` hands the saved item to the page once and deletes it; with no App Group it reports nothing, so the app is unaffected.
- `src/lib/shareInbox.js` (`watchShared` at start, on focus and when the app returns to the front), `App.jsx` (`incoming`, opens the Assistant), `ChatView` (picks Translate or Photo; waits until AI is set up), panels take `incomingText` / `incomingImage`.
- The native code could not be compiled or run where it was written; only the page side is tested (`share_test.py`). Try it on a real iPhone.

## Plain English in AI answers
Learners may not know grammar words. `PLAIN_ENGLISH_RULE` (src/lib/ai/prompts.js)
is added to every AI prompt that explains things: no participle / infinitive /
definite / neuter etc.; explain the idea with examples ("en-words", "et-words").
Ready-made lightbulb answers follow the same rule.
`CLARITY_RULES` (same file) is part of `PLAIN_ENGLISH_RULE`, so every prompt that explains or writes a card (lightbulb, chat, photo, text extract, Add a grammar card) carries the owner's quality rules. Any new explaining prompt must include `PLAIN_ENGLISH_RULE`. All 1,438 Basic lightbulb cards were audited twice by independent reviewers against these rules; `tests/lightbulb_check.mjs` also bans filler wording and jargon.

## Word levels
Level by what the word is *for*, not just how common or how compound it is.
Words needed for forms (fornavn, efternavn, telefonnummer), travel (kuffert),
health (apotek, medicin), shopping and ordering food stay Basic. Simple
everyday words (banan, gaffel, ske, sok, hat, kok) stay Basic. Specific
items and long compounds of simpler words (håndklæde, tandbørste) go to
Intermediate. Level changes reach saved cards automatically and never touch
known / starred marks.

## App Store
- Study and Library work with no network; only AI features need one.
- The in-app About / Privacy / FAQ text is `INFO_PAGES` in `src/data/infoPages.js`;
  `privacy.html` mirrors the privacy text. Keep them in step.
- The opening screen is the `#splash` block in `src/index.html`.

## Contact
`CONTACT_EMAIL` in `src/data/infoPages.js` adds a Contact item to the menu; empty hides it. The privacy policy URL for the App Store needs a contact too.

## Naming
The app is called Dansk. "Broen" ("the bridge") appears only on the opening
screen and in About. Keep the storage names (`dansk` database,
`dansk-sync` channel) as they are: renaming them would orphan every saved
deck. Icons live in `icons/`; `icon-1024.png` is the App Store icon (full
square, no transparency, no baked-in rounded corners).

## Code layout and building
Source is in `src/` (Vite + React 18):
- `App.jsx` root component: startup pipeline, state, layout. `main.jsx` entry.
- `data/` built-in content (categories, words.tsv, grammar, corrections).
- `lib/` logic with no UI: storage, vocabulary, migrations, level-up,
  backup, speech, `ai/` providers.
- `components/` shared UI pieces; `views/` the screens (Study, Library,
  Add, Assistant, settings panels).

Commands: `npm install` once, then `npm run lint`, `npm run build`,
`npm test`. `npx vite build` writes the single self-contained `index.html`
at the repo root, which GitHub Pages serves — commit it with every release.
Static root files: `sw.js`, `manifest.webmanifest`, `privacy.html`, `icons/`.
The on-device model's software is built into `vendor/web-llm.js` (`npm run build:webllm`, only after upgrading `@mlc-ai/web-llm`) and loaded from the app's own site, never from a third-party CDN; commit it. The model files themselves download once from Hugging Face / GitHub.
Bump `CACHE_NAME` in `sw.js` when shell files change.

## iPhone app
See CAPACITOR.md. `npm run cap:sync` builds and copies into the Capacitor project. `isNativeApp()` (src/lib/platform.js) hides web-only AI options. AI calls are blocked until `aiConsent` is set in AI settings (requireConsent in src/lib/ai/http.js).

## Analyze sentence and Backup (kept short)
"Analyze sentence" (text and photo share `SENTENCE_ANALYSIS_RULES` in src/lib/ai/prompts.js and `src/components/SentenceResult.jsx`) is NOT a full breakdown and has no fixed opener. The AI picks ONE or TWO things worth knowing the text shows about Danish (the topic list in the prompt is examples of what it MAY pick, not a checklist) and says in one quiet line when the structure works like English. Each idea: a short title ("handlede om = was about"), an optional word-for-word line, 2-4 short sentences, and a "More" tap for extra examples of the same pattern. The whole sentence is never repeated. A mistake note shows first, only when there is one. No headings: parts are told apart by type and spacing. Each idea has its own tick (the first is ticked at first) and saves as one grammar card. Only these grammar words are allowed: verb, subject, noun, plural, past; vague wording ("in front", "second place") and markdown asterisks are not; the AI must check a claim against the text before writing it. This prompt uses `CLARITY_RULES`, not `PLAIN_ENGLISH_RULE`. The depth follows the level chosen on the Study screen (`src/lib/analysisLevel.js`); with none or all chosen the AI judges from the text. The text version asks Gemini not to "think" first (`fast: true`, `thinkingBudget: 0`, retried normally if refused) and keeps the answer small to be quick. Backup is two buttons and two switches; the long explanation is behind the "?". Test: `tests/analyze_test.py`.

## AI setup (guided steps)
AI settings opens on two cards: Claude (first, Recommended) and Gemini (free). Tapping one starts short steps read first (sign in, create key, what the key looks like and to copy it), then a button that opens the provider's key page, then paste and Save; the button comes last so the learner has read what to do before leaving the app; the "?" icon holds the longer explanations. The step is remembered while the learner is away getting the key (`wizardMemory`). Save also records consent, then makes one tiny test call so a bad key shows up at once. Links open inside the iPhone app (`src/lib/openLink.js`, `@capacitor/browser`, a sheet with Done) and in a new tab on the website. Other engines (local model, Ollama, Chrome translator) are under "More options" on the website only. Test: `tests/secrets_test.py`.

## AI keys
Every read or write of an AI key goes through `src/lib/secrets.js`
(`secretGet` / `secretSet` / `secretRemove`), never `storeGet` / `storeSet`.
In the iPhone app keys live in the iOS Keychain (`capacitor-secure-storage-plugin`);
a failed Keychain write is reported and never redirected to ordinary storage.
On the website they stay in the site's own storage. Keys are never in backups
or URLs (they travel in request headers). Do not return the plugin object from
a Promise (Capacitor plugins look like Promises and hang); `secrets.js` wraps it.
`clearLeftoverSecrets` removes Keychain keys left by a deleted install.

## Recent changes (wide layout, closing, safety)
- Wide screens (iPad/browser): `.app-shell` grows to 780px (900px on big screens) with CSS `zoom`; the bottom tab bar is replaced by `.nav-wide` in the Header. Height maths divides by `var(--z, 1)`.
- Popups close with Escape; the AI settings panel has an X and Done; the auto-backup popup has "Not now".
- Translate detects the language with `guessEnglish` first, then asks the AI (fast, no thinking), and retries the other direction if the result is unchanged.
- Contact address everywhere: isolatedroutes@gmail.com (`CONTACT_EMAIL` in src/data/infoPages.js).
- Startup never throws unhandled: bad cards/categories are set aside as `cards_unreadable_*` / `categories_unreadable_*` (a failed copy shows the load-error screen). Restoring a backup saves `preRestoreBackup` first and rolls back if a write fails. `addCards`/`addCategory` read `cardsRef`/`categoriesRef`. A closed IndexedDB connection is reopened.

## Cloud sync: Google Drive and Dropbox (iPhone app and website)
Where to sync is chosen in Backup → Sync (`SyncChooser` in `src/views/BackupPanel.jsx`): iCloud (iPhone app only), Google Drive, Dropbox, or Off. One place at a time; the choice is the per-device setting `syncProvider` (not synced). The merge rules are the same as iCloud (`src/lib/sync.js`, newest change wins, AI key never travels); `syncWithStore` in `src/lib/icloud.js` runs one round against any store, `cloudStore` writes the whole snapshot as one JSON file `broen-sync.json`.
- `src/lib/useSync.js` (was useICloudSync): provider choice, sync at start / on return / 4 s after a change / every 60 s for Drive and Dropbox, `choose`, `signOutOf`, `goBack`.
- `src/lib/cloud/oauth.js`: sign-in with no server of ours. Dropbox and Google-on-iPhone: authorization code + PKCE (the website returns to its own address and `completeWebSignIn` finishes it; the iPhone app uses the in-app browser and the `broen://oauth` return through `@capacitor/app`). Google on the website: Google's own script gives a short-lived token (`drive.appdata` scope only). Tokens are kept with the AI keys (`secrets.js`: Keychain on the phone), never in backups.
- `src/lib/cloud/providers.js`: read/write the file in Google's hidden `appDataFolder` or Dropbox's app folder.
- `src/data/cloudConfig.js`: the public client IDs (`googleWebClientId`, `googleIosClientId`, `dropboxAppKey`). Empty = that place is not offered. One-time registration steps: `CLOUD_SETUP.md`. `scripts/set-ios-scheme.mjs` (part of `cap:sync`) adds Google's return address to Info.plist.
- Sync gotchas learned the hard way: Google's hidden `appDataFolder` may be separate per OAuth client (web vs iOS), so Dropbox is the sure way to share between phone and website; Google on the website gives an hour-long pass and needs a TAP to renew (`reconnect`, pop-ups must open straight from a tap with the script preloaded); the same word can be a built-in card on one device and an own card on the other, so `mergeSnapshot` crosses marks between kinds (`progressOnly`); a newer snapshot version is never overwritten (`UPDATE_APP`); a sync re-merges if the deck changed while it ran; the Sync screen shows what the shared copy holds and has Sync now. `tests/upgrade_test.py` needs the full git history (commit 1a1ef0d), which a shallow clone lacks.
- "My cards" holds only what the person added. `adoptBuiltInCopies` (migrations.js, runs at startup) turns older plain copies of built-in words/lessons (old decks, old backups) back into built-in cards; marks, notes and their own wording stay. A word the person deleted from the built-in deck stays theirs. Test: `python3 tests/adopt_test.py`.
- Test: `python3 tests/cloud_test.py` (pretend Dropbox, Google and sign-in pages; two devices). The phone-side sign-in could not be run where it was written; try it on a real iPhone once the IDs are filled in.

## Voice tutorial and clear buttons
- Speech picks the nicest Danish voice (`bestDanishVoice`: Premium / Natural / Enhanced / Google first). `DanishVoiceNote` is a dismissable popup plus a short step-by-step tutorial per device (iPhone/iPad, Mac, Android, computer): shown every tap when there is no Danish voice, and ONCE (`voiceTipSeen`) when the best voice is only a plain one. Test: `voice_test.py`.
- Every text box is wrapped in `Clearable` (`src/components/ui.jsx`): a small x inside it that empties it (accessible name "Empty this box"). New text boxes should use it. `CenteredOverlay` takes `closeX` for popups without their own close button; all popups also close with Escape or a tap outside. Test: `clear_test.py`.
- The Library tab is called "Dictionary" on screen (code and storage still say library). Its icon is "Aa" (`Icon.Books`).
- Two open tabs reload each other when one saves the deck (BroadcastChannel). So a normal start must NEVER save unless something really changed (`tests/twotabs_test.py` checks this). A past bug: `VOCAB_TRANSLATION_CORRECTIONS` and `STARTER_TRANSLATION_UPDATES` undid each other on every launch, so every start rewrote the deck and two tabs looped forever. A tab that already reloaded for another tab in the last 20 s will not do it again.
- On computers the sidebar column has `z-index: 50` so popups opened from it (Backup, AI settings) sit above the page. Contact opens a small sheet showing the address with Copy (not straight into a mail app).
- Dictionary filing (`src/lib/dictionarySort.js`, test `node tests/dictionary_check.mjs`): en/et/at are skipped; in a fixed expression (not a sentence) a leading small preposition (i, på, til, af, med, om, for, fra, ved) and a following det/den/de are skipped too ("i dag" under D, "på grund af" under G). The preposition alone and full sentences keep their real first letter.
- Chat and the Ask box use `ANSWER_DEPTH_RULE` (prompts.js): useful patterns, never "no rules, just memorize"; each message continues the conversation (the whole chat is sent as history; flashcard-only turns get a note, never an empty turn). "Save as flashcard" shows the card first (`review` popup) and adds exactly ONE card; a grammar point keeps its 3 examples inside the lesson (no separate sentence cards). Test: `tests/chat_test.py`.
- The star and check icons are focusable svgs (keyboard use). A tap must leave no focus line behind: Shell.jsx hides the outline on `svg[role="button"]` except for keyboard focus (`:focus-visible`). Test: `tests/focusline_test.py` (Chromium; the line was seen on the owner's device, so confirm there).

## Broen AI (no-key AI through our own relay) — step 1
- `server/worker.js` is a Cloudflare Worker (deploy steps: `CLOUDFLARE_SETUP.md`). It holds the Anthropic key as a secret and relays `POST /ai` ({device, system, messages, maxTokens}); `GET /status?device=`. Per-install free tries (`TRIAL_USES`, ever), per-network-address and whole-service daily caps (Durable Object `Counter`, so counts are atomic), a failed AI call gives the use back, nothing is stored or logged. Test: `node tests/worker_check.mjs` (pretend Anthropic and counters).
- App side: engine `"broen"` (`src/lib/ai/broen.js`, routed in `src/lib/ai/index.js`, photos in `PhotoPanel`). It is offered only when `src/data/aiConfig.js` `proxyUrl` is filled in; empty = hidden, nothing changes. AI settings shows a "Broen AI · No key needed" card with its own consent sentence. Privacy/FAQ paragraphs are added only when enabled (`BROEN_AI_PRIVACY` in infoPages.js); `privacy.html` must be updated by hand at the same time. Test: `python3 tests/broen_ai_test.py`.
- Step 1 is free tries only: no payments, no App Attest yet. Reinstalling resets the trial (fine for a trial, not for paid credits).

## Website (landing page)
- `welcome/index.html` (plus `bridge.png`, `og.png`) is the public page for search and sharing: one self-contained file, same colours and fonts as the app (Georgia + system sans, paper/rust/terracotta/fjord), no external requests. Live at `/welcome/` next to the app, which stays at the site root. Its links are relative (`../` = the app, `../privacy.html`). When a custom domain is bought: set the canonical / og:url / sitemap addresses in `welcome/index.html`, `robots.txt` and `sitemap.xml`, and decide whether the landing page becomes the root (then move the app to `/app/` and update the manifest `start_url`/`scope`, `sw.js` file list and every link).
- App Store button: the "Coming soon to the App Store" pill (`#store`) becomes a real link once the app is live. The text claims on the page (8,000 words, 100 lessons, four levels, free, no account) mirror the FAQ in `src/data/infoPages.js`; keep them in step.
- Search basics are in the page: title, 154-character description, canonical, Open Graph / Twitter tags, JSON-LD (SoftwareApplication + FAQPage whose questions are also visible on the page). Test: `python3 tests/welcome_check.py`.
- Hero: headline "Your bridge to learning Danish." with a short owner-approved lead under it (curated 8,000-word deck; learning pathways you control; "An AI assistant that analyzes and incorporates the real Danish you encounter into your study."; "you don't just learn Danish. You understand it."); the full description sits at the start of How it works. Next to it a looping phone demo (`.demo`, FOUR scenes, `.sc.s1`, `.s3`, `.s5`, `.s6`: flip the "hvad" card then open its lightbulb; photo of a sign; Analyze sentence; pick words to keep; the owner wants the hero short — the other features get their own small animations in the feature cards below; dots to jump; plays even with Reduce Motion on). Plain CSS + a tiny inline script. If the app's look changes, update the mock screens.
- Copy voice: plain and specific, written from how the app really works (real numbers: 8,002 words, 101 lessons, levels 1,409 / 3,123 / 2,639 / 831). Say what the person does, not what the app "has"; no app-internal names a first-time visitor has not met; no "calm", "curious", "right time", slogans in threes; no competitor names; nothing repeated between sections. The owner's point: no lessons or set order, for people past the beginner stage, a place that keeps the words you look up.
- Full-text pages: `welcome/how-it-works/`, `faq/`, `about/`, `terms/` are GENERATED from `src/data/infoPages.js` by `node scripts/build-welcome-pages.mjs` (run it and commit after editing infoPages; app wording like "in this menu" is rewritten for the web in `WEB_WORDING`). The landing page menu links to them; its footer carries the same links (the menu is hidden on phones). Anywhere the text tells someone to open Broen, it is a bold rust underlined link to the app (`a.applink`; not `.app`, which the demo uses).
- "How it works" on the landing page is the owner's own description: 4 intro paragraphs, then five cards (The deck, Track progress, Deepen understanding, Ask a question, Assistant — labels name what each does, not the icon; lightbulb and question mark stay separate), each with a tiny looping `.mini` demo that is a CROP OF A REAL APP SCREEN built from the same classes as the hero phone (`.mapp` canvas 375px wide, scaled to the card by a few lines of script; `aria-hidden`). They and the hero ALWAYS play: the owner's iPhone has Reduce Motion on and wants the animations anyway, so there is no `prefers-reduced-motion` override. When the app's look changes, update these too. Add a card = add a `.mini`.
- The install steps (iPhone, Android, computer) live on their own generated page `welcome/phone/`, not on the landing page; the hero button "Use on your phone" and the menu item "On your phone" go there.
- Page order (about 3,800 px tall on a laptop, kept short on purpose): hero + demo, How it works (intro + 5 cards), Questions (6 short answers shown in a 2-column grid, no tap-to-open), footer with the one-line About. The visible questions and the JSON-LD FAQ come from the same list. Keep claims true to the app: the lightbulb notes for built-in words work with no AI; AI is the questions, translating, photo reading and Look up.

## Dictionary rows, card popup, Chat examples
- Dictionary row: speaker on the LEFT of the word; right side only check, star, pencil (`Icon.Edit3`), trash. No eye and no lightbulb on the row. Tapping the word opens `WordCardPopup` (LibraryView.jsx), laid out like the Study card: star top left, check top right, lightbulb ("Explore") bottom left, question mark ("Ask") bottom right, word + speaker and translation in the middle, notes under them; no topic / level line and no close button (Escape or a tap outside closes it). Nothing in the UI ignores or un-ignores a card any more (saved `ignored` marks are kept).
- `src/components/AskCardPopup.jsx` is the one "Ask about this word" popup, shared by Study and the Dictionary.
- Chat: the example prompt buttons always show while the chat is empty (the old `chatExamplesDone` setting is no longer used).
- Lightbulb explanations never repeat a plain example (a sentence that only shows the meaning again; the "In a sentence" box has one). A 351-card sweep removed them; `tests/lightbulb_check.mjs` fails on the pattern `"X" means ...: Danish (English).` unless the card is in its reviewed `KEEP_EXAMPLE` list. Vague lines such as "it is not the same as X" or "means nearly the same" must say HOW they differ or what to use instead (see "dog").

### Wording rules added after the Nov 12 deck audit (owner's examples)
Every one of the 8,002 cards was read again against these; `WORD_INSIGHT_SYSTEM_PROMPT` and `CLARITY_RULES` carry them for live AI answers.
- No repeating inside an explanation: say what the parts of a word mean ONCE ("solbriller" = sol (sun) + briller (glasses); never add "briller on its own means glasses"), never restate the meaning in other words ("en sygdom ... You say Jeg er syg about yourself" repeated "syg"), never say "comes first on a menu" after "before the main course".
- No redundant example: an example in the explanation must teach something the forms, the related list and the "In a sentence" box do not (keep "Jeg har feber", it shows Danes drop en). Cut `brød med skinke (bread with ham)`, `hente pakken på posten`, the second of two examples for one point (Polen: i / til when the box already shows one).
- No phrases a beginner cannot picture: "on its own", "in general", "the usual word", "always used for more than one, even for a single pair". Say exactly when and how, in plain concrete words (`Bag` means "behind" and must be followed by what it is behind; if you do not name anything, use bagved). `tests/lightbulb_check.mjs` bans the common ones.
- Every Danish word has its English beside it, even small ones: ikke (not), nogen (any), da (when), hvornår (when).
- Quotes: see the quality bar above (Nov 14 version: every Danish phrase and sentence in quotes).
- A word in the related list must not be mentioned in the explanation (if the explanation needs it, swap the related entry).
- Dictionary search: typing in the search box lists the matching words straight away (exact word first, then words that start with it), with no letters to open; clearing the box brings the A–Z index back.
- Dictionary AI lookup (`src/components/DictionaryLookup.jsx`, test `tests/dictlookup_test.py`): when nothing in the deck matches the search, the line says "Not in your deck. Press Return to look it up with AI." Return runs ONE AI call (`LOOKUP_SYSTEM`, the same as Add a card; never while typing, never when filters are on) and shows a card: "Not in your deck · looked up by AI", both sides, word type · level · topic, "Add card" (saves it like Add, with level-up forms) and "Not right?" (closes it). With some matches, Return does nothing; a small "Not what you wanted? Look up "x" with AI" link under the list does the lookup. If the AI's word is already in the deck it says "Already in your deck" with "Show it" instead of a second copy. Missing key / no network show the usual AI error note. The component is mounted with `key=` the typed text, so changing the text drops the old answer.

### Round 2 wording rules (Nov 14, owner's examples: fjerde, for, omkring, ved, hovedpine, stærk, kvart over)
Every card was read again; `WORD_INSIGHT_SYSTEM_PROMPT` and `CLARITY_RULES` carry the same rules for live AI answers; `tests/lightbulb_check.mjs` enforces what a script can see.
- Never "Compare X with Y" (or Contrast / Look at): it asks the learner to compare and says nothing. Say what each one means or does, each with its own quoted example. Never put two things side by side with "but" without saying the difference ("fjerde" is for order, "fire" only for counting).
- A word with several uses gets one short quoted example per use, each labeled (For a place: ... For an amount: ... For a time: ...). No "a rough number": say "an amount" and show it ("omkring hundrede mennesker" (about a hundred people)).
- Never list a few specific uses as if they were all ("stærk ... for people, coffee, tea, wind"): general idea first, then "such as".
- Plain wording: "you can tell which one it is from the context of the sentence", never "the rest of the sentence shows which one it is"; "Do not mix it up with", never "Careful"; literal translations: real meaning first, then (literally, "...").
- Test: every English gloss that starts with a capital letter (a phrase or sentence) must follow a closing quote.

### Round 3 wording rules (Nov 14, owner's examples: "det gør ikke noget", "badetøj")
The writer sometimes adds sentences that sound like advice but point at an abstract label or at nothing ("which is for choices", "a group word for all the pieces together", "you do not count it", "say the exact item"). `WORD_INSIGHT_SYSTEM_PROMPT` / `CLARITY_RULES` and `tests/lightbulb_check.mjs` carry the rules; the sweep's instructions were `/home/claude/review3/RULES3.md`.
- "So what" test for every sentence after the opening: after reading it, can the learner say, avoid or recognize something new? If not, delete it. Short cards are fine ("hvad" is the model).
- Allowed sentence types: the moment (when you say it, plus a quoted exchange); what to do with the small words ("you do not use an article, so leave out "en" and "et"" plus an example); a mix-up (what each look-alike means, each with its own quoted example); one labeled example per use; how it is built (once); a literal translation after the real meaning. If none fits, stop.
- Never describe how a word behaves with a grammar label ("group word", "collective", "has no plural", "countable", "as a whole") or an abstract category ("for choices", "for situations", "is about X"). Say what the learner does, with the actual small words.
- A closing tip must name a real Danish word with English and an example, or be dropped ("the exact item", "the right word", "a more specific word" point at nothing).
- The deck test bans the known shapes; it cannot judge meaning. There is no human reader, so the guard is the principle at the top of `CLARITY_RULES` plus an independent AI re-read of the deck with `docs/LIGHTBULB_REVIEW.md` (principle only, no phrase lists). Run that review after any change to the rules.
- Round 3b (Nov 14, "juli"): say "lowercase letter" / "uppercase letter", never "small letter" or "capital letter". A look-alike warning must say what each word means with its own quoted example; "it looks similar" or "check the middle" tells the learner nothing, and pairs nobody would confuse (juli / juni) get no warning at all. The deck test bans "looks similar/close" and "small/capital letter".
- Round 4 (Nov 14, independent beginner read of every card, no phrase list): reviewers asked seven general questions of every sentence (correct English term, clear on first read, useful, backed by an example, true, quotes and glosses, no repeats). About 330 cards changed. Most common problem types: pointless look-alike warning (~40), claim about usage without a quoted example (~50), pointless extra word-part note (~15), unclear or clumsy English. This general read, not a longer phrase list, is how new problems are found: when the owner reports a card, fix it, then run this same seven-question read over the whole deck. The same questions are in `WORD_INSIGHT_SYSTEM_PROMPT`.
- A "not X" example shows a wrong DANISH form the learner might really write or say ("i juli", not "i Juli"), never an English phrase. All 22 "not ..." usage examples in the deck were checked: only juli and juni were wrong.
- Round 5 (Nov 14, "færdig med"): teach a pattern with labeled examples, never with stand-in words ("you put the thing", "an action starting with at", "what follows"). Name each use in everyday words and give its own quoted example ("To say what you finished: ... To say you finished doing something, add "at" before the action word: ..."); if two examples already show the pattern, delete the sentence that explains it. In the prompt and the deck test; sweep instructions were `/home/claude/review5/RULES5.md`.
- Round 6 (Nov 14, "helst": "It shows your first choice"): write TO the learner, never ABOUT the word. No sentence that describes what a word "does" in the abstract (shows / expresses / signals / fits / "used for things such as ..."). Say when you would say it, with a quoted example ("Use it to say what you would like most: ..."), or delete the sentence if the meaning already says it. In the prompt and the deck test; sweep instructions were `/home/claude/review6/RULES6.md`. Concrete facts about things (a calendar shows the days of the year) stay.
- Round 7 (Nov 14, "To say who gets it"): be PRECISE. Name exactly who or what (the person who receives the text, the place you are going to) and use exact verbs (receives, indicates, names), never "who gets it", "tell which one", "what you do", or an "it / one / they" with no clear referent. In the prompt and the deck test; sweep instructions were `/home/claude/review7/RULES7.md`.
- Round 8 (Nov 14): the owner said fixing phrases is not the goal; the general idea is. `CLARITY_RULES` now opens with ONE principle (a teacher speaking to a beginner who cannot ask questions: rewrite any sentence they would have to guess), the other rules are examples of it. `docs/LIGHTBULB_REVIEW.md` is the reusable review checklist; the whole deck was re-read with it.

### Final card rules (Nov 14, after the owner's review of good and bad cards)
The owner's 17 numbered card rules are in `docs/LIGHTBULB_REVIEW.md` and in `CARD_RULES` (`src/lib/ai/prompts.js`, appended to `WORD_INSIGHT_SYSTEM_PROMPT`; where older wording conflicts, CARD_RULES wins). New in this round: allowed additions are a closed list; never restate the English translation (except for things specific to Denmark); never repeat an idea or an example frame anywhere on the card; the opening translation equals the forms-list translation; every example has a lead-in; verb, noun, adjective, article, plural and past tense are allowed grammar words, technical terms are not. `node tests/card_rules_report.mjs` lists deck cards that probably break a rule (candidates for reading, not a pass/fail test); `docs/FREE_COMBINATION_CARDS.md` holds the rule-9 flags. Deck status after the first scan: see the list of counts in that script's output; most flagged groups (describing the meaning after the translation, repeated examples, "often/usually" claims, bare "also ...:" examples) still need a card-by-card read and rewrite, which has NOT been done yet.
- Nov 15 pilot (10 cards, shown in full to the owner): found and fixed in the rules, not just the cards: a word with no article still has a gender (name only en or et, from its "the" form; unsure = "without an article"); an example must match the statement before it; the opening translation alone is never enough (add a common phrase or what a word part means elsewhere); use natural English ("To whom are you speaking?"); a contrast pair counts as one example. Process in `docs/LIGHTBULB_REVIEW.md` ("How to apply the rules").
- Nov 15 ("anden"): unclear wording such as "For order" and "can mean either" came from the instructions (the prompt modeled uses as clipped labels "For a place: ...", asked to "name the use", banned grammar words, capped sentence length). New positive rule CLEAR LANGUAGE in `CARD_RULES` and `docs/LIGHTBULB_REVIEW.md` (13c): introduce each use with a full "When you ..." sentence, one tiny example, repeat a meaning in quotes instead of "either/both/this", simplest correct word, read as someone who never saw the card. The two old label examples in the prompt were rewritten to "When you mean a place: ...". The report script now lists 652 clipped labels and 134 pointer words for the deck pass.
- Nov 15 prompt structure: `CLEAR_WRITING_RULES` (clear language, natural language, exact nouns, example matches statement, short sentences, certain claims) is part of `CLARITY_RULES`, so EVERY explaining prompt (lightbulb, chat, photo, text extract, grammar card, sentence analysis) carries it; `CARD_RULES` holds the card-only rules (opening, allowed additions, related words, en/et) and is appended to `WORD_INSIGHT_SYSTEM_PROMPT`. The old "Allowed sentence types" list (which modeled the wrong 'leave out \"en\" and \"et\"') was replaced by a pointer to ALLOWED ADDITIONS.
- Nov 24 English standard: the owner flagged sentences that read badly ("use it for a place", "Danish says", "With a number, it means", "the word for a gift", "is a different word", "also appears in"). Cause: the old rules prescribed sentence shapes and the AI filled them with loose pronouns and vague verbs. Replaced the CLEAR LANGUAGE list by ONE principle (correct, natural, unambiguous English, as a careful editor would write it) plus HOW A USE IS WRITTEN (rule first, quoted Danish word as subject, condition after it by meaning, example after "as in"), PEOPLE AND WORDS ACT, EVERY SENTENCE EARNS ITS PLACE (link, pattern, information: the owner flagged a random "-ar also appears in arkivar", a lone "fest" example and "a different word"; the cause was content with no stated reason to be on the card, so the principle is that a sentence shows why it is there), a three-way reviewer's read (English editor, beginner, teacher) and eight model explanations. Lives in `CLEAR_WRITING_RULES` (`src/lib/ai/prompts.js`), `docs/CARD_STANDARD.md` (writing test 6), `docs/LIGHTBULB_REVIEW.md` (13c) and `deck_pass/RULES.md`. `tests/card_rules_report.mjs` has new candidate lists (language-acts, pronoun-instruction, dangling-opener, the-word-for, different-word, example-as-subject, when-you-mean, also-appears-in, phrase-repeated). The deck itself has NOT been rewritten to this standard yet; next step is a 10-card pilot, then an independent English-editor pass.
- Nov 24 pilot (10 cards, shown in full): five more faults found and fixed in the rules, not the cards. Test 9 now has four tests: TOPIC (every sentence is a claim about the card's own word; a sentence about how a part works in other words, or about a whole group of words, is about those words and is cut, checked by deleting the other words and the example), SCOPE (a rule is written for every case it covers and the example follows with "as in", never inside the rule or in its words: "before jeg", "such as X in Y" were too narrow), ONE CLAIM (a build note and a pattern are two sentences), INFORMATION (a build note whose parts mean the same as the whole, as in "tommel (a thumb) + finger", raises a question and is not written). The report script lists build notes whose part equals the whole and examples placed inside rules.
- Nov 24 learner-first rules: 10 random cards re-read as a learner found five general faults (facts true of the word but not useful to a learner; vague words that carry nothing such as "related to" and "a particular sort"; grammar labels instead of a matched pair of examples; changed verb forms and mismatched glosses in examples; no main use first). Added LEARNER FIRST (four learner questions, SOMETHING TEST, PAIRS, TRACE, MAIN USE FIRST, EARNED FACTS, LEARNER WALK-THROUGH) to prompts.js, CARD_STANDARD.md (test 10), LIGHTBULB_REVIEW.md, deck_pass/RULES.md; new report lists vague-words, grammar-term, changed-form-in-example. Second pilot in deck_pass/rewrite/pilot2_nov24.json.
- Nov 24 who-acts rules: the owner flagged "goes with it", "once it is granted", "so it is literally", "is a phrase that gives a first impression", "where English says", "it then comes with an adjective", and a restated English meaning. Root causes were in my own rules: the layout rule made every sentence start with the quoted word and say what it "does", and "only people and quoted words act" let words act. Now: a quoted word only means / is / stands for / is built from / comes from; a person does everything else (WHO ACTS + VERB TEST); closed sentence patterns (MEANING, USE, SITUATION, PAIR, SPEAKERS, BUILD with "it means, verbatim,"); NO ENGLISH AFTER THE TRANSLATION; the 35-word minimum is dropped (a short card is complete, never padded). New report list: word-acts. pilot2_nov24.json rewritten.
- Nov 28 natural-English rules: the owner said the English was still bad. Re-read as an editor: instrument "with" for a quoted word ("apply for one with at søge om"), saying a verb instead of using it ("you say at overholde when you follow"), loose "one/it/then", verbs stretched to fit a slot ("start with yourself", "handle a passport"), and the approved models themselves used acting verbs ("expresses", "has a similar meaning but describes", "go on either side"). Root causes: the closed patterns I wrote were skeletons that gave grammatical but unnatural sentences; the models contradicted the rules (the writer copies models); I judged my own English. Now: FRAME BANK of natural frames approved by the owner (frames, not cards), MENTION NOT USE, LOOSE WORDS, FIT THE VERB TO THE OBJECT, READ ALOUD, INDEPENDENT READ before any deck pass; six models rewritten to match; report list mention-vs-use (601 cards). pilot2_nov24.json rewritten.
- Dec 1 claim-size rules: the owner flagged "Ved første øjekast is what you say when you judge something quickly" (invented situation), "an adjective such as tvivlsom" (a rule from one example) and a "use X when the body part hurts / use Y when you hurt" pair (conditions that both fit one situation). One root: the claim was sized from the writer's analysis, not from the source and the learner's view. Added CLAIM SIZE, COUNTER-QUESTIONS and ONE SITUATION OR TWO to prompts.js, CARD_STANDARD.md, LIGHTBULB_REVIEW.md and deck_pass/RULES.md; frames WHICH WORD now "You can use", TWO OPTIONS became TWO WAYS, WHAT TO SAY only when a source gives the situation; new report lists what-you-say-when and use-x-when-pair. "en lomme" has no verified lesson and was dropped from pilot2.
- Dec 1 method: the owner said the rules were still being patched. Proof of the real fault: the "at gøre ondt" card passed every named rule and taught nothing (it described where words sit in two sentences), while the real lesson was missing (after "at have ondt i" the body part takes its "the" form, "foden", not "min fod"). Root cause: cards were written to satisfy rules, not to teach. Added METHOD to the top of the prompt, CARD_STANDARD.md, LIGHTBULB_REVIEW.md and deck_pass/RULES.md: find the lesson in the sources, state it in one plain reusable sentence, show it with one example, then check against the rules. A card that passes every check and teaches no lesson fails. The long rule list is now a check, not a writing guide; consolidate it to a short list after the pilot.
- Dec 1 written check: the owner said the "at gøre ondt" card was still unclear. Faults found by re-reading it from the learner's seat: "another way to say it" (it points at an idea, not a noun); "as in" twice in a row; the lesson stated for one body part only (breaks SCOPE); it never said that "the foot" still means "my foot" (the learner's first question). Root cause: I judged each sentence against the rules from memory, and with this many rules the check was never real. Now: LOOSE WORDS point only at a single noun right before them, and the check must be written down per sentence (pronoun targets, general or example-only, the beginner's next question and where it is answered); a check not written down was not done.
- Dec 1 resolve before showing: the owner said a card must never be inaccurate or make the learner guess. I had flagged an open question (min fod vs foden) and unverified claims instead of resolving them. Method step 5: a question the card raises is answered or the example changed; a claim without a source is cut; a card is never shown with a flag or caveat. All pilot2 claims were re-checked against sources; unverifiable ones were cut ("en tvivlsom eksistens", the "plet" = spot build note, the "guess" use of ramme plet, the "at putte" claim); "en eksistens" and "en lomme" have no verified lesson and get no lightbulb.
- Dec 1 unverifiable phrases are cut: the owner said a phrase that cannot be verified must not be used. "Ved første øjekast" was cut from the "et øjekast" card (no Danish dictionary line found). Method step 5 now says this covers every Danish word, phrase and example.
- Dec 1 every word gets a lightbulb: the owner said all cards must have lightbulbs, so "en lomme" and "en eksistens" are NOT dropped. Method step 2 now says: if no lesson is found, search for the best verified fact beyond the translation (another meaning, a compound the word starts, a fixed combination); the opening alone is the last resort. New verified cards in pilot2: lomme (a pocket cut into meat, DanNet example) and eksistens (start of eksistensberettigelse = raison d'être, lex.dk).
