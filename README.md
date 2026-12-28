
What & why

Adds handoff documentation for the PS team (DI-4667, DI-4668):
- docs/EL_RUNBOOK.md: pipeline overview and schedules, promotion flow and approvals, pipeline inputs and common recipes, troubleshooting for known issues, open items and contacts.
- docs/PROMOTION_GUIDE.md: step-by-step dev → test → prod MR flow, approval rules per target branch, protected branch settings, pre-prod checklist and steps if a prod run fails.

Before this, pipeline knowledge, fixes and the promotion process were not written down in one place.

Type of change

☑ Documentation only (already checked, leave the rest unchecked)

Data impact

- Models / sources affected: none
- Needs a full refresh after merge: no
- Grain, key, or column renames: none
- Queries run to validate: N/A (documentation only)

Delete the empty --sql box.

Checklist

☑ README / reference docs / onboarding decks assessed and updated where needed. Check this one.
Leave the code-related items unchecked: pre-commit, pyright, bl evaluate, models documented, and column names. You can add N/A – docs only next to them if you like.
