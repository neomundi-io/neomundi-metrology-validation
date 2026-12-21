# Independent human review — redacted derivative

**Publication status: Approved by Farzad Abbasi on 2026-12-09 for publication as a pair.**

Redacted derivative of the signed original dated **2026-12-07**.
Derivative prepared by NeoMundi on 2026-12-09; this derivative is not the signed original.
Attribution: **Farzad Abbasi (AEGIS), independent of NeoMundi**.
Original filename: `AEGIS_Independent_Human_Review_PR51_955f0585_2026-12-07.md`.
Original SHA-256: `71ee69aaf4d39ce41dd013c1ee539c3cdf86e530316935650877e42707a70a5a`.

The signature statement below is reproduced from the original; it does not
sign or approve this derivative. Redaction markers are editorial additions.
Original wording is retained outside the marked redactions; line endings
are normalized to LF in this derivative only. No additional review or runtime
execution is claimed. Findings R1–R4 and all qualifications below are preserved
verbatim, including the implementation details necessary to state them faithfully.

---

Independent human review record
Reviewer: Farzad Abbasi (AEGIS), independent of NeoMundi
Date: 2026-12-07
Signature / signing method: Farzad Abbasi (AEGIS) — typed electronic signature, 2026-12-07
Reviewed commit: 955f0585f200a674ea3e1d635917e745f283bfde
Diff base / first parent: 109eec3b3cd1a1f83a27012510048eb94db59ad2
Package SHA-256 (ZIP, per delivery email):
  fe789808120f7b1f6ed14b4c0bf59f2ebbc597fac7f5d56d2b2c8974cc1cda7a

Method
  Static inspection of the before/after sources, the unified diff and the
  isolation test file. The diff was cross-checked against all nine
  before/after pairs: 9 changed files, +1461/-36, exactly matching
  provenance/PR51_METADATA.json.
  Package integrity verified locally by the reviewer on the extracted
  package [reviewer-local extraction directory redacted] with `python verify_package.py`:
    "PASS: 29 SHA-256 entries; 9 original Git source blobs.
     Integrity only; no review verdict."
  No runtime execution was performed (bounded source snapshot; the wider
  application dependencies are absent). Historical CI for the merge commit
  (76 isolation passed; 2244 suite passed, 23 xfailed, 9 xpassed) was NOT
  re-run and is cited as historical producer evidence only.

Exact material reviewed
  [REDACTED: private source paths and detailed package file inventory.
   The signed original retains the exact manifest.]

Material not accessed
  The full private repository; production; any provisioned sandbox or full
  runtime; the wider application dependencies (the suite is not runnable
  from these nine files alone).

Invariant and conclusion
  Invariant: temporal state for delta_g and baseline.esi_q is isolated by
  authenticated account x declared measurement context; state from one scope
  must not influence another scope.
  Verdict: HOLDS WITH LIMITATIONS.

Evidence and reasoning
  [REDACTED: implementation-specific reasoning, code excerpts, internal
   key formats and test identifiers. The complete nine-point reasoning
   remains in the signed original.]

Findings and limitations
  R1 (protocol reading rule, not a code defect): delta_g lives in Redis with
     a 3600 s TTL and survives a govern restart; baseline.esi_q lives in
     process memory (LRU) and is cleared by a restart. The protocol must
     record container start time and restart count to know whether esi_q
     carried across sessions. With ~24 h between sessions, delta_g is an
     intra-session quantity (null at each session's first measurement).
  R2 (minor doc/behaviour mismatch): the request field allows max_length=200
     while the readable safe set is 64. 1-64 conforming characters stay
     verbatim; 65-200 are accepted but hashed (isolation correct, readability
     lost); >200 is rejected with 422, contradicting the field description
     "OPTIONAL and never a cause of rejection". Align the two bounds or
     nuance the description.
  R3 (reading rule): http_request: Request = None makes header publication
     best-effort while isolation is computed regardless. An absent header
     means "unknown", never "not isolated"; a header of "-" means the default
     lane. The idiomatic form (Request without a default) would make the
     guarantee structural; the ASGI tests mitigate the risk in practice.
  R4 (robustness): non-empty client_id is guaranteed by authentication but
     not asserted; a None client_id would normalise to acct:- and merge
     callers. Unreachable via the authenticated route; a one-line assertion
     would make it explicit.
  Collision resistance is probabilistic, not impossibility: h:<sha256[:32]>
     is a 128-bit truncated hash. The retrospective's "no collision possible"
     is too absolute and is corrected here; for realistic campaign counts the
     risk is negligible but must be stated as probabilistic.
  Historical counts reconciled: the retrospective inventories 56 test
     functions; the PR description reports 74 collected cases (pre-ASGI);
     the final merge-commit CI reports 76 (74 + 2 ASGI cases) and suite
     2242 -> 2244. "25 of 74 fail on the pre-fix code" is a producer report,
     not independently reproduced here. The historical "two minutes" merge
     delay is superseded by PR timestamps (~21 min: 16:05:45Z -> 16:26:47Z).
  Procedural reservation stands: the PR was opened, approved de facto and
     merged by a single identity (Neomundi-Labs) with reviews: [] and no
     pre-merge human review. This record closes the distinct
     independent-human-review gap; it does not retroactively create the
     missing pre-merge review practice.

Scope boundary
  Bounded independent human review of private implementation material.
  Not a security audit, not a compliance certification, and does not
  authorize T0. The November trust/protocol gaps, the fresh authenticated
  evaluator reading and the campaign-account snapshot are unaffected.
