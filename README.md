# TLD dataset

Open data about domain extensions: who runs each one and why it exists, who may register it, which documents it needs, registration periods, length limits, IDN and DNSSEC support, redemption period, and the RDAP and WHOIS servers that answer for it.

- **Page:** https://nameocean.net/data/tlds/ (field descriptions, examples)
- **Files:** [`tlds.json`](tlds.json), [`tlds.csv`](tlds.csv), also live at https://nameocean.net/data/tlds/tlds.json and https://nameocean.net/data/tlds/tlds.csv (CORS enabled)
- **Updated:** this repository pulls the files every Monday and commits only when something changed, so the git history is a record of every rule change. Rows are re-collected every 30 days.
- **Covers:** the extensions [NameOcean](https://nameocean.net) sells, including second-level country-code extensions such as `co.uk` and `com.tr`.

## Fields

| Field | Description | Source |
|---|---|---|
| `tld` | Extension without the leading dot | registrar |
| `unicode` | Unicode form of an internationalised extension | derived |
| `kind` | generic, new generic, country code, country code (second level), community, sponsored | llm |
| `country` | Country or territory of a country-code extension | llm |
| `operator` | Registry operator (ICANN agreement for generic TLDs, else IANA manager) | icann/iana |
| `registry_url` | Registry website | iana |
| `restricted` | `true` if not everyone may register it | llm |
| `purpose` | Who runs it, what it was created for, who typically uses it | llm |
| `who_can_register` | Eligibility and local-presence rules | llm |
| `documents` | Documents or identifiers the registry may ask for | llm |
| `notes` | Other rules worth knowing | llm |
| `min_years`, `max_years` | Registration period in years | registrar |
| `chars_min`, `chars_max` | Allowed label length | registrar |
| `idn` | Internationalised names supported | registrar |
| `dnssec` | DNSSEC supported | registrar |
| `redemption_days` | Days an expired, deleted name can still be restored | registrar |
| `rdap_server`, `rdap_works` | RDAP base URL from the IANA bootstrap for the top-level zone, and whether it answered our survey | iana + survey |
| `whois_server`, `whois_answers` | Port 43 WHOIS server listed by IANA, and whether it answered | iana + survey |
| `rdap_checked` | Date of the RDAP/WHOIS survey | survey |
| `nameocean_url` | Page about the extension on nameocean.net | nameocean |
| `sources` | Pages the row was built from | nameocean |
| `checked_at` | When the row was last collected (UTC) | nameocean |

Fields marked **llm** are summaries a language model wrote in its own words from the pages in the row's `sources` (the registrar's TLD page, IANA's root zone database and, for generic TLDs, ICANN's registry agreement). Check the registry's own rules before relying on them for a legal or business decision.

Prices are not part of the dataset.

## Examples

```bash
# open extensions that allow internationalised names
curl -s https://nameocean.net/data/tlds/tlds.json | jq -r '.tlds[] | select(.restricted == false and .idn == true) | .tld'
```

```python
import pandas as pd
df = pd.read_csv("https://nameocean.net/data/tlds/tlds.csv")
df[df.rdap_works == "no"][["tld", "whois_server"]]   # extensions you still need WHOIS for
```

## Found a mistake?

[Open an issue](https://github.com/NameOcean/tld-data/issues/new) with the extension and a link to the registry's rule. Corrections go into the next update.

## License

The data is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). If you use it, credit "NameOcean" with a link to https://nameocean.net/data/tlds/.
