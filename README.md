# arkade-crypto-vectors

Pinned cryptographic test vector corpora for the
[arkade firmware](https://github.com/Arkade-Platform) CI gate.

This repo is a **fallback mirror** for the upstream NIST CAVP and
Wycheproof corpora consumed by the Phase 1 crypto-test-vector CI gate
(`arkade_blaster_v3` repo: `tools/signing/tests/fetch_corpora.py`,
`tools/signing/tests/corpora.lock`).

## Pinned files (matches `corpora.lock` SHA-256)

| File                        | Size       | SHA-256                                                            | Source                                                                                   |
|-----------------------------|------------|--------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| `nist-cavp-gcm.bin`         | 9,154,174  | `f9fc479e134cde2980b3bb7cddbcb567b2cd96fd753835243ed067699f26a023` | NIST CAVP `gcmtestvectors.zip` (2013)                                                   |
| `nist-cavp-sha.bin`         | 4,909,729  | `929ef80b7b3418aca026643f6f248815913b60e01741a44bba9e118067f4c9b8` | NIST CAVP `shabytetestvectors.zip` (2014)                                               |
| `wycheproof-aes-gcm.bin`    | 213,177    | `985e5ecc172e181eaf49e89508b9470dcf478002eb7e8559c707eb42dc97dfe7` | C2SP/wycheproof `testvectors_v1/aes_gcm_test.json` @ `4d535535851fff6e3f4a50ab1062faca5a13a302` |
| `wycheproof-ed25519.bin`    | 122,087    | `70471c053c711731f2195ef4875b60ea7f5d6793939d99058ac12da810cb8e00` | C2SP/wycheproof `testvectors_v1/ed25519_test.json` @ `4d535535851fff6e3f4a50ab1062faca5a13a302` |

## Trust model

The `corpora.lock` file in the firmware repo is the **single source of
truth** for these SHA-256 values. The fetcher (`fetch_corpora.py`) tries
the upstream URL first, falls back to this mirror on upstream failure,
then SHA-256-verifies whichever bytes it received against `corpora.lock`.

**Tampered mirror is detected by hash mismatch, not by trust.** The bytes
served here are not assumed authoritative — they are bytes that
historically matched the recorded SHA-256. If they ever drift, CI fails.

## Sync discipline

This mirror is updated **only via deliberate PR** that is paired with a
same-PR bump of `corpora.lock` in the firmware repo. Never auto-sync.

Update procedure:

1. In the firmware repo, edit `corpora.lock` (new URL or new commit pin).
2. Run `python tools/signing/tests/fetch_corpora.py --dest .corpus-cache --bootstrap`
   to compute the new SHA-256.
3. Open a PR in the firmware repo with the lockfile change. Verify CI
   passes (the new bytes pass all corpus tests under the new SHA).
4. After firmware PR merges, push the new bytes to this mirror with a
   commit message referencing the firmware PR.

## License / provenance

All vector files are derived from upstream public sources:
- NIST CAVP — public domain (US government work).
- C2SP/wycheproof — Apache-2.0 (see upstream LICENSE).

This mirror redistributes them unchanged for CI fallback purposes only.
