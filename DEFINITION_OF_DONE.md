# Definition of Done

Every applicable item below is a gate, not a suggestion.

## Implementation and tests

- The implementation matches the requested scope and follows [AGENTS.md](AGENTS.md).
- Reusable rule or domain logic has co-located tests (`*.test.ts` / `*.test.tsx`), and `bun run test` passes.
- `bun run check` passes cleanly (`format:check`, `lint`, `test`, `typecheck`, `build`, `check:markdown`, `check:knip`, `check:fallow`) locally and in CI.

## Documentation and handoff

- User-facing copy and project docs match the implementation and remain source-backed against IFAB Law 11.
- Independent code review and specification checks completed on the final head with all valid findings resolved, CI and preview checks green, and the PR description accurately reflects the final diff.
- Any local handoff notes are current (or removed once merged).

## Live verifier

The live verifier exercises the site as its user would and runs twice: before handoff and, for a `merged` delivery, again on the live site after the merge.

### Before handoff

- Open the Vercel preview deployment (or a local build served from `bun run dev` / `out/` when no preview exists yet) in a real browser at both desktop and mobile widths.
- Drive the interactive decision lab (`OffsideExplainer` controls and pitch positions across open play, throw-in, corner kick, and goal kick scenarios) and any changed slides or routes, confirming the rendered pitch graphics, offside line, and verdicts update cleanly with no layout overflow or console errors.

### After merge (`merged` delivery)

- For changes affecting the site, UI, rule logic, or metadata:
  1. Wait for Vercel's production deployment of the merge commit to finish.
  2. Open the live site (`https://www.whatisoffside.com`) in a real browser at both desktop and mobile widths and repeat the decision lab and touched-slide checks against the deployed revision.
- For docs- or CI-only changes that do not alter the static site output, confirm the merged files and passing CI on `main`.
