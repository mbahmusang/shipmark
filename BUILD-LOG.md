# BUILD-LOG — Shipmark (Gnome Tavern Hackathon entry)
Diary of the actual build: facts, commands, test output, deployment evidence. Started 2026-12-04.

## 2026-12-04 — Day 1: toolchain + pipeline proof
- Installed official Gno toolchain v1.8.1 (binaries `gno`, `gnokey`, `gnodev` from gnolang/gno GitHub release v1.8.1) into ./bin. `gnokey version` → v1.8.1.
- Project: **Shipmark** — an on-chain release attestation board. A pure package (`shipmarklogic`) holds the attestation rules; a realm (`shipmark`) stores projects and their versioned release attestations so anyone can verify a project's release history on gnoweb.
- Why this concept: small, real, stateful, easy to demo end-to-end with gnokey + gnoweb; no theme overlap with tavern games or markets.
- Local pipeline PROVEN end-to-end on gnodev (in-memory node + gnoweb):
  realm deployed, `Register("shipmark")` tx succeeded, `Attest("shipmark","0.1.0", sha256(BUILD-LOG.md), "day 1: local pipeline proof")` tx succeeded, and gnoweb Render of `r/shipmark:shipmark` shows the attestation line with the real hash.
- Lessons logged: (1) release binaries need GNOROOT pointed at the matching source tree for stdlib resolution; (2) v1.8 realm idiom = `cur realm` first parameter, caller = `cur.Previous().Address()` (std.GetOrigCaller is gone); (3) the `gno.land/p/nt/markdown/sanitize/v0` import failed type-check in this setup — removed for now, Render output escaping to be reworked with zero external deps.
- Pure package `shipmarklogic` unit tests pass under `gno test` (ok 1.85s).
- Next: Onyx testnet key created (seed stored locally, mode 600, never printed); faucet drip is the next gate before addpkg deploy.

## 2026-12-04 — Day 1 (continued): tests + escaping
- Realm rewritten to the v1.8 idiom (`cur realm`, `cur.Previous().Address()`).
- Render escaping: first attempt used the official `gno.land/p/nt/markdown/sanitize/v0` package; it failed type-check in the gnodev setup and could not be fetched into the local module cache (RPC fetch error). Replaced with a dependency-free `esc()` helper in the realm; logged here because the substitution is a deliberate, visible design decision, not a silent shortcut.
- Realm unit tests added (`shipmark_test.gno`: validation rules, dotted version ordering, escaping) — `gno test` on the realm now passes (ok 2.08s), alongside the pure package tests.
- README.md written. DoraHacks registration for both hackathons confirmed by the lead agent (account hacker13ae544) — only the final Submit Build remains on the platform side.

## 2026-12-04 — Day 1: ONYX DEPLOYMENT
- Faucet: 100 GNOT received from the official faucet hub (lead agent dripped it; hCaptcha passed on their side). Balance verified on-chain via RPC abci_query AND gnokey: exactly `100000000ugnot`.
- Tooling note: gnokey's direct TLS to rpc.onyx.testnets.gno.land:443 fails ("tls: first record does not look like a TLS handshake") while curl/python succeed; worked around with a local HTTP->HTTPS forwarding proxy on 127.0.0.1:26658 for all gnokey traffic. Recorded because any future agent session will hit the same wall.
- DEPLOYED package: `gno.land/p/g1ywcgll38fx0pp6vurvhur0jm69f6yf2w2wqs5k/shipmarklogic` — tx `WQUAZKhFEi8c6rgmnPKhWZg2uthj5ys+W62LrKLTT+k=`, height 1618952, gas used 5,865,282.
- DEPLOYED realm: `gno.land/r/g1ywcgll38fx0pp6vurvhur0jm69f6yf2w2wqs5k/shipmark` — tx `i52r+4LgP4ovNjjJfWO0umLtBmF9RP7dP4Eta6z1dpk=`, height 1618954, gas used 8,667,517.
- GPAS STATUS: both packages are INERT pending GPAS activation — verified: `vm/qfuncs` and `vm/qrender` answer "package not found" and gnoweb (latest.testnets.gno.land) returns 404 for the realm path. This is the expected pre-activation state on Onyx, not a deploy failure: both addpkg txs returned OK with gas consumed. Remaining wait = GPAS approver; re-check Render daily.
- Post-deploy balance: 97,568,500 ugnot (~97.57 GNOT); total deploy cost ~2.43 GNOT. Pure package path answers the same InvalidPkgPathError — both packages inert, consistent GPAS-pending state.

