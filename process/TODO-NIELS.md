# TODO-NIELS.md
*Your ledger — every remaining item on the project that only you can move, in dependency order. Started 2026-07-30. Safe to commit under process/ (it is repo-destined) on one absolute condition, stated here so the file itself enforces it: **no beta-reader names ever appear in this file** — names live only in archive/, outside git. Refer to readers as R1, R2… here.*

## 0. Done — recorded because ledgers should show movement
- [x] The dedication stands — gate one cleared 2026-07-30.
      **Reopened and closed again 2026-08-20: no change.** *"For my brother, who was not comforted."*
      was weighed against plain *"For my brother"*. Kept, because it is not
      an unclear line but a plant: it pays off in Ch. 5's comfort section (*"I remember telling my
      brother. He was not comforted… this chapter is, among other things, my long answer to him"*)
      and again in the Epilogue's dated list. Plain *"For my brother"* could preface any book; this
      could only preface this one. *(The private process around this line was trimmed here
      2026-08-28 — see `record/SCRUB_TRIM_2026-08-28.md`.)*
- [x] Claude account export archived; both chats extracted; Dropbox copy confirmed.
- [x] ChatGPT snippets archived (three threads, verbatim, provenance headers).
- [x] All repo rulings delivered (route, process/, licenses, email, name, figures).
- [x] **Public-surface sweep 2026-09-03.** Site, repository, and both Amazon listings verified
      live (amazon.com $14.99, amazon.de 121,40 DKK with free first-order delivery to DK — relevant
      when ordering the control copy; description wording intact on both, 206 pp, publisher of
      record correct). The isbn.dk register check closed: the page serves its data from the public
      search endpoint regardless of login, and the public view carries name, website, and the ISBN
      list only — no address, no email, no phone. All ten ISBNs still read "Brugt: Nej".

## 1. The beta send — the only clock that matters. This week.
- [x] **Stamped-PDF safeguard — done 2026-07-31.** The stamped bytes (sha256 `25bf5f23…5735e02`) were found byte-exact on the external-disk mirror (`E:\…\manuscript\billiard_ball_universe.pdf`, disk untouched) and committed as `timestamps/billiard_ball_universe.pdf` beside its proof; ANCHOR updated. Desktop rebuilds are now harmless. Remaining thirty-second bit: drop a copy in Dropbox beside the archive. (The other three stamped artifacts were already safe: anchor + tex + cover_wrap byte-exact in git at `f79ba9b`; export zip has its Dropbox copy per §0.)
- [ ] Choose 2–4 readers, one per promised audience. Write their names in archive/ only; here they are pseudonyms.
  - [x] **The first seat — secured 2026-08-01.** Name in archive/ only. The ask
        was designed to invite blunt failure reports in as many words: *"I liked it"* is
        the one reply that is no use; wanted instead was where the reading stopped, bored, or
        disbelieved. "Somewhere in chapter 5" is precision enough.
  - [ ] **The second seat is still open — this does not block the send.** Stagger it: the first
        reader's three weeks start now, the second's whenever the yes comes. Waiting for a matched
        pair costs calendar and buys only a tidier comparison.
        *(Seat characterizations trimmed 2026-08-28 — see `record/SCRUB_TRIM_2026-08-28.md`.)*
- [x] **Reply date set: Thursday 20 August 2026** (19 days out; matches §3's "~20 August", so the
      rest of the ledger needs no edit). A weekday deadline reads as a real one.
- [ ] Fill the reader note: **[N] = 180** (confirmed 2026-08-01 against the reader-draft PDF),
      **[date] = 20 August 2026**. The note itself lives outside this repo.
