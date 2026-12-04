# What's New with GitHub Copilot

> Latest updates from the last 30 days

**Last Updated**: December 04, 2026

This page highlights significant Copilot updates from the past 30 days. Content older than 30 days moves to [CHANGELOG.md](CHANGELOG.md).

---

## ⚠️ Action Required

*Deprecations and breaking changes from the last 30 days. See [Deprecations & Breaking Changes](DEPRECATIONS.md) for the full list.*

- **Nov 30, 2026** - 🚫 **Deprecation** - [Deprecating redirect URI fragments for OAuth and GitHub Apps](https://github.blog/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps)
- **Nov 30, 2026** - 🚫 **Deprecation** - [Claude Opus 4.8 (fast) deprecated on November 30, 2026](https://github.blog/changelog/2026-11-30-claude-opus-4-8-fast-deprecated-on-november-30-2026)
- **Nov 12, 2026** - 🗑️ **Retirement/Removal** - [Actions for ARM32 Linux & Windows retirement](https://github.blog/changelog/2026-11-12-actions-for-arm32-linux-windows-retirement)

---

## This Week (Last 7 Days)

### [Focused issue timeline in public preview](https://blog.github.com/changelog/2026-12-03-focused-issue-timeline-in-public-preview/)
*Dec 3, 2026*

Catching up on an issue shouldn’t mean scrolling through events or repeatedly selecting Load more to follow the conversation. We’re introducing a focused issue timeline as an opt-in public preview. It shows more comments and key updates up front, makes mentions from other issues and pull requests easier to find, and keeps the full issue history available in the Activity panel.

### [Pull request Overview updates for comments and reviews](https://blog.github.com/changelog/2026-12-03-pull-request-overview-page-improvements-nov-16-30-public-preview/)
*Dec 3, 2026*

You can now update branches, manage the merge queue, and scan comments and reviews more easily on the pull request Overview page. Update an out-of-date branch from the pull request header. Click the Queued badge at the top left, then select Remove from queue.

### [SHA-256 Git repositories are now in public preview](https://blog.github.com/changelog/2026-12-03-sha-256-git-repositories-are-now-in-public-preview/)
*Dec 3, 2026*

Support for Git repositories that use SHA-256 is now available in public preview on github.com and GitHub Enterprise Cloud with data residency, giving you a more secure alternative to SHA-1 for new repositories. Git has traditionally used the SHA-1 hash algorithm to identify objects.

### [Connect Azure DevOps, Trello, Cypress, and more to Copilot](https://blog.github.com/changelog/2026-12-03-connect-azure-devops-trello-cypress-and-more-to-copilot/)
*Dec 3, 2026*

You can now connect 17 more services to GitHub Copilot using connectors, which are GitHub-verified MCP servers. The new connectors are available in public preview and join more than 30 services you can already connect, like Slack, Figma, and Sentry. To see the full list, open Customize in the Copilot app or browse the Copilot customization page.

### [Copilot code review: Dependency vulnerability and license compliance scans](https://blog.github.com/changelog/2026-12-03-copilot-code-review-dependency-scans/)
*Dec 3, 2026*

Copilot code review can now flag a risky dependency in the pull request that adds it, so you can fix it before you merge. Both scans are in public preview and subject to change. They're available to Copilot Pro, Pro+, Max, Business, and Enterprise plans, and add to the AI credits a review uses.

---

## Last 30 Days

### [GitHub Copilot server-to-server authentication is now generally available](https://blog.github.com/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/)
*Dec 3, 2026*

Server-to-server authentication for GitHub Copilot is now generally available. Introduced in public preview in October, this capability lets services and agents built with the Copilot SDK use short-lived GitHub App installation tokens to make requests on behalf of an organization without relying on a signed-in user’s credentials.

### [Billing usage report API limited to the past 24 months](https://blog.github.com/changelog/2026-12-02-billing-usage-report-api-limited-to-the-past-24-months/)
*Dec 2, 2026*

Starting January 1, 2027, the Get billing usage report REST API endpoints return only data from the past 24 months. This matches the retention of the other billing usage report endpoints, such as the AI credit and premium request usage reports. This affects users and organizations on all plans, and enterprises on GitHub Enterprise Cloud, including those with data residency.

### [pull_request_target enforcement begins December 2](https://blog.github.com/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/)
*Dec 2, 2026*

Starting Wednesday, December 2, 2026, GitHub Actions will block pull_request_target workflows by default in affected public repositories unless an applicable GitHub Actions event policy explicitly allows them. This is a reminder of the change we announced on November 2. The enforcement date hasn't changed.

### [How do you build securely when AI is writing more of the code?](https://blog.github.com/security/application-security/how-do-you-build-securely-when-ai-is-writing-more-of-the-code/)
*Dec 2, 2026*

GitHub outlines how to combine code scanning, Copilot code review, and broader security analysis to assess AI-authored changes. The article follows a change from the agent session through its pull request and the wider codebase, showing how to investigate findings and apply fixes.

### [Usage reports now include a user ID column](https://blog.github.com/changelog/2026-12-02-usage-reports-now-include-a-user-id-column/)
*Dec 2, 2026*

The new `user_id` field helps teams identify usage from deleted accounts, follow users after username changes, and match report rows with audit-log events. It appears in detailed usage, AI usage, and premium request reports, shifting every column after `username` one position to the right. Update scripts to read fields by header instead of fixed column positions.

### [Per-model token breakdown in the AI usage REST API](https://blog.github.com/changelog/2026-12-02-per-model-token-breakdown-in-the-ai-usage-rest-api/)
*Dec 2, 2026*

The enterprise, organization, and user AI-credit usage endpoints now return per-model input, output, image, and cache token counts. The fields use the same definitions as the AI usage report and respect existing filters, making it easier to build token-level usage dashboards without downloading a report.

### [Private vulnerability reporting is reshaping open source security on GitHub](https://blog.github.com/security/vulnerability-research/private-vulnerability-reporting-is-reshaping-open-source-security-on-github/)
*Nov 30, 2026*

This year, security researchers submitted over 85,000 private vulnerability reports on GitHub, more than eight times the total for all of 2025. Maintainers completed more triage decisions than in any previous full year, but report volume grew even faster, increasing the number and share of reports waiting for triage.

### [More agents, fewer blind spots: Inside GitHub Copilot code review](https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)
*Nov 30, 2026*

Agents are writing more of our code every day, and every pull request still needs a review before it merges. Human reviewers can’t read every line of that growing volume, so teams are using AI to help. An AI reviewer has to clear a hard bar, though.

### [Automation And More In Github Copilot For Jetbrains](https://github.blog/changelog/2026-11-30-automation-and-more-in-github-copilot-for-jetbrains)
*Nov 30, 2026*

This update brings automation, more model options, and expanded change review to GitHub Copilot for JetBrains. It also makes settings easier to navigate and chat sessions more reliable. You can now create automated tasks in Copilot for JetBrains and run them on a regular schedule.

### [Claude Opus 4 8 Fast Deprecated On November 30 2026](https://github.blog/changelog/2026-11-30-claude-opus-4-8-fast-deprecated-on-november-30-2026)
*Nov 30, 2026*

GitHub deprecated Claude Opus 4.8 (fast) across Copilot Chat, inline edits, ask and agent modes, and code completions on November 30, 2026. The change follows Anthropic's decision to end access to the model. Claude Opus 4.8 (fast) is no longer available in the Copilot model picker.

---

## Older Updates

See [CHANGELOG.md](CHANGELOG.md) for the full historical timeline.

---

_All dates are complete and sorted newest first. For a full list of updates, see [CHANGELOG.md](CHANGELOG.md)._
