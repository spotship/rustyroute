# rustyroute

[![crates.io](https://img.shields.io/crates/v/rustyroute.svg)](https://crates.io/crates/rustyroute)
[![docs.rs](https://img.shields.io/docsrs/rustyroute)](https://docs.rs/rustyroute)
[![CI](https://github.com/spotship/rustyroute/actions/workflows/ci.yaml/badge.svg)](https://github.com/spotship/rustyroute/actions/workflows/ci.yaml)
[![License: EUPL-1.2](https://img.shields.io/badge/License-EUPL--1.2-blue.svg)](LICENSE)
[![MSRV](https://img.shields.io/badge/MSRV-1.93.0-orange.svg)](Cargo.toml)

rustyroute computes the shortest maritime route between two points on
Earth — the path a ship actually sails around coastlines and through
named straits and canals, not the great-circle line a naive distance
calculation would draw straight through land. A route can be forced
around a named chokepoint (e.g. the Suez Canal) by blocking its edge
group, so "what if this canal were closed" is one function call.

It ships as a Rust library, pre-baked at five resolutions (5–100 km),
with an optional command-line tool for one-off queries from the shell.

Maritime sea-routing primitives on Eurostat MARNET data, in safe Rust:
5 resolutions, 13 named chokepoint groups, zero-copy mmap load. The
graph data ships inside the crate, so there is nothing to download and
no service to call.

> **Status: pre-1.0.** The API can break between minor versions, and
> `rustyroute` is not yet published to crates.io — the crates.io and
> docs.rs badges above stay grey until the first release. This crate is
> the routing core behind Spot Ship's `marine-router` production
> service. Distance matrices and further algorithms follow in later
> releases; see [`CONTRIBUTING.md`](CONTRIBUTING.md) for the scope
> policy.

## Quickstart (library)

rustyroute is **not on crates.io yet**, so until the first release
depend on it by git:

```sh
cargo add rustyroute --git https://github.com/spotship/rustyroute
```

After the first release, plain `cargo add rustyroute` will work.

That is the whole setup on your side. The default features bake the
50 km graph into your binary, so the snippet below runs as-is — no
environment variable, no data directory, nothing to configure. Note that
rustyroute's *own* first build is slow: its `build.rs` compiles a
bundled SQLite and parses ~16 MiB of GeoPackages into the five graph
archives. That cost is paid once, at build time; every run afterwards
just memory-maps the result.

```rust
use rustyroute::Graph;
use std::collections::HashSet;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Works on default features: the 50 km graph is baked into the crate.
    let graph = Graph::load(50)?;

    // Coordinates are (lat, lng) — Marseille to Shanghai.
    let route = graph.route((43.30, 5.37), (31.23, 121.47), &HashSet::new())?;

    println!("{:.1} km over {} points", route.distance_km, route.coordinates.len());
    println!("first: {:?}", route.coordinates[0]); // (lat, lng)
    Ok(())
}
```

This prints `16354.1 km over 106 points`.

## Quickstart (HTTP server with axum)

A complete routing service in about fifty lines. Add these dependencies:

```toml
[dependencies]
# Until the first crates.io release; afterwards: rustyroute = "0.1"
rustyroute = { git = "https://github.com/spotship/rustyroute" }
axum = "0.8"
tokio = { version = "1", features = ["macros", "net", "rt-multi-thread"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

```rust,no_run
//! ENG-4683: minimal axum HTTP server over rustyroute.
//!
//! Run it:
//!
//!     cargo run --example axum_server
//!     curl "localhost:3000/route?fromLatLng=43.30,5.37&toLatLng=31.23,121.47"
//!
//! This file is the single source of truth for the README's HTTP
//! quickstart — `tests/readme_contract.rs` asserts the README fence and
//! this file are byte-identical, so edit here and re-sync the README.

use std::collections::HashSet;
use std::sync::OnceLock;

use axum::extract::Query;
use axum::http::StatusCode;
use axum::response::{IntoResponse, Response};
use axum::routing::get;
use axum::{Json, Router};
use rustyroute::{EdgeId, Graph, RouteError};
use serde_json::json;

/// Which pre-baked grid to serve. Used for both the load and the
/// reported `resolution`, so the two cannot disagree. (Don't reach for
/// `Graph::resolution_km()` here: it returns 0 for a handle built with
/// `Graph::from_bytes`, which is exactly the substitution suggested
/// below.)
const RESOLUTION_KM: u32 = 50;

/// Load the graph once and leak it for the process lifetime — the
/// long-lived-handle pattern documented on `rustyroute::Graph`. `Graph`
/// is `Send + Sync` but not `Clone`, so a handler shared across tokio
/// worker threads needs `&'static Graph` (or an `Arc`).
///
/// `Graph::load` needs no setup on default features: it falls back
/// to the `data-50km` slice baked into the binary. Without a filesystem
/// (wasm, scratch containers) use that slice directly instead —
/// `Graph::from_bytes(rustyroute::data::BYTES_50KM)` — which requires
/// the `data-50km` feature to be enabled.
fn graph() -> &'static Graph {
    static G: OnceLock<&'static Graph> = OnceLock::new();
    G.get_or_init(|| {
        let g = Graph::load(RESOLUTION_KM).expect("load the graph");
        Box::leak(Box::new(g))
    })
}

/// `?fromLatLng=43.30,5.37&toLatLng=31.23,121.47&block=suezCanal`
#[derive(serde::Deserialize)]
#[serde(rename_all = "camelCase")]
struct RouteQuery {
    from_lat_lng: String,
    to_lat_lng: String,
    /// Comma-separated edge-group names; see `rustyroute::EDGE_GROUPS`.
    block: Option<String>,
}

/// Parse a `"lat,lng"` pair. The library's coordinate order is
/// (lat, lng) — the same order this endpoint accepts.
fn parse_lat_lng(s: &str) -> Option<(f64, f64)> {
    let (lat, lng) = s.split_once(',')?;
    Some((lat.trim().parse().ok()?, lng.trim().parse().ok()?))
}

async fn route(Query(q): Query<RouteQuery>) -> Response {
    let Some(from) = parse_lat_lng(&q.from_lat_lng) else {
        return bad_request("fromLatLng must be `lat,lng`");
    };
    let Some(to) = parse_lat_lng(&q.to_lat_lng) else {
        return bad_request("toLatLng must be `lat,lng`");
    };

    let graph = graph();
    let blocked: HashSet<EdgeId> = match q.block.as_deref().filter(|s| !s.is_empty()) {
        None => HashSet::new(),
        // Trim, then drop empties, so `block=suezCanal,` and
        // `block=a,%20,b` mean what the caller obviously intended. The
        // CLI does the same (src/bin/rustyroute.rs) — without it a
        // trailing comma reports `unknown edge group: ` with a blank
        // name, which tells the caller nothing.
        Some(names) => match graph
            .edges_for_groups(names.split(',').map(str::trim).filter(|n| !n.is_empty()))
        {
            Ok(ids) => ids,
            Err(e) => return bad_request(&e.to_string()),
        },
    };

    match graph.route(from, to, &blocked) {
        Ok(r) => {
            // THE coordinate swap. The library speaks (lat, lng);
            // GeoJSON positions are [lng, lat]. Getting this backwards
            // is the single most common mistake — do it once, here, at
            // the response boundary.
            let mut coordinates: Vec<[f64; 2]> =
                r.coordinates.iter().map(|&(lat, lng)| [lng, lat]).collect();
            // A self-route returns one coordinate, but RFC 7946 §3.1.4
            // requires a LineString to have two or more positions.
            // Repeat the point for a valid degenerate line — the same
            // thing the `rustyroute` CLI does.
            if coordinates.len() == 1 {
                coordinates.push(coordinates[0]);
            }
            Json(json!({
                "type": "FeatureCollection",
                "features": [{
                    "type": "Feature",
                    "geometry": { "type": "LineString", "coordinates": coordinates },
                    "properties": {
                        "distance_km": r.distance_km,
                        "resolution": RESOLUTION_KM,
                    },
                }],
            }))
            .into_response()
        }
        // Every error leaves by the same door, so a client can parse one
        // shape: `{"error": "..."}` with a meaningful status.
        Err(RouteError::NoRoute) => error(StatusCode::NOT_FOUND, "no route"),
        Err(e) => bad_request(&e.to_string()),
    }
}

fn error(status: StatusCode, msg: &str) -> Response {
    (status, Json(json!({ "error": msg }))).into_response()
}

fn bad_request(msg: &str) -> Response {
    error(StatusCode::BAD_REQUEST, msg)
}

#[tokio::main]
async fn main() {
    let app = Router::new().route("/route", get(route));
    // Loopback by default: this is example code people paste, and it
    // should not expose a routing service on every interface just
    // because someone tried the quickstart. Set `HOST=0.0.0.0` when you
    // actually want that — in a container, say.
    //
    // `PORT=0` asks the OS for a free port, which is how
    // tests/axum_example_e2e.rs boots this example without colliding
    // with anything already on 3000. The line below prints whichever
    // address was actually bound.
    let host = std::env::var("HOST").unwrap_or_else(|_| "127.0.0.1".into());
    let port = std::env::var("PORT").unwrap_or_else(|_| "3000".into());
    let listener = tokio::net::TcpListener::bind(format!("{host}:{port}"))
        .await
        .unwrap();
    println!("listening on http://{}", listener.local_addr().unwrap());
    axum::serve(listener, app).await.unwrap();
}
```

Run it and ask for a route:

```sh
cargo run --example axum_server
curl "localhost:3000/route?fromLatLng=43.30,5.37&toLatLng=31.23,121.47"
```

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "type": "LineString",
        "coordinates": [[5.1927490234375, 43.230220794677734], "..."]
      },
      "properties": { "distance_km": 16354.07348421216, "resolution": 50 }
    }
  ]
}
```

Add `block` with a comma-separated list of [edge groups](#edge-groups)
to route around them:

```sh
curl "localhost:3000/route?fromLatLng=43.30,5.37&toLatLng=31.23,121.47&block=suezCanal"
```

That is the same voyage sent around Africa, 25,047 km in place of
16,354 km. Unparseable coordinates and unknown group names return
`400`, and a destination that blocking makes unreachable returns `404`;
every error body is `{"error": "..."}`.

The graph is loaded once, on the first request, and shared by every
request after it: `route` neither mutates nor copies it.

**Mind the coordinate order.** `rustyroute` speaks `(lat, lng)`, because
that is the order people write coordinates in. GeoJSON positions are
`[lng, lat]`. The example does that swap once, at the response boundary,
and it is the single thing new users most often get backwards — note
that the first position above begins `5.19…` (a longitude near
Marseille), not `43.23…`.

## CLI

An optional `rustyroute` binary is available behind the `cli` feature.
It is not built by default, so library-only consumers never compile
`clap`:

```sh
cargo install --path . --features cli
```

```sh
rustyroute route --from 43.30,5.37 --to 31.23,121.47
```

| Flag | Values | Default |
|------|--------|---------|
| `--from` / `--to` | `lat,lng` decimal degrees | required |
| `--resolution` | `5`, `10`, `20`, `50`, `100` (km) | `50` |
| `--block` | comma-separated edge groups, e.g. `suezCanal,menaiStrait` | none |
| `--format` | `json`, `geojson`, `line` | `geojson` |

The `cli` feature also enables every `data-{N}km` feature so an
installed binary can serve any `--resolution`.

Results go to stdout, diagnostics to stderr. Exit codes:

| Code | Meaning |
|------|---------|
| 0 | route found |
| 1 | bad arguments |
| 2 | no route between the endpoints |
| 3 | graph data unavailable for the requested resolution |
| 4 | failed to write output |

## How the data is built

Everything happens at compile time. `build.rs` reads the vendored
GeoPackages, builds a CSR adjacency, classifies the chokepoint groups,
and writes one rkyv archive per resolution. At run time the library
either mmaps that archive or reads the copy baked into your binary —
either way the graph is used in place, with no parsing step.

```text
  build time (build.rs)                          run time
  ─────────────────────                          ────────

  vendor/eurostat-marnet/
    marnet_plus_{5,10,20,50,100}km.gpkg
              │
              │  build/gpkg_io.rs   read GeoPackage LineStrings
              ▼
        RawEdge stream
              │
              │  build/csr.rs       dedupe nodes, build CSR adjacency,
              │                     haversine edge weights (km)
              ▼
          CsrBuilt
              │
              │  build/groups.rs    12 `pass`-tag groups + menaiStrait
              │                     (bbox); empty group => build error
              ▼
         GraphData  ──  build/archive.rs  ──▶  $OUT_DIR/data/{N}km.rkyv
              │                                  b"RRG1" + u32 version
              │                                  + rkyv payload
              │
              │  build/registry.rs
              ▼
    $OUT_DIR/edge_groups.rs  ──▶  pub const EDGE_GROUPS: &[&str; 13]
                                             (included by src/lib.rs)

                                   $OUT_DIR/data/{N}km.rkyv
                                             │
                        include_bytes! ──────┤ (src/data.rs, gated by
                        4-byte aligned       │  the data-{N}km feature)
                                             ▼
                                   rustyroute::data::BYTES_{N}KM
                                             │
     Graph::load(N) ── mmap from disk ───────┤── Graph::from_bytes(..)
       $RUSTYROUTE_DATA_DIR                  │      (any target, incl. wasm)
       → $OUT_DIR → static slice             ▼
                                          Graph
                                             │
                                             ▼
                              Graph::route((lat,lng), (lat,lng), &blocked)
                                             │
                                             ▼
                        Route { coordinates: Vec<(lat, lng)>,
                                distance_km, edge_ids }
```

## Data and features

The maritime network is Eurostat's SeaRoute / MARNET dataset, vendored
byte-for-byte under `vendor/eurostat-marnet/` from upstream commit
`88a2e568a8e0144d1f5a81c3931a7bc2bcce6901` and published by Eurostat
under EUPL-1.2 — the same licence as this crate. See [`NOTICE`](NOTICE)
and [`vendor/eurostat-marnet/README.md`](vendor/eurostat-marnet/README.md)
for the full provenance chain, checksums, and download date.

Each resolution is a separate feature, so you pay only for the grids you
use. Sizes are the rkyv archive baked into your binary:

| Feature | Resolution | Nodes | Edges | Baked size |
|---|---|---:|---:|---:|
| `data-5km` | 5 km | 36,121 | 72,478 | 2.90 MiB |
| `data-10km` | 10 km | 23,288 | 48,301 | 1.93 MiB |
| `data-20km` | 20 km | 14,046 | 29,581 | 1.18 MiB |
| **`data-50km`** (default) | 50 km | 7,390 | 15,498 | **632 KiB** |
| `data-100km` | 100 km | 4,688 | 9,847 | 402 KiB |

To swap the default resolution, turn the defaults off and pick another:

```toml
# Until the first crates.io release; afterwards replace `git = "..."` with `version = "0.1"`
rustyroute = { git = "https://github.com/spotship/rustyroute", default-features = false, features = ["data-20km"] }
```

Two other ways to get graph data in:

- **From disk.** Set `$RUSTYROUTE_DATA_DIR` and `Graph::load(N)` mmaps
  `{N}km.rkyv` from there instead of using a baked copy — useful when you
  want one archive shared by several processes, or a binary that stays
  small.
- **From a byte slice.** `Graph::from_bytes(rustyroute::data::BYTES_50KM)`
  works on every target including `wasm32`, where there is no filesystem
  to mmap. This still needs a data feature: `default-features = false`
  on its own compiles no `BYTES_*KM` constant at all, so write
  `default-features = false, features = ["data-50km"]`.

## Edge groups

Thirteen named chokepoints and passages are baked into every archive.
Resolve any of them to a set of edge ids with
`graph.edges_for_groups(["suezCanal"])` and pass that set to `route()` to
find the path that avoids them. The names are also available at compile
time as `rustyroute::EDGE_GROUPS`.

| Group | Source |
|---|---|
| `suezCanal` | upstream `pass` tag `suez` |
| `panamaCanal` | `pass` tag `panama` |
| `malaccaStrait` | `pass` tag `malacca` |
| `gibraltarStrait` | `pass` tag `gibraltar` |
| `doverStrait` | `pass` tag `dover` |
| `beringStrait` | `pass` tag `bering` |
| `magellanStrait` | `pass` tag `magellan` |
| `babElMandebStrait` | `pass` tag `babelmandeb` |
| `kielCanal` | `pass` tag `kiel` |
| `corinthCanal` | `pass` tag `corinth` |
| `northwestPassage` | `pass` tag `northwest` |
| `northeastPassage` | `pass` tag `northeast` |
| `menaiStrait` | bbox `lng ∈ [-4.20, -4.00]`, `lat ∈ [53.13, 53.30]` |

Twelve of the groups come straight from the upstream `pass` attribute.
`menaiStrait` has no upstream tag, so it is derived geometrically: any
edge whose LineString intersects that closed bounding box joins the
group. A group that ends up empty at any resolution is a hard build
error, so all thirteen are guaranteed present in shipped data.

Blocking the Suez Canal on a Marseille → Shanghai route lengthens it
from 16,354 km to 25,047 km — the trip around the Cape of Good Hope.

## Performance

Two numbers are asserted by the test suite as budgets: a cold
`Graph::load(50)` under 50 ms and a warm one under 1 ms. That test is
`#[ignore]`d, because CI runners vary too much for a hard timing gate.

Measured on 2026-12-28 on an Apple M1 Max (macOS 27.3) with rustc
1.94.1, release profile:

| Operation | Time |
|---|---|
| `Graph::load(50)` — first call in a process | 51 µs |
| `Graph::load(50)` — every later call | 18 µs |
| `Graph::from_bytes(BYTES_50KM)` | 75 ns |
| `route()` — 50 km, Marseille → Shanghai (106 points) | 1.2 ms |
| `route()` — 5 km, same pair (204 points) | 6.6 ms |

The `from_bytes` and 50 km rows need `data-50km` (on by default); the
5 km row needs `data-5km`, which is not.

Each figure is a median. The first-call row is one load per process
over 31 fresh processes, and ranged from 39 µs to 166 µs; the archive
was already in the operating system's file cache, so a load from a cold
disk is not measured here. `cargo bench` covers the later-call load and
the 50 km route (`graph_load_50km/cold` and
`route_marseille_shanghai_50km/open`) and agrees with both rows. The
other three rows have no benchmark and were timed with a one-off
program.

Loading is effectively free: the archive is mmapped or already resident
in the binary, and rkyv reads it in place with no deserialisation. The
cost that matters is `route()` itself, currently dominated by a
linear-scan nearest-node snap over the node table — a k-d tree is
tracked for a later release.

For size, the default features add about 632 KiB to your binary and all
five resolutions add about 7.0 MiB. That is the whole footprint — there
is no sidecar data file to ship — so a container image carrying this
crate grows by whichever resolutions you enable and nothing else. Treat
these numbers as observations on one machine, not guarantees.

## Rollback

A release has two surfaces: the crates.io publish (owned by release-plz)
and the cargo-dist binaries and installers (owned by `release.yaml`,
triggered by the `vX.Y.Z` tag). A crates.io yank touches only the first.

**State as of this writing.** `rustyroute` has never been published to
crates.io, so this procedure has not been rehearsed: there is no
published version to yank and un-yank. Rehearse it against the first
published version and record the result here.

### crates.io (yank)

Yank the bad version:

```sh
cargo yank rustyroute --version X.Y.Z
```

This stops new dependency resolutions selecting that version. It does
**not** remove the version from the registry and does **not** break
existing `Cargo.lock` files that already pin it: anyone already
depending on it keeps building.

To restore it:

```sh
cargo yank rustyroute --version X.Y.Z --undo
```

To confirm a yank took effect, resolve the crate fresh in a scratch
project (no lockfile to reuse) and check it selects the previous good
version, not the yanked one:

```sh
scratch=$(mktemp -d) && cargo init --lib --name rustyroute_yank_check "$scratch" && cd "$scratch"
cargo add rustyroute
cargo tree -p rustyroute
```

If the yanked version is the only version ever published, the expected
result is a failed resolution, not one against an older version.

### What a yank leaves behind

A yank reverts nothing else. Each remaining piece has its own undo:

| Left behind | What undoes it |
|---|---|
| The `vX.Y.Z` git tag | Leave it. Tags are history; deleting one breaks anyone who pinned it. The fix ships as a new tag. |
| The release-plz version-bump and CHANGELOG commit on `main` | Do not revert it. The next release (the patch) bumps past it; add a CHANGELOG line noting the yank. |
| The GitHub release for the tag, and any binaries attached to it | Delete the release's assets, or delete the release, so the installers stop serving them (see below). |
| Binaries already installed on users' machines | Nothing on our side removes them. Ship a patch release and tell users to reinstall. |

### Binaries and installers (cargo-dist)

**Does a tag trigger `release.yaml`?** It fires on a pushed `v*.*.*` tag,
but release-plz pushes that tag with `RELEASE_PLZ_TOKEN`, falling back to
`GITHUB_TOKEN`. A tag pushed with `GITHUB_TOKEN` does not trigger other
workflows. So binaries exist for a release only if the `RELEASE_PLZ_TOKEN`
repo secret is set. As of this writing it is not set (neither as a repo
nor an org secret), so a release tag does not trigger `release.yaml` and
no cargo-dist binaries exist. Check the release's page: if it has no attached
assets, there is nothing on this surface to roll back. In addition,
`release.yaml` and `dist-workspace.toml` have not yet been regenerated
with the real dist CLI (see the comments in both files), so treat the
binary surface as not yet live.

`dist-workspace.toml` enables three installers:

- **shell** (`curl ... | sh`) and **powershell** (`irm ... | iex`). Both
  download the binaries attached to the GitHub release. Deleting the bad
  release's assets, or the release itself, is what stops them installing
  the bad version; mark the previous good release as "latest" so they
  fall back to it.
- **homebrew**. **Not set up yet.** The tap repo `spotship/homebrew-tap`
  and its `HOMEBREW_TAP_TOKEN` secret do not exist, as
  `dist-workspace.toml` records, so no formula has ever been published
  and there is nothing to roll back. Once the tap exists, remove or
  revert the bad formula in it as well.

### Yank vs. patch release

Yank when the version must stop being resolved by new builds: it is
broken, insecure, or otherwise unfit to depend on. Publish a patch
release instead when the version is still safe and the fix is routine.
When a release is unfit **and** a fix is ready, do both: yank, then
publish the patch.

## License and attribution

Licensed under the
[European Union Public Licence v. 1.2](LICENSE) (`EUPL-1.2`).

rustyroute is based on and inspired by Eurostat's
[SeaRoute](https://github.com/eurostat/searoute) project, published
under EUPL-1.2 by the European Union (Eurostat). The vendored MARNET
GeoPackages are redistributed unmodified under the same licence. See
[`NOTICE`](NOTICE) for full attribution.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md). All commits must be signed off
under the [Developer Certificate of Origin](https://developercertificate.org/)
— `git commit -s` does this for you.

`task init` is the one [Task](https://taskfile.dev) command here: it
fetches the crate's dependencies and installs the pre-commit hook. The
`task lint` and `task test` commands used in other Spot Ship repositories
do not exist here: `cargo fmt` and `cargo clippy` lint, and `cargo test`
tests. The exact
invocations CI enforces are listed once, in the "Local validation"
section of [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Security

See [`SECURITY.md`](SECURITY.md). Do **not** report vulnerabilities via
public issues.