- [x] **The re-cut is built and staged — done 2026-08-03 at the desktop. The supersession is
      closed; nothing about it is left to decide.** The file to attach is
      **`bbu_reader_draft_2026-08.pdf` at the repo root** (sha256 `3182e939…c7323e1c`,
      14,130,409 bytes; gitignored by `bbu_reader_draft*.pdf`, as an emailed deliverable should
      be). Cut by the recipe below, and both tex edits were reverted afterwards — the tex is
      byte-identical to `1db6b8d` and the working PDF is back to the 184 pp draft-apparatus build.
      Verified against the July cut, not merely in isolation:
      - 180 pp · **0 overfull** · no `Craft notes` anywhere (draft apparatus off)
      - `local surplus` ×6, `local ratio` ×0 — exactly the mirror of July's ×0/×6
      - full-text diff July→August is **only** the title line and the Ch. 5 surplus rewrite
      - **pagination identical page-for-page** at every landmark (all four Part pages, both
        Ch. 5 section heads, Coda, Epilogue) and the fan2023 "one part in a million million"
        note sits on the same page in both. So `[N] = 180` and every page reference hold.
      - *Ledger correction, harmless:* that note is on **PDF p. 108**, not p. 172 — the older
        entry's page number was wrong, but it was wrong about July too, so nothing downstream
        moves.
      Recipe, recorded because the reader draft is not a repo state and this will be needed
      again: set `\draftnotesfalse` (line 111), change the title line `{\small Draft 1 ---
      \today\par}` (line 135) to *"Reader's draft --- <month> 2026 --- please do not share"*,
      run `manuscript/build.bat`, then **revert both edits and rebuild**.
- [ ] Send it. One email per reader: note + `bbu_reader_draft_2026-08.pdf`.
      The superseded `bbu_reader_draft_2026-07.pdf` is still sitting beside it at the repo root —
      **delete it or move it aside before you attach anything**, since the two names differ by one
      character and only one of them says *surplus*.
- [ ] Mark the send date here: ______

## 2. During the beta window — sized exactly for these three weeks
- [ ] **Finish your own cold read** on the current PDF. Your paper copy died at ~p. 110 two hundred edits ago; the touched-passages list from the patches is your priority route through the back half.
- [x] **Index pass — first pass done for you, 2026-08-20.** Rather than wait on your marking run,
      code-claude tagged 77 anchors (41 terms, 36 persons) from TODO.md §5's starter list plus
      curated additions, activated `\printindex`, and rebuilt: both editions **202 pp**, 0/0, index
      on folios 191–192. No prose was touched — proven by strip-and-diff against HEAD. What is left
      is **yours and is a judgement call, not a chore**: every entry currently has exactly one page
      reference, and the house terms that carry the book (*massion*, *the gap*, *cascade*,
      *shadow push*, *the local surplus*) deserve the two or three places they do real work.
      Mark second anchors on your read-through, or say the word and the Dictionary gets tagged as
      the standing second reference. Three further questions wait in
      `record/INDEX_PASS_2026-08-20.md` §"Open, for the author".
- [x] **Coda-reprise plate — RULED IN 2026-08-20, and it cost nothing.** *"Both Coda and toy-map
      plates are fine."* Placed full-page on the verso facing the Coda's open door: the endless
      recursion beside the one way out. The feared art-facing-art crowding does not materialise —
      the plate page carries no folio and no text, so the spread reads as one composition.
      **No new asset was needed:** the "composed from the tiles" preview in `nbj/` turned out to be
      the cover master flattened to grayscale (mean absolute difference 0.044, max 2), so the book
      now points at `cover/cover_recursive_ball.png` directly. One `\includegraphics`, nothing
      duplicated, nothing to keep in sync.
- [x] **Toy-map figure (P10/E5) — RULED IN 2026-08-20.** Lifted verbatim from the marked block and
      placed in Ch. 7 immediately after the E3 box and ahead of the First Wound; it heads folio 89,
      with the First Wound opening below it. The E3 box **stays**, as ruled — box for the flip-back,
      figure for the first read. It needed no preamble change: the master already defines
      `bbuBlue`/`bbuRed`/`bbuGold` against `\ifdigitaledition` and already loads the `calc` library,
      so the grayscale twin (song 0.60, cascade 0.42, push 0.22) came through untouched.
