<img alt="danilo gómez — madrid, utc+1" src="assets/header-dark.svg#gh-dark-mode-only">
<img alt="danilo gómez — madrid, utc+1" src="assets/header-light.svg#gh-light-mode-only">

I build the parts of distributed systems nobody wants to own: traces that actually join up, migrations that finish without a maintenance window, and SQL that stops lying about its own latency.

Most of what I know came from databases that were bigger than they should have been, and from alerts that fired a little too late.

## open source

A regex eating 400 ms under load is a bug you cannot see. So I instrument the things that quietly get slow.

| project | what it does |
| :-- | :-- |
| [opentelemetry-instrumentation-re](https://github.com/nilox94/opentelemetry-instrumentation-re) | spans for Python's `re`, `regex` and `google-re2` |
| [otel-sqlparamstyle-processor](https://github.com/nilox94/otel-sqlparamstyle-processor) | collapses literal-heavy SQL spans into stable statements |
| [tscatalog](https://github.com/nilox94/tscatalog) | TUI for local processes and Compose stacks, published to your tailnet |

## pull requests

| Project | Description | PRs |
| :-- | :-- | :-- |
| [ClickHouse/clickpy](https://github.com/ClickHouse/clickpy) | PyPI analytics on ClickHouse | [2](https://github.com/ClickHouse/clickpy/pulls?q=is%3Apr+author%3Anilox94) |
| [tobilg/polyglot](https://github.com/tobilg/polyglot) | SQL transpiler | [1](https://github.com/tobilg/polyglot/pulls?q=is%3Apr+author%3Anilox94) |
| [cajal-technologies/talos](https://github.com/cajal-technologies/talos) | Wasm interpreter in Lean | [1](https://github.com/cajal-technologies/talos/pulls?q=is%3Apr+author%3Anilox94) |
| [dlukanin/node-pexels](https://github.com/dlukanin/node-pexels) | Pexels API client | [3](https://github.com/dlukanin/node-pexels/pulls?q=is%3Apr+author%3Anilox94) |
<!-- | [BetterStackHQ/clickhouse-analyzer](https://github.com/BetterStackHQ/clickhouse-analyzer) | SQL analyzer | [1](https://github.com/BetterStackHQ/clickhouse-analyzer/pulls?q=is%3Apr+author%3Anilox94) | -->

## migrations

Two different problems that people use the same word for.

- **Moving data.** 100M+ rows out of one shape and into another while the product kept serving traffic.
- **Changing schemas.** On tables around a billion rows, where a lock is an outage. Evolutionary instead: expand, migrate, contract, one deploy at a time.

## long enough ago to be funny

- 🔬 Microscope slides rendered through Leaflet, a mapping library built for tiles, with segmented polygons living in PostGIS.
- 📶 A userspace VPN acting as a sinkhole so chat would work on 2G.
- ✉️ A transport layer over email that a real app used to reach its server without internet access.

## elsewhere

[email](mailto:danilogomez3.14@gmail.com) · [ctftime](https://ctftime.org/user/165429) · [linkedin](https://www.linkedin.com/in/nilox94/)

Go · Python · Postgres · MySQL · OpenTelemetry · Kubernetes
