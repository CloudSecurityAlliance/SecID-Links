# SecID-Links

The public index of [SecID](https://github.com/CloudSecurityAlliance/SecID): the identifiers each provider has issued, and how to find the ones that are not listed.

SecID's registry says what a source is and how its identifiers are shaped (a regex). This repository says which identifiers actually exist. Together they let a resolver answer two questions: *does this look like a NIST 800-53 control?* (the registry's regex) and *is `AC-2(1)` a real one?* (the list here).

The content behind these identifiers (extracted text, summaries, structured records) is kept separately and is not part of this repository. This repository holds identifiers and lookup rules only.

## What is listed

**Every item, where that is practical.** A source is listed in full unless its identifier space is huge, changes constantly, or adds little value as a copy. For those, this repository holds **rules**: how to match an identifier and where the complete, current list is published.

| Source | Here |
|---|---|
| DISA STIG rules, CWE, ATT&CK, NIST 800-53 controls, NIST publications | Every identifier |
| CVE, GHSA, OSV | Rules only: the providers publish complete, current lists (the CVE list on GitHub, cve.org, NVD, the advisory databases) |

## Layout

The same layout as SecID's registry: type, then the domain in reverse-DNS, then one set of files per source.

```
<type>/<tld>/<domain>[/<path>]/<source>.csv         every identifier, one per row, with a link or a rule
<type>/<tld>/<domain>[/<path>]/<source>.meta.json   where the list came from
<type>/<tld>/<domain>[/<path>]/<source>.rules.json  how to match identifiers and build their links
```

Examples:

```
control/mil/disa/stig.csv
control/gov/nist/800-53/rev5.csv       versioned catalogues: one list per version
weakness/org/mitre/cwe.csv
ttp/org/mitre/attack.csv
advisory/org/mitre/cve.rules.json
```

## File formats

**`<source>.csv`**: one identifier per row, sorted by `id`, UTF-8, [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180) CSV with a header row.

```csv
id,link
AC-2,
AC-2(1),
V-230221,rule:document-zip
X-1,https://example.org/odd-page-for-x1
```

| Column | Required | Meaning |
|---|---|---|
| `id` | Yes | The identifier in the provider's exact form (`AC-2(1)`, `RHSA-2026:0932`, `V-230221`). No normalisation: no lowercasing, no character stripping. Unique within the file. |
| `link` | No | How to reach the item. **Blank**: the source's `default` rule. **`rule:<name>`**: the named rule in `<source>.rules.json`. **`https://...`**: a direct link, for an item whose link follows no rule. |

Quote a field (`"..."`) when it contains a comma, a quote or a line break, as RFC 4180 says.

**`<source>.meta.json`**:

```json
{
  "secid": "secid:control/disa.mil/stig",
  "source_url": "https://public.cyber.mil/stigs/srg-stig-library-compilations/",
  "source_version": "U_SRG-STIG_Library_October_2026.zip",
  "generated": "2026-12-17",
  "generator": "scripts/sync-disa-stigs.py",
  "count": 14104
}
```

**`<source>.rules.json`**: how identifiers are matched and how their links are built. Every rule is a URL template (`{id}` is replaced by the identifier) or a fixed URL. The `default` rule applies to every row whose `link` is blank. A source that is not listed has a rules file and no CSV.

```json
{
  "secid": "secid:control/disa.mil/rhel-8",
  "pattern": "^V-\\d+$",
  "rules": {
    "default": {"url": "https://dl.dod.cyber.mil/wp-content/uploads/stigs/zip/U_RHEL_8_V2R8_STIG.zip",
                "note": "DISA publishes no per-rule page; the rule is inside this document."}
  }
}
```

```json
{
  "secid": "secid:advisory/mitre.org/cve",
  "pattern": "^CVE-\\d{4}-\\d{4,}$",
  "listed": false,
  "complete_list": "https://github.com/CVEProject/cvelistV5",
  "why_not_listed": "Large and changes daily; the provider publishes a complete, current list.",
  "rules": {
    "default": {"url": "https://www.cve.org/CVERecord?id={id}"}
  }
}
```

| Field | Meaning |
|---|---|
| `secid` | The SecID of the source. |
| `pattern` | The identifier's shape, the same as the registry's regex. |
| `listed` | `false` when the source has no CSV (huge, high-churn or low-value). Default `true`. |
| `complete_list`, `why_not_listed` | For an unlisted source: where the provider's full list is, and why it is not copied here. |
| `rules` | Named rules. `default` is required. Each has `url` (a template with `{id}`, or a fixed URL, `https://` only) and an optional `note`. |

## Rules

- **Generated, never hand-edited.** Every list is written by a generator that reads the provider's own machine-readable source (OSCAL, STIX, the CWE XML, the DISA compilation, NIST's catalogue, EUR-Lex). A wrong entry is fixed in the generator, and the generator is run again.
- **Identifiers only.** No titles, descriptions or other content.
- **Lists only grow.** An identifier the provider withdraws stays listed, so that existing references keep resolving.

## How resolvers use it

SecID's resolver checks the registry's regex first, then the list here. An identifier that matches the regex but is not listed is still returned, flagged as not in the list as of its generation date, because a list always lags its provider a little. A source with only rules is checked against the regex alone.

Design and status: [SecID #584](https://github.com/CloudSecurityAlliance/SecID/issues/584).

## License

[CC0 1.0](LICENSE), the same as SecID's registry.