- [ ] **Uzan craft item** (the last open fact-check flag): read the quasar-constants passage's two sentences once against Uzan's abstract → tell code-claude to mark the craft note resolved.
- [ ] **CONV-0c** — export DONE (2026-07-30 16:22; zip on the external mirror, sha256 `9f35cd53…284885c`, OTS-stamped 2026-07-31 with the .ots committed in `timestamps/`). Remaining, at the desktop: zip → archive/ + Dropbox, then tell code-claude to update the chatgpt_README completeness line.

## 3. Beta close (~20 August)
- [x] **Beta window closed 2026-08-20 — and it closed empty. Recorded plainly, 2026-08-21.**
      The window ran 30 July–20 August and closed empty: **no invited reader replied, and no seat
      was filled.** So: **no external human read this book before publication.** Nobody but the
      author.
      **What stood in for it** — all of it in `record/`, and all of it machine or author, not a
      stranger's eyes: the hostile read (P1–P16), the reference census, the cold check, and the
      pre-release audit of 2026-08-21 that found the shipping build was still the draft build.
      **The book claims nothing it did not get** — verified 2026-08-21 by sweep: the manuscript makes
      no acknowledgement of readers, no thanks to a reviewer, no claim of outside review. The only
      "early readers" phrases in the source are inside suppressed craft notes. Nothing to retract.
      **Open question, and it is the author's alone:** whether the how-made note should *say* that no
      one outside read it. The book's standing rule is that concessions stay on the page; this is a
      concession, and it is currently not on the page.
      **The reception gate therefore moves to publication, and the errata loop is its instrument** —
      `README.md`'s issues route, the gate, the patch, the `ERRATA` line, the next printing. The book
      said it can lose; that is now where it finds out, in public, rather than in a reader's email.
- [x] **Thank the readers — moot, closed 2026-08-21.** There is no feedback to thank anyone for and
      none to quote; the ledger closes the item.
- [x] **Declare the interior final — DONE 2026-08-21.** *"interior is final."* No further prose
      changes without a reopened ledger. The state being declared final: **202 pp, both editions
      0 errors / 0 Overfull**, index live on folios 191–192, both plates in, ISBN in the kolofon.
      The last prose-adjacent patch was P17 (`ce4a7d4`), which changed no prose — its one conditional
      did not fire because the page already carried the paragraph it would have added.

## 4. Convergence — fires only after §3
- [x] **Final interior build approved, and the page count is 202.** Both editions built 2026-08-21:
      0 errors, 0 Overfull, 202 pp, trim 432 × 648 pt. Identical box counts between editions, as they
      must be — the only edit that day was a source comment.
- [ ] KDP setup: account, new paperback title, metadata (title, subtitle, author, description = the back-cover blurb, categories/keywords — chat-claude drafts these on ask), pricing (yours), territories.
- [x] **ISBN — done, and the route changed: it did not come from KDP.** Registered with DBC
      2026-08-10: publisher of record **Niels Bonde Jensen**, forlagsnummer 977519, this paperback
      **978-87-977519-1-6**. Now in the kolofon (with a publisher line, which the page had never
      carried) and in a real EAN-13 on the back cover — see `record/ISBN_AND_BARCODE_2026-08-20.md`.
      **KDP is therefore set up with your own ISBN**, not KDP's free one: theirs is Amazon-locked
      and would split the edition IngramSpark has to share. Expanded Distribution stays **OFF**.
- [ ] Confirm "First edition, 2026" is still true of the calendar; if it slips, the year changes with it.
- [x] **Cover: `\PAGECOUNT` set to 202 and the spine computed — done 2026-08-21.** Spine
      **0.5050 in**, wrap **12.7550 × 9.25 in** (3827 × 2775 px at 300 dpi), 0 errors / 0 Overfull,
      barcode re-scanned and still decodes `9788797751916`. Spine ink centred to within 0.005 in,
      margins 0.1833 / 0.1783 in against KDP's 0.0625 in minimum. **The cover file is now
      upload-ready** — `cover/cover_wrap.pdf`.
