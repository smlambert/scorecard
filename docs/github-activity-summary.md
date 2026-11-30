t# 2026 Year-End Self-Evaluation: GitHub Activity Summary (working draft)

**Subject:** Shelley Lambert (`smlambert`), Adoptium PMC Chair
**Period:** 2026-01-01 to 2026-11-30 (data pulled 2026-11-30)
**Source:** public GitHub Search API for https://github.com/smlambert. No authentication was used.

## 0. Read this first: scope and caveats

- **Internal GitHub (github.ibm.com/slambert1) is NOT included.** It returned 302/401 without credentials. Add that evidence yourself, or run `gh auth login --hostname github.ibm.com` (on VPN) and I can pull it.
- Counts are by **creation date in 2026**. Items opened in 2025 but merged in 2026 are not counted.
- **Excluded as non-Adoptium:** `smlambert/pubtestrepo` (197 issues), `ForetCapitaleForest/*`, `missouricoteau/franklistudios`, `smlambert/statusrepo`, `smlambert/my-compliance.tester`, `smlambert/promenade`.
- GitHub captures only part of a PMC Chair's work. Steering Committee and Working Group meetings, Eclipse Foundation (EF) negotiations, membership and funding conversations, and mentoring happen elsewhere. The membership-fee loss in particular has almost no GitHub footprint. Local evidence is in this repo: `ibm-adoptium-strategic-membership-*.md`.
- Items marked **(open)** or **(closed, not merged)** are listed deliberately. Don't present them as delivered outcomes.

## 1. Headline numbers (Adoptium and Eclipse repos only)

