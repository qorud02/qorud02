# 배경한 | Kyunghan Bae

[![GitHub Sponsors로 오픈소스 후원](https://img.shields.io/badge/GitHub_Sponsors-Support_my_work-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/qorud02)

Founder & CEO of [UNICUP COMPANY](https://www.unicupcompany.com), a software and advisory company. I build **AI사장님 (AI Sajangnim)**, AI work automation for restaurants and small businesses, on 10 years of F&B experience, and I work on reproducible research and open-source fixes.

외식업 10년 경력을 바탕으로 외식·소상공인 AI 업무 자동화 서비스 **AI사장님**을 만들고, 기업·기관 협업, 업무용 AI 활용 교육, 재현 가능한 데이터 분석을 합니다. 한국어·영어로 질문과 제안을 받습니다.

**NVIDIA Inception Program Member** (UNICUP COMPANY, 2026.11) · **엔비디아 인셉션 프로그램 회원사**

Contact: [ceo@unicupcompany.com](mailto:ceo@unicupcompany.com)

[Career & public work / 경력과 활동](https://profile.unicupcompany.com/) · [AI training for organizations / 기관·기업 AI 교육](https://education.unicupcompany.com/)

Elsewhere / 채널: [Official profile](https://profile.unicupcompany.com/) · [LinkedIn](https://www.linkedin.com/in/kyunghan-bae/) · [ORCID](https://orcid.org/0009-0009-7311-4651) · [Instagram](https://www.instagram.com/kyunghan_tech_bae/) · [Threads](https://www.threads.com/@kyunghan_tech_bae) · [YouTube](https://www.youtube.com/@kyunghan_unicup) · [Brunch](https://brunch.co.kr/@qorud01)

## Professional activities / 전문 활동

- ReScience C: submitted one public manuscript review of computational reproducibility; author revisions received, November 2026. [Review report](https://github.com/ReScience/submissions/issues/142#issuecomment-6623986639)
- JAFSCD: activated as a reviewer, November 2026.
- Unfunded List: completed five nonprofit proposal evaluations, October 2026.
- [Full career, qualifications and training / 전체 이력·자격](CAREER.md)

## Research and scholarly work / 연구·학술 활동

[ORCID: 0009-0009-7311-4651](https://orcid.org/0009-0009-7311-4651)

**게재 승인 · Accepted article**  
*Operational domain histories and later restaurant inspection citations in New York City* — [NHI Hospitality International Journal](https://journal.poltekpar-nhi.ac.id/index.php/nhij), October 2026.

My research combines foodservice operations with open data, statistical simulation, and reproducible software. Research repositories include source traces, executable analyses, and numerical results.

| Research project | What the repository contains |
| --- | --- |
| [Bootstrap confidence-interval replication](https://github.com/qorud02/bootstrap-ci-replication) · [Preprint](https://doi.org/10.5281/zenodo.23298767) | Seven interval methods, small-sample coverage experiments, and checks against Hesterberg's numerical targets. |
| [Shared-ingredient cafe replenishment](https://github.com/qorud02/cafe-replenishment-simulation) · [Preprint](https://doi.org/10.5281/zenodo.23298824) | Generated-demand experiments comparing three replenishment policies across 54 settings, with separate calibration and evaluation runs. |
| [Robert's truncated-normal algorithms](https://github.com/qorud02/robert1995-truncated-normal-replication) | Independent calculations of 27 printed acceptance probabilities, an algorithm-switching boundary, and Monte Carlo checks. |

**학술 심사 · Peer review**

- **JAFSCD 심사위원 · Peer Reviewer, Journal of Agriculture, Food Systems, and Community Development (JAFSCD)** — reviewer account activated by the journal editor, November 5, 2026; no manuscript assigned or reviewed yet. [Journal](https://www.foodsystemsjournal.org/)
- **NHI Hospitality International Journal** — completed one manuscript peer review, October 2026.

**저서 · Book** — *AI 프랜차이즈 혁명: 기술을 통해 경영을 바꾸다* (퍼플, 2025). [ISBN 9788924174588](https://www.kobic.net/book/bookInfo/view.do?isbn=9788924174588)

## Selected projects / 주요 프로젝트

- **[TinyQuant Lab](https://github.com/qorud02/tinyquant-lab)**: pure-NumPy 8/4/3-bit weight quantization with real bit packing, held-out calibration and independent stored-model verification. The recorded 4-bit experiment reaches **97.46% mean test accuracy** with a **6.45× smaller model payload**; 25 unit tests run in CI. [Measured results](https://github.com/qorud02/tinyquant-lab/blob/main/docs/validation.md)
- [F&B Menu Margin Kit](https://github.com/qorud02/fnb-margin-kit): menu contribution and sales-mix analysis with Korean CSV, VAT and delivery-platform costs. [Release v0.7.0](https://github.com/qorud02/fnb-margin-kit/releases/tag/v0.7.0)
- [JSON Repr Probe](https://github.com/qorud02/json-repr-probe): detect JSON/CLI inconsistencies caused by ordering, formatting and Unicode. [Examples](https://github.com/qorud02/json-repr-probe/tree/main/examples)
- [JUnit Evidence Gate](https://github.com/qorud02/junit-evidence-gate): check test counts, duplicate identities and skip budgets before accepting CI reports.
- [Public Data Sentinel](https://github.com/qorud02/public-data-sentinel): validate offline CSV, TSV and JSON files against explicit data contracts.

## Selected open-source contributions / 주요 오픈소스 기여

### Merged pull requests

Member of [MLCommons](https://github.com/mlcommons) (Croissant) on GitHub.

- MLCommons Croissant [#1074](https://github.com/mlcommons/croissant/pull/1074), [#1058](https://github.com/mlcommons/croissant/pull/1058): preserve timezone offsets when serializing midnight datetimes; fix the Titanic metadata paths in the Python README.
- scikit-hep hist [#725](https://github.com/scikit-hep/hist/pull/725), [#726](https://github.com/scikit-hep/hist/pull/726): preserve count-axis ticks in `plot2d_full` side panels; document weighted fills and uncertainty error bars.
- [iiif-prezi3 #310](https://github.com/iiif-prezi/iiif-prezi3/pull/310): load bundled extensions from string config paths.
- [WP-CLI handbook #665](https://github.com/wp-cli/handbook/pull/665): fix PowerShell argument handling in the spam-comment deletion example.
- [STFC cloud-image-builders #228](https://github.com/stfc/cloud-image-builders/pull/228): terminate generated sudoers entries with a newline.
- [Rule2DRC #4](https://github.com/snu-mllab/Rule2DRC/pull/4): require every testcase execution to succeed.
- [Open-Meteo python-requests #117](https://github.com/open-meteo/python-requests/pull/117): correct the test dependency group in the development setup command.
- [Python Korean documentation #1201](https://github.com/python/python-docs-ko/pull/1201): translate three CSV dialect documentation paragraphs; merged into the 3.14 branch.

- [mediation #81](https://github.com/kosukeimai/mediation/pull/81): return two-sided analytic TSLS p-values.
- [USGS dataretrieval-python #431](https://github.com/DOI-USGS/dataretrieval-python/pull/431): reject missing nearest-observation timestamps; included in [v1.4.0](https://github.com/DOI-USGS/dataretrieval-python/releases/tag/v1.4.0).
- [scikit-hep-testdata #240](https://github.com/scikit-hep/scikit-hep-testdata/pull/240): isolate the cache failure test from network access and shared state.
- [HDX Python API #114](https://github.com/OCHA-DAP/hdx-python-api/pull/114): correct resource-generation date examples to use explicit keyword arguments.
- [kiwipiepy #236](https://github.com/bab2min/kiwipiepy/pull/236): support empty Kiwi format strings.
- ForestCI [#128](https://github.com/scikit-learn-contrib/forest-confidence-interval/pull/128), [#130](https://github.com/scikit-learn-contrib/forest-confidence-interval/pull/130), [#132](https://github.com/scikit-learn-contrib/forest-confidence-interval/pull/132): correct bias correction, single-sample variance, and calibration with supplied sampling counts.
- [ForestCI #134](https://github.com/scikit-learn-contrib/forest-confidence-interval/pull/134): release unselected class-probability arrays before stacking.

### Credited bug report and candidate patch

- [Agent-Blackbox #10](https://github.com/TaewoooPark/Agent-Blackbox/issues/10#issuecomment-6566447181): reproduced Windows UNC and extended-length path selection issues and supplied a candidate patch. The maintainer implemented and merged the fix with regression tests in [their PR #11](https://github.com/TaewoooPark/Agent-Blackbox/pull/11).

## Contribute

Start with a runnable example or a reproducible bug. The contributor guides explain the tests and review process:

[TinyQuant Lab](https://github.com/qorud02/tinyquant-lab/issues) · [JSON Repr Probe](https://github.com/qorud02/json-repr-probe/blob/main/CONTRIBUTING.md) · [JUnit Evidence Gate](https://github.com/qorud02/junit-evidence-gate/blob/main/CONTRIBUTING.md) · [Public Data Sentinel](https://github.com/qorud02/public-data-sentinel/blob/main/CONTRIBUTING.md) · [F&B Menu Margin Kit](https://github.com/qorud02/fnb-margin-kit/blob/main/CONTRIBUTING.md)