- [ ] **Yours now: KDP previewer → order the one physical proof.** Judge the proof on paper:
      **parchment right, sanguine not maroon**, the hatching gaps open (check the sparsest hatching
      near the glare and the densest at the ball-cluster inset and the spiral), plates crisp, spine
      centred, and — added 2026-08-21 — **the black title sits *with* the plate rather than *on* it**.
      Two fallbacks are named in advance so the read stays binary: gaps plugged by dot gain →
      `HIGH` = `#F1E9D6` and never darker ink; title reading detached → `#241812`, never oxblood.
- [ ] On proof approval: the release commit — imprint URL + ISBN + \PAGECOUNT in one commit, tagged first-edition-1.0 → code-claude runs the flip checklist (pending markers zero, CI gitleaks + reuse lint, beta-name sweep) → **flip the repo public** → publish on KDP. One day, all of it.

## 5. After publication
- [x] **DONE 2026-09-15 — KB ACKNOWLEDGED RECEIPT BY EMAIL. The pligtaflevering is made; the
      one item on this ledger that was law rather than housekeeping is discharged.** KB's Fysisk
      pligtaflevering office wrote *"Tak for den tilsendte leverance"* the day the resent package
      arrived — a written acknowledgement from the recipient, which is better evidence than any
      tracking page, so the residual postal-code check is moot and dropped. Only caveat, theirs:
      if anything proves unclear or missing in processing they may come back (nothing owed unless
      they ask). Same email corrects the record on the free-label portal — it is their standard
      route and works; the two failures were transient. Details in `SEND_BOOKS_KB_DBC.md`.
      Was: RESENT by 2026-09-15 (Niels) — the two copies + signed afleveringsliste went out on a
      new label after the mis-send. Was: REOPENED 2026-09-12 — the KB package never reached KB. Shipped 2026-09-09 with the
      right recipient *name* on the label but the wrong *address*: PostNord tracking
      (00073215400700552894) shows it delivered **4100 Ringsted, Fri 11 Sept 11.44** — your own
      town, not 1219 København K. The two copies and the signed afleveringsliste are in hand, so
      nothing is lost and nothing needs reprinting; **the deposit itself has not been made.**
      Deadline is untouched (~2027-02-25). Resend steps, with the postal-code check that would
      have caught it, are in `SEND_BOOKS_KB_DBC.md` §"The KB package went to the wrong address".
      *(The DBC package on the same morning went to 2750 Ballerup correctly — that item stands
      done.)* Was: DONE 2026-09-09 — pligtaflevering shipped via postnord.dk (paid label; KB's
      free-label portal was down two days, SMRP1024/SMRP1013 — FYI email sent to
      pligtaflevering.kbh@kb.dk same day); this one is law, not housekeeping. Author copies
      arrived 2026-09-08 (five, inspected, fine). CORRECTED 2026-09-08 against KB's own
      legal-deposit Q&A (pro.kb.dk): **two copies**, not four — sent to Det Kgl. Bibliotek,
      Christians Brygge 8, 1219 København K; deadline up to six months after publication
      (2026-08-25 → ~2027-02-25). The duty is the publisher's own here: the Danish-printer
      automatic route does not apply to KDP print-on-demand. Budget from the five in hand:
      2 to KB, 2 to DBC (their submission page asks for two + the oplysningsskema), leaving 1.
      **Full walk-through — addresses, the DBC form, and how mailing works post-PostNord —
      in `SEND_BOOKS_KB_DBC.md` (2026-09-08).**
