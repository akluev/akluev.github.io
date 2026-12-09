# SQLcl Project Awards 2026 Nominations: review notes

Working article: `_posts/2026-12-14-sqlcl-project-academy-awards-2026-nominations.md`.
Publication date and web image directory are 14 December 2026 for Talan APEX Week.
The title and slug are unchanged. The site has future: true, so the post can
be published before the displayed date. Design sources retain their creation directories.
The 2026 season concludes with a review of surviving nominees in February 2027;
the exact voting deadline and ceremony date have not been chosen.

## Current source of truth

Alex has rebuilt `C:/repo/realSQLclProject/docs/10.1-sqlcl_project_bugs.md`.
Use its permanent bug IDs for article nominees, not regression test IDs.
The register covers all tracked bugs, including those without automated tests.
The test kit provides supporting evidence for the cases it covers.

The reviewed summary has 33 entries:

- Fixed: 12, bugs #1, #6, #7, #8, #11, #12, #13, #14, #15, #16, #17, #30.
- Open: 14, bugs #9, #10, #18, #20, #22, #23, #24, #25, #26, #27,
  #28, #29, #32, #33.
- Dropped: 7, bugs #2, #3, #4, #5, #19, #21, #31. Do not include these in the article.
- Bug #22 is Open in readable mode and fixed in APEXlang mode only.

Do not confuse bug #30 (checksum) with test 024, bug #20 (ORDS export) with
test 011, or bug #32 (failed import recorded as run) with test 025.

## Current review scope

The approved opening, Mister caption and TL;DR are in the article. The TL;DR
links to Before the ceremony and introduces Academy membership in a gold
award callout. A table of contents follows it.

The post title is the only H1, supplied by the layout. TL;DR, Before the
ceremony, Welcome to the SQLcl Project Academy, In Memoriam and Nominations
are H2. In Memoriam follows Welcome and precedes Nominations; it is not an
award category. Award categories are H3, with individual bug discussions at H4.
An H2 Summary of nominees follows the final award and precedes Cast your
votes. Its 14 rows use register names, numeric bug order and links to all
categories in which each bug is nominated.

In Memoriam thanks the SQLcl team for bugs that affected Alex and were fixed
in 2026. All 12 Fixed records are linked individually. The callout has no
partial goodbye for bug #22 or technical caveats. Lifespans use SQLcl releases,
from the first recorded version to the version with the fix. The twelve
entries are sorted by permanent bug ID. They are not all automated tests.

The nominations have been shortened using Alex's latest notes. Nominee labels
use the permanent numbers and real names from the register summary. The
Before the ceremony section links both bug #30 and test case 024, and names
APEX 26.2 and ORDS 26.3 as the first new configuration. Each category has
a gold award callout containing its trophy and eligibility rule, immediately
after its heading and before the nominees. The image is centred above the
text at 220 pixels wide. In Memoriam has all explanatory text in its callout
before the table; there is no closing explanation after the table.

The callout is `.callout .callout-award` in `assets/css/style.css`, with a warm
gold background/border, dark-mode colours and a contained, responsive bug image.
The green Mister caption stays green. Images retain the normal lightbox.

## Current award categories

Prefer ironic "Best" titles and straight-faced praise for the bugs' unwanted
achievements. The descriptions should make the practical problem clear.
"Worst" feels closer to a complaint ranking; "Best" fits the Academy ceremony.
In Memoriam and Lifetime Achievement do not need a Best prefix.

The current order keeps Lifetime Achievement first, smaller annoyances early,
and Best Production Impact as the finale:

1. Lifetime Achievement: #20 and #10.
2. Best Everyday Annoyance: #9, #22 (readable mode), #23, #28 and #33.
3. Best Supported Issue: #9, #25, #26 and #28.
4. Best Improvisation: #24.
5. Best SQL Deployment Guardian: #18, #24, #26, #27, #28, #29 and #32.
6. Best Non-Project Bug: #10 and #32.
7. Best Production Impact: #32, #29, #24 and #20.

Best Supported Issue and Best SQL Deployment Guardian are working names based
on Alex's suggested categories. The former reflects Alex's view of intentional
behaviour; it does not imply that Oracle has confirmed every nominee as By design.
Documentation is not a condition of eligibility. The Guardian list uses short
entries to avoid repeating full descriptions of crossover nominees.
Best Supported Issue now uses the familiar "That's not a bug, it's a feature"
framing. Best Improvisation specifically requires behaviour accepted or
defended by the SQLcl team that contradicts the documentation and harms the
developer experience. Bug #24's defended APEXlang-mode layout qualifies.
Best Production Impact opens with "And finally, our most important category."

