# Data provenance and compatibility

[Documentation index](README.md) · [Repository entry](../README.md)

Each dataset exposes `DatasetProvenance()`. The returned mutable metadata value
names the source, retrieval date, upstream version, license, SHA-256 checksum,
generator version and ordered transformations. Each call creates a fresh
transformation slice; copies of that returned struct share its slice unless the
caller copies it. `Validate` checks required field shape offline, not content
authentication or license validity.

Pinned inputs are CLDR 48.2 country/subdivision data, the IANA Language Subtag
Registry dated 2026-06-14 through `x/text` v0.42.0, SIX ISO 4217 lists published
2026-09-17 (List One) and 2026-01-01 (List Three), and `nyaruka/phonenumbers`
v1.8.1 reconciled with libphonenumber v9.0.32. Postal syntax compatibility is
pinned to `brick/postcode` 0.5.0 at
commit `ead386982c31d825843e80ab86a1919eca1a1ad5`, except the Vietnam rule,
which is pinned to `brick/postcode` 0.7.0 at commit
`4c9484da6100a4dec32a4b6e338258c89f71d91c`. See
`THIRD_PARTY_NOTICES.md` for licenses.

| Dataset | Authority and version | License | Pinned source checksum |
|---|---|---|---|
| Country | Unicode CLDR 48.2 `region.xml` plus `supplementalData.xml` | Unicode-3.0 | `e751e0eedd46b52c38f3cdb72b0fab61ac8b48e052e8b28ba74b6ac26c4c8cb1` plus `cd2af39aef82fdbfba4d591c87548203350538ad2318486d104b3b38b8d62f1a` |
| Subdivision | Unicode CLDR 48.2 `subdivision.xml` plus English names | Unicode-3.0 | `93b12c9d55938266c96d44a7ccbb66800afeef4f9dd48b0dc16edfab89833d95` plus `997a14da1144bb66f36a829db1783afe41f7529e33070afbe964bdd8e387b1d2` |
| Language and locale | IANA registry 2026-06-14 through `x/text` v0.42.0 | IANA terms; BSD-3-Clause | `be1fad86a99e3a932d07b80c9b3c271ec2381a5909ce22420144e5077ab0a43a` |
| Currency | SIX ISO 4217 List One 2026-09-17 and List Three 2026-01-01 | SIX ISO 4217 terms | `33139b438657d1cee116ba737807ea71d19d6de4b90f799a09c56f0cc6a1b0ff` plus `98fde2423cdb916dd59dcf5fe96222edad8fa198d865c1c83dbc464b9cc52387` |
| Phone | `nyaruka/phonenumbers` v1.8.1, upstream v9.0.32 | Apache-2.0 | `79ff27d5ee74c223c5851d9c562751bc21863358c1b7070d3ec2ab9b0cd6a070` |
| Postal syntax | `brick/postcode` 0.5.0 formatter rules and upstream test vectors; Vietnam rule and vectors from 0.7.0 | MIT | commit `ead386982c31d825843e80ab86a1919eca1a1ad5`; deterministic Git archive `8a5dd1f053a349468ea5ee32e6cc55b8e5c9c2adbecbfd2f0ecadc0512e7232f`; Vietnam: commit `4c9484da6100a4dec32a4b6e338258c89f71d91c`, `VNFormatter.php` `b483c7fac62962c1c77855526031daccbbae460a1c999188310915ff38dc3b45` |

The active parser uses `x/text` v0.42.0. Its language tables are byte-identical
to the reviewed v0.40.0 snapshot, so the registry date, retrieval date and
source checksum remain unchanged. Historical specification evidence retains
its original source revision.

For multi-file generated datasets, `DatasetProvenance().SHA256` is the SHA-256
of the verified source payloads concatenated in the table order. The generator
also pins and verifies each individual payload checksum before parsing it.

Generated tables never update at runtime. An update must change pinned URLs or
checksums, run the generated-data operation with `scripts/check-generated.sh`,
review the semantic `DatasetDiff`, verify licenses with
`scripts/check-provenance.sh`, run `scripts/check.sh`, and record versions
and compatibility effects in
`CHANGELOG.md`. Additions are normally compatible. Removals, status changes,
canonicalization changes, or phone classification changes require explicit
release notes and may require a major release.

The checked semantic baseline, record counts, and exact review procedure are in
`docs/dataset-report.md`. `go run ./cmd/international-dataset-review -snapshot
data/dataset-snapshot.json` refreshes the projection and `go run
./cmd/international-dataset-review -before ... -after ...` emits the
classified JSON review.
Independently frozen expected results and their source labels are exported by
`internationaltest`; they protect representative current, historic, reserved,
canonicalization, formatting, and policy behavior from generator self-agreement.

The shared API gate compares the current exported module API with the configured
v5 baseline; released v1 to v4 snapshots remain historical inputs. Intentional incompatible changes require a major-version module path
and a deliberately reviewed baseline update.

Persisted identifiers retain their textual identity. Applications must not
silently reinterpret stored money, addresses, or user records when metadata
changes; revalidation and migration are application decisions.

For phone metadata, update the pinned `nyaruka/phonenumbers` module, confirm its
declared upstream libphonenumber reconciliation commit, rerun differential and
public example vectors, review calling-code/type/validity changes, update the
checksum and provenance version together, then run every local gate. Never
replace that dependency with home-grown numbering-plan tables.

For postal syntax, update the pinned Brick revision, regenerate the rule table
and conformance cases from `src/Formatter/*Formatter.php` and
`tests/Formatter/*FormatterTest.php`, review every changed acceptance boundary,
rerun the full conformance corpus, and update `SyntaxDataset`, the source
checksum, notices, and changelog together. The committed conformance test names
the exact source revision and license; it is generated from the upstream
literal formatter vectors and must not be hand-edited. The one exception is
the Vietnam override under INTERNATIONAL-DEC-004: its rule and its two
conformance rows follow brick/postcode 0.7.0 at `4c9484da` while every other
country and `SyntaxDataset` stay on 0.5.0, and a full upgrade replaces both.

Choose the next guide in the [documentation index](README.md)
or return to the [repository entry](../README.md) for installation and ownership.