- [x] **SUBMITTED 2026-09-09 — Lektørudtalelse door: 2 copies + printed oplysningsskema
      shipped to DBC Ballerup via postnord.dk. The sending IS the submission; DBC's lektors
      select from what arrives — if written, publishes ~3 months later. Was:** submit and get
      it accepted; it is what puts the book in front of Danish
      libraries, and it is week-one work, not someday work. **Clarified 2026-09-08: it cannot be
      applied for** — you send 2 copies + the oplysningsskema to Dansk Bogfortegnelse (DBC,
      Ballerup) for national-bibliography registration, and DBC's lektors select from what
      arrives; the sending IS the submission. Same afternoon as the KB package —
      see `SEND_BOOKS_KB_DBC.md`.
- [x] **US Copyright Office registration — EVERY ACTIVE STEP DONE; only the certificate
      wait is left.** Case **1-15268305891**, Standard/TX, filed and $65 paid 2026-09-25 via
      Pay.gov (a Danish card works). Claimant address = the MBE box. The two items that
      carried the clock are both discharged: the **shipping slip** was created on the planned
      retry 2026-09-30 (the 09-25 failure was the known eCO flakiness, nothing about the
      case), and the **deposit was posted the same morning and DELIVERED Washington DC
      2026-10-07, 08:36** — seven days door to door, six weeks inside the mid-October target
      and seven weeks inside the retroactive window (~2026-11-25). Effective date is the
      Office's receipt, which has happened; the offsite-screening worry is moot. Tracking
      screenshots in `nbj/rights/usco-mailing/`. **Nothing to do but wait ~4–6 months for the
      certificate at the MBE box (roughly Feb–Apr 2027) — which is the reason the MBE box has
      to stay alive, and the one live dependency.** **The box itself is confirmed ACTIVE since
      2026-10-07** (activation notice + their written "nothing outstanding, it is active
      now"; found in the mailbox and logged 2026-12-13 in
      `nbj/rights/MBE_BOX_ACTIVE_2026-10-07.md` — the two-month "MBE silent" alarm was a
      logging miss, not their silence). Unlogged in passing: eCO warned on 2026-11-16 that
      the account password expired 11-24 — the next login will ask for a new one, nothing
      more. One loose end, not on the clock: *the $65
      is not evidenced in `nbj/rights/`.* The folder's USCO PDF is eCO's application receipt
      and carries no payment reference; Pay.gov sends no email. Pull it from eCO's case
      payment status or the 09-25 card statement before the certificate lands — recorded in
      `US_COPYRIGHT_REGISTRATION.md` §"Evidence gap". Was: FILED AND PAID 2026-09-25 with (a)
      the slip and (b) the mailing outstanding; was: IN MOTION 2026-09-25; was:
      decide by late September / early October, lean yes. Researched properly 2026-09-12; the
      whole plan is in `US_COPYRIGHT_REGISTRATION.md`. Three things the old row got wrong: what
      must arrive by ~2026-11-25 is the application **and fee and deposit copy**, and the deposit
      is a **printed book mailed from Denmark** through offsite mail screening, so the real
      deadline is weeks earlier; it is the **Standard application ($65), not the Single ($45)**,
      because only the Standard can disclaim the AI plates and filing the wrong one is refused
      rather than corrected; and the fee rises to $85 around 2026-11-11. Decision 0, which sets
      everything else: the amazon.com listing went live two days after publication, so this most
      likely counts as a **US publication** — which also triggers §407 mandatory deposit to the
      Library of Congress, satisfied by the same copy. Settle the public claimant address first
      (it goes in the public catalogue permanently), and order a spare author copy now. Was:
      by mid-November 2026, and lean yes. Copyright
      exists automatically under Berne; *registration* (~$65 online, eco.copyright.gov, one deposit
      copy) is what buys standing for statutory damages and attorney's fees in US courts — and in
      practice it has been the entry ticket to AI-training settlements, which is not hypothetical
      for this book's primary market. Registering within three months of first publication
      (2026-08-25 → deadline ~2026-11-25) preserves those benefits retroactively to publication
      day; later registration covers only what comes after it. No US deposit copies otherwise —
      mandatory deposit and the LoC cataloging programs do not apply to a Danish publisher.
