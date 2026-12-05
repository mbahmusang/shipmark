# Submission checklist — Gnome Tavern Hackathon (self-audit, 2026-12-04)

Criteria from the official DoraHacks hackathon page (read 2026-12-04).
READY = evidence in this repo/on-chain · PENDING = outside this repo.

## Hard requirements (missing any = disqualification risk)
- [x] Working testnet deployment + link — READY. Onyx (chain onyx-1),
      GPAS-activated:
      realm `gno.land/r/g1ywcgll38fx0pp6vurvhur0jm69f6yf2w2wqs5k/shipmark`
      https://latest.testnets.gno.land/r/g1ywcgll38fx0pp6vurvhur0jm69f6yf2w2wqs5k/shipmark
      addpkg txs: package `WQUAZKhFEi8c6rgmnPKhWZg2uthj5ys+W62LrKLTT+k=`
      (height 1618952), realm `i52r+4LgP4ovNjjJfWO0umLtBmF9RP7dP4Eta6z1dpk=`
      (height 1618954). Live Register + Attest executed on-chain
      (tx `8owI6ivQlXPchkiZKD24PFt91qvfks9LsY2S97EfkCE=`); Render verified
      via `vm/qrender`.
- [x] Genuine Gno component — READY: realm + pure package in this repo,
      both deployed from this source.
- [x] Public repo link (Required field) — READY:
      https://github.com/mbahmusang/shipmark (published 2026-12-05, MIT,
      full commit history preserved).
- [x] README — READY (`README.md`: concept, usage, enforced rules, tests).
- [x] Demo video (Required) — READY as a file (`media/demo.mp4`, 79 s,
      all values are the real Onyx records). The file ships in the repo
      (media/demo.mp4); if the form requires a hosted URL, upload is a
      short owner step.
- [x] Short description — READY, copy-paste draft below.
- [x] Project name rule — "Shipmark": no "Gno" prefix, no implied
      official connection. ✓
- [x] One genuine project, documented build process — READY
      (`BUILD-LOG.md` + commit history; anti-"mass generated" evidence).

## Short description (draft for the form)
Shipmark is an on-chain release attestation board on Gno.land. A project
registers once, then posts versioned release attestations — version
label, SHA-256 of the released artifact, short note — into a public
realm. History is readable via gnoweb/Render, versions must strictly
increase, and only the registering owner can attest, so a project's
release record cannot be quietly rewritten after the fact.

## Judging criteria (official weights) — where our evidence sits
- Technical quality (40%) — realm follows the current v1.8 idiom
  (`cur realm`, `cur.Previous()` caller identity), dependency-free
  Render escaping for user-controlled text, unit tests for the package
  AND the realm (`gno test` green), pure-package split for the logic.
- User appeal (20%) — anyone can verify a project's releases from a
  browser (gnoweb) or one RPC query; README shows the two gnokey
  commands end-to-end.
- Creativity (20%) — release provenance as a public good: the "fact of
  a release" separated from publisher-controlled pages.
- Documentation & demo (20%) — README, BUILD-LOG diary, DEMO-SCRIPT,
  79 s video built only from real chain records.

## Known gaps (honest)
- gnoweb browser screenshots are not in the package: headless Chrome in
  our environment cannot reach the testnet web UI (proxy tunnel
  refused); the video's read-proof is the verified `vm/qrender` output
  instead. A human-session screenshot can replace slide 5 later.
- On-chain board currently shows one registered project (shipmark
  itself, used for the live demo). More registrations are possible any
  time before submission at trivial gas cost.
