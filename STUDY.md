# prs-pure-rsi-genesis-2026-11-29

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Pure RSI genesis: level-1 inheritance against a random-generalisation control — and what the control showed.

| | |
|---|---|
| OMEGA seal | OMEGA-000000947 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-29T16:52:14Z |
| Merkle root | `c0ebb3101b4b9f3961a0a1fdeccfac4daed04d65bf0057d693b3f8afd9e2516d` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 10 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/prs-pure-rsi-genesis-2026-11-29/`.

## Contents

- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PRS_DEVIATIONS.json`
- `PRS_ENGINE_FREEZE.json`
- `PRS_LIMITATIONS.md`
- `PRS_PREREGISTRATION.json`
- `PRS_REPORT.md`
- `PRS_RUN_REPORT.json`
- `SALTS.revealed.json`
- `verify_prs_offline.py`
