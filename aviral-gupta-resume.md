<!--
Plain-text mirror of the styled HTML/PDF (single-column + standard headings = ATS-parseable).
Location set to "India" (add a city if you want).
Metrics are sourced from Jira/Confluence; where an initiative isn't quantified in the docs it's
stated qualitatively rather than with an invented number. Experience is grouped by theme, AI work first.
-->

# Aviral Gupta

AI Agents & MCP · Test Infrastructure · Release & Performance Guardrails

guptaavi352@gmail.com | +91 7726924322 | India | linkedin.com/in/aviral-gupta-754341152 | [Workday Manager Reviews](https://aviralgupta752.github.io/Aviral-Resume/)

## Summary

Software Engineer with 3.8 years on Postman's Test Infrastructure Platform team, focused on improving the developer experience of testing and shipping reliable Postman web and desktop apps. Builds AI agents and MCP servers that triage CI failures and explain regressions, release gates that block slow or unstable builds, and the Playwright and CI/CD platform engineers use to write and debug tests.

## Experience

### Postman - Software Engineer 2
Test Infrastructure Platform Team | India | Jan 2023 - Present

**AI & Agentic Systems**

- Built an MCP server (`test-infra-mcp-server`) and LLM triage agents that diagnose failing CI runs and re-trigger them; they investigate **30-50 failures a week** and **resolve ~70% without manual triage**, also exposed in Slack (`Quality-bot`).
- Flaky specs arrived with no root cause or owner, so all landed on Test Infra. Built a weekly digest: an agent reads screenshots, failed requests and logs from AWS S3 via MCP tool calls, groups specs by root cause, labels each **product, test, or infra** with verified evidence, and tags the owning squad's on-call (**12+ squads**). One week: **80 flaky specs became 41 issues**, including **7 real product bugs** (e.g., signup API returning 400/500).
- Built an agent-driven "E2E Coverage Gaps" platform that keeps a feature registry from docs, release notes and PR diffs and flags untested critical flows using support tickets, incidents and Slack. Adopted company-wide as a **blocking PR guardrail** for teams below **95% E2E coverage**: company coverage rose from **50% to 74%**, the pilot org from **52% to 96%**.

**Performance & Release Guardrails**

- Built a **blocking performance gate on every desktop release**: each build is launched 200 times on macOS and Windows and compared with the version customers use today and with last week's builds; a slowdown over **100 ms (macOS) / 150 ms (Windows)** stops the release. Extended it to everyday user flows such as switching workspaces via Playwright timing checks.
- Made the gate trustworthy on shared CI machines, whose speed varies from one VM to the next: cut false alarms from **17.7% to 6.3% (macOS)** and **15.3% to 3.5% (Windows)** while catching more real slowdowns (68% to 81% on Windows), by comparing only identical hardware and discounting unusually fast or slow machines.
- Added an AI agent that investigates every slower release: it reads app logs, network logs and CPU/memory profiles from S3, says whether the slowdown is real or caused by the test machine, and names the likely change and owning squad. Its first run showed a **+682 ms** alert came from the measurement setup, not the app (real change: +23 ms).
- Built a release-confidence gate that blocks rollout below a **95% E2E quality threshold**, with automated daily release analysis and Slack summaries, cutting manual sign-off from **~4 hours to under 45 minutes**.

**Test Platform & CI/CD**

- PRs ran a costly E2E suite from hand-kept test mappings, yet frontend bugs still leaked into mainline. Built coverage-based selective execution: an hourly job maps each web and desktop source file to the 1,300+ Playwright specs that run it (V8 coverage + source maps), so a PR runs only the specs its diff reaches, blocks merge on first-time failures, and stops new flaky specs. Cut PR bug leakage from **~30% to under 10%**.
- Hardened selection: scoped test-helper and `package.json` edits (**~75% of 17,481 specs** picked across 200 PRs) to specs using the changed code (e.g., **845 to 18 specs**), made shared-suite specs (**~25% of the suite**) selectable, lifted a 250-spec CI cap, and blocked publishing a broken map after a WAF rule silently emptied it for six weeks.
- Parallel Windows CI runners had to be allowlisted in a 1,000-IP Cloudflare group whose API raced on concurrent writes; built an AWS Lambda + SQS queue that adds and removes runner IPs reliably.
- Led the migration of desktop and web E2E suites from WebdriverIO to Playwright: **halved test execution time**, **cut authoring time 2x**, and onboarded ~10 teams.
- Rolled out patch-coverage gating via reusable GitHub Actions across ~70 backend repos so new code must meet test thresholds, lifting coverage from **42% to 68% in 3 months**.


## Skills

- **AI & Agentic Systems:** Model Context Protocol (MCP), LLM agents, agent skills, Claude/Cursor automation APIs
- **Languages:** TypeScript, JavaScript, Python, C++, Bash
- **Test Platforms:** Playwright, WebdriverIO, Puppeteer, Allure, NYC/Istanbul, V8 coverage mapping
- **Performance & Reliability:** App launch benchmarking, statistical regression gating, CPU/network throttling, bundle-size gates
- **CI/CD & Build:** GitHub Actions, CircleCI, npm/yarn workspaces, selective test execution
- **Observability & Cloud:** New Relic (NRQL), AWS (Lambda, SQS, S3, Redshift), Looker, incident.io
- **Competitive Programming:** [LeetCode (max rating 2109)](https://leetcode.com/u/aviralgupta752/)

## Education

### Indian Institute of Information Technology, Allahabad - B.Tech, Information Technology
Jul 2019 - Jul 2023 | CGPA 8.53
