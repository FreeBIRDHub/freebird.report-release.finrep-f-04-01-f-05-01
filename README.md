# freebird.report-release.finrep-f-04-01-f-05-01

SM Cubes 2.0 report release, published in v1.3.0.

FINREP **F 04.01** and **F 05.01** reported from the ECB modules: the same report-template, reference-output-layer, semantic-integrations and transformations modules that [freebird.workspace.finrep-all](https://github.com/FreeBIRDHub/freebird.workspace.finrep-all) pins for these two reports.

This root exists so the ECB reports have a home of their own. It does not disturb [freebird.report-release.corep_finrep](https://github.com/FreeBIRDHub/freebird.report-release.corep_finrep), whose C 91.00 and C 07.00.a content is untouched, and `freebird.workspace.finrep-all` is unchanged by this release.

## Why these 22 modules

Eight are the ECB report modules. The rest are what those modules need and what a two-report root does not inherit from a FINREP-wide workspace:

- **`freebird.configuration-extensions.finrep`** — the layer that registers the derivations. The shared `freebird.configuration.finrep` enables 1 of its 43 and none of the eight Annex V types; without this module F 04.01 reports zero in every cell.
- **`freebird.input-extensions.finrep`** and **`freebird.reference-definition-extensions.finrep`** — the EIL input items and subdomains the ECB cubes name.
- **`freebird.semantic-integration-extensions.finrep`** — the routine-coordinate mappings.
- **`freebird.manual-derivation-extensions.f-04-01-f-05-01`** — the corrected short-position accounting classification.

## Changes in v1.3.0

v1.3.0 republishes v1.2.1 with a single-commit history. Module versions, dependency pins and documentation are updated; no artefact changes.

## Changes in v1.2.1

v1.2.1 publishes every active FreeBIRDHub module at one version, each pinning its dependencies to their v1.2.1 commits, and adds the Apache License 2.0 to every repository as LICENSE. Content changes: the copyright and EPL-2.0 header comment is removed from the 51 Python files of freebird.generated-python.derivations and from the short-position derivation in freebird.manual-derivation-extensions.finrep and its copy in freebird.manual-derivation-extensions.f-04-01-f-05-01; and freebird.transformations.f-05-01 drops F 05.01's two TYP_INSTRMNT_147 stub rules on TYP_FNNCL_ASST_INSTRMNT_ANNX_V with their 2 cube links, 8 cube structure item links and 8 value routines. No other artefact changes.

## Pinned modules

| Module | Version | Commit |
| --- | --- | --- |
| [freebird.configuration-extensions.finrep](https://github.com/FreeBIRDHub/freebird.configuration-extensions.finrep) | `v1.3.0` | `99104002897c89077a9d043aa860993950130ff8` |
| [freebird.configuration.finrep](https://github.com/FreeBIRDHub/freebird.configuration.finrep) | `v1.3.0` | `7b55e5d63ac14964b06e3743455549f8d2fe63a0` |
| [freebird.generated-python.derivations](https://github.com/FreeBIRDHub/freebird.generated-python.derivations) | `v1.3.0` | `01efb27f8f4ba2776d31f9c2b621ac56510ad18b` |
| [freebird.input-extensions.finrep](https://github.com/FreeBIRDHub/freebird.input-extensions.finrep) | `v1.3.0` | `ce9264094dbd33525a51aaa72051cbd0fee92712` |
| [freebird.input-layer.eil](https://github.com/FreeBIRDHub/freebird.input-layer.eil) | `v1.3.0` | `9955487417880ef1da692513277766745580d6d6` |
| [freebird.manual-derivation-extensions.f-04-01-f-05-01](https://github.com/FreeBIRDHub/freebird.manual-derivation-extensions.f-04-01-f-05-01) | `v1.3.0` | `de7f5d7fb52b68e34a827140ad99f46455cd51b4` |
| [freebird.manual-derivations.shared](https://github.com/FreeBIRDHub/freebird.manual-derivations.shared) | `v1.3.0` | `933422d2740e2cf401d4c70d635e9f541ef8a5fe` |
| [freebird.non-reference-definition-extensions.finrep](https://github.com/FreeBIRDHub/freebird.non-reference-definition-extensions.finrep) | `v1.3.0` | `f1ed2f04bef792abb462d9fa4409cccea58ddeb1` |
| [freebird.non-reference-definitions.finrep](https://github.com/FreeBIRDHub/freebird.non-reference-definitions.finrep) | `v1.3.0` | `54f17d873d78708da25fa502b3e9ff099b66b591` |
| [freebird.reference-definition-extensions.finrep](https://github.com/FreeBIRDHub/freebird.reference-definition-extensions.finrep) | `v1.3.0` | `d54161d14a9075d4d4bd3f6b1a7913965bc7f19b` |
| [freebird.reference-definition-extensions.shared](https://github.com/FreeBIRDHub/freebird.reference-definition-extensions.shared) | `v1.3.0` | `36716f8864a920074fe603e302552fb113d79745` |
| [freebird.reference-definitions.shared](https://github.com/FreeBIRDHub/freebird.reference-definitions.shared) | `v1.3.0` | `7dff279229ecbe84f5ff60ba61ce6ea1a0a47d92` |
| [freebird.reference-output-layer.f-04-01](https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-04-01) | `v1.3.0` | `3b33d6a39e0dc625889a713a96cea0392b3b39c1` |
| [freebird.reference-output-layer.f-05-01](https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-05-01) | `v1.3.0` | `c2eaa3504c2867db11f08438f42b5bce4148ef1b` |
| [freebird.report-template.f-04-01](https://github.com/FreeBIRDHub/freebird.report-template.f-04-01) | `v1.3.0` | `a11e246053777a4e7103651c5ca5feee3d9063db` |
| [freebird.report-template.f-05-01](https://github.com/FreeBIRDHub/freebird.report-template.f-05-01) | `v1.3.0` | `5ce96bcaee41c3866d16f8e6618fbfb219415fab` |
| [freebird.semantic-integration-extensions.finrep](https://github.com/FreeBIRDHub/freebird.semantic-integration-extensions.finrep) | `v1.3.0` | `d1b28a96155996896b0da1cc5d088c3a1698e190` |
| [freebird.semantic-integrations.f-04-01](https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-04-01) | `v1.3.0` | `35898e6da8bf6e04e37ff9f994032e92efd62725` |
| [freebird.semantic-integrations.f-05-01](https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-05-01) | `v1.3.0` | `33861e3989140c39e446a93704027a0d7e91a4fb` |
| [freebird.semantic-integrations.shared](https://github.com/FreeBIRDHub/freebird.semantic-integrations.shared) | `v1.3.0` | `68663eaaaae8fe882d0de9e47281322212a209c9` |
| [freebird.transformations.f-04-01](https://github.com/FreeBIRDHub/freebird.transformations.f-04-01) | `v1.3.0` | `f04607eaf6b17ab1bf2c1f38488f9a337d21061d` |
| [freebird.transformations.f-05-01](https://github.com/FreeBIRDHub/freebird.transformations.f-05-01) | `v1.3.0` | `e6c1b73140ad07dda5d2e21a4a3684333a738816` |

Every module is at v1.3.0, pinned to its v1.3.0 commit.

## Changes in v1.0.2

The eight report modules drop the `-ecb` suffix: `freebird.<kind>.f-04-01-ecb` and `.f-05-01-ecb` v1.0.0
are published unchanged as `freebird.<kind>.f-04-01` and `.f-05-01` v1.1.0, and this root pins those. Every
artefact is byte-identical. The `-ecb` repositories are archived, and so is
`freebird.report-release.corep_finrep`, which pinned the plain repositories' earlier content.
No other pin changes.

## Test suite

[freebird.testsuite.finrep-ecb](https://github.com/FreeBIRDHub/freebird.testsuite.finrep-ecb) at `v1.0.1` holds 53 datapoint cases, **44 passing**.

## Known limitation

Nine datapoints of scenario `_002` are reported incorrectly. **The same nine fail identically on `freebird.workspace.finrep-all`**, measured over its own 263-module closure, with every actual value the same — this root inherits the defect and introduces no regression.

| Template | Datapoint | Expected | Reported |
| --- | --- | ---: | ---: |
| F_04_01 | R0010_C0010_OL | 17,400,000 | 19,400,000 |
| F_04_01 | R0050_C0010_OL | 4,000,000 | 6,000,000 |
| F_04_01 | R0120_C0010_OL | 21,037,760,000,000 | 1,037,759,999,993 |
| F_04_01 | R0150_C0010_OL | 20,000,300,000,000 | 300,000,000 |
| F_04_01 | R0180_C0010_OL | 34,000,000,000 | 33,999,999,993 |
| F_04_01 | R0190_C0010_OL | 37,777,777,700,000 | 37,777,777,699,993 |
| F_05_01 | R0010_C0005_OL | 7,000 | 2,000,000,007,000 |
| F_05_01 | R0060_C0030_OL | 6,000,000,000,000 | 2,100,000,006,028 |
| F_05_01 | R0080_C0030_OL | 6,200,000,006,000 | 4,300,000,012,028 |

`freebird.transformations.f-04-01` publishes two statements about `INSTTTNL_SCTR` that disagree. Its value routine carries the unconditional body `return self.PRTY.INSTTTNL_SCTR`, while 18 `Update DataPointCube` routines assign the same column — `R_F_04.01_R0030` sets it to `INSTTTNL_SCTR_S1_MDB` where `MLTLTRL_DVLPMNT_BNK_INDCTR = MLTLTRL_DVLPMNT_BNK_INDCTR_1`. The generator emits the value routine and not the assignments, so the generated cells filter on a column nothing assigns; `F_04_01_OL_logic.py` names neither `MLTLTRL_DVLPMNT_BNK_INDCTR` nor `S1_MDB`.

`LOAN_DEVELOPMENT_BANK` carries 20,000,000,000,000 against a party with an empty `INSTTTNL_SCTR` and `MLTLTRL_DVLPMNT_BNK_INDCTR` of 1. R0150 selects `S122_A`, `S122_A_1` and `S122_A_2`, so without the indicator branch the amount matches no sector row and leaves both R0150 and R0120, the sum row that contains it.

Resolving it means changing `freebird.transformations.f-04-01`, which `freebird.workspace.finrep-all` also pins. That is out of scope for this root.
