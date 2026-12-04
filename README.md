# Shipmark — on-chain release attestations

**Shipmark is a release attestation board on Gno.land.** A project registers
once, then posts versioned release attestations — a version label, the
SHA-256 hash of the released artifact, and a short note. The full history
lives in a realm and stays readable through gnoweb, so anyone can verify
what a project shipped, in what order, without trusting a website the
project controls.

Built for the **Gnome Tavern Hackathon** (Gno.land) on DoraHacks.

## Why

Release notes and download pages are controlled by the publisher. Shipmark
moves the *fact of a release* — version, artifact hash, timestamp on-chain —
into a public realm that the publisher cannot quietly rewrite afterwards:
versions must strictly increase, only the registering owner can attest,
and every attestation is a signed transaction.

## Layout

| Path | What |
| --- | --- |
| `r/shipmark/` | The realm: project registry, attestation log, `Render` board. |
| `p/shipmarklogic/` | Pure package with the validation and version-ordering rules, unit tested in isolation. |
| `BUILD-LOG.md` | The build diary: facts, commands, test output, deployment evidence. |

## Use it (testnet)

```sh
REMOTE=https://rpc.onyx.testnets.gno.land:443
REALM=gno.land/r/<deployer-address>/shipmark

# 1. Register your project (one per name)
gnokey maketx call -pkgpath $REALM -func Register -args "myproject" \
  -gas-fee 100000ugnot -gas-wanted 5000000 -chainid onyx-1 -remote $REMOTE you

# 2. Attest a release (hash = sha256 of the artifact you shipped)
gnokey maketx call -pkgpath $REALM -func Attest \
  -args "myproject" -args "1.0.0" -args "<64-hex-sha256>" -args "first stable" \
  -gas-fee 100000ugnot -gas-wanted 5000000 -chainid onyx-1 -remote $REMOTE you
```

Then read the board in a browser at
`https://latest.testnets.gno.land/r/<deployer-address>/shipmark`
and a project's history at `.../shipmark:myproject`.

## Rules the realm enforces

- A project name can be registered once; only its owner can attest.
- Version labels must increase (dotted-numeric comparison; other labels
  must at least change).
- Hashes must be 64 lowercase hex characters (a SHA-256 digest).
- Notes are capped at 280 characters; user text is escaped before it is
  rendered as markdown.

## Tests

```sh
gno test ./r/shipmark ./p/shipmarklogic
```

## Status

Local end-to-end pipeline verified (deploy, Register, Attest, Render on a
local gnodev node). Onyx testnet deployment follows in `BUILD-LOG.md`.