- [ ] **Rights-evidence folder built 2026-09-19 — `nbj/rights/` (private, stays out of git).**
      A signable one-page publishing-rights declaration plus an indexed exhibit pile, ready so
      that a platform rights query becomes a ten-minute reply instead of a week of digging —
      plausible rather than hypothetical, since the manuscript source is public while the book
      is paid. The paperwork side is done: declaration built (1 pp, 0 errors), title/copyright
      pages extracted from the exact uploaded interior, commit history exported, exhibit index
      written. **Yours to finish, ~30 min, and one item is time-ordered:** read the folder's
      `README.md` first — it names one check to make at the publishing dashboard *before* any
      query arrives, and that check is the only thing in the folder that could cost anything —
      then export the three e-mails listed in `EVIDENCE_INDEX.md` §C (ISBN registration
      2026-08-10, legal-deposit list 2026-09-09, KB acknowledgement 2026-09-15) and re-save the
      one password-locked PDF openably. This folder is also the evidence base the US copyright
      registration (row above) will draw on.
- [ ] **LessWrong — not visited yet (noted 2026-09-07), and it is the book's most natural room.**
      The audience that takes minimal-arbitrariness arguments seriously reads there. The right form
      is not an announcement but a post that can lose on its own: the core argument (*less arbitrary,
      one mystery*) stated at full strength in one or two thousand words, the concessions kept on the
      page as the book keeps them, the book linked at the end rather than led with. Site norms point
      the same way — new accounts are moderated and promotion-shaped posts are received badly, so the
      post has to be a contribution first and a pointer second, which is conveniently the book's own
      standard. code-claude drafts on ask.
