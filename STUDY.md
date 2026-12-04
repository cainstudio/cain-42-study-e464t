# e464-truth-maintenance-2026-11-28

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** A support set is a claim, not a proof.

| | |
|---|---|
| OMEGA seal | OMEGA-000000791 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T16:29:13Z |
| Merkle root | `5f287ab92412b04212471bc2c40baf5cf41c9d28cf96ca5685e5b5026bcf9001` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **TRUTH_MAINTENANCE_VERIFICATION_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e464-truth-maintenance-2026-11-28/`.

## Contents

- `E464T_ACCEPTANCE_REGISTRY.json`
- `E464T_DEVIATIONS.json`
- `E464T_EXTERNAL_REVIEW_STATUS.json`
- `E464T_FINAL_REPORT.md`
- `E464T_LIMITATIONS.md`
- `E464T_MANIFEST.json`
- `E464T_NEXT_PLAN.md`
- `E464T_OMEGA_SEAL.json`
- `E464T_PILOT.json`
- `E464T_PREREGISTRATION.json`
- `E464T_PREREGISTRATION_FREEZE.json`
- `E464T_PUBKEY.pem`
- `E464T_PUBLIC_SUMMARY.md`
- `E464T_RUN_REPORT.json`
- `E464T_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e464t_offline.py`
