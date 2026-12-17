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

**`<source>.csv`**: one identifier per row, UTF-8, [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180) CSV with a header row.

**Byte-for-byte stable, so that a regeneration changes only the rows that really changed:**

- **Rows are sorted by the UTF-8 bytes of `id`.** Simple, universal, and the same on every machine: no locale, no language rules, no "natural" sorting. The reference implementation is Python: `rows.sort(key=lambda r: r["id"].encode("utf-8"))`, which gives the same order as Python's plain `sorted()` on strings and as `LC_ALL=C sort`. A generator in any other language must match it. This puts `AC-10` before `AC-2`; that is fine, because the order exists to keep diffs small, not for reading.
- `\n` line endings, a final newline, no byte-order mark, no trailing spaces.
- Fields are quoted only when RFC 4180 requires it (a comma, a quote or a line break).

```csv
id,link
AC-2,rule:control-page
AC-2(1),rule:control-page
V-230221,rule:document-zip
X-1,https://example.org/odd-page-for-x1
X-2,
```

`X-2` exists, but where it lives is not known yet.

| Column | Required | Meaning |
|---|---|---|
| `id` | Yes | The identifier in the provider's exact form (`AC-2(1)`, `RHSA-2026:0932`, `V-230221`). No normalisation: no lowercasing, no character stripping. Unique within the file. |
| `link` | Yes (the cell may be empty) | How to reach the item, stated on every row: **`rule:<name>`**, a named rule in `<source>.rules.json`; **`https://...`**, a direct link; or **empty**, meaning *the identifier is known to exist but its link has not been found yet*. Empty is never a fallback to some other rule: it marks a gap to fill. |

**Empty links are the to-do list.** Every row with an empty `link` is an identifier we know about but cannot yet send anyone to. Counting them per source shows what is missing and needs finding; filling one in is fixing a gap, not changing a rule.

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

**`<source>.rules.json`**: how identifiers are matched and how their links are built. Every rule is a URL template (`{id}` is replaced by the identifier) or a fixed URL, and applies only where a row names it. A source that is not listed has a rules file and no CSV, and names its rule in `lookup_rule`.

```json
{
  "secid": "secid:control/disa.mil/rhel-8",
  "pattern": "^V-\\d+$",
  "listed": true,
  "rules": {
    "document-zip": {"url": "https://dl.dod.cyber.mil/wp-content/uploads/stigs/zip/U_RHEL_8_V2R8_STIG.zip",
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
  "lookup_rule": "cve-record",
  "rules": {
    "cve-record": {"url": "https://www.cve.org/CVERecord?id={id}"}
  }
}
```

| Field | Meaning |
|---|---|
| `secid` | The SecID of the source. |
| `pattern` | The identifier's shape, the same as the registry's regex. |
| `listed` | Required. `true` when the source has a CSV; `false` when it has none (huge, high-churn or low-value). |
| `complete_list`, `why_not_listed` | For an unlisted source: where the provider's full list is, and why it is not copied here. |
| `lookup_rule` | For an unlisted source: the rule that builds the link for any identifier matching `pattern`. |
| `rules` | Named rules. Each has `url` (a template with `{id}`, or a fixed URL, `https://` only) and an optional `note`. A rule applies only where a CSV row or `lookup_rule` names it, and every rule a CSV names must exist here. |

## Rules

- **Generated, never hand-edited.** Every list is written by a generator that reads the provider's own machine-readable source (OSCAL, STIX, the CWE XML, the DISA compilation, NIST's catalogue, EUR-Lex). A wrong entry is fixed in the generator, and the generator is run again.
- **Identifiers only.** No titles, descriptions or other content.
- **Lists only grow.** An identifier the provider withdraws stays listed, so that existing references keep resolving.

## How resolvers use it

SecID's resolver checks the registry's regex first, then the list here. An identifier that matches the regex but is not listed is still returned, flagged as not in the list as of its generation date, because a list always lags its provider a little. A listed identifier with an empty link is returned as found, with no link and a note that its link has not been found yet. A source with only rules is checked against the regex and linked through its `lookup_rule`.

Design and status: [SecID #584](https://github.com/CloudSecurityAlliance/SecID/issues/584).

## License

[CC0 1.0](LICENSE), the same as SecID's registry.
