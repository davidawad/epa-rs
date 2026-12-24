# epa-rs

Read EPA toxic releases, Superfund sites and measured air quality for a US place from Rust.

![Toxic releases and Superfund sites from invented responses](docs/showcase/envirofacts_showcase.png)

*Real output on invented sample data; more in [docs/showcase.md](docs/showcase.md).*

## Install

```toml
[dependencies]
epa = { git = "https://github.com/davidawad/epa-rs", tag = "v0.1.0" }
```

## Toxic releases and Superfund sites: `epa::envirofacts`

Blocking Rust client for EPA toxic-release (TRI) totals from Envirofacts and Superfund NPL sites near a point, with no key and nothing written to disk.

### Usage

See `examples/envirofacts_basic.rs` (compiled by `cargo build --examples`):

```rust
use epa::envirofacts::{Client, TriArea};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = Client::new();
    let year = client.latest_tri_year(2026)?;
    let tri = client.tri_summary(&TriArea::County("48201".into()), year)?;
    println!("{year}: {} facilities, {} lbs", tri.facilities, tri.onsite_release_lbs);
    for site in client.npl_sites_near(29.7604, -95.3698, 25.0)?.iter().take(3) {
        println!("{} {:.1} km", site.name, site.distance_km);
    }
    Ok(())
}
```

### Auth and behavior

No key. Every call is a live request; the client keeps no cache. Transport errors, HTTP 429 and 5xx are retried three times with jittered backoff. Pages of 2,000 joined rows are read until a short page.

### Endpoints covered

- `https://data.epa.gov/efservice/tri_facility/{zip_code|state_county_fips_code}/<v>/tri_reporting_form/reporting_year/<y>/tri_release_qty/JSON`: one row per form and release medium; `total_release` (pounds) is summed across the on-site media (air, water, underground injection, landfill, land treatment, surface impoundment, other disposal). Dioxin forms report grams in the same field and are not converted.
- `https://data.epa.gov/efservice/tri_reporting_form/reporting_year/<y>/count/JSON` to find the latest reporting year.
- EPA's ArcGIS feature layer "Superfund National Priorities List (NPL) Sites with Status Information" (point-radius query).

### Terms

| Source | Automated access | Redistribution and attribution | Rate limits |
|---|---|---|---|
| [EPA Envirofacts](https://www.epa.gov/enviro/envirofacts-data-service-api) | Public REST service, no key. | US federal data, public domain; credit EPA TRI. | None stated; the client retries politely. |
| [EPA Superfund NPL](https://www.epa.gov/superfund/superfund-data-and-reports) | Public ArcGIS query service. | US federal data, public domain; credit EPA. | None stated. |

Fixtures are synthesized, not copied from upstream. Live tests are `#[ignore]`.

## Air quality: `epa::aqs`

`epa-rs` is a blocking Rust client for the U.S. Environmental Protection Agency Air Quality System API.

### Usage

The same flow is compiled from [`examples/aqs_basic.rs`](examples/aqs_basic.rs). Set `EPA_AQS_EMAIL` and `EPA_AQS_KEY` before running it.

```rust,no_run
use std::env;
use epa::aqs::{response_rows, Client, Credentials};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let credentials = Credentials::new(env::var("EPA_AQS_EMAIL")?, env::var("EPA_AQS_KEY")?)?;
    let client = Client::new(credentials)?;
    let query = client.query("pm25_annual_mean", "county", "06037", None, None, 2024)?;
    let rows = response_rows(&client.fetch(&query)?)?;
    println!("{} rows", rows.len());
    Ok(())
}
```

`Credentials` are supplied by the caller. The example reads the registration email and key from the environment and never contains a credential.

### Coverage

| Upstream endpoint or file | Supported access |
| --- | --- |
| AQS annual summary | PM2.5 annual mean and ozone fourth-highest eight-hour value by county or CBSA |
| AQS daily summary | Days over AQI 100 and nearest PM2.5 daily queries by county or coordinate box |
| AQS JSON responses | Success validation, row extraction, credential-free reporting URLs, and numeric cells |

### EPA AQS terms

Terms reviewed 2026-11-26. This summary does not replace the [AQS API documentation and User Limits and Terms of Service](https://aqs.epa.gov/aqsweb/documents/data_api.html).

| Question | Terms summary |
| --- | --- |
| Automated access allowed? | Yes. The API is provided for application developers and data analysts, and a registered email/key is required. |
| Redistribution of data | AQS data may be obtained by API users; confirm the current EPA conditions before redistributing a derived product. |
| Attribution required? | Identify the EPA Air Quality System as the source and preserve the public query URL when reporting results. |
| Rate limits | EPA asks clients to wait five seconds between requests and stay within ten requests per minute; callers own pacing and caching. |

## Related crates

No crate on crates.io covers Envirofacts or the Air Quality System. Checked on crates.io 2026-12-24.

## License

GPL-3.0-or-later; see [LICENSE](LICENSE). Unofficial client, not affiliated with or endorsed by the Environmental Protection Agency.