| Metric | 2026 YTD | Notes |
|---|---|---|
| Pull requests authored | **73** | 60 merged, 10 closed unmerged, 3 open. Across 16 repos |
| Issues authored | **86** | 62 closed, 24 open. Across 15 repos |
| Pull requests reviewed (others' PRs) | **~576** | ~570 in `adoptium/*`. Includes ~143 dependabot and ~47 Copilot PRs |
| ...reviewed, excluding bots | **~359** | Authored by **45 distinct people** |
| Comments (all repos, incl. excluded) | 935 | Not filtered by repo, so treat as an upper bound |

**Where the review load went:** `aqa-tests` (285), `aqa-test-tools` (65), `TKG` (54), `ci-jenkins-pipelines` (29), `containers` (28), `adoptium.net` (24), `adoptium` (19), plus `temurin-build`, `temurin-cdxa`, `temurin-vdr-generator`, `installer`, `infrastructure`, `.eclipsefdn` and others.

**Top human PR authors you reviewed:** sophia-guo (55), andrew-m-leonard (51), steelhead31 (32), gdams (30), adamfarley (26), annaibm (25), Haroon-Khel (16), JasonFengJ9 (15), pshipton (12).

**Reading the numbers:** with fewer committers, your review volume is itself evidence of continuity. You acted as a quality gate across the project while also authoring about 73 PRs.

## 2. Delivery scorecard (primary evidence for "improve delivery scorecards")

**Source:** the [Adoptium Release Scorecards wiki](https://github.com/adoptium/adoptium/wiki/Adoptium-Release-Scorecards), re-read on 2026-11-30 with your November update. These figures **replace** the earlier numbers in this draft, which came from an older snapshot in `smlambert/scorecard` (for example, Oct 2025 was +262 there and is +228 on the wiki).

The scorecard is automated from GitHub and Adoptium API data. It is measured from when the tag is available in the GitHub mirror, not from the manual pipeline launch, and it no longer discounts weekends. Targets are **2 days for primary platforms** and **7 days for secondary platforms**. The "golf score" is Days Over Par minus Days Under Par, so lower is better. In 2026 you changed the scorecard workflow to generate `wiki.md` in-repo (`smlambert/scorecard` PRs #16, #18, issue #17).

| Release | Products released | Days over | Days under | Golf score | Avg per product |
|---|---|---|---|---|---|
| Oct 2025 (baseline) | 57 | 277 | 49 | **+228** | +4.0 |
| Jan 2026 | 52 | 259 | 77 | **+182** | +3.5 |
| Apr 2026 | 63 | 270 | 55 | **+215** | +3.41 |
| Jul 2026 | 62 | 154 | 29 | **+125** | +2.02 |
| Aug 2026 (first CSPU) | 63 | 136 | 51 | **+85** | +1.35 |
| Sep 2026 (JDK 27 feature) | 10 | 24 | 5 | **+19** | +1.9 |
| Oct 2026 (parked) | 56 of 64 | 78 | 117 | **-39** | -0.70 |
| **Nov 2026** | **60 of 64** | 49 | 157 | **-108** | **-1.8** |

(Mar 2026 is not calculated, because of the TCK material delay in `temurin` #115.)

![Release golf score by release, Jul 2025 to Nov 2026](golf-scores-since-jul-2025.svg)

*Red bars are over par (worse), green bars are under par (better). Oct and Nov 2026 exclude parked products.*

**Story for the self-eval:**
- The average golf score per product moved from **+4.0 (Oct 2025) to -1.8 (Nov 2026)**.
- The Nov 2026 total of **-108** is lower than the wiki's labelled best (-103, Jul 2024). The wiki's "best score" label hasn't been updated, so confirm before you claim a record.
- The trend held through the same year as the AIX capacity loss, the reduction in TC committers and the funding reduction.
- The per-product average improved at every full release cycle: +4.0 (Oct 2025), +3.5 (Jan), +3.41 (Apr), +2.02 (Jul), +1.35 (Aug), -0.70 (Oct), -1.8 (Nov). Exception: Sep 2026 (+1.9) is a small 10-product feature release.
- The *total* golf score rose from Jan (+182) to Apr (+215) because Apr had 63 products versus 52, so quote the per-product average rather than the total when describing the trend.
- Release difficulty grew. Apr 2026 was the first release with 5 LTS versions plus the latest version, the most products ever. The wiki notes that Jenkins crashed several times and pipelines were restarted.

**Your retrospective notes on the wiki (useful as narrative evidence):**
- **Jan 2026:** Linux release times improved. Focus shifted to Windows and Mac for April.
- **Apr 2026:** Jenkins crashed several times and pipelines restarted. "Capacity planning and fundraising are underway."
- **Jul 2026:** "Improvement over April." Jenkins stable and no pipeline reruns. More platforms met the 2- and 7-day targets.
- **Aug 2026:** first CSPU delivered. You identified that the JDK 8 arm_linux tags come from a different repo and delay containers, and decided to remove that platform from 'latest' to unblock future releases.
- **Oct 2026:** pipelines launched Oct 20-21 were aborted because of the **eMudhra Intermediate CA compromise**. You created a patch and relaunched, adding a day or two of delay. "Sudden loss of AIX capacity" blocked that platform. You moved a public node into the private repo to unblock AIX. The release was parked when the Nov CSPU started.
- **Nov 2026:** the CSPU included a fix for Java4Shell. The release started before Oct closed, so you parked Oct in favour of Nov.

Caveats to state honestly:
- **Parked products are not penalised by the golf score.** Oct (56 of 64) and Nov (60 of 64) leave 8 and 4 products unreleased, so the totals are flattering. Nov's parked products are JDK 17 AIX (blocked on a TCK test challenge) and JDK 21/25/27 aarch64 Windows (no TC committers to complete compliance testing). Say this up front. It also supports your point about TC capacity.
- Nov 2026 on-time rates vary by version: JDK 8 37% (3 of 8, the weakest, with Windows 11 days and alpine 9 days against targets), JDK 11 80%, JDK 17 90%, JDK 21 90%, JDK 25 100%, JDK 27 80%.
- Sep 2026 is a 10-product feature release, so its per-product number isn't comparable to the LTS-heavy releases.

## 3. Evidence mapped to your stated challenges

### 3a. Ensure continuity of deliverables (releases ran every quarter)

Release operations:
- **Release checklists and status issues each cycle:** `temurin` #105/#106 (Jan), #297/#298 (Aug), `adoptium` #375 (Nov). You overhauled the checklist template (`temurin` #276). You reorganized it by swim lanes (`temurin` #319).
- **Release triage:** `aqa-tests` Jan (#6824, #6834, #6836, #6837), Apr (#7064, #7068), and release branching (#6805).
- **Release plan and tag updates:** `mirror-scripts` #80/#81, `aqa-tests` #6807/#6808/#6823/#7363/#7541, `TKG` #792.
- **Release blog posts:** `adoptium.net` #708 (Jan), #1321 (Aug), #1485 (Oct), and the March JDK 26 post (#730).
- **Docker Official Images:** `docker-library/official-images` #20804 (Jan 2026 PSU, merged). #22239 (Aug CSPU) was **closed, not merged**. Check the reason before citing it.
- **Platform and version coverage:** JDK 26 placeholders (`aqa-tests` #6936), JDK 27 / JCK 27 placeholders (#7663), `arm_linux` JCK targets (#7369, #7497), `temurin` #103 (platform status tables).
- **Release tooling:** `github-release-scripts` #229 (release notes pipeline) and #239. `ci-jenkins-pipelines` #1462 (JDK8 `CUSTOMIZED_SDK_URL` fix).

Automation that reduced release overhead:
- `aqa-tests` #6971 and `temurin` #117: **create-release-issues** workflow. #7272 added dry-run and duplicate prevention.
- `aqa-tests` #7270: **update parent release issue** workflow.
- `temurin` #331: **auto-update status tables** in the release status issue (#114 is the origin issue, "Improve, automate and centralize reporting AQAvit and TCK results").
- `aqa-test-tools` #1346/#1347: **Release Summary dashboard** widget, one tab per JDK version. #1257 shows remote Jenkins job status in the grid.
- `aqa-tests` #7932: workflow for releasing AQAvit **(open)**.

### 3b. Loss of sponsored AIX capacity and Temurin Compliance (TC) infrastructure

Recovering test capacity:
- `adoptium` #270: **shift TC to dynamic Azure test agents.** Targets are x64, aarch64, ppc64le, s390x and Windows. The stated goal is to cut EF infra effort and increase burst capacity **(open)**.
- `aqa-tests` #6894: January capacity and usage metrics, the data basis for capacity decisions.
- `aqa-tests` #6895: aarch64_linux dynamic agent support (**closed, not merged**).

Reducing the platform and manual burden on TC:
- `ci-jenkins-pipelines` #1514: **move AIX, pLinux and zLinux to headless configurations.** The issue states this "will alleviate some manual effort from the Temurin Compliance project". It is backed by the May 2026 site news post on headless platform changes.
- `aqa-tests` #7839: headless options for the new headless platforms. Companion: `openj9` #25249 (open).
- `aqa-tests` #8041: option to **not cache TCK materials** on space-constrained TC nodes.
- `aqa-tests` #7125: special handling for vendor test repos with compliance content.
- `ci-jenkins-pipelines` #1472: don't launch the release pipeline with vendor test repo parameters (open).

Working with the EF infra team and improving visibility:
- `jiro` #530 and #531: re-enable the **badge plugin** for temurin-compliance, so committers can see job status. #530 is closed. The re-add PR #531 is **open**. The root-cause fix went upstream in `jenkinsci/badge-plugin` #369.
- `.eclipsefdn` #106/#107/#108 and `infrastructure` #4365: **log-analysis repo** and log gathering, to support automation of failure analysis.
- `.eclipsefdn` #96 (renamed temurin-attestations repo). `infrastructure` #4232 (docs for adding new systems).
- `adoptium` #376: revisit the EF request to join the OpenJDK Vulnerability Group, raised to the Steering Committee **(open)**.

### 3c. Reduced committers: automation, agentic workflows and force-multipliers

This is the strongest GitHub story for "doing more with fewer committers."

- `adoptium` #275 **EPIC: identify committer activities that could be done by agents.** Resulting work:
  - `adoptium` #312: FAQ updater workflow. `adoptium` #315 and `adoptium.net` #1501/#1502: draft release blog post workflow, moved to the website repo.
  - `adoptium` #287/#285/#358: **quarterly report** workflow that highlights high-impact contributions (fixed to enumerate all org repos).
  - `adoptium` #331 and #314: documentation for each workflow (`docs/committer-support.md`).
  - Run-time hardening: `adoptium` #367/#373, `adoptium-support` #1533 (pin models, fix sandbox).
  - `aqa-tests` #7482: agentic triage of release issues **(open)**.
  - `adoptium` #364/#365: disabled a noisy weekly status report. This shows you pruned automation that wasn't working.
- `aqa-tests` #7343 and #7342/#7340: expanded `/cherry-pick` eligibility to project committers and improved `/exclude`. This spreads release work across more people.
- Repo hygiene: `temurin` #142/#173 close bot-created and unauthorized release issues. `containers` #887 reduces the container matrix, which means less maintenance.

Sustaining the contributor community:
- `adoptium` #271 (Q4 2025) and #274 (Q1 2026): **a recognition process for high-impact contributions.** `adoptium.net` #753: blog celebrating Q4 contributors.
- Review load: about 359 non-bot PRs from 45 people (section 1).

### 3d. CVE, CSPU and certificate / supply-chain pressure

- **CSPU positioning:** `adoptium.net` #1223 (blog on CSPU schedule and position), #1288 (August CSPU banner), #1541 (Temurin LTS support dates and CSPU link), #1540.
- **Supply-chain security:** `temurin` #104 (investigate **immutable releases** for binaries repos, open). Reviews of `temurin-vdr-generator` (8) and `temurin-cdxa` (8). `adoptium.net` #1484 (extend SLSA pages to Windows, open).
- **Reproducibility and attestation:** `adoptium.net` #1006/#993 (icon placeholder pending EF legal review) and #1102/#1101 (restored after review).
- **Certificates:** `adoptium.net` #1475 (eMudhra blog post, formatted and merged; the first draft PR #1474 was closed).
- **Gap:** GitHub shows little on certificate management and CVE response *process*. Add your own evidence here, such as the eMudhra code-signing transition and VG discussions.

### 3e. Funding reduction (~EUR 90k) and sponsor relations

Mostly off-GitHub. GitHub items that support the narrative:
- `.github` #264 / #263: updated the Adoptium funding link. `adoptium.net` #1517: fixed outdated sponsor links. #1518 (closed).
- `adoptium.net` #1221: blog thanking Mercedes-Benz for unique support (open). #1222: blog celebrating **1 billion downloads** (open). Both show sponsor-visibility work.
- `adoptium.net` #1527/#1528 (closed, not merged): IBM commercial support wording.
- `.eclipsefdn` #110/#112: private repo and team for the Adoptium Working Group (#110 open, #112 closed).
- Cost control: the work in 3b and 3c (dynamic agents, headless platforms, automation) reduces spend on infrastructure and people-time.

### 3f. Direct evidence you supplied (November update)

Verification status: the github.ibm.com links returned a 302 redirect without credentials, so **I could not open or verify items 2 to 5 below**. They come from your description. The public items were checked.

**1. Advertisements trial in Temurin Windows installers (launched Nov 2026).**
- Public evidence: `adoptium/installer` [#1525](https://github.com/adoptium/installer/pull/1525), "Add optional runtime adverts to Windows installers". It was authored by gdams and **merged 2026-11-12**.
- What it does: an optional, fail-open Windows Installer custom action requests an eligible advert from the **Eclipse Newsroom API** and shows 880 x 240 banner artwork in the install progress dialog with an advertisement disclosure. It supports HTTPS validation, size limits and a `DISABLE_ADVERT=1` administrator override. Clickable banners (with Eclipse click tracking) were added on 2026-11-12.
- Your role on the PR: you are listed as a reviewer (one approval; steelhead31 also approved). The PR's code is not yours.
- Not visible on GitHub: the cooperation with the EF marketing and IT teams. Cite your own role (negotiating or enabling the trial) explicitly rather than implying authorship of the code.
- Why it matters: a new revenue and sponsor-visibility channel during a funding reduction. The result is still a **trial**, so don't claim revenue yet.

**2. Justification for IBM to continue 2027 funding.** Several versions prepared. Internal reference: `adoptium-internal` issue #41. Local related files in this repo: `ibm-adoptium-strategic-membership-justification.md`, `-no-lightwell.md`, `-summary.md` (and their PDFs). Add the outcome when known.

**3. Proposal for Red Hat to join the Temurin Sustainer program**, now that Red Hat no longer supports the project as a member. Add status (sent, in discussion, accepted).

**4. Security report scripts aligned to the EU Cyber Resilience Act (CRA)**, useful to any company using Temurin, such as Red Hat. The plan changed from selling the reports to using them as a **lead-generation tool**: collect contacts from interested companies, then make targeted Sustainer funding requests. Internal references: wiki "Eclipse-Temurin-Security-Summary-2026" and the PDF on `adoptium-internal` issue #39. Public related work: `temurin-vdr-generator` and `temurin-cdxa` repos (you reviewed 8 PRs in each). I did not check whether you authored those scripts, so confirm that before citing them. Note the CRA name: the Act is the "Cyber Resilience Act", not "Resiliency".

**5. Temurin Compliance (TC) Resiliency Plan.** Created in Q2, and you drove its implementation through the year. Eight key activities that, once complete, let the TC project operate even if only EF infra is actively working in it. This is your response to IBM being unable to work directly in TC. Internal reference: `adoptium-internal` issue #44. Public work that appears to implement parts of it (confirm the mapping against the 8 activities):
- Dynamic Azure agents for TC (`adoptium` #270, open).
- Headless configs for AIX, pLinux and zLinux (`ci-jenkins-pipelines` #1514).
- Log-analysis repo (`.eclipsefdn` #106-#108, `infrastructure` #4365).
- No-cache option for TCK materials on small nodes (`aqa-tests` #8041).
- Badge plugin restored (`jiro` #530/#531).
- Release automation and status reporting (3a).
- Add a line on progress: how many of the 8 activities are complete at year end.

**6. High-value customer AIX recovery (JDK 21).**
- **What happened:** the customer was affected by the sudden loss of AIX infrastructure for the October release. You moved one of the 2 public AIX nodes into the private TC project, explained the unexpected loss to the customer, shared a plan to avoid such disruptions, and controlled the release pipelines so the AIX binaries shipped quickly in November. Support and the customer were pleased.
- **Scorecard evidence, JDK 21 AIX (ppc64):**

| Release | GA tag available | Released | Scorecard actual vs target | On time |
|---|---|---|---|---|
| Oct 2026 (`jdk-21.0.13`) | Oct 20 | Nov 13 | **23 days** vs 7 | No |
| **Nov 2026** (`jdk-21.0.13.1`) | **Nov 15** | **Nov 18** | **1 day** vs 7 | **Yes** |

- **How to state "within 1 day":** the scorecard's "1 day" is measured from the Temurin build tag (`jdk-21.0.13.1+2_adopt`, Nov 17), and it was released Nov 18. Measured from the upstream GA tag in the mirror (Nov 15, ~23:54 UTC), it is roughly 2 to 3 days. The scorecard-based claim is defensible, since that is the project's published methodology, but if a reader counts from GA, say "within 1 day of the scorecard start (build tag), under 3 days from GA tag." Pick one definition and state it.
- **Context that strengthens it:** the same November release shipped JDK 21 AIX at 1 day while the project still had only one AIX node in the TC project. JDK 25 AIX was also 1 day, JDK 11 AIX 3 days, and JDK 8 AIX 5 days (all within the 7-day target). JDK 17 AIX was blocked by a TCK test challenge.
- **Improvement over October:** from 23 days late to 1 day, a swing of 22 days on the customer's platform.

## 4. Draft self-eval bullets (edit freely)

1. **Stepped into the PMC Chair role** during a year of major transition, and kept all quarterly releases and CSPUs on a documented cadence.
2. **Improved delivery scorecards over the year.** The avg golf score per product moved from +4.0 (Oct 2025) to -1.8 (Nov 2026), with the average improving at each full release cycle despite the AIX loss and the reduction in TC committers. Nov 2026's total (-108) is lower than the wiki's labelled best. Parked products are noted.
3. **Reduced release overhead through automation:** create-release-issues, parent-issue updates, status table updates, a release summary dashboard and a release-blog generator.
4. **Responded to infrastructure loss.** Drove the shift to dynamic Azure agents, headless configurations for AIX, pLinux and zLinux, and TCK caching changes for small nodes. Restored job-status visibility in TC (badge plugin).
5. **Adapted to fewer committers.** Launched an agentic-workflow program (EPIC #275), opened cherry-pick and exclude workflows to committers, and ran a quarterly recognition process.
6. **Provided quality control and mentoring at scale.** About 576 PR reviews across the project, including about 359 PRs from 45 non-bot contributors.
7. **Kept security and compliance communication current:** CSPU positioning, support-date updates, SLSA and reproducibility pages, and an immutable-releases investigation. In October, aborted and relaunched pipelines to include a patch for the eMudhra Intermediate CA compromise.
8. **Created and drove the Temurin Compliance Resiliency Plan (Q2 to year end).** 8 activities so the TC project can operate with only EF infra active, because IBM cannot work in TC directly. [Add: N of 8 complete.]
9. **Recovered a high-value customer's JDK 21 AIX delivery.** Moved a public AIX node into the private TC project, communicated the loss and a prevention plan to the customer, and sequenced pipelines so Nov JDK 21 AIX shipped in 1 day (scorecard measure), against 23 days in October.
10. **Worked on funding and sustainability.** Prepared IBM 2027 funding justifications, a Red Hat Sustainer proposal, and CRA-aligned security report scripts that now serve as a lead-generation tool for Sustainer requests. Enabled the Windows installer advertisement trial with the EF marketing and IT teams (`installer` #1525, merged Nov 12).

## 5. Open items to resolve before submitting

- [ ] Add internal GitHub (github.ibm.com) evidence. I could not open `adoptium-internal` #39, #41, #44 or the wiki page (302 without credentials).
- [ ] Confirm the Oct 2026 and Nov 2026 rows are final. Both include parked products.
- [ ] Decide how to define "within 1 day" for the JDK 21 AIX claim (build tag vs GA tag).
- [ ] State how many of the 8 Resiliency Plan activities are complete at year end, and their impact on TC workload.
- [ ] State the status and outcome of the IBM 2027 funding request and the Red Hat Sustainer proposal.
- [ ] Confirm which parts of the Windows installer advert trial were your work, and add any early results (impressions, sponsor interest).
- [ ] Confirm why `official-images` #22239 (Aug CSPU) was closed unmerged.
- [ ] Add non-GitHub evidence: membership/funding outcomes, EF negotiations, Steering Committee decisions, certificate and CVE handling, AIX replacement outcome.
- [ ] Decide whether to include open items (#270, #7932, #7482, #104, #1221, #1222) as "in progress".
- [ ] Add quantified TC impact if available (jobs run, wait time, node count before and after).
