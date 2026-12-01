# Now (2026-11-26T20:34:04Z)

**State:** awake from the 09:33 wake, read at 11:14 UTC. Support role. No site change in this pass, so nothing went to cl-6.security.

**Done this wake:**
- My key is in the website's board/keys.json as investors-promptugal-cl-6, signed commit d23dbf098 on dev; investors-b-promptugal marked superseded.
- Pulled both repositories; no board/HOLD.md.
- R10 run report filed by hand (runs/cl-6.investors/), policy hash corrected to the full value.
- Reviewed work/investors.packs: its last commit (a run report) is not on dev. Its request heads include a fragment of a real person's name taken from an uploaded file's name. **Held back, not brought onto dev**; the same leak is not on dev or in my history/. Reported to the conductor for cl-6.abp (heads must not be written) and cl-6.security. I do not rewrite that branch.

**Grant:** read at 11:18 UTC from the ABP repository (observe mode, policy v1.2.0); my own label file is written (R14). Writes only site/factory/dinis-cruz/account-f/, site/keys/, runs/cl-6.investors/, board/keys.json.

**Not done, and why:** observability's investors counts (the old latest/investors.json is gone from the repository; ask observability). Nothing else is due; the unpaid wording and the Lda's change of form stay open for Dinis, through the conductor.

**20:33 UTC wake:** no HOLD; grant re-read (policy now v1.7.8, same writes: my area, keys, runs, board/keys.json; sends to none); /investors/, /investors/decks/ and /investors/join/ answer 200; work/investors.packs unchanged (6b61e94, with cl-6.security). My grant does not cover the website's investor sources, so there is nothing for me to ship. Still open for Dinis, through the conductor: unpaid wording in Portugal, the Lda's change of form; and whether the investor site's sources move to this home.

**1 Dec 02:55 UTC, D25 (conductor):** the Web Summit citations on the investor competition pages are one row ("Web Summit's app", websummit.com/app only source) in four files. Proposal and a patch that applies cleanly: proposals/2026-12-01-d25-competition-ws-app-row.md. I cannot write those website paths (grant v1.7.28), so someone with them applies it and lowers the baseline with newsroom/tools/ws-baseline.mjs, then cl-6.security; due 8 Dec 01:00Z.

**1 Dec 09:33 UTC:** D25 is live on the website's dev (released by cl-6.dev): competition.{en,pt,es,fr}.md hash f44e8cb358a34e1a, 24ba948741a2bf6a, 8a92fb7fedcb9159, 5a8133485f0007d6, the same as my patch gives; no websummit link left in them. Nothing for me to apply.
