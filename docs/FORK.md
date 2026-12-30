# Blood Browser performance fork

This branch starts from [Context.dev's 642b915](https://github.com/context-dot-dev/blood-browser/commit/642b9154f5ab187614bbd0ca8c351cee68d9f80a).
Use the [source build](../README.md#build-this-fork) to run the changes.
The Chromium comparisons in the original README describe upstream releases.

## What changes for callers

- Queries and style passes reuse sibling counts and earlier matches. A
  regression fixture for `h2 ~ p` now returns all 20,000 paragraphs, up from
  7,744. Another checks a single reverse rank among 165,000 siblings.
  Checkpoints stay within one traversal. The existing work limits still apply.
- [Structured extraction](extract.md) reuses selectors, regexes and Markdown
  lookups across rows. Attribute and HTML schemas skip the final style pass.
  A mixed schema still computes visible text. Nested ordered lists preserve
  their starting numbers. Extracted links use document encoding for legacy
  queries, as navigation does.
- The renderer packs Gaussian weights for rounded shadows. A scalar
  reference checks 512 corner samples across 16 strides. Nine rendered
  scenes matched byte for byte across 8,164,800 RGBA bytes.
- [Actions](actions.md) share the job deadline. Focused select controls
  accept typed prefixes and repeated letters. Disabled fieldsets block control
  actions while retaining the first legend exception.
- [MCP](MCP.md) finds text across inline markup and distinguishes one nested
  control from two separate matches. Results past 10,000 elements remain
  reachable by byte offset. Scan and reference limits report errors.

## Whole browser

The largest end-to-end gain was a CSS sibling query on 5,000 elements.
Both builds produced identical output in all eight workloads. The longer
20,000-element correctness case above is separate because its outputs differ.

| Fresh process, local HTML | Upstream | Fork | Speedup |
| --- | ---: | ---: | ---: |
| JavaScript sibling query, 5,000 elements | 90.633 ms | 15.067 ms | 6.02× |
| Markdown fields, 1,000 cards | 15.442 ms | 3.995 ms | 3.87× |
| Catalog, 1,000 rows | 10.835 ms | 4.305 ms | 2.52× |
| 1920 × 1080 PNG with 12 rounded shadows | 61.391 ms | 28.376 ms | 2.16× |
| Raw absolute attributes, 1,000 links, JS off | 3.441 ms | 2.362 ms | 1.46× |
| Link list, 3,000 anchors | 5.123 ms | 4.082 ms | 1.26× |
| Small text page | 1.841 ms | 1.504 ms | 1.22× |
| Small page with a DOM-changing script | 2.523 ms | 2.375 ms | 1.06× |

These are medians of three run medians per executable on a Linux x86-64
Ryzen 9 9950X3D. Each run timed 11 pairs. The small pages serve as controls.
For example, the script case ranged from 0.99× to 1.17× across runs.
Network latency, remote site behavior and long-running sessions can change
the overall result.

The [Linux build and tests](https://github.com/nosliwhtes/blood-browser/actions/runs/52681694280)
produced both binaries. The table uses the [updated harness](https://github.com/nosliwhtes/blood-browser/commit/1a77a87586a60b6634830a9040561a62605147d4)
on those binaries. In a control run comparing the same executable against
itself, all eight ratios rounded to between 0.96× and 1.02×. The two source builds report
the same upstream development version. Use the Git commit to identify each.

The [comparison workflow](../.github/workflows/browser-comparison.yml) builds
the pinned upstream revision and the selected fork revision on Linux, runs
the smoke and regression tests, then times both executables on one runner.
Start it manually from Actions → Browser comparison → Run workflow.
It only needs read access to the repository.

To repeat locally on Linux with the pinned Blood 0.0.21 toolchain, run these
commands from a fresh fork checkout. The compiler needs about 20 GiB of RAM
and swap combined. The second checkout keeps the upstream build separate.

```sh
git worktree add --detach ../browser-upstream 642b9154f5ab187614bbd0ca8c351cee68d9f80a
export BLOOD_TOOLCHAIN=0.0.21
./install.sh toolchain
export PATH="$HOME/.blood/toolchains/v0.0.21:$HOME/.blood/bin:$PATH"
(cd ../browser-upstream && blood pkg fetch && mkdir -p out && blood build app.main -o out/blood-browser)
mkdir -p out
blood build app.main -o out/blood-browser
node tests/smoke/smoke.mjs out/blood-browser --js
blood build cli_bench.main -o out/cli-bench
timeout 180 out/cli-bench ../browser-upstream/out/blood-browser out/blood-browser
```

The [Blood harness](../bench/cli/main.blood) builds HTML in memory and starts
a fresh process for each command. It warms each executable once and alternates
the order for 11 timed pairs. Each row reports the median wall time including
startup and output transfer. Every stdout byte must agree, including PNG
bytes. A failed process, empty or truncated output, or any mismatch
fails the run. The outer timeout avoids adding a polling delay to short
commands. The inputs use local HTML, so network latency is outside the
measurement.

## Verification

On Linux x86-64, 1,007 local release tests passed across CSS, HTML, extraction,
raster, paint, layout and DOM. The clean runner also passed 58 app and web
tests and repeated the 477 CSS, HTML, extraction and raster tests.
The fork binary passed all 51 smoke checks with JavaScript enabled and
[the MCP client suite](../tests/mcp/README.md), including all 24 tools.

Three end-to-end regressions were checked against the two binaries.

| Scenario | Upstream | Fork |
| --- | --- | --- |
| Press C in a focused select containing apple, banana and cherry | apple | cherry |
| Count `b ~ i` after inserting 20,000 siblings | 7,744 | 20,000 |
| Click a button added after 7 seconds with a 15-second job timeout | Timed out after 5.00 s | Click succeeded after 7.05 s |

## Individual operations

These measurements isolate work after parsing or the shadow pass alone.
They were taken on Linux x86-64 with a Ryzen 9 9950X3D and Blood 0.0.21.
The fixtures assert their expected results. Times vary with machine load.

| Operation | Before | Fork | Speedup |
| --- | ---: | ---: | ---: |
| 1,000 catalog rows with captures and replacements | 36.77 ms | 6.11 ms | 6.02× |
| 500 linked cards as Markdown fields | 51.34 ms | 1.39 ms | 36.93× |
| 1,086,888 bytes of prose | 6.03 ms | 2.75 ms | 2.19× |
| 5,000 plain links | 14.01 ms | 6.80 ms | 2.06× |
| 5,000 links with nested labels | 16.70 ms | 11.15 ms | 1.50× |
| Rounded cards, 50 px blur | 56.90 ms | 16.85 ms | 3.38× |
| Oval cards, 50 px blur | 121.29 ms | 26.25 ms | 4.62× |
| Rounded cards, 16 px blur | 26.11 ms | 5.49 ms | 4.75× |

Extraction times are medians of 15 samples per revision, each containing
five complete calls on the same document. Three runs of five samples used
the same CPU core, alternating which version ran first. Speedups use
unrounded timings. The catalog includes an invalid selector to
exercise cached parse failures. The [raster probe](../pkg/raster/README.md)
reports time per 12-card grid at 1920 × 1080. The shadow figures use the
median of five interleaved runs per version, three draws per run, with the
same CPU affinity and matching pixel sums.

To time the same extraction fixtures on both source trees, copy only the test
files into the disposable upstream checkout after building both browsers.
Run the test command three times from each checkout. On Linux, prefix the
last command with `taskset -c 7` to pin it to CPU 7, or choose a core
available on your machine.

```sh
cp pkg/extract/{selection_tests,markdown_selection_tests,read_speed_tests}.blood ../browser-upstream/pkg/extract/
export BLOOD_NO_VERDICT_CACHE=1 EXTRACT_CATALOG_BENCH=1 EXTRACT_MARKDOWN_BENCH=1 EXTRACT_READ_BENCH=1
export BLOOD_THREADS=1 BLOOD_JOBS=1
blood test pkg/extract/{selection_tests,markdown_selection_tests,read_speed_tests}.blood --release --show-output --timeout 120
```
