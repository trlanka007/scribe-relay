# M3.2/M3.3 — Manual browser feasibility observations

Date: 2026-11-30 | Evidence: owner-performed synthetic experiments, screenshots reviewed in conversation. No authenticated automation, publication, or private draft identifiers retained here. This is a sanitized transcription of visible observations, not raw screenshot attachments or an independent rerun. No task acceptance implied.

## Environment and provenance

Windows x64, user-agent strings report Edge 158.0.0.0 and Chrome 158.0.0.0 (both Chromium); exact installed versions and OS build unknown. Local origin http://localhost:8765, secureContext, clipboardWrite and clipboardItem all true in both. Personal Article editor. Rich-text runs used the user-triggered clipboard spike, not the standalone HTML rendered-selection baseline. Repository reference clipboard/index.html blob 059ade767b8d84a90b4cce9e75989c729e1276e4; media/index.html blob 440ebf60be3bc92b7e64d399f2f6d3769bd5c707; anchor.svg reference f807403ee6dede83bdc2ada441b946a258e59f54. These are repository identities, not independently checked local working-file hashes. Exact execution timestamps, local revision, extensions, correction counts and active timings not supplied. Scope authorized for manual synthetic experiments.

## Local clipboard observations (F08)

| Scenario | Observation | Boundary |
|---|---|---|
| T1 Edge explicit rich write / receiver | text/html and text/plain received; visible semantic tags for all E01–E11, Unicode, link target; browser document wrappers and fragment markers | Screenshot inspection only, not byte equivalence |
| T2 Edge explicit plain write / receiver | text/plain only, html empty; visible words, code lines and tab-separated table cells | Link URL, list numbering/nesting, divider and formatting lost; not complete semantic preservation |
| T3 Edge selection + Ctrl+C / receiver | Both representations; semantic markup and substantial inline browser CSS | Normalize carefully; no destination result for this text-copy route |
| T4 Edge site Clipboard toggle off | Toggle visibly off and status Rich write resolved | No rejection observed; fresh write under restriction reported by tester sequence, actual clipboard contents not rechecked for this attempt; exception path untested |
| T7 Chrome explicit rich write / receiver | Both representations, visible fixture HTML and plain text | Same observed structure as Edge, not byte equality |

## Personal Article observations (F01–F04, F07)

Edge initial paste and tester-confirmed reopen, Chrome initial paste only. All use explicit rich-write route followed by human paste. No corrections reported in these text drafts; separate post-correction checkpoint and timing absent. Chrome reopen not confirmed. Visible result is not editor model verification.

| ID | Edge paste | Edge reopen | Chrome paste |
|---|---|---|---|
| E01 H2 | Heading appearance | Same | Same appearance |
| E02 Unicode / br | Unicode visible, Second line flattened onto first | Same | Same |
| E03 bold/italic/inline code | Bold/italic visible, inlineCode() ordinary appearance | Same | Same |
| E04 H3 | Heading appearance; H2/H3 distinction uncertain | Same | Same |
| E05 link | Example reference blue link appearance | Same | Same |
| E06 ordered list | Two numbered items in order | Same | Same |
| E07 nested unordered list | Parent itemNested item concatenated; second item separate | Same | Same |
| E08 quote | Quotation visible with left bar | Same | Same |
| E09 divider | Horizontal rule visible | Same | Same |
| E10 table | FeatureValueAlphaOneBetaTwo concatenated; cell boundaries gone | Same | Same |
| E11 pre/code | Four visible code lines, indentation appears retained | Same | Same |

All 11 elements assessed visually; hyperlink target inside LinkedIn, exact heading levels and exact code whitespace remain unknown. No additional visible loss on Edge reopen, but no claim of semantic or byte equivalence. No repeatable supported profile promoted. Chrome persistence unknown.

## Media observations (F05/F06)

Separate drafts; browser appears Edge from UI and test sequence, exact version for media not independently shown. No Chrome media run yet.

| Scenario | Initial observation | Later observation / limitation |
|---|---|---|
| T8 rendered SVG selection paste | Heading and anchors A/B visible in order; image and caption absent; no visible warning | Actual copied media payload not captured; cannot localize loss to clipboard or editor; reopen unknown |
| T9A local PNG export | 480 x 240, 13,655 bytes; displayed SHA-256 b0025b663a9439f0dc5a59773c4b11f8c7d630d3bf8c07eace0935ea0291a2fa | Saved-file independent hash not supplied; no binary identity claim |
| T9B native body PNG upload | Image visibly between anchors, both labels and full border visible, caption control present | Alt control unknown |
| T9C body caption | Caption A — image between anchors. visible below image, anchors remain ordered | Whether screenshot followed reopen unconfirmed; persistence unknown |
| T10 native cover PNG upload | Image visible above title, both labels visible, horizontal borders visible but vertical border sides cropped; credit/caption control visible; body text remains separate | Reopen, entered cover caption, alt availability and exact crop geometry unknown |

## Proposed implications, not accepted rules

- Prefer explicit controlled HTML/plain clipboard write; manual selection alternative adds markup. Plain fallback needs explicit semantic-loss warnings.
- Test separate paragraphs for br, explicit hierarchy indicators and separate list items, readable row-labelled table text retaining source cells, and inline code alternatives. These are untested transformations, not supported capabilities. Do not silently concatenate cells or items.
- Manual native PNG body insertion with ordered anchor context and separate caption is a viable candidate recovery route on observed initial insertion. Keep asset and occurrence identities separate; retain original caption/alt values. Direct image paste remains unverified for other formats/routes. Cover requires separate crop-aware preview/guidance; do not assume body and cover rendering equivalent.
- Do not infer successful write from site permission state; handle actual promise resolution/rejection and test failure path separately.

## Remaining acceptance evidence

Confirm Chrome text reopen; inspect exact link target, heading styles, code whitespace, local fixture hashes and environment details; record separate rendered-selection text baseline and correction checkpoints as required by run sheet. Confirm saved PNG hash, body/caption and cover persistence, alt controls, direct media copy payload and reopen, and separate Chrome media runs. Test controlled clipboard rejection and destination alternatives. F11 benchmark still unmeasured. Ten informal scenarios attempted is not ten passed or full protocol completion. M3 remains open, no production changes, no accepted destination profile. #151/#171 evidence merged via #170/#173; owner acceptance remains separate.