| Permanent bug | Test, if any | Current categories |
|---|---|---|
| #9, missing DROP INDEX | - | Best Everyday Annoyance; Best Supported Issue |
| #10, APEX import through MCP | - | Lifetime Achievement; Best Non-Project Bug |
| #18, stale alias folders | - | Best SQL Deployment Guardian |
| #20, ORDS exported for connected user | 011 | Lifetime Achievement; Best Production Impact |
| #22, lowercased names and validation failures | 001, 005 | Best Everyday Annoyance, readable mode |
| #23, unwanted users/table data | 007 | Best Everyday Annoyance |
| #24, source layout | 006 | Best Improvisation; Best SQL Deployment Guardian; Best Production Impact |
| #25, earlier-version APEX controller rejected | 008 | Best Supported Issue; older-format migration remains open |
| #26, old SQL controller retained | 010 | Best Supported Issue; Best SQL Deployment Guardian |
| #27, old entries restored on regeneration | 022 | Best SQL Deployment Guardian |
| #28, second export requires a clean Git state | 021 | Best Everyday Annoyance; Best Supported Issue; Best SQL Deployment Guardian |
| #29, missing workspace | 026 | Best SQL Deployment Guardian; Best Production Impact |
| #32, failed import recorded as successful | 025 | Best SQL Deployment Guardian; Best Non-Project Bug; Best Production Impact |
| #33, deleted components retained | 003 | Best Everyday Annoyance, readable mode |

Lifetime Achievement requires an Oracle acknowledgement at least three months
before nominations and an unresolved issue. The five-release threshold has
been removed. Bug #20 was acknowledged on 1 September 2026 and bug #10 on
5 June 2026, so both qualify. No automated test is required to qualify.

Best Production Impact covers serious production risk or severe difficulty
with deployment work. Bug #29 remains nominated with its properties-file
workaround explained; the category does not require an absence of workarounds.

## Evidence details to keep precise

- Alex dates bug #20 to the early SQLcl Project releases in 2025, at least
  25.4, from his manual experience. The automated kit starts at 26.1.2;
  that is not the first version in which he encountered the problem.
- Bug #17 was fixed in readable mode in 26.2.2 and APEXlang mode in 26.3.1.
- Bug #22's two tests cover related effects of one bug, not two permanent bugs.
  Its remaining readable-mode defect is an Everyday Annoyance nominee, not
  an obstacle specific to APEXlang deployment. The prose explicitly credits
  the APEXlang-mode fix in 26.3.1. Bug #27 still affects APEXlang mode.
- Bug #14's code fix does not normalise old Windows tracking rows automatically.
- Bug #16 is Fixed in 26.2 according to the register and Alex's manual
  verification. Archived readable-mode test 015 fails on 26.2.2 and passes
  from 26.3.0. The tribute attributes versions to the register; keep the
  test-history difference in mind if expanding this entry.
- Bug #6 is Fixed in 26.1.2 in the register. The suite's earliest pass does
  not independently prove when the fix first shipped.
- Bug #12's fix is verified by Alex in January 2026, despite the 25.4.0 label.
- Bug #11 (Project commands through MCP) is fixed. Bug #10 (APEX import
  through MCP) remains Open; do not merge them.
- Bug #25 remains Open for upgrades from SQLcl 26.1 or earlier across a
  controller-format change. Alex clarified that a pass between recent
  releases does not exercise the older migration case. Keep this detail here;
  Alex requested a short published description about deleting generated
  files so SQLcl can generate them again. The unused test 008 source link
  has been removed from the article.
- Bug #26 requires cleanup in the main branch as well as the current branch,
  according to Alex's experience. The article makes this migration cost explicit.
- Retired test 023 mixed bugs #29 and #32. Its retirement is not a fix.
- A 26.3.2 result describes its recorded configuration, not all combinations.
- The current test report's failed-row count includes mode distinctions and
  a retired test, so it is not a count of permanent open bugs.
- Bug #28's register name and minimal test refer to an unchanged second
  export. The article's examples now describe changes in APEX Builder and
  the next export, which is the normal workflow affected by the same guard.
  The rm joke remains in Everyday Annoyance.
