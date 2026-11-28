<!--
Plain-text mirror of the styled HTML/PDF (single-column + standard headings = ATS-parseable).
Location set to "India" (add a city if you want).
Metrics are sourced from Jira/Confluence; where an initiative isn't quantified in the docs it's
stated qualitatively rather than with an invented number. Experience is sorted by impact, AI work first.
-->

# Aviral Gupta

Software Engineer 2 - Test Infrastructure & Developer Productivity

guptaavi352@gmail.com | +91 7726924322 | India | linkedin.com/in/aviral-gupta-754341152

## Summary

Software Engineer at Postman on the Test Infrastructure & Developer Productivity team. Over 3.5 years, focused on improving the developer experience of testing and shipping reliable Postman web and desktop applications. Built robust CI/CD pipelines, custom AI skills, and MCP servers to help engineers write, debug, and maintain tests efficiently, while eliminating test flakiness and ensuring releases are automated and dependable.

## Experience

### Postman - Software Engineer 2
Test Infrastructure & Developer Productivity | India | Jan 2023 - Present

- **Test Platform & CI/CD:** Built selective test execution for E2E suites: mapped source files to test specs using V8 coverage hashes and source maps to detect regressions early in development, cutting PR bug leakage from ~30% to under 10%.
- **Runner Reliability:** Built an event-driven AWS Lambda and SQS pipeline to dynamically allowlist Windows runner IPs, resolving a Cloudflare API race condition during CI runs.
- **Framework Modernization:** Led the migration of desktop and web E2E test suites from WebdriverIO to Playwright: eliminated legacy wrappers, halved test execution times, cut authoring time by 2x, and onboarded ~10 teams across Postman to provide faster feedback and easier debugging.
- **AI & Agentic Systems (Triage):** Built an MCP server (`test-infra-mcp-server`) and LLM triage agents to diagnose flaky and failing tests and trigger CI runs; automatically investigates 30-50 CI failures weekly and resolves ~70% without manual triage. Integrated the server with Slack (`Quality-bot`) to allow engineers to trigger pipelines and inspect flaky test metrics directly.
- **E2E Coverage Gaps Platform:** Built an agent-driven "E2E Coverage Gaps" platform: automatically maintains a feature registry from documentation, release notes, and PR diffs, cross-referencing customer signals from support tickets (CUE), incident.io, and Slack to highlight untested critical user flows and prioritize test coverage.
- **Coverage Governance:** Rolled out incremental (patch) coverage gating via reusable GitHub Actions across ~70 backend repositories, requiring new code to meet test thresholds and lifting overall coverage from 42% to 68% in 3 months.
- **Performance Guardrails (Confidence Scoring):** Built a release-confidence gating system requiring builds to pass a 95% quality threshold before rollout; automated daily release analysis and Slack summaries, cutting manual signoff time from ~4 hours to under 45 minutes.
- **Performance Guardrails (Benchmarking):** Developed desktop app warm-boot benchmarking on CircleCI with New Relic telemetry; created a self-serve tool for engineers to test PR performance regressions against production baselines across macOS, Windows, and Linux.
- **Operations:** Migrated team alerting and paging from Opsgenie to incident.io: simplified alert routing with de-duplication rules and added Cursor automations for triage.

### AccioJob - Data Structures & Algorithms Mentor
Apr 2022 - Dec 2023

- Mentored students through data-structures and algorithms problem-solving - debugging approaches, explaining optimal solutions, and sharpening problem-solving technique.

## Skills

- **Languages:** TypeScript, JavaScript, Python, C++, Bash
- **AI & Agentic Systems:** Model Context Protocol (MCP), LLM Agents, Skills, Cursor/Claude Automation APIs
- **CI/CD & Build:** CircleCI, GitHub Actions, npm/yarn, yarn workspaces, selective test execution
- **Test Platforms:** Playwright, WebdriverIO, Puppeteer, Allure, NYC/Istanbul, V8 Coverage AST mapping
- **Observability & Cloud:** New Relic (NRQL), AWS (Lambda, SQS, S3, Redshift), Looker, incident.io, Opsgenie
- **Performance & Reliability:** Warm-boot & relaunch benchmarking, P-min regression gating, critical-path bundle-size gates
- **Competitive Programming:** [LeetCode (max rating 2109)](https://leetcode.com/u/aviralgupta752/)

## Education

### Indian Institute of Information Technology, Allahabad - B.Tech, Information Technology
Jul 2019 - Jul 2023 | CGPA 8.53

## Recognition

> "Operated like a one-man army across multiple initiatives, embracing AI technologies into practical offerings... central to shifting Test Infra from a blocker to an enabler of feature releases."
> - [Salil Gupta](https://www.linkedin.com/in/salil-gupta-33247a22/), Engineering Manager, Postman ([View quarterly reviews](https://aviralgupta752.github.io/Aviral-Resume/))