- [ ] **Phase 2: IngramSpark — DEFERRED TO OCTOBER 2026 (author's call, 2026-09-25).**
      Researched 2026-09-12, full setup guide in `INGRAMSPARK_PHASE2.md` (written up
      2026-09-15). The original "two to three weeks behind KDP" schedule would have made it
      due mid-September; waiting a month costs reach, not correctness. The one item worth
      doing *during* the wait, because it is a round-trip to Tennessee by email: send the
      DK-payout question to ingramsparkinternational@ingramcontent.com now, so the answer is
      in hand when the account opens. The short version: spine maths identical (206 pp →
      0.5150"), no title transfer needed because Expanded Distribution was never on, setup free —
      but the cover must be re-wrapped onto their per-title template, and **one question must be
      answered before opening the account**: whether a Danish bank can receive the EUR payout
      (Denmark is not eurozone; currency choice is effectively permanent) — ask
      ingramsparkinternational@ingramcontent.com first, fallback is USD PayPal with a $30
      threshold. Three decisions to make up front: payout currency, wholesale discount
      (55%+Yes-Destroy for stockability vs 40%+non-returnable for margin), per-market list
      prices (US stays $14.99 to match KDP). The whole reason the ISBN came from DBC
      rather than KDP is that this edition has to stay one edition across both. Expanded Distribution
      stays **OFF** on KDP (§4).
- [x] **PUBLISHED 2026-10-27 — submitted to KDP at $6.99 (70 %, $4.56/US sale), In review,
      live within ~72 h.** Same day as decided: pipeline built (`ebook/`), EPUB verified,
      author previewed in KDP's online previewer and approved ("it works"), DRM OFF
      (author's call, permanent), Select OFF, worldwide, ISBN + publisher in the KDP record.
      Full trail in `record/EBOOK_BUILD_2026-10-27.md`. Same day: EPUB bytes OTS-stamped
      (`timestamps/2026-10-27-ebook-first-edition/`), DBC e-bog registration SUBMITTED
      (ref SDKUN-38862, confirmation to the letterbox). KB e-book deposit DONE same day
      too (14:43 via aflevering.kb.dk, EPUB+cover, "Gennemført"; Niels's own 14:08
      submission makes it a harmless duplicate — KB reconciles on ISBN). **Tail CLOSED
      2026-10-29: (a) live-check PASSED a day early — ebook went live the same day it
      was submitted (KDP email 10-27 15:46 UTC), both formats linked on one product
      page, Kindle $6.99 (shows $8.74 from DK = + 25 % VAT, not an error), and the
      listing's gallery already serves the new back cover ("…and what survives");
      (b) evidence FILED in `nbj/ebook-deposit/DEPOSIT_EVIDENCE_2026-10-29.md` — DBC
      SDKUN-38862 verbatim + KDP live emails + back-cover screenshot. One
      expectation corrected: aflevering.kb.dk sends no receipt e-mail; KB's receipt
      is the portal's own Sendt list ("Gennemført"), re-viewable with MitID.**
      Was: **Kindle ebook edition — DECIDED YES 2026-10-27, and RE-SEQUENCED same day: ebook FIRST,
      IngramSpark waits (author's call — "ebook is important to start selling, IngramSpark not so
      much"; the Phase 2 guide and the unsent DK-payout email keep, nothing goes stale but fee
      figures already flagged re-check-at-signup).** ISBN
      **978-87-977519-4-7** (own forlagsnummer, assigned same day). Coexists with the free repo
      PDF deliberately — different audiences; the listing may say so. Quality target: reflowable
      EPUB built from the master tex, judged on an actual Kindle before it goes up; KDP Select
      stays OFF (exclusivity is foreclosed by the free PDF). The back-cover/listing copy it
      inherits is the 2026-10-27 wording — see `record/COVER_HEADLINE_2026-10-27.md`. code-claude
      scopes and builds the conversion on ask. Note: a digital edition raises its own
      pligtaflevering question (digital deposit is its own rule) — check when it ships.
- [x] Re-export the Claude data once this chat closes — **done 2026-08-24**: last-30-days export
      (full-history links failed as single-use/consumed; the 30-day filter includes active chats in
      full, largest chat complete through the close), filed in `archive/export-2026-08-24/`, stamped
      pre-scrub as `timestamps/2026-08-24-archives/`; `archive/` copied to the external mirror +
      Dropbox same day. Remaining: re-run the converter when CONV-1 starts.
- [ ] **Audiobook — STARTED 2026-10-29 (author's call: "we need to expand also with
      options… it is an experiment"; AI narration, author-owned master).** Route:
      ElevenLabs Studio (~$99 one-time, one month of Pro at render time), distribute
      Spotify + Google Play + Kobo + site, NOT Audible (ACX bars third-party AI
      narration for now), pligtaflevering on release via the same DBC/KB digital
      doors. Pipeline built and run clean same day: `audiobook/` converts the
      verified ebook build into 18 narration files (53k words ≈ 6 h) with 92
      flagged adaptation points. **All 95 flags are now DRAFTED with a proposed
      ruling and the exact spoken words — `audiobook/NARRATION_RULINGS.md` —
      and the spoken credits are in `audiobook/CREDITS_DRAFT.md`. Your sitting
      is the only thing blocking the render.** You need only disagree; anything
      untouched stands. Four calls are genuinely yours: (1) the three PAGEREF
      sentences that point at the page ("the table above") and are untrue in
      audio — the fix is prose; (2) whether the how-made note gains one sentence
      naming the narration (recommendation: yes, your words); (3) voice pick from
      samples; (4) price. **ISBN DONE 2026-10-29: 978-87-977519-5-4** (your own
      forlagsnummer 977519, check digit verified — paperback -1-6, e-book -4-7,
      audio -5-4; register with DBC at release as the other two were). Render
      gate: zero unresolved `[[` markers — the audio sibling of zero-overfull.
- [ ] CONV-1 with chat-claude: the marked-redaction scrub of both transcripts + per-chat INDEX → conversations/ tier goes public.
- [ ] Watch the letterbox: repo issues → gate → patch → ERRATA line → next printing. The book said it can lose; this is where it finds out.
- [ ] Someday, not now: RM-1's entrainment debt — edition two's first question, waiting in memos/.
