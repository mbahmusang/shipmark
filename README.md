# Shipmark — on-chain release attestations

**Shipmark is a release attestation board on Gno.land.** A project registers
once, then posts versioned release attestations — a version label, the
SHA-256 hash of the released artifact, and a short note. The full history
lives in a realm and stays readable through gnoweb, so anyone can verify
what a project shipped, in what order, and whether a downloaded artifact
matches the hash its owner attested — without trusting a website the
project controls.

Built for the **Gnome Tavern Hackathon** (Gno.land) on DoraHacks.

## Live on Onyx testnet (v2)

- Realm: `gno.land/r/g1ywcgll38fx0pp6vurvhur0jm69f6yf2w2wqs5k/shipmark2`
- Board: https://latest.testnets.gno.land/r/g1ywcgll38fx0pp6vurvhur0jm69f6yf2w2wqs5k/shipmark2
- Pure logic package: `gno.land/p/g1ywcgll38fx0pp6vurvhur0jm69f6yf2w2wqs5k/shipmarklogic`
- Deployer: `g1ywcgll38fx0pp6vurvhur0jm69f6yf2w2wqs5k`
- v2 addpkg tx: `WYv1D11BdXq8BEH3+PPz8VaS4l/9kZYjVY8xzx+f4OA=` (height 1845306)

The v1 realm (`.../shipmark`, submitted 5 Dec as DoraHacks build 53326)
stays live for the record; v2 supersedes it. See "What v2 fixed" below —
the audit findings are documented honestly in `BUILD-LOG.md`.

## Why

Release notes and download pages are controlled by the publisher. Shipmark
moves the *fact of a release* — version, artifact hash, block height,
timestamp — into a public realm that the publisher cannot quietly rewrite
afterwards: versions must strictly increase, only the registering owner can
attest, every attestation is a signed transaction, and a compromised
release can be **yanked** (marked with a public reason, never deleted)
instead of silently disappearing.

## What v2 fixed (audit of v1, 14 Dec 2026)

1. **Render escaping was dead code.** v1 shipped an `esc()` helper but
   never called it, so a project name or note could inject arbitrary
   markdown links into the board. v2 escapes every user-controlled string
   (names, descriptions, notes, yank reasons, including `|` so notes
   cannot break the history table) — and a test proves it.
2. **The pure package was unused.** v1's realm duplicated validation and
   version-ordering inline while the deployed `shipmarklogic` package sat
   idle. v2 imports it, so the unit-tested rules are the rules that run.
3. **Attestations were space-joined strings.** v2 stores structured
   records with block height + UTC timestamp + status.
4. **The board was human-only.** v2 adds `Verify(name, version, hash)`
   (one-call artifact check for downloaders and other realms), `Latest`,
   `ProjectCount`, `AttestationCount`, and `chain.Emit` events
   (`ProjectRegistered`, `ReleaseAttested`, `ReleaseYanked`,
   `ProjectTransferred`) for indexers.
5. **No compromised-release story.** v2 adds `Yank` (visible forever,
   `Verify` refuses it, `Latest` falls back past it) and `Transfer`
   (maintainer/key rotation without losing history).
6. **Names were free-form.** v2 restricts names to `[a-z0-9-]{3,32}` so
   they are safe in Render paths and cannot impersonate another project.
7. **The board was nearly empty.** v2 is seeded with real registrations
   and attestations (see `BUILD-LOG.md` for tx hashes), including a
   yanked demo release so judges can see the full lifecycle on-chain.

## Layout

| Path | What |
| --- | --- |
| `r/shipmark2/` | v2 realm: registry, structured attestation log, Verify/Yank/Transfer, Render board. |
| `r/shipmark/` | v1 realm, kept for the record (superseded). |
| `p/shipmarklogic/` | Pure package: validation + version-ordering rules, unit tested in isolation, imported by v2. |
| `BUILD-LOG.md` | Build diary: facts, commands, tx hashes, heights, audit findings. |
| `media/demo.mp4` | Demo video built only from real Onyx records. |

## Use it (testnet)

```sh
REMOTE=https://rpc.onyx.testnets.gno.land:443
REALM=gno.land/r/g1ywcgll38fx0pp6vurvhur0jm69f6yf2w2wqs5k/shipmark2

# 1. Register your project (one per name)
gnokey maketx call -pkgpath $REALM -func Register \
  -args "myproject" -args "what it is" \
  -gas-fee 100000ugnot -gas-wanted 5000000 -chainid onyx-1 -remote $REMOTE you

# 2. Attest a release (hash = sha256 of the artifact you shipped)
gnokey maketx call -pkgpath $REALM -func Attest \
  -args "myproject" -args "1.0.0" -args "<64-hex-sha256>" -args "first stable" \
  -gas-fee 100000ugnot -gas-wanted 5000000 -chainid onyx-1 -remote $REMOTE you

# 3. Anyone can verify a downloaded artifact against the attestation
gnokey query vm/qeval -data "$REALM.Verify(\"myproject\", \"1.0.0\", \"<sha256>\")" -remote $REMOTE
```

Then read the board in a browser at the link above, and a project's
history at `.../shipmark2:myproject`.

## Rules the realm enforces

- A project name (`[a-z0-9-]{3,32}`) can be registered once; only its
  owner can attest, yank, or transfer it.
- Version labels must strictly increase (dotted-numeric comparison; other
  labels must at least change).
- Hashes must be 64 lowercase hex characters (a SHA-256 digest).
- Notes/descriptions/reasons are capped at 280 characters; all user text
  is escaped before it is rendered as markdown.
- A yanked release stays visible with its reason; `Verify` refuses it.

## Tests

```sh
cd r/shipmark2 && gno test -v .   # 5 tests: attest/verify, yank, name rules, escaping, board render
cd p/shipmarklogic && gno test -v .
```

Note: `gno test` tries to download the already-deployed `shipmarklogic`
dependency from the chain; in sandboxes where direct TLS to the RPC is
blocked that download step fails while the package's own tests still run
and pass (`ok .`). Rejection paths that panic across a cross-realm call
(non-increasing version, non-owner attest) cannot be recovered inside
`gno test`, so they are exercised against the live realm and logged in
`BUILD-LOG.md`.

## Roadmap (retention phase)

- Mainnet deployment once the organizers' GNOT batch for mainnet
  publishing is received (per the 12 Dec organizer update; testnet build
  first, mainnet before the 18 Dec deadline).
- A small CLI (`shipmark attest ./dist/app.tar.gz`) that hashes, attests,
  and prints the gnoweb proof link in one command.
- Signature co-attestations: let a second maintainer countersign a
  release, so `Verify` can require 2-of-n agreement for high-value
  artifacts.
