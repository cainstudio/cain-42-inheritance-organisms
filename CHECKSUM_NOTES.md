# Checksum notes

Checked 16 December 2026 at commit `715a70c`, as part of an internal check of every checksum list in the public CAIN-42 repositories.

Some checksum lists here name files that are not in this repository, or whose contents differ from the listed checksum. The lists and the files have been left exactly as they were. This note only records the differences.

| | Entries |
|---|---:|
| Entries in all checksum lists | 1,707 |
| Present here, but different from the listed checksum | 3 |
| Not in this repository; identical copy in another public CAIN-42 repository | 0 |
| Not in any public CAIN-42 repository | 0 |

## Files that differ from the listed checksum

Each of these files has only one version in this repository's public history. The difference was therefore already there when the file was first published here.

| List | File | Listed | Published | What was found |
|---|---|---|---|---|
| `bundles/org1-cognitive-organism-2026-11-29/ORG1_MANIFEST.json` | `bundles/org1-cognitive-organism-2026-11-29/MERKLE_ROOT.txt` | `15fb481e313f` | `625052506348` | **Unresolved.** The listed version was not found in the public repositories or the private archive. |
| `bundles/org2-quantitative-organism-2026-11-29/ORG2_MANIFEST.json` | `bundles/org2-quantitative-organism-2026-11-29/ORG2_PUBLIC_CHECK.json` | `ca22727d53fd` | `1e2972b3cecd` | **Unresolved.** The listed version was not found in the public repositories or the private archive. |
| `bundles/org2-quantitative-organism-2026-11-29/ORG2_MANIFEST.json` | `bundles/org2-quantitative-organism-2026-11-29/ORG2_SNAPSHOT.json` | `b9c31f0d89ee` | `26da9498ed08` | **Unresolved.** The listed version was not found in the public repositories or the private archive. |

## Limits of this check

It compares checksums only. It does not test whether any result is correct, and archives such as `.zip` files were not opened. The private archive was searched by file name, so a renamed copy could have been missed. It was run by the project itself and is not an external review.
