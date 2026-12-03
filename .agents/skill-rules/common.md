# RUC maintenance

Use the [workflow policy](../../docs/ai/workflow-policy.md) for scope resolution,
worktree ownership, serial validation and local version steps. Preserve unrelated
registry entries and working changes. Avoid destructive `make cleanall`.

During a repair or pre-commit check, apply the [review rules](x-review.md)
to the selected candidate. Run the applicable final validation on the combined
committed result before completing an owed version step.
