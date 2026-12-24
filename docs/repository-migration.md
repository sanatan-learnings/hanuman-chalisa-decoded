# Repository identity migration review

Tracked by [source issue #1](https://github.com/sanatan-learnings/hanuman-guide/issues/1).
This is a preparation record. The agreed repository name is
`hanuman-guide` and the public title is **Hanuman Guide**. The owner will perform
the GitHub rename after reviewing the prepared source and consumer changes.

## Scope and current evidence

The source baseline is `ee532271bf93b38ac8962942bbe99dbd31406c0c`.
The consumer's [Learn organization, PR #74](https://github.com/sanatan-learnings/hanuman-gpt/pull/74),
was merged on 2026-12-24. It already separates four shared Foundations chapters
from the Hanuman Chalisa path and preserves eight legacy website redirects.

| Surface | Finding | Migration action |
| --- | --- | --- |
| Source README | Current title, introduction, chapter grouping, issue URL and attribution use the Chalisa identity | Introduce the agreed umbrella identity and Foundations/text paths; retain original credit and explain the former title |
| Source editorial guide | Purpose, seven-part organization and return-to-Chalisa convention assume one reading path | Describe Foundations and the existing Chalisa path; retain text-specific requirements and review future paths separately |
| Source chapters and graphics | Existing filenames, chapter numbers, internal links and credits are stable | Preserve during the rename; handle editorial changes separately |
| Source AGENTS.md | Links to editorial guide and requires preservation of sources, credits and navigation | Retain and follow |
| Source LICENSE | CC BY-SA 4.0 | Preserve byte for byte, including third-party exclusions |
| Source automation | No workflows, badges, package files or publishing configuration are tracked at this baseline | No source automation migration identified; separately inspect GitHub settings, integrations and repository description |
| Consumer registry | `_data/chalisa-learning.json` holds repository, revision, title and credit | Update identity after review; pin a real, verified source commit; retain original attribution |
| Consumer CI | Source checkout repeats the repository name | Read repository and revision together from the registry; keep imports pinned |
| Consumer documentation | `docs/guides/chalisa-learning.md` and `docs/guides/agentic-content.md` describe the former identity | Update source identity and import instructions; retain stable technical filenames |
| Consumer exports | Generator derives source repository, revision, license and attribution from the registry | Verify all provenance fields against the registry; retain `decoded/` IDs and `/content/v1/` URLs |
| Consumer UI | `/learn/`, `/learn/foundations/` and `/learn/hanuman-chalisa/` already express the intended structure | Preserve routes, chapter anchors, navigation and legacy redirects |

Repository description to apply during the rename:
“Shared foundations on Hanumanji, the Ramayana and Tulsidas, with text-specific
learning paths beginning with the Hanuman Chalisa.”

## Separate editorial work

A rename does not make these chapters comprehensive coverage of other texts.
Keep the following as an editorial backlog; do not silently rewrite imported prose:

- Part 1 opens with entering the world of the Chalisa and ends with a Chalisa connection.
- Part 2 frames its opening, choice of tellings and Kanda overview around Chalisa references.
- Part 3 introduces Hanumanji's names through the Chalisa, returns to Chalisa verses and transitions to Tulsidas.
- Part 4 opens with the poet behind the Chalisa, includes composition traditions and leads into Part 5.
- Parts 5–6 remain explicitly Hanuman Chalisa material. Part 7 remains in development.
- Future paths require their own source review, explanations and navigation; the rename creates no new published chapters.

The existing Chalisa connections remain useful examples within Foundations.
Any broadened opening, transition or additional text-specific connection should
receive an editorial review with sources before a fresh pinned import.

## Reviewed migration sequence

1. Naming agreed: `hanuman-guide` / **Hanuman Guide**.
2. Review the source README/editorial-guide changes and a separate consumer migration diff. Preserve source history, author credits, individual notices, chapter filenames and license.
3. Publish and merge the reviewed source identity changes, then record the resulting full commit SHA in the consumer. A local draft SHA supports local verification only; if merging produces a different SHA, update the pin and rerun import verification.
4. Owner handoff: after the prepared diffs are reviewed, rename the existing GitHub repository in **Settings → General → Repository name** from `hanuman-chalisa-decoded` to `hanuman-guide`. Update its description and check external integrations. Do not create a replacement repository or rewrite history.
5. Update maintained Git remotes, issue/source links, import instructions and consumer registry to the new repository. Pin the reviewed source commit.
6. Regenerate snapshots with `node scripts/import-chalisa-learning.mjs --source /path/to/source`, then run the same command with `--check`. Review the diff; unchanged chapters and graphics should remain unchanged.
7. Run learning tests, Python export fixture tests, Jekyll build, rendered learning-link checks and the full source/schema/export checker using the consumer CI commands. Check source links, all provenance fields, chapter navigation, English/Hindi behavior, stable export IDs and all eight old website routes.
8. Review and merge the separate consumer PR. Check live old GitHub URLs/remotes and website redirects after the rename; keep the issue open until this evidence is recorded.

If publication must be paused, keep the existing consumer pin and repository
metadata until the source is available at its reviewed new location. Retain both
old and new identity information in the reviewed attribution so prior creators
remain credited.
