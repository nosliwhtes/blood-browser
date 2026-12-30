# Real-page benchmarks

This Blood program compares three Blood Browser revisions and Chromium.
The live test answers a specific question. Starting with a fresh profile,
how long does one command take to return the DOM of a public page?
It includes startup, network, scripts, serialization and process exit.
It does not measure first paint or navigation in a running browser.

## Reproduce on Linux

Use a system with GNU `timeout`, a sandboxed Chromium executable and the
[build prerequisites](../../README.md#build-from-source). Allow about
20 GiB of memory and swap for compilation. Build one checkout at a time.
These commands assume a fresh checkout of this fork at the repository root.

```sh
git worktree add --detach ../bb-original 642b9154f5ab187614bbd0ca8c351cee68d9f80a
git worktree add --detach ../bb-initial f3e16c9ef8cdef8e96f3604a92b0b69b51ad967c
export BLOOD_TOOLCHAIN=0.0.21
./install.sh toolchain
export PATH="$HOME/.blood/toolchains/v0.0.21:$HOME/.blood/bin:$PATH"
(cd ../bb-original && blood pkg fetch && mkdir -p out && blood build app.main -o out/blood-browser)
(cd ../bb-initial && blood pkg fetch && mkdir -p out && blood build app.main -o out/blood-browser)
mkdir -p out/measure
blood build app.main -o out/blood-browser
blood build real_bench.main -o out/real-bench
blood test bench/real --release
original="$PWD/../bb-original/out/blood-browser"
initial="$PWD/../bb-initial/out/blood-browser"
optimized="$PWD/out/blood-browser"
chromium="$(command -v chromium)"
"$chromium" --version
cd out/measure
../real-bench startup 8 "$original" "$initial" "$chromium" "$optimized" > startup.tsv
../real-bench live 4 "$original" "$initial" "$chromium" "$optimized" > live.tsv
../real-bench raw 6 "$original" "$initial" "$optimized" > raw.tsv
```

Set `chromium` to the actual browser executable if your installation uses
another name. The program needs a writable working directory. It creates
unique directories for profiles, then removes just those directories.
Omit the last path for a pilot run. Valid round counts are 1 through 10.
Live and raw runs contact public sites and their resources. Run them
sparingly. No recorded HTML, account data or cookies belong in the repository.

## Reading the results

**Live.** The nine URLs and required content markers are in
[main.blood](main.blood). Each round visits every page in serial order.
The starting engine rotates by page and round. Blood uses
`html --json --timings --wait-until load`. Chromium uses headless
`--dump-dom`. Both keep scripts enabled. The viewport request is 1280 × 720.
Each invocation has a new home and profile, an 18-second deadline and
a 32 MiB capture limit. The OS resolver and machine file cache can stay warm.

Both DOMs are reparsed and passed through the same text extractor **after**
timing. A page must contain the expected text outside scripts and styles,
and have at least 12 distinct words. The harness compares distinct ASCII
words among the first 5,000 tokens. The fraction shared is the size of the
intersection divided by the larger vocabulary size. Every engine must score
at least 0.70 against Chromium. A nonzero exit, incomplete Blood load,
non-2xx Blood response or failed content check excludes the entire group.
Chromium's DOM dump does not expose HTTP status or pending request counts.
The checks detect many error pages and incomplete results, but cannot
establish identical DOMs, pixels, accessibility or application behavior.

The Blood `pending` column records outstanding script requests at return.
The load event does not wait for all background activity. The optional
`stages_us` column lists first byte, event wait, parse, CSS parse, script,
script layout, font index, serialization and total in microseconds. Missing
stages are zero. Some stages overlap, so do not add them.

**Startup.** The same command sequence uses a tiny inline data URL. Treat it
as a control. Do not subtract its time from live measurements.

**Raw attributes.** [raw.blood](raw.blood) compares only Blood executables.
The default settling policy applies. Scripts are off, and the schema reads
all `a[href]` attributes. A valid run requires successful HTTP responses,
the expected title, minimum result counts and identical ordered hrefs,
including duplicates. Even a legitimate change to a link marks that round
as different. The per-job deadline is 15 seconds.

**Screenshot replay.** Save a single trusted HTML response for each of
the six URLs in [raw.blood](raw.blood) under the names `functions.html`,
`rfc.html`, `w3.html`, `sqlite.html`, `html.html` and `python.html`.
Use a separate local directory. To run with the same variables as above,
set `pages` to its absolute path.

```sh
../real-bench replay 3 "$pages" "$original" "$initial" "$optimized" > replay.tsv
```

[replay.blood](replay.blood) opens each file twice under the same fresh
home, with JavaScript off and external styles, images, scripts, fonts and
media blocked. The second process can reuse the on-disk font index.
Every 1280 × 720 PNG must match the first one for that page byte for byte.
This isolates work on the captured HTML and inline styles. The screenshots
will differ from a live site with all its external resources.

Each mode prints tab-separated rows and returns a nonzero status if any
group fails validation. Keep the failed rows. Report per-site medians over
matched rounds, and give each site equal weight when aggregating speedups.
