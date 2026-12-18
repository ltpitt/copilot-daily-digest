# What's New with GitHub Copilot

> Latest updates from the last 30 days

**Last Updated**: December 18, 2026

This page highlights significant Copilot updates from the past 30 days. Content older than 30 days moves to [CHANGELOG.md](CHANGELOG.md).

---

## ⚠️ Action Required

*Deprecations and breaking changes from the last 30 days. See [Deprecations & Breaking Changes](DEPRECATIONS.md) for the full list.*

- **Nov 30, 2026** - 🚫 **Deprecation** - [Claude Opus 4 8 Fast Deprecated On November 30 2026](https://github.blog/changelog/2026-11-30-claude-opus-4-8-fast-deprecated-on-november-30-2026)
- **Nov 30, 2026** - 🚫 **Deprecation** - [Deprecating Redirect Uri Fragments For Oauth And Github Apps](https://github.blog/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps)

---

## This Week (Last 7 Days)

### [GitHub Copilot app versions now available in the usage metrics API](https://blog.github.com/changelog/2026-12-17-copilot-app-versions-now-available-in-the-usage-metrics-api-ga/)
*Dec 17, 2026*

You can now see the latest Copilot app version recorded for each user in per-user Copilot usage metrics reports. Use it to track app rollouts, find users on older versions, and check versions when troubleshooting. Scope: Enterprise and organization per-user 1-day reports, as well as the daily records in 28-day per-user reports.

### [List GitHub Code Quality findings with the GitHub MCP server](https://blog.github.com/changelog/2026-12-17-list-github-code-quality-findings-with-the-github-mcp-server/)
*Dec 17, 2026*

The GitHub MCP server now includes a list_code_quality_findings tool, so your AI agents can find and triage GitHub Code Quality findings in a repository without you looking up finding numbers first. With the new tool, agents can:
List a repository's open or dismissed code quality findings. Sort findings from newest or oldest and page through the results.

### [Customize GitHub Copilot in the cloud with dotfiles](https://blog.github.com/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/)
*Dec 17, 2026*

You can now bring your personal skills, custom agents, and custom instructions into Copilot in the cloud by pushing them to your dotfiles repository. Your customizations follow you across cloud sessions, no matter which client you use to start them, including github.com and GitHub Mobile. Previously, customizations saved in your ~/.copilot directory were only available locally.

### [GitHub Code Quality checks billing before you enable it](https://blog.github.com/changelog/2026-12-17-billing-prerequisites-for-enabling-code-quality-ga/)
*Dec 17, 2026*

On GitHub Team and GitHub Enterprise Cloud, you now need billing set up for your organization or enterprise to enable GitHub Code Quality on private or internal repositories. This check leaves existing settings unchanged. On GitHub Free, Code Quality now skips CodeQL scans on private or internal repositories.

### [Secret risk assessments now show enterprise public leaks](https://blog.github.com/changelog/2026-12-17-secret-risk-assessments-show-enterprise-public-leaks/)
*Dec 17, 2026*

You can now see how many secrets GitHub public monitoring has attributed to your enterprise in a secret risk assessment, even if your enterprise doesn't have GitHub Secret Protection. This feature is generally available to GitHub Enterprise Cloud customers, helping you understand your exposure and decide what to do next.

---

## Last 30 Days

### [Rerun checks and manage reviews from pull request Overview](https://blog.github.com/changelog/2026-12-17-pull-request-overview-page-improvements-public-preview/)
*Dec 17, 2026*

You can now rerun failed checks and manage reviews more easily from the new pull request Overview page. You can now retry a failed GitHub Actions check without opening its details page. On Overview, expand Checks, open the menu next to the failed check, and select Re-run job.

### [Corrected VS Code agent counts in Copilot usage metrics](https://blog.github.com/changelog/2026-12-17-corrected-vs-code-agent-counts-in-copilot-usage-metrics/)
*Dec 17, 2026*

We fixed a bug in Copilot usage metrics that counted Copilot agent activity in Visual Studio Code twice. Your developers' actual Copilot usage hasn't changed. Before the fix, each VS Code agent edit was counted twice: once under the agent_edit feature and again under chat_panel_agent_mode.

### [How GitHub Copilot Fusion picks a model, and other questions from GitHub Copilot Day](https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/)
*Dec 17, 2026*

GitHub Copilot Day streamed live on December 15, 2026 to discuss the latest and greatest from the people building it and the developers putting it to work. If you missed the event, here’s what we covered:
GitHub Copilot Fusion picks the model, or combination of models, for each task at the effort level you choose.

### [GitHub Copilot is now generally available in Xcode](https://blog.github.com/changelog/2026-12-16-github-copilot-in-xcode-now-in-stable-ga/)
*Dec 16, 2026*

With Xcode 27.3, you can use GitHub Copilot directly in Xcode's built-in coding assistant without installing a beta version of Xcode. This integration brings Copilot's agentic coding capabilities into your native Xcode workflow, helping you write code, explore your codebase, and make changes across files. The existing GitHub Copilot for Xcode extension remains available as a separate option.

### [How to use evals to make GitHub Copilot more effective](https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/)
*Dec 16, 2026*

You use skills to get GitHub Copilot to handle your recurring tasks. But how do you know a skill actually gets every part of the job right, with different inputs and different models? It runs your task and compares the results to what you expect.

### [Enterprise teams now support up to 15,000 members](https://blog.github.com/changelog/2026-12-16-enterprise-teams-now-support-up-to-15000-members/)
*Dec 16, 2026*

You can now manage access and assign GitHub Copilot seats to larger groups without splitting them across multiple enterprise teams. On GitHub Enterprise Cloud, the default limit has tripled from 5,000 to 15,000 members for all enterprise teams, with no special exception needed. You can still assign each team to up to 1,000 organizations.

### [GitHub CLI: Expiring tokens by default for new sign-ins](https://blog.github.com/changelog/2026-12-16-github-cli-expiring-tokens-by-default-for-new-logins-ga/)
*Dec 16, 2026*

Starting with GitHub CLI 2.108, when you sign in with gh auth login through the OAuth device flow in your browser, GitHub CLI will request short-lived OAuth access tokens by default. Since October, you've been able to opt in to expiring tokens. GitHub CLI automatically refreshes them when needed, so you can stay signed in while limiting how long a leaked access token can be used.

### [How GitHub Copilot Fusion can save energy on coding agent tasks](https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/)
*Dec 15, 2026*

In a new analysis with Microsoft's AI for Good Lab, Copilot Fusion used an estimated 41% less energy per attempt than the runner-up on Terminal-Bench 4.1. Here's what we found and how we measured it. Instead of picking the same model for every task in a long coding session, Copilot Fusion decides and orchestrates which models to call and when. Sometimes one model can handle the whole task.

### [GitHub availability report: November 2026](https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/)
*Dec 10, 2026*

We continue to share monthly updates on the work behind GitHub's availability and reliability. The short version of November: Now, github.com runs mostly on independently scalable Azure capacity and has started serving traffic from a second Azure region. Incidents in mid-November and early December showed that we still have to find and remove the new limits that come with new infrastructure.

### [Update on the May 2026 GitHub security incident](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)
*Dec 10, 2026*

GitHub is publishing this update of a previously reported May 2026 data exfiltration incident to provide customers and the broader community with a clear account of what happened, what we learned, and the actions we have taken to protect our systems from similar threats. Our goal is to be factual and transparent about the incident while avoiding speculation beyond the evidence available to us.

---

## Older Updates

See [CHANGELOG.md](CHANGELOG.md) for the full historical timeline.

---

_All dates are complete and sorted newest first. For a full list of updates, see [CHANGELOG.md](CHANGELOG.md)._
