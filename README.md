# cain-42-inheritance-organisms

**CAIN-42 is an AGI–RSI superorganism on a Byzantine trust fabric. It doesn't read prompts; it gates actions.**
Main repo: [CAIN-42-Superorganism](https://github.com/cainstudio/CAIN-42-Superorganism) · **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Inheritance, meta-research and lineage organisms (PRS, META, IOP, ORG, SYNTH, OEL, CROWN, LEV, ACE, CIC, CLW).

**89 OMEGA-sealed evidence bundles.** Each is preregistered and signed (Ed25519 manifest, per-file SHA-256, Merkle root) and ships a standalone offline verifier that imports no CAIN code. Positive, partial and negative results are published alike.


Engine source is withheld (FIRME AI CORPORATION IP). Verification is record-level. Seals: [cain-42-verifier-kits](https://github.com/cainstudio/cain-42-verifier-kits).


## Audit it yourself

```bash
git clone --depth 1 https://github.com/cainstudio/cain-42-inheritance-organisms && cd cain-42-inheritance-organisms
python3 -m venv v && v/bin/pip install -r requirements-audit.txt
v/bin/python verify_all.py --full        # run every bundle's verifier (can take several minutes)
v/bin/python verify_all.py               # quick: integrity checks; a skipped verifier shows as PARTIAL, not PASS
```

For each bundle, `verify_all.py` checks the OMEGA seal's Ed25519 signature, recomputes the Merkle root inside that seal, hashes every file, compares all names and bytes with a signed content ledger, and runs the bundle's own verifier on a clean copy. Exit code 0 means every bundle passed; 1 means a check failed; 2 means something was not checked.

**Our own full run: 85 of 89 PASS, 0 FAIL, 2 PARTIAL, 2 UNSUPPORTED, 0 BLOCKED** (`REFERENCE_RESULTS.json`).

| Not a PASS | State | Why |
|---|---|---|
| `cmp-composition-2026-11-29` | UNSUPPORTED | verifier_imports_withheld_code:cain |
| `leve9-research-system-2026-12-01` | PARTIAL | weak_root_covers_first_file_only |
| `levx-powered-level-e-2026-12-01` | PARTIAL | weak_root_covers_first_file_only |
| `meta-meta-recursive-improvement-2026-11-29` | UNSUPPORTED | verifier_imports_withheld_code:cain |

PASS means the published records are intact and internally consistent. It does not re-run the experiments and is not a third-party review: the seals, ledger, verifiers and this script all come from CAIN-42.

**Correction, 2026-12-07:** kit 1 counted skipped verifiers as passes, did not check seal signatures and did not fail on a root mismatch. Kit 2.0.0 fixes this. The earlier results are superseded.

| Bundle | OMEGA seal | Sealed |
|---|---|---|
| [`level-e-supreme-6g-v2-exp-space-2026-12-01`](bundles/level-e-supreme-6g-v2-exp-space-2026-12-01/) | OMEGA-000001579 | 2026-12-01 |
| [`level-e-omega-2-multigen-2026-12-01`](bundles/level-e-omega-2-multigen-2026-12-01/) | OMEGA-000001565 | 2026-12-01 |
| [`level-e-omega-recursive-research-2026-12-01`](bundles/level-e-omega-recursive-research-2026-12-01/) | OMEGA-000001564 | 2026-12-01 |
| [`level-e-reviewer-packet-2026-12-01`](bundles/level-e-reviewer-packet-2026-12-01/) | OMEGA-000001563 | 2026-12-01 |
| [`level-e-supreme-6g-12lin-2026-12-01`](bundles/level-e-supreme-6g-12lin-2026-12-01/) | OMEGA-000001550 | 2026-12-01 |
| [`levx-powered-level-e-2026-12-01`](bundles/levx-powered-level-e-2026-12-01/) | OMEGA-000001538 | 2026-12-01 |
| [`leve9-research-system-2026-12-01`](bundles/leve9-research-system-2026-12-01/) | OMEGA-000001525 | 2026-12-01 |
| [`ascent-1-discovery-process-2026-12-01`](bundles/ascent-1-discovery-process-2026-12-01/) | OMEGA-000001524 | 2026-12-01 |
| [`e246y-level-e-selector-2026-12-01`](bundles/e246y-level-e-selector-2026-12-01/) | OMEGA-000001523 | 2026-12-01 |
| [`e246x-meta-method-transfer-2026-12-01`](bundles/e246x-meta-method-transfer-2026-12-01/) | OMEGA-000001522 | 2026-12-01 |
| [`e488-csp1-cost-selection-2026-12-01`](bundles/e488-csp1-cost-selection-2026-12-01/) | OMEGA-000001513 | 2026-12-01 |
| [`e513-blind-grammar-transfer-2026-12-01`](bundles/e513-blind-grammar-transfer-2026-12-01/) | OMEGA-000001512 | 2026-12-01 |
| [`level-e6-evidence-curve-2026-12-01`](bundles/level-e6-evidence-curve-2026-12-01/) | OMEGA-000001509 | 2026-12-01 |
| [`leve2-six-generations-2026-12-01`](bundles/leve2-six-generations-2026-12-01/) | OMEGA-000001508 | 2026-12-01 |
| [`e487-rdx2-hard-family-2026-12-01`](bundles/e487-rdx2-hard-family-2026-12-01/) | OMEGA-000001506 | 2026-12-01 |
| [`level-e4-heterogeneous-2026-12-01`](bundles/level-e4-heterogeneous-2026-12-01/) | OMEGA-000001496 | 2026-12-01 |
| [`e486-lev3-selection-fidelity-2026-12-01`](bundles/e486-lev3-selection-fidelity-2026-12-01/) | OMEGA-000001488 | 2026-12-01 |
| [`level-e3-meta-improvement-2026-12-01`](bundles/level-e3-meta-improvement-2026-12-01/) | OMEGA-000001487 | 2026-12-01 |
| [`e485-pdi1-primitive-identification-2026-12-01`](bundles/e485-pdi1-primitive-identification-2026-12-01/) | OMEGA-000001486 | 2026-12-01 |
| [`leve-evaluation-repair-compounding-2026-12-01`](bundles/leve-evaluation-repair-compounding-2026-12-01/) | OMEGA-000001484 | 2026-12-01 |
| [`level-e1-improver-fixed-point-2026-12-01`](bundles/level-e1-improver-fixed-point-2026-12-01/) | OMEGA-000001444 | 2026-12-01 |
| [`meta-e135-order-2026-12-01`](bundles/meta-e135-order-2026-12-01/) | OMEGA-000001363 | 2026-12-01 |
| [`e484-oel-joint-identification-2026-11-30`](bundles/e484-oel-joint-identification-2026-11-30/) | OMEGA-000001023 | 2026-11-30 |
| [`e483-oel-invented-macro-2026-11-30`](bundles/e483-oel-invented-macro-2026-11-30/) | OMEGA-000001019 | 2026-11-30 |
| [`e482-oel-fresh-salt-2026-11-30`](bundles/e482-oel-fresh-salt-2026-11-30/) | OMEGA-000001014 | 2026-11-30 |
| [`e481-oel-open-ended-lineage-2026-11-30`](bundles/e481-oel-open-ended-lineage-2026-11-30/) | OMEGA-000001007 | 2026-11-30 |
| [`crown-improver-selection-2026-11-30`](bundles/crown-improver-selection-2026-11-30/) | OMEGA-000000996 | 2026-11-30 |
| [`lev2-improver-improvement-2026-11-30`](bundles/lev2-improver-improvement-2026-11-30/) | OMEGA-000000993 | 2026-11-30 |
| [`lev1-level-e-2026-11-29`](bundles/lev1-level-e-2026-11-29/) | OMEGA-000000973 | 2026-11-29 |
| [`synth2-inheritance-budget-2026-11-29`](bundles/synth2-inheritance-budget-2026-11-29/) | OMEGA-000000968 | 2026-11-29 |
| [`cmp-composition-2026-11-29`](bundles/cmp-composition-2026-11-29/) | OMEGA-000000964 | 2026-11-29 |
| [`xgr-grammar-extension-2026-11-29`](bundles/xgr-grammar-extension-2026-11-29/) | OMEGA-000000961 | 2026-11-29 |
| [`act1-real-activation-2026-11-29`](bundles/act1-real-activation-2026-11-29/) | OMEGA-000000951 | 2026-11-29 |
| [`synth-synthesized-operator-2026-11-29`](bundles/synth-synthesized-operator-2026-11-29/) | OMEGA-000000949 | 2026-11-29 |
| [`prs-pure-rsi-genesis-2026-11-29`](bundles/prs-pure-rsi-genesis-2026-11-29/) | OMEGA-000000947 | 2026-11-29 |
| [`ifi-intelligence-feeds-intelligence-2026-11-29`](bundles/ifi-intelligence-feeds-intelligence-2026-11-29/) | OMEGA-000000941 | 2026-11-29 |
| [`coe-coevolution-plateau-2026-11-29`](bundles/coe-coevolution-plateau-2026-11-29/) | OMEGA-000000940 | 2026-11-29 |
| [`meta-meta-recursive-improvement-2026-11-29`](bundles/meta-meta-recursive-improvement-2026-11-29/) | OMEGA-000000937 | 2026-11-29 |
| [`org2-quantitative-organism-2026-11-29`](bundles/org2-quantitative-organism-2026-11-29/) | OMEGA-000000936 | 2026-11-29 |
| [`cic6-learned-research-policy-2026-11-29`](bundles/cic6-learned-research-policy-2026-11-29/) | OMEGA-000000935 | 2026-11-29 |
| [`cic5-third-order-space-2026-11-29`](bundles/cic5-third-order-space-2026-11-29/) | OMEGA-000000933 | 2026-11-29 |
| [`iop2-meta-research-2026-11-29`](bundles/iop2-meta-research-2026-11-29/) | OMEGA-000000931 | 2026-11-29 |
| [`org1-cognitive-organism-2026-11-29`](bundles/org1-cognitive-organism-2026-11-29/) | OMEGA-000000930 | 2026-11-29 |
| [`cic4-process-self-improvement-2026-11-29`](bundles/cic4-process-self-improvement-2026-11-29/) | OMEGA-000000929 | 2026-11-29 |
| [`cic3-third-generation-2026-11-29`](bundles/cic3-third-generation-2026-11-29/) | OMEGA-000000926 | 2026-11-29 |
| [`iop-inheritance-organism-2026-11-29`](bundles/iop-inheritance-organism-2026-11-29/) | OMEGA-000000924 | 2026-11-29 |
| [`cic2-gate-calibration-2026-11-29`](bundles/cic2-gate-calibration-2026-11-29/) | OMEGA-000000923 | 2026-11-29 |
| [`cic1-cognitive-inheritance-2026-11-29`](bundles/cic1-cognitive-inheritance-2026-11-29/) | OMEGA-000000922 | 2026-11-29 |
| [`classel-class-selection-2026-11-29`](bundles/classel-class-selection-2026-11-29/) | OMEGA-000000917 | 2026-11-29 |
| [`ace3-split-majority-2026-11-29`](bundles/ace3-split-majority-2026-11-29/) | OMEGA-000000916 | 2026-11-29 |
| [`cov2-partition-discovery-2026-11-29`](bundles/cov2-partition-discovery-2026-11-29/) | OMEGA-000000914 | 2026-11-29 |
| [`ace2-prior-replication-2026-11-29`](bundles/ace2-prior-replication-2026-11-29/) | OMEGA-000000910 | 2026-11-29 |
| [`cov1-grammar-coverage-2026-11-29`](bundles/cov1-grammar-coverage-2026-11-29/) | OMEGA-000000911 | 2026-11-29 |
| [`ace-autonomous-cognitive-evolution-2026-11-29`](bundles/ace-autonomous-cognitive-evolution-2026-11-29/) | OMEGA-000000904 | 2026-11-29 |
| [`clw-closed-loop-world-model-2026-11-29`](bundles/clw-closed-loop-world-model-2026-11-29/) | OMEGA-000000887 | 2026-11-29 |
| [`acx-surface-invariant-2026-11-29`](bundles/acx-surface-invariant-2026-11-29/) | OMEGA-000000880 | 2026-11-29 |
| [`cap-capability-activation-2026-11-29`](bundles/cap-capability-activation-2026-11-29/) | OMEGA-000000879 | 2026-11-29 |
| [`capa-capability-acquisition-2026-11-29`](bundles/capa-capability-acquisition-2026-11-29/) | OMEGA-000000877 | 2026-11-29 |
| [`cii-cumulative-intelligence-index-2026-11-29`](bundles/cii-cumulative-intelligence-index-2026-11-29/) | OMEGA-000000876 | 2026-11-29 |
| [`e464-evg-bounded-memory-2026-11-28`](bundles/e464-evg-bounded-memory-2026-11-28/) | OMEGA-000000802 | 2026-11-28 |
| [`e464-tcl-team-contract-lease-2026-11-28`](bundles/e464-tcl-team-contract-lease-2026-11-28/) | OMEGA-000000795 | 2026-11-28 |
| [`e464-promotion-gate-2026-11-28`](bundles/e464-promotion-gate-2026-11-28/) | OMEGA-000000794 | 2026-11-28 |
| [`cga-curriculum-admission-2026-11-28`](bundles/cga-curriculum-admission-2026-11-28/) | OMEGA-000000793 | 2026-11-28 |
| [`e464-hdo-handoff-dividend-2026-11-28`](bundles/e464-hdo-handoff-dividend-2026-11-28/) | OMEGA-000000792 | 2026-11-28 |
| [`e464-truth-maintenance-2026-11-28`](bundles/e464-truth-maintenance-2026-11-28/) | OMEGA-000000791 | 2026-11-28 |
| [`csg-curriculum-supply-2026-11-28`](bundles/csg-curriculum-supply-2026-11-28/) | OMEGA-000000789 | 2026-11-28 |
| [`e463-discovery-ledger-2026-11-28`](bundles/e463-discovery-ledger-2026-11-28/) | OMEGA-000000788 | 2026-11-28 |
| [`e463-selective-action-2026-11-28`](bundles/e463-selective-action-2026-11-28/) | OMEGA-000000787 | 2026-11-28 |
| [`e463-tct-team-contract-2026-11-28`](bundles/e463-tct-team-contract-2026-11-28/) | OMEGA-000000786 | 2026-11-28 |
| [`e463-cdm-coverage-dividend-2026-11-28`](bundles/e463-cdm-coverage-dividend-2026-11-28/) | OMEGA-000000785 | 2026-11-28 |
| [`e461-halo-hedged-alignment-2026-11-28`](bundles/e461-halo-hedged-alignment-2026-11-28/) | OMEGA-000000784 | 2026-11-28 |
| [`cgo-curriculum-organism-2026-11-28`](bundles/cgo-curriculum-organism-2026-11-28/) | OMEGA-000000782 | 2026-11-28 |
| [`e462-alpha-ledger-2026-11-28`](bundles/e462-alpha-ledger-2026-11-28/) | OMEGA-000000781 | 2026-11-28 |
| [`e461-osr-open-set-routing-2026-11-28`](bundles/e461-osr-open-set-routing-2026-11-28/) | OMEGA-000000779 | 2026-11-28 |
| [`e461-credit-ledger-2026-11-28`](bundles/e461-credit-ledger-2026-11-28/) | OMEGA-000000778 | 2026-11-28 |
| [`e461m-budget-routing-2026-11-28`](bundles/e461m-budget-routing-2026-11-28/) | OMEGA-000000777 | 2026-11-28 |
| [`e459m-nonstationary-routing-2026-11-28`](bundles/e459m-nonstationary-routing-2026-11-28/) | OMEGA-000000776 | 2026-11-28 |
| [`e460-aln-two-sided-alignment-2026-11-28`](bundles/e460-aln-two-sided-alignment-2026-11-28/) | OMEGA-000000775 | 2026-11-28 |
| [`e460m-memory-conformance-2026-11-28`](bundles/e460m-memory-conformance-2026-11-28/) | OMEGA-000000774 | 2026-11-28 |
| [`e459c-contrast-set-2026-11-28`](bundles/e459c-contrast-set-2026-11-28/) | OMEGA-000000770 | 2026-11-28 |
| [`e458-xfr-abstraction-transfer-2026-11-28`](bundles/e458-xfr-abstraction-transfer-2026-11-28/) | OMEGA-000000767 | 2026-11-28 |
| [`e457m-scope-certified-repair-2026-11-28`](bundles/e457m-scope-certified-repair-2026-11-28/) | OMEGA-000000765 | 2026-11-28 |
| [`e458p-cause-set-2026-11-28`](bundles/e458p-cause-set-2026-11-28/) | OMEGA-000000763 | 2026-11-28 |
| [`e457c-skill-card-2026-11-28`](bundles/e457c-skill-card-2026-11-28/) | OMEGA-000000729 | 2026-11-28 |
| [`e456s-organism-scheduler-2026-11-28`](bundles/e456s-organism-scheduler-2026-11-28/) | OMEGA-000000726 | 2026-11-28 |
| [`e455r-stopping-rule-2026-11-28`](bundles/e455r-stopping-rule-2026-11-28/) | OMEGA-000000724 | 2026-11-28 |
| [`e455m-derivational-repair-2026-11-27`](bundles/e455m-derivational-repair-2026-11-27/) | OMEGA-000000723 | 2026-11-28 |
| [`prsi-portfolio-2026-11-27`](bundles/prsi-portfolio-2026-11-27/) | OMEGA-000000587 | 2026-11-27 |
| [`e246-recursive-policy-2026-11-25`](bundles/e246-recursive-policy-2026-11-25/) | OMEGA-000000187 | 2026-11-25 |
