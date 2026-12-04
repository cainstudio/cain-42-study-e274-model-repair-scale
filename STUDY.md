# e274-model-repair-scale-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000233 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T14:15:32Z |
| Merkle root | `b813f6e47a7de46af082507b9d76ab28bc4502bfd37c8adbe501ef7d7f0729c5` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PARTIAL** |
| Files | 17 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e274-model-repair-scale-2026-11-25/`.

## Contents

- `E274_API_LEDGER.jsonl`
- `E274_DEVIATIONS.json`
- `E274_FINAL_REPORT.md`
- `E274_LIMITATIONS.md`
- `E274_MANIFEST.json`
- `E274_NEXT_PLAN.md`
- `E274_PREREGISTRATION.json`
- `E274_PREREGISTRATION_FREEZE.json`
- `E274_RESULTS.json`
- `E274_REVIEWER_INVITATION.md`
- `E274_REVIEWER_REGISTRY.json`
- `E274_ROWS.json`
- `E274_SIGNED_BODY.json`
- `E274_VARIANTS_COMMITMENT.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `verify_e274_offline.py`
