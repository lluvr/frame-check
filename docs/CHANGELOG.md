# Changelog

All notable changes to the Frame Check MCP server are documented here, in reverse chronological order. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres to [semantic versioning](https://semver.org/).

This changelog covers the public release line beginning with `0.8.0` (2026-04-27). Earlier development history is not part of the public canon. The Zenodo concept-DOI ([10.5281/zenodo.19888849](https://doi.org/10.5281/zenodo.19888849)) auto-resolves to the latest release for citation.

## [Unreleased]

## [1.3.1] - 2026-11-28

### Added

- **More true figures confirmed, never more called wrong.** A figure bound
  to no country, or taken by an aside ("Because the dobra is pegged to the
  euro and Portugal is the main supplier, inflation was 7.9%"), is also
  tried against the country the answer opens on and names most, when the
  figure's own clause names no country. Only an exact match counts.
- Growth is read where it is named by a country or demonym ("Croatian
  growth was 3.3%"), after an aside ("North Macedonia, which borders Greece
  and Serbia, grew 2.9%"), or carried from the figure before it ("The
  Ivorian economy expanded 7.2% ..., while Gabon managed 3.9%"). These
  confirm only.

## [1.3.0] - 2026-11-28

### Changed

- **The World Bank can call a figure wrong again, where its country is
  settled.** A disagreement becomes a contradiction only when the
  figure's own clause names that country and no other, its section is
  headed with it, or the answer names that country alone. A country
  named in an aside, a comparison, or another clause does not count, and
  a place the checker cannot read ("in the territories", "Scotland")
  leaves the figure unchecked. Seven fresh test sets were written to
  break the rule; the seventh found no true figure called wrong (0 of
  2,224) and caught 169 of 2,133 false ones.
- One country under two spellings is one place ("Türkiye" and "Turkey"),
  matched by World Bank code.
- Most other sources show their own figure beside a disagreeing one
  instead of calling the figure wrong. A company's filing and the
  document's own arithmetic still can.

### Added

- A company figure is checked against the filing for the period the
  text names, with the document's own arithmetic as a further check.
- Binding reads more of how answers are written: section labels and
  headings with an article ("## The Gambia"), demonyms, "for Bosnia and
  Herzegovina" after a figure, currency phrases that are not places
  ("GDP in current US dollars"), and growth carried across a short chain
  of figures.

### Fixed

- The MCP registry description stays within its 100 character limit.
  The longer 1.2.4 text was rejected.
- A figure written to its unit of rounding is compared at that precision
  ("roughly 230 billion" for 233.6 billion is a match).
- Line endings from Windows clients no longer change how paragraphs are
  read.

## [1.2.4] - 2026-11-26

### Fixed

- **PyPI stopped at 1.2.2.** The 1.2.3 tag built a wheel and opened a
  GitHub release, then waited on review because the public leak gate was
  red. This release publishes that checker: FRED by the period the text
  names, Wikidata units, and the US series fixes listed under 1.2.3.
- Removed a test that imported a module this package does not ship.
  That import failed the public leak gate, so the 1.2.3 tag was not
  approved.
- Wheel verification uses `--owner lluvr`. The 1.2.2 attestation is
  signed by `lluvr/frame-check`. `--owner Clarethium` does not resolve.

### Changed

- The PyPI summary matches the check this server runs, and it says this
  package lags the live site at frame.clarethium.com. The README source
  list names Wikipedia, Wikidata, CoinGecko, and web search, which the
  server already calls.

## [1.2.3] - 2026-11-07

### Added

- **FRED by period.** US macroeconomic figures (GDP, unemployment, CPI
  inflation, the funds rate, mortgage and Treasury rates, federal debt) are
  checked against the year or month they name. Rates are compared in points,
  and a stale figure is named: "That is the 2022 figure." Needs `FRED_API_KEY`.
- **Wikidata.** Heights and elevations, lengths, areas, diameters and radii,
  masses, city populations and company headcounts are checked in the claim's
  own unit, and a unit slip is named: "The figure is right in feet, not
  metres."

### Changed

- **Verdicts change for existing users.** Re-baseline anything that pins
  these results.
- The optional claim reader (`CLAIM_READER=on`, off by default) reads each
  document twice and keeps only what both readings agree on, so a verdict
  does not flip between runs. A metric that only the reader supplies can
  confirm a figure but not refute it.
- When Wikidata holds a value and disagrees, a matching Wikipedia passage no
  longer confirms the figure.

### Fixed

- "St. Louis" and similar abbreviations no longer split a sentence and lose
  its subject.
- True US macro figures are no longer contradicted by the wrong series. Core
  CPI, PCE, core PCE, the 2, 5 and 30-year Treasury yields and the mortgage
  rate are checked against their own series, and "core inflation", a credit
  card or loan interest rate, or a Treasury maturity with no series here is
  left unverified rather than read against the headline figure.
- A year-end figure ("ended 2023 at 3.9%") is read in December; a figure for
  part of the year, one end of a stated range, or a count ("raised rates 11
  times") is never contradicted by the year's average.
- A growth rate is only contradicted by two figures of its own metric, never
  when a source confirmed it, and never for comparable or same-store sales.
- A figure in parentheses is read as negative, a figure in another currency
  is not compared with a filing in dollars, and a split ratio ("50-for-1") is
  not read as an amount.
- A count beside the word GDP is not compared with GDP, and core inflation is
  not compared with the World Bank's headline rate.
- A measurement stated to the unit is no longer confirmed by a value 0.1 to
  0.5 percent away.
- The claim reader no longer retries past its timeout, and has a hard
  deadline, so a slow or stalled model call falls back to the rule-based
  reading instead of using up the whole verification budget.
- A US rate is read for the period nearest it in the text: a month named
  without its year ("up 7.0% in December"), a year-end, or an annual average
  beside a December figure. With no period named, December or the year's
  average confirms it, and only missing both contradicts it. A peak or a
  record low is never contradicted by an average, "a year earlier" is read a
  year earlier, and a document that says its figures are annual averages is
  read that way.
- A year in an aside dating another event ("before the stock split in
  2024") is not the figure's period. A bullet labelled with a business line,
  or a figure listed after "including", is not compared with the company's
  total.
- A bridge's span is not its length, and a height to the roof or the tip is
  not confirmed by a single height that may run to either.
- A year is confirmed only by a passage naming the same event and kind of
  place, and a census count only by its own year and digits.
- A multiple ("2.2 times") is not an amount, a figure in yen is not compared
  with World Bank dollars, and the World Bank no longer compares a count with
  a rate or a city with its country.

## [1.2.2] - 2026-11-06

### Changed

- **Verdicts change for existing users.** Documents now carry subject and year
  across sentences, so more numbers get checked and some come back with a
  different verdict. Re-baseline anything that pins these results.

### Fixed

- Documents now carry subject and year across sentences, so "the company" or
  "its GDP that year" can be checked, and sentences with figures in separate
  clauses are checked per clause. A figure belongs to the nearest name. Regions
  and data sources are not subjects. An inherited year, or a subject that is a
  guess in a document naming several entities, can confirm but not refute.
- More numbers get checked. SEC filings now answer operating income, gross
  profit, R&D and diluted EPS, and fetch each concept once per request. "Lowe's"
  resolves, and "Revenue 500" keeps its number.
- World Bank does not contradict a sentence naming two years. Vague and
  life-expectancy figures get 2% tolerance from reference text rather than 5%.

## [1.2.1] - 2026-11-05

### Fixed

- Source-network verdicts, so results can change again from 1.2.0. A country
  followed by Canal, Bridge, Strait and similar stays in the subject's name.
  "Runs for" and "stretches for" count as lengths. Reference prose must mention
  the claimed year to confirm a dollar figure. SEC does not contradict a sentence
  with two figures and two metrics, and World Bank does not compare a named month
  with an annual figure.
- Extraction drops a bare number after a capitalized name when its sentence has
  another number, so "Taipei 101 stands about 620 meters tall" is checked on the
  620 and not the 101. This also removes citation-style numbers such as a working
  paper's, so claim counts can fall on existing documents.
- A capitalized opening word is not part of a possessive subject, so "While Kraft
  Heinz's sales" names Kraft Heinz. "Kilometers" and "kilometres" count as
  distance, so a figure in feet cannot confirm a claim in kilometers.
- World Bank area data can confirm a claim but no longer contradicts one, which
  reverses the area contradictions added in 1.2.0. The series reported Canada at
  15.6M square km against a true 9.98M.

### Added

- `.github/workflows/registry.yml` publishes `server.json` to the MCP registry,
  and the README carries the `mcp-name` marker the registry requires. No earlier
  release can be listed there, because their PyPI READMEs lack the marker.

### Changed

- CI pins ruff, and the lint findings a newer ruff introduced are fixed with no
  change in behaviour. The release guide has current paths and steps.

### Removed

- `framecheck_mcp/source_network.py` from the wheel. It was a stale copy nothing
  imported, and it still held the `verify_rest_countries` function that 1.2.0
  reported as removed.

## [1.2.0] - 2026-11-05

### Changed

- **Verdicts change for existing users.** Expect fewer false confirmations
  and more unresolved results. Source-network checks now confirm a number
  only when the reference describes the same claim, and they decline to rule
  when they cannot tell. Some claims that came back verified or contradicted
  under earlier versions now come back unverifiable, and some claims that
  came back unverifiable now get a verdict from the World Bank. Source
  matching is stricter too, so `in_source` counts can fall on existing
  documents. Re-baseline anything that pins these results.

### Fixed

- Source-network verification now checks that a reference describes the
  claim, not only that the digits agree. SEC EDGAR and Alpha Vantage answer
  only a metric the claim names. A claim with no year can match only the
  latest period, and a mismatch there is not a contradiction; neither is a
  mismatch in a sentence that names two years. SEC citations name the data
  year and the metric. Reference text must carry the metric near the number
  in the same unit, must not describe a subgroup, and must share a content
  word when the metric is generic.
- Web search snippets are reported as leads and no longer decide a verdict.
- World Bank checks resolve countries from the World Bank's own list, since
  restcountries.com retired the API they depended on, and answer area and
  life expectancy. REST Countries is no longer routed. False population and
  area totals are contradicted.
- Metric recognition covers "revenues", "profits", "diameter" and British
  "kilometres"; hyphenated company names stay whole and resolve to the
  company named; durations such as "83 years" keep their value.
- A short sentence is analyzed within its own bounds, so a claim no longer
  takes its subject from the next sentence.
- Source matching treats a different dollar scale as a different number:
  "$12.5 million" no longer matches "$12.5 billion". `unsourced_details`
  entries carry `raw`.
- SEC EDGAR compares only the level figure a concept holds, so growth rates,
  per-share figures, margins, gross and operating profit return no data. A
  fiscal year is read two ways, by the filing's fiscal-year tag and by end
  date, and contradicted only if it matches neither. Neighbouring years
  neither confirm nor contradict. Quarters inside 10-K data and year-to-date
  rows are excluded, and a net loss matches a negative filing.
- Company lookup uses whole words in SEC file order, and common words no
  longer resolve to tickers. Subjects prefer a possessive, month and weekday
  names are not entities, and FRED is asked only about the United States.
- World Bank checks do not compare a rate with a total, accept a stated
  country total without the word "population", and do not contradict place
  names that are also US states or common words.
- A stated limit ("exceeded $34 trillion") is not contradicted by a different
  figure. In reference text a lone letter scales a number only when attached,
  so "3,776 m" is metres. Physical measurements get 2% tolerance rather than
  5%, and vague height words count only when they name the subject.
- Source matching respects number boundaries: 5% is not in 25%, 12.5% is not
  12%, and 500 is not in 1,500.
- Voice: "US" is not first person, short imperatives count, and a
  first-person recommendation reads as advisory. Attribution wording in the
  portrait says a number was credited, not that it holds up.

### Removed

- `source_network.verify_rest_countries`. restcountries.com retired the API
  it called, so it could only return no data. REST Countries is no longer a
  verification source.

## [1.1.3] - 2026-07-02

### Fixed

- The divergence block no longer reports retired or meta-side (`n/a`)
  frames as `absent_frames`. A retired detector or a meta-side frame with
  no text-side rule can never fire on a document, so surfacing it as a
  document-level absence was a phantom absence an agent could not act on
  (e.g. FVS-001, retired, previously appeared with `signal_strength:
  high`). Such frames remain available as library vocabulary via the
  resources; only active-detection frames now appear as absences.
- Re-synced the packaged data staged under `framecheck_mcp/` with the
  canonical `data/` tree (frame-library detection index and worked-example
  outputs). The build already re-stages fresh, so shipped wheels were
  correct; this fixes the stale committed copies that dev-tree reads and
  a staging-skipped build would otherwise see.

## [1.1.2] - 2026-07-02

### Added

- Coverage attribution now reports `markers_unattributed` on each coverage
  dimension: markers that are counted but cannot be mapped to a sentence
  (short sentences and headings the tokenizer drops) are surfaced so the
  headline count and the cited `sentence_matches` reconcile, rather than
  the difference vanishing silently. Additive output field.

### Changed

- The bundled worked-example outputs and the frame-library detection index
  were reconciled with the shipped detector state: the retired FVS-001
  detection rule no longer appears in worked-example `frame_matches`, and
  FVS-008 / FVS-015 are marked active. Bundled data only; the LLM response
  text and the detector code are unchanged.

### Fixed

- Temporal orientation no longer mislabels a document with tied past and
  future markers as present-oriented at 0% present. The dominant tense is
  now the actual most-frequent tense; the balanced flag (`dominant_margin`
  == 0) conveys the tie.
- Coverage analysis on punctuation-sparse input is no longer quadratic in
  document length. The forward diminisher window is bounded before the
  search runs, closing a denial-of-service vector on the MCP path
  (documents up to 1,000,000 chars). Detector output is unchanged.
- The cross-model comparison verdict no longer contradicts itself when two
  responses share a frame at different signal densities. It now recognizes
  the shared frame by identity instead of naming the same frame twice and
  then asserting the two measure different things.

## [1.1.1] - 2026-06-02

### Fixed

- The citation string in every tool response (`provenance.citation`) and
  in the two bundled worked-example outputs titled Frame Check "a research
  instrument for framing and verification in documents." It now reads "a
  structural framing analysis tool," matching the project description and
  README. Citation text only; no API, schema, or behavior change.

## [1.1.0] - 2026-06-02

Repository, packaging, and documentation release. **No breaking changes:**
the wheel's import surface (`import mcp_server`, the `frame-check-mcp`
entry point), the MCP tool/resource surface, and every wire-payload
field name and structure are unchanged. Adopters on 1.0.x upgrade with
no code changes.

### Repository moved to a personal account

The canonical home is now `github.com/lluvr/frame-check` (public),
transferred from `github.com/Clarethium/frame-check`. GitHub redirects
the old location. All in-repo URLs (Project-URLs, badges, citations,
docs) now point at the new home; dead methodology-canon pointers
were repointed or removed.

### Packaging: src-layout

Sources moved under `src/` (`package-dir = {"" = "src"}`). They still
install as top-level modules, so the wheel's import surface is
identical. The repo root drops to 10 files.

### Removed the research/validation apparatus from the bundle

The pre-registered validation studies (`validation/wedge_behavior/`,
`validation/baseline_comparison/`), the rater protocol, and
`docs/RATERS.md` no longer ship. The decision-readiness corpus and
results that back the `aggregate`/`corpus` MCP resources are retained.

### Wire-payload guidance text reworded (non-breaking)

`agent_guidance` strings dropped the "sovereignty" framing (now plain
reader-judgment language), the "Phase 2 / pre-registered validation"
framing (status stays `experimental`), and the methodology-as-canon
wording. Field names, structure, and values are unchanged; only
descriptive text changed.

### Documentation

README leads with adopter value; the Zenodo DOI badge was removed (the
DOI stays in `CITATION.cff`). Methodology references point at
`frame.clarethium.com/corpus/methodology`. Em-dash sweep across docs
and comments; CI workflow paths fixed for the src-layout.

Deferred to 2.0 (committed in `ROADMAP.md`): renaming the technical
"canon" vocabulary (frame-status taxonomy, `canon_*` wire fields, the
`curator` metadata field) and the reliability-field keys, all breaking
wire/data changes.

## [1.0.12] - 2026-05-11

### Schema coherence: full canonical URI/URL quartet on every frame-reference shape

Closes the schema-coherence backlog opened at v1.0.10/v1.0.11.
Fresh-eyes audit on the v1.0.11 baseline surfaced two remaining
instances of the same defect class:

  - `frame_opportunities[*]` (opt-in LLM-composed teaching
    questions): emitted only `citation_uri` for the MCP resource
    URI; missing `library_resource_uri` (decision_readiness
    convention) and the `library_url`/`public_url` pair entirely.
  - `decision_readiness.dimensions[*].library_entries[*]` (and
    `fired_library_entries[*]`): emitted only `library_resource_uri`
    + `public_url`; missing the `citation_uri` and `library_url`
    aliases used by the `absent_frames` + `typical_co_*` blocks.
  - `divergence.absent_frames[*]` and `corpus_context.typical_co_*`:
    emitted citation_uri + library_resource_uri + library_url, but
    missing `public_url`.
  - `frame_library_matches[*]`: emitted library_resource_uri +
    library_url, but missing citation_uri and public_url.

Every frame-reference record across the payload now carries the
full canonical quartet `{citation_uri, library_resource_uri,
library_url, public_url}` where:

  - `citation_uri` ≡ `library_resource_uri` (both point to the
    `frame-check://library/<fvs_id>` MCP resource)
  - `library_url` ≡ `public_url` (both point to the same HTTPS
    GitHub URL for the entry markdown, or both are None when the
    entry has no canonical filename)

An adopter writing a single FVS-reference renderer can now read
the same field shape regardless of which payload block they're
parsing. Pre-v1.0.12 integrations that used only one alias name
per pair remain valid; the additive aliases are forever.

Code sites edited:

  - `decision_readiness.py:170-185` (`library_entry_ref`)
  - `mcp_compose.py:1291-1320` (absent_frames)
  - `mcp_compose.py:2607-2640` (frame_check
    frame_library_matches)
  - `mcp_compose.py:3498-3530` (frame_compare
    frame_library_matches)
  - `corpus_intelligence.py:447-470` (typical_co_fires + absences)
  - `frame_opportunities.py:265-289` (frame_opportunities[*])

Pinned by
`tests/test_mcp_server.py::test_all_frame_reference_shapes_carry_canonical_uri_url_quartet`:
walks the payload, finds every dict with fvs_id or frame_id
matching the FVS- prefix, asserts the quartet on each, asserts
the alias-equality invariant. Verified on 19 distinct FVS IDs
across all 5 emit sites in the bundled Grok-NVIDIA fixture.

Snapshot refreshed.

### Deferred from this round (with rationale)

The wider field-name pairs `name` ↔ `title` and `fvs_id` ↔
`frame_id` remain divergent across blocks:

  - `name` ↔ `title`: NOT semantically equivalent.
    `frame_library_matches[*].name` carries an absence-qualifier
    (e.g., `'Failure Framing (absent)'`) when the frame fires as
    absence-pattern; `title` is canonical without qualifier.
    Naive aliasing would conflate distinct content. Decision
    required.
  - `fvs_id` ↔ `frame_id`: same value in current data, safe to
    alias mechanically. Deferred, the `frame_id` rename in
    particular touches more integrations than the URI/URL pair
    and warrants explicit consideration.

## [1.0.11] - 2026-05-11

### Schema alignment: `library_resource_uri` on `corpus_context.typical_co_fires` / `typical_co_absences`

Same defect class as the v1.0.10 fix on `divergence.absent_frames[*]`,
discovered at a different emit site by a fresh-eyes schema-coherence
audit on the v1.0.10 baseline. The `corpus_context.typical_co_fires`
and `corpus_context.typical_co_absences` records (under both
`frame_library_matches[*]` and `divergence.absent_frames[*]`) carried
only `citation_uri` for the MCP resource URI; not the
`library_resource_uri` field that the parallel
`decision_readiness.dimensions[*].library_entries[*]` block emits.
An MCP-integrated agent that learned the decision_readiness shape
and looked for `library_resource_uri` on co_fires per analogy got
nothing.

This release adds `library_resource_uri` to both blocks at the
`corpus_intelligence.py:438,447` emit site. Both fields carry
identical `frame-check://library/<fvs_id>` values; pre-1.0.11
integrations using `citation_uri` keep working. Schema-additive
only.

Pinned by
`tests/test_mcp_server.py::test_typical_co_fires_carry_library_resource_uri`:
asserts the field exists on every typical_co_* record, matches
expected URI shape, and equals citation_uri.

Snapshot refresh on the bundled Grok-NVIDIA worked example so the
worked-example regression test continues to pass against the new
wire shape.

### Deferred from this round (with rationale)

The fresh-eyes audit also surfaced wider field-name divergence
across blocks: `name` vs `title` vs `frame_title` for the human-
readable label; `library_url` vs `public_url` for the GitHub URL;
`fvs_id` vs `frame_id` for the identifier. Aliasing was NOT
applied across the board:

- `library_url` ↔ `public_url`: byte-identical values in current
  data. Safe to alias mechanically. Deferred pending a deliberate
  schema decision (additive aliases are forever; the choice
  shouldn't be rushed).
- `fvs_id` ↔ `frame_id`: same value. Safe to alias.
- `name` ↔ `title`: NOT semantically equivalent.
  `frame_library_matches[*].name` carries an absence-qualifier
  suffix (e.g., `'Failure Framing (absent)'`) when the frame
  detects as absence-pattern; `title` is canonical without
  qualifier. Naive aliasing would conflate distinct content.

These three non-fixed items are tracked as schema-coherence
backlog; v1.0.11 closes only the `library_resource_uri` instance
because that fix matches the v1.0.10 pattern exactly with no
semantic risk.

## [1.0.10] - 2026-05-11

### Schema alignment: `library_resource_uri` on `divergence.absent_frames`

Phase-2 client validation surfaced an MCP schema
inconsistency. `decision_readiness.dimensions[*].library_entries[*]`
emits frame references with the shape
`{fvs_id, library_resource_uri, public_url}` (see
`decision_readiness.py:167-174`). `divergence.absent_frames[*]`
emitted the parallel concept under different field names:
`{frame_id, citation_uri, library_url}`. An MCP-integrated agent
that learned the decision_readiness shape and looked for
`library_resource_uri` on absent_frames per analogy got None.

The cross-block inconsistency was load-bearing in practice: the
v1.0.9 Phase-2 protocol document (`Test 2, Frame Divergence`)
asked Claude Desktop to cite absent frames by `library_resource_uri`
per the decision_readiness convention; the client run
found the field absent on absent_frames and surfaced this
correctly.

This release adds `library_resource_uri` to `absent_frames`
records as an alias for `citation_uri`. Both fields carry
identical values
(`frame-check://library/<frame_id>`); pre-v1.0.10 integrations
using `citation_uri` remain valid. Schema-additive only, no
fields renamed or removed.

Pinned by
`tests/test_mcp_server.py::test_absent_frames_carry_library_resource_uri`:
asserts the field exists on every absent_frame, matches the
expected URI shape, and equals the existing `citation_uri`. A
future composer change that drops the alias fails the test.

The parallel `frame_id` ↔ `fvs_id` and `library_url` ↔ `public_url`
field-name pairs remain divergent across blocks; promoting either
of those to alias-pair status is a separate decision (the
`frame_id` rename in particular would touch more integrations
and is deferred pending adopter feedback).

## [1.0.9] - 2026-05-11

### Source-fidelity diagnostics: per-claim `unsourced_items`

The source-fidelity ratio (Layer 4: digit-substring match of a
document's numbers against the source it was supposed to be
grounded in) is the capability that distinguishes Frame Check
from framing-only tools. Pre-v1.0.9, the wire format reported
the COUNT of unsourced numbers
(`source_fidelity.not_in_source: 2 out of 25`) but not WHICH
specific numbers. Adopters reading "23/25 in source" got the
headline but couldn't act on the 8% unsourced rate without
manually diffing source vs. summary side-by-side, which
defeats the tool's purpose for AI-output auditing.

The internal data was already computed:
`clarethium_measure.source_matching()` builds
`unsourced_details` as `[{value, type, context}, ...]` where
`context` is the claim-sentence the number appeared in
(`clarethium_measure.py:843-846`). The MCP composer at
`mcp_compose.py:2708` was reading the summary fields and
dropping the items list.

This release surfaces `verification.source_fidelity.unsourced_items`
on the wire when `source_text` is provided. Adopters now see:

    {"value": "100000000", "type": "integer",
     "context": "NVIDIA RTX now serves 100 million gamers..."}

against the load-bearing demo (Grok-on-NVIDIA worked example):
Grok's summary contains the literal value "100 million" tied to a
user-count claim ("RTX now serves 100 million gamers and
creators") that the source press release does not contain. The
literal-substring check surfaces the deviation; whether the value
was derived, rounded, pulled from training data, or fabricated is
downstream interpretation the tool does not claim. The source-
fidelity capability surfaces presence-in-source, not numeric
correctness, the construct-honesty boundary is named in the
field's `note` string.

Known limit-class on the literal-substring approach: same number
expressed in materially different formats (e.g., `$22.1 billion`
vs. `$22,100,000,000`) will register as `not_in_source` despite
semantic equivalence. Documented in `docs/MCP_SERVER.md` under
the verification block; adopters needing format-tolerant matching
layer normalization on top.

Wire-format addition only (no removed or renamed fields). The
new field is omitted when no `source_text` is supplied (same
schema-stability discipline as the rest of the verification
block). Pinned by
`tests/test_mcp_server.py::test_source_fidelity_carries_per_claim_unsourced_items`.

## [1.0.8] - 2026-05-11

### Same-class fix: `git_sha=unknown` in version banner

The v1.0.7 cut closed three manifest-block fields with broken
`__file__`-relative data lookups (pipeline_version,
frame_library_version, sn_corpus). Phase-1 e2e against the live
v1.0.7 wheel surfaced a fourth field with the same root cause:
`mcp_server.py:_install_version_info` has its own SHA detection
chain (separate from `version.py:_detect_pipeline_version`) that
also reads `pipeline_version.txt` from `_SCRIPT_DIR` only, so
`frame-check-mcp --version` reports `git_sha=unknown` on every
fresh-venv install, even though the manifest field now reports
the correct SHA.

Cosmetically minor (the wire-format manifest carries the correct
SHA), but adopter-facing: the version banner is the first thing
an adopter runs after install, and seeing `git_sha=unknown`
undermines confidence in the install. Same dual-path fix as
v1.0.7: probe both `_SCRIPT_DIR/pipeline_version.txt` and
`_SCRIPT_DIR/framecheck_mcp/pipeline_version.txt`.

CI hardening: the publish.yml smoke step now captures the
`frame-check-mcp --version` output and fails if it contains
`git_sha=unknown`. Closes the bug class on the version-banner
surface alongside the manifest-field assertions added at v1.0.7.

Note on duplication: `mcp_server.py` and `version.py` carry
parallel SHA-detection chains by design, `mcp_server.py` runs
git-rev-parse first (so dev always sees the current commit, not
the last baked SHA), while `version.py:PIPELINE_VERSION` checks
env var → baked file → git in that order (so production reads
the build-time SHA before falling back to git, since `_SCRIPT_DIR`
in a wheel install has no .git directory). Consolidating into
one helper would invert the dev-mode precedence and risk a
silent staleness regression. Two parallel fixes is the right
shape.

## [1.0.7] - 2026-05-11

### Production manifest self-reporting was broken in three fields

A fresh-venv install + neutral-cwd smoke (the discipline the v1.0.6
publish step did not exercise) surfaced three manifest fields the
production wheel had been emitting wrong since v1.0.0:

  - `manifest.pipeline_version`: 'unknown' (expected: short git SHA
    of the commit that built the wheel)
  - `manifest.frame_library_version`: '0.0.0' (expected: the
    library version pinned in `data/frame_library/VERSION`)
  - `manifest.sn_corpus.version`: 'unknown', `size`: 0, `seeded_at`:
    'unknown' (expected: values from
    `calibration/source_network_corpus.yaml`)

Same root cause for all three: the loader functions in `version.py`
and `manifest.py` resolve data files via
`Path(__file__).resolve().parent / "..."`. In the source tree the
data lives next to the modules at the repo root, so the lookup
works in dev. The wheel layout is different: the modules install
as top-level py-modules at `/site-packages/`, while
`pyproject [tool.setuptools.package-data]` bundles the data inside
`/site-packages/framecheck_mcp/`. The single-path `__file__`-
relative lookup misses the framecheck_mcp/ subpackage every time.

`mcp_server.py:_DATA_ROOT` and `frame_library_index.py:_DATA_ROOT`
already had a dual-path probe for exactly this reason
(documented in the comment headers). `version.py` and `manifest.py`
were never updated to follow the same pattern, so adopters'
manifests have been quietly missing self-reporting since v1.0.0.

Fix is mechanical:

  - `version.py:_detect_pipeline_version()`: probe both
    `pipeline_version.txt` next to version.py AND inside
    `framecheck_mcp/`.
  - `manifest.py:_frame_library_version()`: probe both
    `data/frame_library/VERSION` next to manifest.py AND inside
    `framecheck_mcp/data/frame_library/`.
  - `manifest.py:_calibration_corpus()`: probe both
    `calibration/source_network_corpus.yaml` locations.
  - `pyproject.toml [tool.setuptools.package-data]`: add
    `calibration/source_network_corpus.yaml` to the framecheck_mcp
    package-data list (was unbundled entirely, so even with the
    lookup fix the file would not have been findable in the
    wheel).

CI hardening: the `publish.yml` `Smoke-test installed wheel` step
now `cd /tmp` before importing (previously it ran from the
checkout directory, which shadowed the installed wheel with the
source tree and let the bug class hide), and asserts the three
manifest fields are non-default. A regression of the same
__file__-relative lookup shape now fails CI loudly at publish
time instead of shipping silently. Verified end-to-end locally
before the v1.0.7 cut: build + install in fresh venv + run from
neutral cwd; all three fields populated.

Wire format unchanged at the field-name level (the same fields
that existed before now carry correct values instead of
fallbacks). Adopters who depended on the fallback values
specifically will see a one-time change at v1.0.7 install; this
is the intent.

## [1.0.6] - 2026-05-11

### publish.yml: post-publish gate jq invocation fix

The post-publish release-body verification gate added in v1.0.5
shipped with a typo: `gh release view ... --json body --jq -r '.body'`.
The `-r` flag is a standalone-`jq` raw-output flag, not valid for
gh's `--jq` (which is a single-argument expression). gh refused
with `accepts at most 1 arg(s), received 2`, the body fetch
returned empty, and the gate fired against an empty string,
falsely reporting divergence on a release whose body actually
matched the annotation byte-for-byte (verified locally).

The v1.0.6 cut drops `-r` from the gh invocation. gh's `--jq`
already prints string primitives raw, so the bare expression is
correct. A defensive comment in the step body documents the
trap so a future contributor doesn't re-introduce it.

The v1.0.5 release itself is correct (PyPI artifact published,
GitHub release body matches annotated tag); only the gate's
verification step failed. v1.0.6 is the live re-test: with the
jq fix in place, the gate should turn green on a matching body
and the entire post-publish-verification commitment lands.

## [1.0.5] - 2026-05-11

### publish.yml: post-publish release-body verification gate

Three release-body bug classes surfaced in the v1.0.x line, each
requiring manual `gh release edit --notes` recovery: commit-message
fallthrough at v1.0.0 (lightweight tag), annotation overwrite at
v1.0.1 (actions/checkout second-fetch), backtick command
substitution at v1.0.2 (`--notes` direct expression interpolation).
Each was caught by the builder noticing the wrong body AFTER the
release shipped.

The new `Verify release body matches annotated tag (post-publish
gate)` step in the github-release job fetches the release body via
`gh release view` after `gh release create` finishes, compares to
the annotated tag content (with trailing-whitespace normalization
to absorb gh's line-ending handling), and fails the workflow on a
mismatch. Any future variant of the release-body bug class fails
CI loudly at publish time instead of waiting on manual
inspection.

The recovery for a future failure stays the same:
`gh release edit <tag> --notes "$(awk extract from CHANGELOG)"`.
The gate's value is in the alarm, not the recovery.

## [1.0.4] - 2026-05-11

### CI: bump GitHub Actions to current major versions

Six actions bumped via dependabot squash-merge (PR #2):

- `actions/checkout` v4 → v6
- `actions/setup-python` v5 → v6
- `actions/attest-build-provenance` v2 → v4
- `actions/upload-artifact` v4 → v7
- `actions/download-artifact` v4 → v8
- `github/codeql-action/{init,analyze}` v3 → v4

The v6 versions of `actions/checkout` and `actions/setup-python`
target Node.js 24 natively, clearing the deprecation warnings that
appeared on every CI log under the prior versions (which were being
forced to run on Node 24 via the `FORCE_JAVASCRIPT_ACTIONS_TO_NODE24`
env var). The env var stays in place as defensive belt-and-suspenders;
it's a no-op under the new versions.

The new attest-build-provenance v4 + upload-artifact v7 +
download-artifact v8 are exercised end-to-end on this tag push (the
sigstore + artifact-handoff path); v1.0.4 is the live verification
that the bumped versions behave the same way against the publish
pipeline.

## [1.0.3] - 2026-05-11

### publish.yml: pass release notes via env var (not direct expression substitution)

`gh release create --notes "${{ steps.notes.outputs.notes }}"` lets
GitHub Actions substitute the notes content directly into the bash
script string. Bash then performs command substitution on any
backticks in the value. The CHANGELOG `[1.0.2]` section included
the literal text `` `git tag -l --format='%(contents)'` `` in a
backtick code span, bash ran that as an actual command, the
output (every tag's annotation, concatenated) got spliced into
the release body, and other backticked code spans (e.g.
`` `actions/checkout@v4` ``) returned empty (not a real command),
which left holes in the prose.

Surfaced at the v1.0.2 cut. Recovery: one-shot `gh release edit
--notes`. Real fix: pass the notes via an env var so bash treats
them as literal characters:

```yaml
env:
  NOTES: ${{ steps.notes.outputs.notes }}
run: |
  gh release create ... --notes "$NOTES" ...
```

`"$NOTES"` is variable expansion only; bash does not perform
command substitution on the value. Backticks inside the
CHANGELOG annotation now reach `gh release create` as literal
characters and render as Markdown code spans on the release page.

This is the third release-body recurrence in the v1.0.x line
(v1.0.0 commit-message fallthrough, v1.0.1 annotation overwrite,
v1.0.2 backtick command substitution). Each cut surfaced a
different load-bearing detail of the release-notes-extraction
path; v1.0.3 is the live test that the env-var fix carries
through.

## [1.0.2] - 2026-05-11

### publish.yml: re-fetch annotated tag after actions/checkout overwrites it

`actions/checkout@v4` with `fetch-tags: true` does TWO fetches: the
first (`+refs/tags/*:refs/tags/*`) gets the annotated tag object;
the second (`--no-tags ... +<commit-sha>:refs/tags/<tag>`)
OVERWRITES the tag ref to point directly at the commit, replacing
the annotated form with a lightweight one. After that overwrite,
`git tag -l --format='%(contents)'` falls through to the commit's
message instead of the annotation.

Surfaced at the v1.0.1 cut even with the v1.0.0 fetch-tags fix
applied: the release body still shipped as the commit message.
Recovery for v1.0.1 was a one-shot `gh release edit --notes`. The
real fix in `publish.yml` is a new step before the extract that
explicitly re-fetches the tag, restoring the annotated object that
checkout's second fetch dropped:

```yaml
- name: Re-fetch annotated tag (work around actions/checkout overwrite)
  run: |
    git fetch origin --force "+refs/tags/${GITHUB_REF_NAME}:refs/tags/${GITHUB_REF_NAME}"
```

Verified locally by replaying the actions/checkout double-fetch
sequence and confirming the re-fetch step restores the annotation.

## [1.0.1] - 2026-05-11

### Per-module 80% coverage on the wheel surface (v1.0 contract closed)

The v1.0 ROADMAP committed each of the seven wheel-surface modules
to 80% production-code coverage; v1.0.0 deferred this because four
modules were below target. The deferral closes at v1.0.1:

| Module                  | At v1.0.0 | At v1.0.1 |
|-------------------------|-----------|-----------|
| `comparison`            |  20.9%    | 86.5%     |
| `clarethium_measure`    |  62.6%    | 84.4%     |
| `framing`               |  69.5%    | 82.6%     |
| `mcp_server`            |  69.4%    | 81.5%     |
| `mcp_resources`         |  90.3%    | 90.3%     |
| `mcp_compose`           |  94.9%    | 94.9%     |
| `mcp_schema`            | 100.0%    | 100.0%    |

Three new test files land alongside the close-out:

- `tests/test_comparison.py` (124 tests): pure-function core +
  provider-mock harness for `generate_gemini`, `generate_grok`,
  `generate_responses`, `generate_stability_check`,
  `stability_n3_check`. The harness seeds `sys.modules` with a
  stub `google.genai` and patches `llm_client.xai_openai_client`
  so the LLM-network entry points exercise without touching any
  external service.
- `tests/test_framing_synthesis.py` (20 tests): targets
  `framing_summary`, `framing_portrait_natural`, and
  `framing_headline` (the synthesis layer the prior surface only
  ran indirectly through the MCP composer).
- `tests/test_mcp_server_cli.py` (29 tests): targets `cli()`
  argv dispatch, `_cli_help`, `_cli_version`,
  `_install_version_info` (including three fallback-path tests),
  the `main()` JSON-RPC stdio loop driven by `io.StringIO`
  patching, the `__getattr__` proxy to `mcp_resources` cache
  state, and the `dispatch()` unhandled-exception branch.
- `tests/test_clarethium_measure_top_level.py` (42 tests):
  `measure()` orchestrator, the layer-function leaves
  (`source_matching`, `entity_provenance`, `vocabulary_proximity`,
  `epistemic_calibration`, `information_novelty`,
  `quality_profile`, `grounding_decomposition`,
  `temporal_consistency`), helper functions, `print_profile`,
  and the `main()` argparse CLI entry.

`scripts/check_per_module_coverage.py` enforces the per-module
floor in CI: it loads the .coverage file produced by
`pytest --cov` and exits non-zero if any of the seven modules
falls below 80%. The new `Per-module 80% floor (v1.0 wheel-
surface contract)` step in `tests.yml` runs this script as
strict-blocking on the 3.12 matrix row. Total tests in the
suite: 666 -> 882 (+216).

### Manifest payload: `frame_check_version` is the canonical field name

The `frame_check` and `frame_compare` MCP tool responses include an
`analysis.manifest` block whose version field was historically
emitted as `framecheck_version` (no underscore between `frame` and
`check`). That was a typo introduced in v0.9.1 (commit `12cb0e29`,
2026-05-07), every other surface in the codebase (the sibling
`provenance.frame_check_version` field, the
`FRAME_CHECK_VERSION` Python constant, all worked-example fixtures,
the version-coherence test) uses the underscore-separated form.

The manifest now emits **both** keys carrying the same value:

```json
"manifest": {
  "frame_check_version": "1.0.1",   // canonical
  "framecheck_version": "1.0.1",    // deprecated, removed at v2.0
  ...
}
```

Adopters who parsed the legacy `framecheck_version` keep working;
new integrations should read `frame_check_version` (which matches
the documented field everywhere else). The deprecated key is
scheduled for removal at the next major version (v2.0). Test
`test_manifest_emits_canonical_and_legacy_version_keys` locks the
additive contract.

### publish.yml: github-release annotation extraction

`actions/checkout@v4` in the `github-release` job uses
`fetch-tags: true`. Without it the runner has the commit history
but not tag *objects*, so the release-body extraction step's
`git tag -l --format='%(contents)'` falls through to the tagged
commit's message instead of the annotation. Surfaced during the
v1.0.0 cut when the GitHub release body shipped as a commit
message; recovered for that release with a one-shot
`gh release edit --notes`; this gate prevents the recurrence in
v1.0.1+.

### publish.yml: workflow_dispatch hardening

The publish-to-pypi, publish-to-testpypi, and github-release jobs
now require `github.event_name == 'push'` in addition to the
existing `startsWith(github.ref, 'refs/tags/v')` gate. Without it,
`gh workflow run publish.yml --ref v<existing-tag>` would build
the wheel and try to publish, fail at PyPI duplicate-version
rejection, and leave noisy failed-run history. Tag pushes still
fire normally; workflow_dispatch (the manual-verification path)
runs only preflight + build.

### Test quality: silent-pass bug surfaced + closed across 125 tests

The `check()` helper at `tests/test_mcp_server.py:47` appends to a
module-level `_FAILURES` list but does not raise. Tests that used
`check()` and didn't snapshot `_FAILURES` plus call
`_assert_no_new_failures` at the end *silently passed under
pytest* even when `check()` had recorded failures. The helper's
docstring documented this gap (lines 56-75); only ~half the file's
tests had adopted the helper pattern.

The 1.0.1 cut surfaced the gap via mutation testing: dropping
`"analysis": analysis,` from the MCP epistemic payload assembly
(a fundamental contract break) caused `test_payload_has_three_sections`
to silently report PASS. Audit found 125 of 244 test functions in
the file with the same shape.

A mechanical retrofit applied the helper pattern to all 125
functions. The retrofit then surfaced **five pre-existing latent
defects** that were silently passing on real regressions:

1. `test_coverage_v2_shape` required `len(construct[field]) > 50`
   for the `reference` URL, which is exactly 48 characters.
   Threshold dropped to `> 40` (still catches missing/empty fields,
   accepts the legitimate URL).
2. `test_mcp_voice_carries_classification_confidence_construct`:
   same `> 50` threshold, same URL, same fix.
3. `test_mcp_temporal_carries_distribution_construct`: same.
4. `test_epistemic_candidate_attribution_surfaces_agency_parentheticals`
   used `(Bloomberg survey, July 2026)` to test the E.3 detector,
   but `survey` matches the primary `_SOURCE_RE` so the sentence
   was correctly classified as primary-sourced and excluded from
   the under-detection candidate list. Replaced fixture with
   `(Census BTOS, June 2026)` (the canonical E.3 example named in
   the detector's own docstring).
5. `test_lift_dry_run_gate_10_matches_rewriter_policy` tested two
   gate patterns. The `paused_pat` for `frame.clarethium.com` was
   removed from `lift.py` at the 0.8.8 cleanup; the test was also
   asserting that URL-prefixed forms match the gate, but the
   gate's intentional `/` lookbehind exclusion delegates URL-
   prefixed forms to the rewriter. Rewrote the test to mirror
   what `lift.py` gate 10 actually catches (bare-host occurrences),
   with explicit property pins for the lookbehind exclusions.

Total tests stay at 882; the behavior change is that 125 tests
that silently passed now actually verify what they claim, and the
five latent defects are caught + fixed.

### Documentation cold-read: stale references

- `docs/MCP_SERVER.md` "Exercised contracts": pointed at
  `test_canon_graph_consistency.py` which doesn't exist; the
  canon-graph assertions live in `tests/test_frame_library_index.py`
  and `tests/test_decision_readiness.py`. Reference updated.
- `docs/MCP_SERVER.md` "Tests" section: the bare
  `python3 test_mcp_server.py` invocation was wrong (no test file
  at repo root). Replaced with the pytest invocation; added the
  full-suite invocation alongside.
- `README.md`: bumped test-file count (21 → 25) reflecting the
  four new test files; named the per-module 80% gate and the
  cookbook-recipe contract suite explicitly.

### Branch protection on master

`master` is now protected via `gh api PUT /repos/.../branches/.../
protection`: force-push blocked, branch deletion blocked, linear
history required. The admin keeps bypass for emergency
recovery (`enforce_admins: false`). No required status checks at
this posture (lightweight for solo development); raise to
PR-required-checks when an external contributor lands.

## [1.0.0] - 2026-05-10

### v1.0 ROADMAP contract: status

The 0.9.x stabilization arc closes.

**Met at v1.0.0:**

- **Strict typing on the public wheel surface.** The seven modules
  (`mcp_server`, `mcp_compose`, `mcp_resources`, `mcp_schema`,
  `framing`, `comparison`, `clarethium_measure`) pass `mypy --strict`
  with zero errors. The strict-blocking matrix job in the PR-time
  quality gate enforces it on every push. Lenient `mypy` and `ruff`
  continue to pass.
- **Adopter-contract test coverage.** `tests/test_cookbook_recipes.py`
  exercises the cookbook claims and the README "Why this and not
  just an LLM" comparison claims against the running API at PR
  time.
- **Conformance driver gate.** `scripts/mcp_conformance_driver.py`
  speaks JSON-RPC over stdio to the freshly-built wheel on every tag
  push and validates every primitive (initialize, tools/list,
  tools/call for `frame_check` and `frame_compare`, resources/list,
  resources/read, prompts/list, prompts/get, ping, error handling).
  30/30 PASS at the v1.0.0 cut.
- **Methodology citation paths.** `CITATION.cff` resolves to the
  Zenodo concept-DOI ([10.5281/zenodo.19888849](https://doi.org/10.5281/zenodo.19888849));
  the README detector-F1 number cites a study artifact reproducible
  from corpus + harness.
- **CI-driven publish.** v1.0.0 is the first release cut entirely
  from CI on this repository alone (see "CI-driven publish from
  this repository" below).
- **Engine V4.2 capability decision.** The named-pattern detector
  reports F1 = 0.36 against expert labelers (pre-registered, below
  the 0.4 useful threshold). v1.0 ships the under-detection-marker
  pivot (per README "Approach") as the load-bearing claim rather
  than waiting for the engine to cross threshold. The MCP response
  field `engine_status: "beta"` and the README + ROADMAP statements
  about detector F1 carry the honest position forward.

**Deferred to a tracked v1.0.x follow-up** (ROADMAP carries the
explicit lines):

- **Per-module 80% coverage on the wheel surface.** The 65% global
  production-code floor stays in place. Of the seven modules, three
  are already above target (`mcp_schema` 100.0%, `mcp_compose`
  94.9%, `mcp_resources` 90.3%); four are below
  (`framing` 69.5%, `mcp_server` 69.4%, `clarethium_measure` 62.6%,
  `comparison` 20.9%). The `comparison.py` gap is the largest and
  needs provider-mocked test infrastructure for the
  LLM-network-dependent paths (`generate_gemini`, `generate_grok`,
  `analyze_model`) that does not exist yet.
- **Validation pre-registration first execution.** The behavior-change
  protocol at `validation/wedge_behavior/PROTOCOL_v1.md` exists with
  the runner at `validation/wedge_behavior/run_pilot.py`. The first
  execution with N ≥ 30 documents per condition, the results
  publication under the same directory, and the CHANGELOG narrative
  linking those results, all land in v1.0.x rather than blocking
  the v1.0.0 cut. The contract item is honestly carried forward
  rather than silently treated as met.

### CI-driven publish from this repository

`v1.0.0` is the first release cut entirely from CI on this repository
alone. The `.github/workflows/publish.yml` pipeline (world-state
preflight + build + sigstore attestation + Trusted Publishing OIDC +
GitHub release) runs end-to-end on this tag push.

Five publish-workflow defects are fixed and held, four from the
0.9.x line, and one more surfaced during this cut itself:

1. The tag-vs-pyproject gate skips under `workflow_dispatch` (no
   longer hard-fails on branch refs).
2. The build job has the `attestations: write` permission sigstore
   needs.
3. The TestPyPI routing condition no longer substring-matches `'a'`
   in `master` under `workflow_dispatch`.
4. Every publish/release job is tag-prefix-anchored.
5. Routing uses `github.ref_name` (the bare tag name, e.g. `v1.0.0`)
   instead of `github.ref` (`refs/tags/v1.0.0`) for the `contains()`
   pre-release check. The prior fix at #3 added the
   `startsWith(refs/tags/v)` prefix to gate against branch refs but
   missed that `'a'` is in the literal `'tags/'` segment of every
   tag ref. Surfaced when v1.0.0 routed to TestPyPI instead of
   PyPI on the first cut attempt; fixed and re-tagged at the same
   commit before the release shipped.

### Source-quality cleanups landed in this cut

- All nine open CodeQL alerts cleared. Four false positives were
  dismissed with documented rationale (the lazy `import mcp_resources`
  inside `__getattr__`, the markdown content-substring check in a
  test, the `_SEC_TICKERS_FAIL_AT` writes that CodeQL did not trace
  through the `global` declaration). Four dead-code branches in
  `source_network.py:_match_in_text` (and the wheel-staged copy) were
  deleted; the function-entry guard already covers the case the inner
  branch tested for. One stale alert auto-cleared on re-scan after
  the underlying line had already been fixed.
- `llm_cost.compute_cost_usd` and `llm_client.xai_openai_client`
  upstream of the strict surface get type annotations so the strict
  pass on `comparison.py` does not surface their cascades.

### Note on prior versions

- `0.9.x` ships working capability and stays installable; `0.9.4` is
  the last 0.9.x release before this v1.0 cut. Existing pinned
  installs to `0.9.x` continue to resolve.
- v1.0 commits to no-breaking-change on the wire surface: the MCP
  URI scheme (`frame-check://library`, etc.), `serverInfo.name`,
  tool names (`frame_check`, `frame_compare`), and every JSON
  response field name carry forward unchanged from 0.9.x. Adopter
  code branching on these stays working.

## [0.9.4] - 2026-05-09

### Public canon: residual document citations scrubbed

Closes the cleanup arc that began with 0.9.0 retiring the in-tree methodology document and the engine gap-inventory file from the wheel. Several adopter-facing surfaces still cited those documents as load-bearing references and the publish-time CI gate still required one of them. Adopters reading the citable artifacts found dead links and false claims; the publish workflow failed at every tag push.

- `CITATION.cff`: drop the dead URL pointing at a methodology file no longer in the public repo, and the false "bundled with the wheel" claim. Point the methodology citation at the published methodology canon (CC-BY-4.0).
- `.github/workflows/publish.yml`: drop the methodology file from the required-files post-build gate. The wheel has not bundled it since 0.9.0; the gate had been failing CI on every tag push (v0.9.1, v0.9.2, v0.9.3 all failed at this step).
- `schemas/attribution-1.0.0.json`, `mcp_server.py`, `tests/test_mcp_server.py`: drop the "documented in §9.1" citations of the retired methodology document. The attribution schema's authoring home is the JSON file itself; its versioning policy is documented inline.
- `docs/FRAME_DIVERGENCE_CONTRACT_v1.md`: drop the versioned methodology resource URI (no implementation; the methodology resource auto-deregisters when the file is absent) and the engine gap-inventory citation in the engine-manifest description.
- `mcp_compose.py`: drop the gap-inventory citation comment on the engine_status assignment.
- `.github/ISSUE_TEMPLATE/feature_request.md`: rephrase the methodology checkbox to reference the empirical-studies / calibration-data surface adopters can actually inspect.
- `data/worked_examples/*` (markdown + JSON): drop the per-bundle citations of the engine gap-inventory and methodology sections in payload metadata and adopter-facing prose.

No code-behaviour change; no test-shape change. The MCP surface continues to advertise `frame-check://methodology` only when the file is present (and gracefully returns the standard 404-style error otherwise). 660 tests pass.

## [0.9.3] - 2026-05-09

### Source comment + docstring cleanup

Docstrings and comments inside shared MCP modules and several test files are rewritten to describe the engineering reality directly. The cleanup removes references to internal-only labels (cross-module composition step numbers, structural-rule revision tags) and a handful of paragraph-level phrases that signaled an internal counterpart. Each occurrence is rewritten in place; no vocabulary swap. After the pass, the extracted public tree audits clean.

### Wheel-build per-card cleanup

The 0.9.3 lift surfaced a parallel gap: wheel-bundled FVS-NNN library cards still carried `## Cross-family reliability` and `## Vocabulary connections` sections (research version trajectory, evaluation paths, ratification narrative). The public extract pipeline already stripped these via `_clean_library_card`; the wheel-build hook applied only the literal canon-substitution map. The two surfaces had drifted. The hook now runs `_clean_library_card` on every wheel-bundled card, replaces `INDEX.md` with the public adopter index, and drops `README.md` (curator-discipline guide). RECORD regeneration handles the dropped paths so pip install verifies the post-cleanup file set.

### README adopter-pass

`README.md` is rewritten to describe the actual 0.9.x wheel content. The Documentation section lists what ships in the wheel today (`MCP_SERVER.md`, `FRAME_DIVERGENCE_CONTRACT_v1.md`, the FVS catalog under `data/frame_library/`, `data/worked_examples/`, governance / contributing / security / citation files). The repo-only web-app section is removed; the wheel's `METADATA` field is generated from `README.md`, so the README is part of the adopter surface.

### Wire-text rename in candidate surfacing

The reader-inspectable candidate-attribution layer in coverage / epistemic / claims is now named the "lower-bound detection posture" in adopter-facing surfaces. The interface is unchanged: `candidate_sentences[]` continues to surface where the primary detector did not fire but secondary patterns did, and the caveat language in MCP responses ("primary detector found N; candidate patterns surface M more the reader should inspect") is unchanged. Only the prose label moved.

### Audit pattern coverage extended

The `canon_audit.sh` RIGID family is extended to catch composition-step references, decomposition-step labels, structural-rule revision labels, and a small set of internal-vocabulary phrases that the prior pattern set missed. The audit run on a fresh extract returns zero hits.

### Test relaxation: methodology resource is optional

`test_resources_list_includes_library_and_docs` no longer requires `frame-check://methodology` in the resources/list response. The wheel does not bundle the methodology document; the resource auto-deregisters when the file is absent. The frame catalog and calibration tiers remain mandatory advertised resources.

### Note on prior versions

- 0.9.2 will be deleted from PyPI following the same policy as 0.8.x and 0.9.0/0.9.1: the wheel content is immutable, the construction pass landed in 0.9.3, and the version number is burned. Pin `>=0.9.3`.

## [0.9.2] - 2026-05-08

### Public canon discipline: residual cleanup + audit pattern extension

A fresh-eyes audit on the published 0.9.1 wheel surfaced two gap classes that the prior pattern set missed:

1. **Residual internal references in shipped Python source and one adopter doc.** Comments in shared MCP modules and several test files named internal audit documents, used sanitization markers, or carried catalog-versioning narrative (commit hash, ratification dates, version-trajectory exposition). Each occurrence has been rewritten to describe the engineering reason directly. The 14-line "Catalog stability and library_v4" block in `docs/MCP_SERVER.md` was rewritten to a 3-line statement: contract pin, future minor-version pin-option path, FVS-020 retirement from detection scope.

2. **Substitution-map shape was wrong.** `scripts/_release_lib/canon_replacements.txt` swapped one sanitization marker for another rather than removing it. Per FM-PCD-2 of the canon discipline, a sanitization marker is itself a leak: the marker reveals an internal counterpart exists. The fix is construction-not-redaction: rewrite each occurrence in the source to be context-neutral, do not swap one marker for another. The map now collapses both forms to a neutral term as a tripwire; the source rewrites are the load-bearing fix.

### Audit pattern coverage extended

`canon_audit.sh` PRIVATE_FILES and RIGID families were extended to catch the audit-document filename shapes, sanitization markers, and ratification-narrative phrasing that slipped through. The audit run on a fresh extract now catches what the prior pattern set missed.

### Note on prior versions

- 0.8.0-0.8.11 and 0.9.0 were deleted from PyPI (not yanked). The version numbers are burned forever. Pinned installs to those versions fail to resolve (404 from the simple-index). Adopters who pinned to a deleted version must upgrade to 0.9.2.
- 0.9.1 remains on PyPI but is superseded by 0.9.2 and may be deleted following the same policy. Pin `>=0.9.2`.
- The 0.9.1 CHANGELOG section below carries a now-inaccurate narrative because the deletion happened after 0.9.1 shipped. The wheel content is immutable; this entry supersedes that narrative.

## [0.9.1] - 2026-05-08

### Public canon discipline: comprehensive cleanup

This release replaces 0.9.0 (which itself superseded the 0.8.x line) as the first wheel that ships construction-clean public canon: documentation, frame catalog, source-comments, and tests have been authored for the adopter audience rather than redacted from internal sources. 0.9.0 was yanked because it still carried research vocabulary in shipped FVS cards and worked-example narrative.

### Catalog: per-card cleanup

- `data/frame_library/INDEX.md` is rewritten as an adopter-facing data table: the 20 entries with their class, detection state, status, and curation date, plus column semantics. The earlier file additionally carried canon-trajectory rationale and library-version landscape exposition that was not adopter-facing.
- Per-card `## Cross-family reliability` and `## Vocabulary connections` sections are stripped from the public extract. The numerical reliability values continue to ship live in MCP responses (`library_consensus_ac1` field on each frame match); the per-card prose carrying the research version trajectory does not.
- Worked-example markdowns (`data/worked_examples/*.md`) had internal "Note on detection state" blockquotes scrubbed; the adopter-facing teaching points remain.

### Wheel: scope unchanged from 0.9.0

The wheel bundles the MCP server contract (`docs/MCP_SERVER.md`), the Frame Divergence interface contract (`docs/FRAME_DIVERGENCE_CONTRACT_v1.md`), the FVS catalog (`data/frame_library/`), and the worked-examples corpus. The MCP resource registry auto-deregisters resources whose underlying files are absent.

### Engine: divergence catalog fallback

- `mcp_resources._library_v3_entries()` now falls back to `data/frame_library/` (excluding FVS-020) when `data/frame_library_v3/` is absent. The public extract drops the v3 directory because it duplicates the v4 catalog content; without this fallback the divergence engine returned an empty absence catalog and named-pattern triggers (`recommendation-without-falsification`, `growth-without-risk`, etc.) could not fire. The 0.9.0 wheel exhibited this regression for adopters whose deployment used the orchestrator-built wheel rather than the dev-tree wheel.

### Pipeline: extract-time + wheel-time guardrails

- `scripts/_release_lib/extract.py` runs nine phases. The canon-substitution phase applies a literal before-to-after map (`scripts/_release_lib/canon_replacements.txt`); the new card-cleanup phase truncates each FVS card at the first of `## Cross-family reliability` or `## Vocabulary connections` and replaces `data/frame_library/INDEX.md` with adopter-facing content; the canon-audit phase runs `scripts/canon_audit.sh` against the extracted tree and halts the release on any non-zero exit.
- `scripts/release.py` orchestrator's `_step_extract_public_tree` now invokes the same phases (`clean_library_cards`, `write_clean_run_tests`, full `.gitignore` including `framecheck_mcp/` build-staging excludes). Earlier the orchestrator had a stripped-down extract path that skipped FVS card cleaning and INDEX.md replacement; releases driven through it would have shipped a leaky wheel even when the standalone path was clean. Both paths now share the same phase set.
- `setup.py` registers a `bdist_wheel` hook that runs the canon-substitution map against the built wheel before it leaves the build directory; the same substitution map governs both the public-extract tree and the wheel content.
- New lift gate (`Canon audit on wheel content`): extracts the wheel and runs `canon_audit.sh` against the contents.
- The `framecheck_mcp/` build-staging tree (data files reconstructed from elsewhere on every wheel build) is now gitignored except for the two tracked source files (`__init__.py`, `source_network.py`). Earlier extracts left the staging tree visible in the public repo.

### Adopter-facing surface

- `AGENTS.md` added at the repo root: guidance for AI coding agents (Claude Code, Cursor, Codex, Aider) that work in the repository, with explicit canon-discipline rules.
- `README.md`, `CONTRIBUTING.md`, `GOVERNANCE.md`, `SECURITY.md`, `docs/README.md`, `docs/MCP_SERVER.md`, `docs/FRAME_DIVERGENCE_CONTRACT_v1.md`, `docs/RATERS.md`, `NOTICE`, `.github/ISSUE_TEMPLATE/*` rewritten to remove dead-link surface and positioning vocabulary.
- The cleaning replaced `evidence discipline` (positioning phrasing) with adopter-facing phrasing throughout.

### Note on prior versions

- The 0.8.x line and 0.9.0 are yanked from PyPI. They shipped working code but bundled documentation and per-card content that mixed adopter-facing prose with internal vocabulary. 0.9.1 is the first construction-clean release. Existing pinned installs continue to work; new installs should pin to `>=0.9.1`.

## [0.9.0] - 2026-05-08

Yanked from PyPI; superseded by 0.9.1. The release renamed the public repository (`Clarethium/frame-check-mcp` → `Clarethium/frame-check`) and tightened the wheel-bundle scope, but per-card content in the FVS catalog and worked-example markdowns still carried internal vocabulary. Adopters who pinned to 0.9.0 should upgrade to 0.9.1.

## [0.8.10] - 2026-05-07

### Changed

- `mcp_compose.py` `PRODUCTION_STATUS` flipped from `"paused"` to `"active"`. The hosted web surface at `frame.clarethium.com` is live again; every MCP response now reports the current status via `provenance.production_status` and `provenance.production_status_note`.
- `CITATION.cff` top-level `version` reset to `"1.0.0"` to match the methodology brand-version axis (independent of the wheel patch version).
- `README.md` and `docs/MCP_SERVER.md` updated to reflect the live web surface.

## [0.8.9] - 2026-05-07

### Fixed

- Bundled documentation (frame catalog, worked examples, wheel-bundled docs) no longer carries broken links to a non-public host. Links that resolve to publicly-bundled paths are rewritten to the canonical `Clarethium/frame-check` URL; links that do not are dropped from the prose.

### Changed

- CI workflows narrowed to pull-request, schedule, and manual dispatch triggers. Push-on-master triggers were duplicating work and burning CI minutes. The release pipeline (`scripts/release.py`) runs preflight gates locally before any tag push.

## [0.8.8] - 2026-05-07

### Fixed

- `manifest.py` is now bundled in the wheel. Releases 0.8.6 and 0.8.7 omitted it, causing `ModuleNotFoundError` for adopters running `frame_check` or `frame_compare` against the installed wheel. Conformance driver against the new wheel passes 32/32.

### Process

- Pytest-against-source is no longer sufficient as a release gate. The conformance driver in `scripts/mcp_conformance_driver.py` imports against an installed wheel via a fresh venv and is the gate that catches missing-from-wheel modules. Future releases run the driver as part of `lift_dry_run` preflight.

## [0.8.7] - 2026-05-07

### Fixed

- `pyproject.toml [project.urls]` re-pointed at canonical `Clarethium/frame-check` URLs so PyPI page links resolve directly. `Homepage` moved to `blog.clarethium.com/frame-check`.
- METHODOLOGY.md §9 citation block: corrected the `master` branch reference (the public mirror's default branch is `master`, not `main`).
- 45 source files plus 29 generated artifacts: legacy `lluvr/frame-check-mcp` references replaced with direct `Clarethium/frame-check` URLs so adopters do not follow a redirect chain to land at the canonical home.

## [0.8.6] - 2026-05-07

### Changed

- Repository organization: 9 substantive docs moved from repo root to `docs/`. Public-mirror root drops to a smaller canonical primary set (`README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `GOVERNANCE.md`, `SECURITY.md`, `LICENSE`, `NOTICE`, `CITATION.cff`). Wheel runtime URI resolution unchanged.
- New `docs/README.md` is the adopter-facing navigation index for the doc set, organized by intent (install + use, evaluate the methodology, validate the substrate, read the worked examples).

### CI

- Test matrix expanded from `["3.12"]` to `["3.10", "3.11", "3.12"]` to match the wheel's `requires-python = ">=3.10"`.
- `.github/workflows/codeql.yml` (new) wires GitHub-provided static security analysis (Python). Findings publish to the repo Security tab.
- `pytest-cov` line-coverage report wired into the `pytest-smoke` CI job.

### Build + test config

- `pytest.ini` consolidated into `pyproject.toml [tool.pytest.ini_options]` per the modern PEP 518 location. Settings preserved verbatim.
- `pyproject.toml [project.optional-dependencies] test` extras now include `pytest-cov`.

### Documentation

- README "Worked example" section added between "Approach" and "Documentation". The four-LLM Bitcoin retirement comparison is the load-bearing demonstration of what Frame Check does.
- README "Running tests" install command changed from `pip install -r requirements.txt` to `pip install -e .[test]`. The pyproject test extras (pytest, pytest-timeout, pytest-cov) plus the wheel dependency (PyYAML) are all an adopter actually needs.

### MCP citation surface: attribution schema 1.0.0

- Per-resource `_meta` block on every `resources/list` entry under reverse-DNS prefix `clarethium.com/` (per MCP spec 2025-06-18 _meta key naming rules). Standard fields: `license`, `license-uri`, `author`, `year`. Researchers and other tools that consume the canon programmatically have an in-band attribution chain.
- `frame-check://corpus/<slug>` URIs (bundled documents) carry `content-type: bundled-document` and `license-note` instead of CC-BY-4.0 attribution, so attribution is not over-claimed over verbatim third-party content.
- `resources/list` envelope carries `_meta.clarethium.com/attribution-schema-version: "1.0.0"` for evolution negotiation.

### Web app

- Layer A split into substrate (mandatory) + Source Network (best-effort) so SN failures degrade to a quiet banner instead of dropping the user's input. Always-render contract pinned by behavioral tests.
- Cloudflare Turnstile widget hardening: `data-refresh-expired="auto"` made explicit on every instance to avoid expired-token rejections on long-idle pages.
- CSS design system: `--bg-warn`, `--accent-warn`, `--bg-muted` tokens defined for both light and dark mode.

### Source Network: env knobs

- `SN_BUDGET_SECONDS` (default `25`): per-claim budget for SN verification across all providers.
- `SN_FETCH_JSON_DEADLINE_SECONDS` (default `8`): hard caller-side deadline on a single provider call.
- `SN_SEC_TICKERS_RETRY_AFTER_SECONDS` (default `60`): cool-down between SEC tickers JSON fetch retries.

## [0.8.5] - 2026-05-01

### Security and privacy

- Nonce-based CSP for inline scripts. The previous CSP allowed `'unsafe-inline'` for script-src; nonce-based CSP gives the browser a second filter against a future template addition that forgets Jinja2 autoescape on a user-controlled field.
- PII redaction now flows through the MCP server's `include_frame_opportunities` LLM path. Pre-fix, the web app's intake-side redaction did not flow through this entry point; closure routes the MCP-side LLM call through the same redactor stack the web endpoints use.
- Redactor unit tests added (`test_pii_redactor.py`, 28 tests) pinning the primitive `redact_pii_in_text` and `redact_pii_in_obj` surfaces.

### Documentation

- README: PyPI / license / Python-versions / methodology / CHANGELOG badges added to the generated header.
- `pyproject.toml` setuptools deprecations resolved (PEP 621 SPDX-string license form).

## [0.8.4] - 2026-05-01

### Fixed

- Public mirror CI restored to green. The mirror's tests workflow had been failing since v0.8.3; v0.8.4 audit fixed three classes of issue: stale test inventory, surgical `pytest.importorskip` gates on test files that exercise both the wheel-bundled subset and a small upstream-only piece, and a `run_tests.py` SKIP-vs-FAIL accounting fix.
- `llm_client.py` added to `pyproject.toml` py-modules; was previously untracked despite being lazy-imported by `comparison.py:154`.

### Changed

- 25 supporting documents were moved out of the public-repo root to clean up the surface; they were later removed from the published tree entirely.

### Source Network

- Six `except Exception: pass` blocks in `comparison.py` and `source_network.py` now log to stderr on failure with the failing model / claim index and exception type. Sentinel-return contracts retained.

## [0.8.3] - 2026-04-28

### Changed

- Release orchestrator (`scripts/release.py`) introduced. Drives wheel build, lift gates, twine upload, public-repo sync, tag push, GitHub release creation, Zenodo poll, and CITATION back-fill inside its lock + state machine.
- `close_out` now bumps `mcp_server.py` `SERVER_VERSION` alongside `pyproject.toml [project] version` so the upstream tree's two version axes stay coherent across the release cycle.

## [0.8.2] - 2026-04-28

### Fixed

- 0.8.1 PyPI artifact had dead URLs in its Project-URL surface. 0.8.2 republishes from the public split repo with all six Project-URLs resolving.

## [0.8.1] - 2026-04-28

### Fixed

- Republished from the public split repo `Clarethium/frame-check` to fix the dead Project-URL surface that shipped in 0.8.0.

## [0.8.0] - 2026-04-27

### Added

- First public PyPI release. The `frame-check-mcp` package ships the analyzer modules (`framing.py`, `frame_library.py`, `claim_analysis.py`, `comparison.py`, `source_network.py`, `decision_readiness.py`, `frame_deepening.py`, `frame_opportunities.py`, `frame_patterns.py`, `entity_classifier.py`, `time_context.py`, `corpus_intelligence.py`, `genre_classifier.py`, `user_goals.py`) plus the MCP plumbing (`mcp_server.py`, `mcp_compose.py`, `mcp_resources.py`, `mcp_schema.py`, `mcp_log.py`).
- The Frame Vocabulary Standard catalog (20 entries under `data/frame_library/`) and worked examples under `data/worked_examples/` ship with the wheel.
- The divergence-block API contract (`docs/FRAME_DIVERGENCE_CONTRACT_v1.md` c1.0) and MCP server reference (`docs/MCP_SERVER.md`) ship as adopter-facing canonical references.
- Default-on frame-divergence block: agents passing the analysis to the user without attribution are flagged. Per the contract, divergence-block emission is mandatory unless the caller explicitly opts out.
- MCP surface delegates V4.2 judgment to the caller's agent model. Frame Check itself spends zero LLM cost per query.
