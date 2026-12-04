# Shipmark — demo video script (~70 seconds)

Slide 1 (0–8s)   Title: "Shipmark — on-chain release attestations on Gno.land"
                 Sub: Gnome Tavern Hackathon · Onyx testnet
Slide 2 (8–20s)  Problem: release pages are controlled by the publisher.
                 Shipmark moves the fact of a release — version, SHA-256 of
                 the artifact, on-chain timestamp — into a public realm the
                 publisher cannot quietly rewrite.
Slide 3 (20–35s) Deploy evidence: addpkg tx hashes + heights for the pure
                 package and the realm (from BUILD-LOG), GPAS activation.
Slide 4 (35–50s) Live realm calls: Register("shipmark") + Attest tx hash;
                 the exact gnokey commands used.
Slide 5 (50–65s) Read proof: vm/qrender output of the project page —
                 owner address + the 0.1.0 attestation line with its hash;
                 gnoweb URL.
Slide 6 (65–72s) Rules enforced on-chain: one registration per name, owner-
                 only attestations, versions must increase, sha256 format
                 checked, notes capped and escaped in Render. Repo + links.

All hashes, heights and outputs shown are the real Onyx records logged in
BUILD-LOG.md — nothing in this video is mocked.
