# Unity project safeguards

Keep these three rules in the project's existing instructions for either
[Unity's official plugin](https://github.com/Unity-Technologies/unity-agent-plugin)
or the [fallback skill](../SKILL.md). Preserve stricter project requirements.

1. **Editor identity.** Read the exact patch in
   `ProjectSettings/ProjectVersion.txt`. Match both the resolved project path
   and Editor version before sending any command. With multiple Editors, target
   only the matching instance. If that instance is ambiguous or unavailable,
   continue with source and serialized-reference inspection.
2. **Unsaved work.** Check the active scene, Play Mode, dirty scenes and assets,
   and unrelated file changes before mutation. Leave other instances alone.
   If unsaved work could be affected or its ownership is unclear, defer the
   affected operation, including refresh, mode changes and saves. Never use
   Save All to resolve uncertainty. Review alone authorizes no edits.
3. **Evidence.** Report static checks, compilation, Edit Mode tests, Play Mode
   behavior and builds separately. Name the project version and observed
   result for each relevant check. An unavailable Editor leaves compilation
   and Play Mode unverified unless independent results for this exact revision
   establish them. Distinguish a skipped check from a failed run and name the
   smallest remaining check.
