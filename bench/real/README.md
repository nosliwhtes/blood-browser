# Real-page benchmarks

These Blood benchmarks compare three Blood Browser revisions and Chromium.
The live test measures a fresh process from launch to exit, including
network, scripts and DOM output. The session test measures navigation
and page source retrieval in an already-open tab. Neither measures first
paint. See the [published results](../../docs/LIVE_PERFORMANCE.md).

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

## Reusing a browser

Use ChromeDriver matching your Chromium build and `/usr/bin/curl`.
From the same measurement directory, start four **local** drivers with
separate empty homes. These ports must be free. Do not expose the drivers
to other machines. Run the following in a subshell so the trap stops
only the processes started here.

```sh
(
  d=$(mktemp -d "$PWD/driver.XXXXXXXX")
  mkdir "$d/base" "$d/prior" "$d/chrome" "$d/new"
  unset XDG_CONFIG_HOME XDG_CACHE_HOME
  export BLOOD_BROWSER_NO_UPDATE_NOTIFIER=1
  HOME="$d/base" "$original" serve --webdriver --host 127.0.0.1 --port 47151 & a=$!
  HOME="$d/prior" "$initial" serve --webdriver --host 127.0.0.1 --port 47152 & b=$!
  HOME="$d/chrome" chromedriver --port=47153 & c=$!
  HOME="$d/new" "$optimized" serve --webdriver --host 127.0.0.1 --port 47154 & e=$!
  trap 'kill "$a" "$b" "$c" "$e" 2>/dev/null || true' EXIT
  sleep 1
  CHROMIUM_BIN="$chromium" ../real-bench session 4 47151 47152 47153 47154 > session.tsv
)
```

The same tab in each session handles all nine URLs across all rounds.
The first navigation is included. Subsequent visits may reuse HTTP caches,
connections, fonts and cookies. A normal WebDriver page load has an 18 s
deadline. Each timed pair includes two local curl invocations, one to
navigate and one to read the page source. Creation, viewport setup,
verification of a 1280 × 720 inner window, and teardown are outside timing.
The local WebDriver HTTP responses must succeed. They do not report the
website HTTP status or pending requests. The same content checks apply.
The temporary homes may contain browsing data and should stay private.

To diagnose one site separately, set `BLOOD_BENCH_SITE` to its key from
[main.blood](main.blood), for example `BLOOD_BENCH_SITE=react`. This limits
only the live and session modes. Use a separate output file to keep the
original failures and avoid mixing different workloads.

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

## Build the report

From the repository root, use the following to render the published data
as a self-contained HTML page. To summarize a new run, set `d=out/measure`
after building. The last three inputs are optional in the order shown.

```sh
blood build site_report.main -o out/site-report
blood test bench/site_report --release
d=bench/real/results
out/site-report "$d/live.tsv" "$d/raw.tsv" "$d/replay.tsv" "$d/startup.tsv" "$d/session.tsv" > out/performance.html
```