- The nominee summary introduces the alternate view by bug number, making
  crossover nominations clear. Its entries reflect the final category edits.

## Voting and publication

- These are Alex's personal awards, unaffiliated with Oracle. His definition
  of a bug can differ from the SQLcl team's definition.
- Readers can send reproducible cases through the end of December 2026 for
  test cases and additional nominations.
- Reader votes go through the existing Discuss this post link, the future
  LinkedIn post sharing the article, or a tag in Alex's SQLcl forum threads
  linked in the article. No poll has been created or votes collected.
- Add the direct LinkedIn post URL after Alex publishes it.
- A verified fix withdraws the affected mode's nomination and receives credit.
- Approved tags and Mister hero photo remain unchanged.
- The working article is a normal Markdown post in `_posts`, so the usual
  localhost Jekyll server includes it. Nothing has been committed or pushed,
  and no reminder or preview server was started.

## Assets

- Official Talan logo: `https://www.talan.com/images/talan-logo-v2-3.svg`.
  Original saved as `source-assets/2026-12-08/talan-logo-original.svg`; web copy
  is `assets/images/2026-12-14/talan-logo.svg`, with intrinsic dimensions set
  to match the original viewBox. Original paths and brand colours are preserved.
  It links to Talan APEX Week and appears beside an italic event note above
  Mister, at 144 pixels wide with white backing for dark-mode legibility.
  The note uses a wrapping flex layout and introduces no extra callout.
  The event page is also listed in Sources.

- Original photo: `source-assets/2026-12-07/mister-concerned.jpg`,
  3943 x 2229, 1,992,176 bytes.
- Web photo: `assets/images/2026-12-14/mister-concerned.jpg`,
  2000 x 1131, 570,369 bytes; JPEG quality 85, original framing, 71.4% smaller.
- Revised gold trophy source: `source-assets/2026-12-08/sqlcl-project-trophy-gold-clean-original.png`.
  A final cutout pass reduced the coloured fringe around the standing figure.
- Web trophy: `assets/images/2026-12-14/sqlcl-project-trophy-gold-clean.png`,
  384 x 384, 149,343 bytes, PNG with alpha; displayed at 220 pixels wide.
  The eyes and terminal board are now metallic gold; the pedestal remains dark.
- Corrected tribute source: `source-assets/2026-12-08/sqlcl-project-tribute-rounded-legs-original.png`.
- Web tribute: `assets/images/2026-12-14/sqlcl-project-tribute-rounded-legs.png`,
  384 x 384, 202,357 bytes, PNG with alpha; displayed at 220 pixels wide.
  The same gold bug lies on its back with exactly six separately visible,
  short, thick legs in three pairs, with smooth rounded oval foot pads matching
  the standing trophy. It keeps the engraved X eyes and the terminal board
  beside it on the dark pedestal. Both the source and web copy were inspected:
  three far-side legs and three near-side legs, no split toes or claws, and
  no central appendage. The standing trophy was supplied as the style reference.
  Superseded image versions have been removed.
- The gold standing trophy appears in the TL;DR and above the seven award categories. The
  legs-up tribute trophy appears only in the tribute to fixed issues.
- Cat image optimisation used deterministic resizing and JPEG compression.
  Neither source photo was modified. The holiday photo remains unused.
- Trophy generation and edits used the built-in image generation tool, not
  the API CLI. Their original prompts are consolidated in
  `image-generation-prompts.md` beside this file.

The trophy concept is an original gold software bug holding a terminal,
on a database-shaped black pedestal with a SQLcl Project plaque. It has the
awards mood without relying on a human Oscar figure. The small web copy is
still zoomable through the site's existing image lightbox.

## Validation and local review

Build with the normal repository command:

```shell
bundle exec jekyll build --strict_front_matter --trace
```

The article is included in the normal site build and in Alex's existing
localhost Jekyll server. Its path is
`/blog/2026/12/14/sqlcl-project-academy-awards-2026-nominations/`.
No special draft flag or temporary HTML preview is needed. The temporary
Academy preview tree and its task-specific helper scripts were removed.

Source and rendered HTML checks confirmed the section order, green Mister
callout, nine gold award callouts, final image paths and twelve Fixed entries
in the tribute. The nomination bug IDs and links match the register summary.
The final image files were visually inspected. A live browser layout check
was not available earlier; review the callouts and tables at narrow widths
through localhost before publication.
