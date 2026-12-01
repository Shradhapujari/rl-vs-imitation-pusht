# Handoff

Updated at the end of every session: done, next, blockers, who drove. Newest at the top.

## 2026-11-30 (driver: SP): onboarding, reviews, SP-7 and SP-2

**Done**
- Setup on SP's Mac with a uv venv (Python 3.10, same pins as `environment.yml`; no conda there):
  `pytest -q` 53 passed, pre-commit installed.
- Reviews: #22 approved (non-blocking: the CLI's `--env-steps 1e6` crashes `detail_tag` after the
  row is written). ZP's PRs: #30 and #32 approved; #31 changes requested (the resume fallback can
  pick a half-written checkpoint; LeRobot writes `training_state/` last); #33 commented (rows are
  from a dirty tree, `8b38f55-dirty`; rerun after SP-7/SP-2).
- #34: `write_json` ends files with a newline (the lint failure on #32/#33) and `rel()` writes
  forward slashes on every OS.
- #35 (SP-7, #26): one `results/evals/<run_id>.csv` per run, read with `load_evals()`. Shown on
  throwaway branches: the old shared `evals.csv` conflicts on merge and rebase, the new layout
  doesn't.
- #36 (SP-2, #16, stacked on #35): provenance columns `config_path, dataset_repo,
  dataset_revision, wandb_run_id`, filled by all five callers; old files get the new header.

**Next**
- MM: review #34, #35, #36. ZP: re-approve #29 (its approval was dismissed by the retarget).
- SP: after #29 merges, the SP-1 protocol sign-off in decisions.md (`sp/docs/eval-signoff`).
  Then SP-3 (W&B run names) and the SP-4 random floor, once #35/#36 are in `main`.
- ZP: rebase #30 onto `main`; fix #31; rerun #33's BC rows from a clean tree after #35/#36.
- MM: rebase `mm/exp/sac-seeds` onto #35/#36 before opening its PR, so its rows use the new
  layout and columns.

**Blockers**
- SP-1 sign-off waits on #29 (both edit `docs/decisions.md`).
- SP-4 cross-check waits on ZP-3 (#11).

**Notes for the next driver**
- For `lerobot/pusht` (images), the Hub's `main` differs from tag `v3.0`, which LeRobot trains on;
  `lerobot/pusht_keypoints` has both at `ace8c161a6`. Relevant to ZP-5.
- SP follow-ups from reading the evaluator: validate `meta` keys before the 50 episodes run;
  `LeRobotPolicy.act` doesn't clip to [0, 512] (check during SP-4); CUDA isn't fully
  deterministic, so Diffusion reruns on a GPU may differ slightly.

## 2026-11-29, second session (driver: MM): MM-1 interfaces (#2)

**Done**
- `tests/test_interfaces.py` pins docs/plan.md section 2 (obs/action space, demos, policy
  adapters, evaluation call, CSV columns, run IDs, checkpoint names); section 2 marked frozen.
- Fixed: an RL run's step-0 evaluation was saved as `<run_id>__final.json`.
- CI on the setup PR (#21) fixed by pinning CPU torch 2.10.0; Auto-fix is on for #21.

**Next**
- ZP and SP: accept the repo invite, review #21 (their commits) and the interfaces PR (2.2 for
  ZP, 2.3-2.5 for SP).
- MM: after both merge, MM-2 (#3) SAC seeds on an idle machine.

**Blockers**
- Reviews need ZP and SP to accept the invite first.

## 2026-11-29 (driver: MM)

**Done**
- Built the first version of the whole repo (see CONTRIBUTIONS.md) and smoke-tested every entry
  point into a scratch folder: SAC, PPO, BC→SAC, BC→PPO, SAC demo buffer, BC, UCB, even split,
  LeRobot training of Diffusion (keypoints and images) and ACT on 21 demos with resume, scoring
  LeRobot checkpoints, plots, summary table, GIFs. `pytest -q`: 25 passed.
- Team setup files: CLAUDE.md, CODEOWNERS, PR template, CONTRIBUTIONS.md, STATUS, decisions,
  pre-commit, CI workflow. `docs/plan.md` with workstream issues, approved by MM.
- GitHub: private repo `MayureshMore/rl-vs-imitation-pusht`, labels, milestones M0-M5, issues
  #1-#20 from docs/plan.md section 3 (MM's assigned); ZP and SP invited with write access.

**Next**
- ZP and SP: accept the repo invite; MM then assigns them their issues (#9-#20).
- Setup PR (closes #1): ZP reviews the imitation commit, SP the evaluation commit; rebase-merge after CI.
- Then each owner drives their own first issue (docs/plan.md section 4).

**Blockers**
- None for P5. Team-wide: Hugging Face org and W&B team are still open (CLAUDE.md section 1).

**Notes for the next driver**
- Scoring Diffusion Policy on the Mac's GPU is very slow (2 episodes took ~30 min with the machine
  loaded); score on the Colab GPU.
- Activate the env first: `conda activate pusht`.
