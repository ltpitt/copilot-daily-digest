# What's New with GitHub Copilot

> Latest updates from the last 30 days

**Last Updated**: December 25, 2026

This page highlights significant Copilot updates from the past 30 days. Content older than 30 days moves to [CHANGELOG.md](CHANGELOG.md).

---

## ⚠️ Action Required

*Deprecations and breaking changes from the last 30 days. See [Deprecations & Breaking Changes](DEPRECATIONS.md) for the full list.*

- **Dec 18, 2026** - 🚫 **Deprecation** - [GitHub Copilot models deprecated on December 18, 2026](https://blog.github.com/changelog/2026-12-18-github-copilot-models-deprecated-on-december-18-2026/)
- **Nov 30, 2026** - 🚫 **Deprecation** - [Claude Opus 4 8 Fast Deprecated On November 30 2026](https://github.blog/changelog/2026-11-30-claude-opus-4-8-fast-deprecated-on-november-30-2026)
- **Nov 30, 2026** - 🚫 **Deprecation** - [Deprecating Redirect Uri Fragments For Oauth And Github Apps](https://github.blog/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps)

---

## This Week (Last 7 Days)

### [Automations cron trigger and more in Copilot for JetBrains](https://blog.github.com/changelog/2026-12-24-automations-cron-trigger-and-more-in-copilot-for-jetbrains/)
*Dec 24, 2026*

This update brings inline chat handoff, more scheduling options for automations, and new ways to start remote sessions in GitHub Copilot for JetBrains. It also adds MCP elicitation support and lets you exclude internal hosts from the custom HTTP proxy. Select Continue in Chat to move an active conversation from inline chat to Copilot Chat.

### [Secret scanning adds CrowdStrike and GoDaddy detectors](https://blog.github.com/changelog/2026-12-23-secret-scanning-adds-crowdstrike-and-godaddy-detectors/)
*Dec 23, 2026*

This update expands secret scanning's detection coverage:
New detectors: Secret scanning now alerts you when it detects CrowdStrike CIDs, CrowdStrike Falcon tokens, and GoDaddy personal access tokens in your repositories. Push protection by default: When push protection is enabled, it now blocks Buildkite, Cloudflare, Docker, Firebase, Flickr, GitLab, and Siemens secrets by default.

### [Secret scanning adds a detector for Confluent](https://blog.github.com/changelog/2026-12-22-secret-scanning-adds-a-detector-for-confluent/)
*Dec 22, 2026*

This update expands secret scanning's detection coverage:
New detector: Secret scanning now alerts you when it detects Confluent Cloud API secrets in your repositories. Push protection by default: Push protection now blocks commits that contain Confluent Cloud API secrets by default.

### [What if your data analytics agent can learn in between requests?](https://blog.github.com/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/)
*Dec 22, 2026*

Earlier this year, we built a Copilot-powered analytics agent to retrieve data and make it easy for teams to self-serve their own data and insights. A curated context layer helped the agent, which we call Qubot, answer questions about GitHub’s data warehouse more accurately and three times faster in our experiments. We cover this in depth in our first post about Qubot.

### [Public monitoring adds alerts for generic patterns](https://blog.github.com/changelog/2026-12-22-public-monitoring-adds-alerts-for-generic-patterns/)
*Dec 22, 2026*

In your enterprise’s "Public monitoring" view, you can now see alerts for secrets that aren’t tied to a specific provider, such as private keys and database connection strings. If you already use public monitoring, you may see more alerts even if there haven’t been any new leaks. These alerts can include secrets detected as far back as when you enabled public monitoring.

---

## Last 30 Days

### [Issue timeline preview on by default and draft issue status](https://blog.github.com/changelog/2026-12-21-issue-timeline-preview-on-by-default-and-draft-issue-status/)
*Dec 21, 2026*

The focused issue timeline public preview will be enabled by default on github.com across all plans, with the change rolling out to all users over the coming week. It loads more comments and key updates up front, makes mentions from other issues and pull requests easier to find, and keeps the full issue history available in the "Activity" panel.

### [Highlights from Git 2.98](https://blog.github.com/open-source/git/highlights-from-git-2-98/)
*Dec 21, 2026*

The open source Git project just released Git 2.98. The release includes 707 non-merge commits and credits 161 contributors. We last caught up with you when Git 2.56 was released.

### [Email notification fixes on github.com](https://blog.github.com/changelog/2026-12-21-email-notification-fixes-on-github-com/)
*Dec 21, 2026*

We’ve fixed several issues affecting notification emails on github.com, including updating email headers and the "Pull Request pushes" email setting. Restored recipient email headers: When you participate in a thread, your email address is again included in Cc: with your profile name when available. Notification emails also include the X-GitHub-Recipient-Address header again.

### [Code scanning webhook for completed SARIF uploads](https://blog.github.com/changelog/2026-12-21-new-webhook-event-for-sarif-processing-completion/)
*Dec 21, 2026*

You can now tell when GitHub code scanning has finished processing a SARIF upload without polling the API. The code_scanning_analysis webhook sends a completed event when processing ends, whether it succeeds or fails. Your integration can wait for this event instead of reacting to individual alerts before the upload finishes.

### [Claude Opus 5.6 and Claude Sonnet 5.6 in GitHub Copilot](https://blog.github.com/changelog/2026-12-21-claude-opus-5-6-and-claude-sonnet-5-6-in-github-copilot/)
*Dec 21, 2026*

Claude Opus 5.6 and Claude Sonnet 5.6, Anthropic's newest Opus and Sonnet models, are now generally available in GitHub Copilot. Claude Opus 5.6 requires data retention by default to operate Anthropic's safety classifiers. Zero data retention (ZDR) is available for eligible enterprise customers.

### [These are the Copilot skills GitHub employees use every day](https://blog.github.com/ai-and-ml/github-copilot/these-are-the-copilot-skills-github-employees-use-every-day/)
*Dec 21, 2026*

You change one sentence in a snippet that other documentation pages reuse. Your pull request shows one changed file. Which documentation pages do you review to see the snippet in context?

### [GPT-Ada is now in private preview for GitHub Copilot](https://blog.github.com/changelog/2026-12-21-gpt-ada-is-now-in-private-preview-for-github-copilot/)
*Dec 21, 2026*

OpenAI's GPT-Ada is now available in private preview for GitHub Copilot for a limited group of customers. GPT-Ada is built for complex, long-running coding work. When familiar approaches stall, it can challenge assumptions, explore alternatives, and coordinate multiple agents to trace subtle failures and compare fixes across large codebases.

### [Adding custom CodeQL queries to Code Scanning](https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/)
*Dec 18, 2026*

CodeQL is a static code analysis tool that finds vulnerabilities in code and is built into GitHub’s Code Scanning. In most cases, the default setting is sufficient, but for others, for example, when you would like to catch bug classes specific to your codebase, it could be beneficial to set up custom CodeQL queries.

### [GitHub Copilot models deprecated on December 18, 2026](https://blog.github.com/changelog/2026-12-18-github-copilot-models-deprecated-on-december-18-2026/)
*Dec 18, 2026*

As of today, December 18, 2026, we have deprecated the following models across all GitHub Copilot experiences (including Copilot Chat, inline edits, ask and agent modes, and code completions). These deprecations were announced on November 13, 2026 and November 17, 2026, and Kimi K3's date was later moved to December 18.

### [How GitHub Copilot Fusion picks a model, and other questions from GitHub Copilot Day](https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/)
*Dec 17, 2026*

GitHub Copilot Day streamed live on December 15, 2026 to discuss the latest and greatest from the people building it and the developers putting it to work. If you missed the event, here’s what we covered:
GitHub Copilot Fusion picks the model, or combination of models, for each task at the effort level you choose.

---

## Older Updates

See [CHANGELOG.md](CHANGELOG.md) for the full historical timeline.

---

_All dates are complete and sorted newest first. For a full list of updates, see [CHANGELOG.md](CHANGELOG.md)._