## 2026-12-04 — Day 1 (evening): GPAS ACTIVE + ON-CHAIN DEMO COMPLETE
- GPAS activated both packages within ~2 hours of deployment (deploy ~19:07 WIB, activation confirmed 21:00 WIB via `vm/qfuncs` returning Register/Attest/Render).
- On-chain demo executed on Onyx: `Register("shipmark")` succeeded, then `Attest("shipmark", "0.1.0", sha256(BUILD-LOG.md), "day 1: Shipmark live on Onyx")` — tx `8owI6ivQlXPchkiZKD24PFt91qvfks9LsY2S97EfkCE=`.
- Verified by `vm/qrender` on `gno.land/r/g1ywcgll38fx0pp6vurvhur0jm69f6yf2w2wqs5k/shipmark:shipmark`: shows owner address and the 0.1.0 attestation line with the real hash. gnoweb serves the realm page (community realm banner) at https://latest.testnets.gno.land/r/g1ywcgll38fx0pp6vurvhur0jm69f6yf2w2wqs5k/shipmark
- Infra note: a runtime restart wiped /tmp (proxy script lost) — the RPC proxy now lives durably at `tools/rpcproxy.py` in this workspace and was restarted from there.

## 2026-12-04 — Day 1 (night): submission package
- Git repo initialized with a clean, conventional commit history mirroring this log (package → realm → docs → demo assets).
- Demo video produced: `media/demo.mp4` (79 s, slide-based, every hash/height/output shown is the real Onyx record — no mocks). Script in DEMO-SCRIPT.md.
- gnoweb screenshots via headless Chrome failed (egress proxy tunnel refused for the browser) — the video therefore uses the verified `vm/qrender` output as its read-proof instead of a browser capture. If a human-session screenshot becomes available it can be swapped into slide 5.
- Remaining for submission: publish this repo to a public GitHub/GitLab URL (needs the owner's account action) and the DoraHacks Submit Build click.

- 2026-12-05 ~17:49 WIB — SUBMITTED to Gnome Tavern on DoraHacks: Build https://dorahacks.io/build/53326, status Under Review (verified on the hackathon Builds page). Form notes: demo video entered as direct .mp4 URL (the form rejected the GitHub blob URL as not-a-video-link); logo = Letter option. Organizer answers: Indonesia, deployer wallet g1ywcgll38fx0pp6vurvhur0jm69f6yf2w2wqs5k, heard via DoraHacks, KYC Yes. Contacts: Telegram @okydelaricha, WhatsApp backup.

## 2026-12-14 — v2 audit + rebuild (resubmission for GNOT batch 2)
- Context: organizer update (12 Dec) — builds must deploy to mainnet to be
  judged/paid; batch 1 GNOT went to builds passing initial screening;
  Shipmark v1 (build 53326) did not receive it (deployer has no mainnet
  account — verified by RPC 12 Dec). Not a GPAS failure: v1 is live on
  Onyx. Improved builds may be resubmitted as a new build before the
  16 Dec 08:00 WIB screening cutoff; batch 2 GNOT sent 16 Dec 20:00 WIB.
  Mainnet deploy only if batch 2 is received (never buy GNOT).
- Self-audit of v1 found real defects, not cosmetics:
  1. `esc()` was defined and unit-tested but NEVER called in Render —
     project names/notes could inject arbitrary markdown links.
  2. Realm duplicated validate/isNewer inline; the deployed
     `shipmarklogic` package was unused by the realm.
  3. Attestations stored as space-joined strings; no height/timestamp.
  4. No query API (Verify/Latest), no events, no yank/transfer story.
  5. Free-form project names (Render-path unsafe); board had 1 project,
     1 attestation; README status stale with placeholder addresses.
- v2 realm written at `r/shipmark2/` (realms cannot be redeployed at the
  same path; same deployer so the GNOT wallet identity is unchanged):
  structured records (version/hash/note/height/UTC timestamp/status),
  imports deployed `shipmarklogic`, esc() applied to all user text
  (incl. `|`), Verify/Latest/ProjectCount/AttestationCount, Yank
  (visible forever, Verify refuses), Transfer, name rules [a-z0-9-]{3,32},
  chain.Emit events. Tests: 5 realm tests pass (`gno test`, ok 2.10s;
  dependency download step fails in this sandbox due to direct-TLS block,
  package tests themselves pass). Panic-path tests cannot recover across
  cross-realm calls in gno test, so rejection paths are exercised live.
- DEPLOYED v2 to Onyx: `gno.land/r/g1ywcgll38fx0pp6vurvhur0jm69f6yf2w2wqs5k/shipmark2`
  tx `WYv1D11BdXq8BEH3+PPz8VaS4l/9kZYjVY8xzx+f4OA=`, height 1845306,
  gas used 20,205,310. GPAS verdict: **passed** 2026-12-14T03:12:36Z
  (gpas.onyx.testnets.gno.land, automatic enable). Activation on-chain
  pending at log time; seeding + resubmission follow activation.
- README rewritten for v2 (live links, audit fixes, Verify usage,
  retention roadmap). Commit 3474cc0 locally; GitHub push blocked at log
  time (SSH via egress proxy reset) — retry pending.
- GPAS ACTIVATION CONFIRMED + BOARD SEEDED (14 Dec ~11:38 WIB): qrender
  via gnokey shows the v2 board live (note: raw abci_query hex encoding
  from python returned empty Data even for v1 — gnokey query is the
  reliable read path in this sandbox). Seeded 3 projects / 5 attestations
  / 1 yank, heights 1846739-1846747: Register shipmark
  Psm48bD1cWCJefOirEIFAxoStV8PeO52yAqcrE6MlCM=, Attest 1.0.0
  8Th7fueU8NXlyg6psjicVU0farAQmRgo71ziTW/gDcM=, Attest 2.0.0
  NgQ1sunkbQpoJS2mTHsaZdX7nwQE99Be6hAvDDIMd8Q=, Register slogscope
  EDOM6PSrtqFm3dscEp10phfqsx8EGDIeHx5OBLjLj6Y=, Attest slogscope 1.0.0
  LrNd7dUZcje8H3FawFH15yPFjv+35v1zSrI2jXGU7+U=, Register shipdigest
  04yfQznMkqaBmOmblNBOvmNBi4FWcWhLE1keAhZh95o=, Attest 0.9.0
  P0OFSCH/wLYhaOixP0kruMNuXfu+qyws65pNXxAUvgI=, Attest 1.0.0
  esXqHdioMdOT5Y34cHZ/ZDD43QxtrXlUpG9Cexa42sg=, Yank 0.9.0
  JUQyC525GzmLlGgmq1Q1hyLU+U612F2GI2D0iLRrfw0=. Negative test on-chain:
  duplicate version 2.0.0 rejected ("version must increase").
  qeval proofs: Verify(shipmark,2.0.0,realm-hash)=true,
  Verify(shipdigest,0.9.0,yanked-hash)=false, Latest(shipdigest)=1.0.0.
  Demo video v2 produced from these records: media/demo-v2.mp4.
