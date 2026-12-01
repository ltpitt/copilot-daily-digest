# What's New with GitHub Copilot

> Latest updates from the last 30 days

**Last Updated**: December 01, 2026

This page highlights significant Copilot updates from the past 30 days. Content older than 30 days moves to [CHANGELOG.md](CHANGELOG.md).

---

## ⚠️ Action Required

*Deprecations and breaking changes from the last 30 days. See [Deprecations & Breaking Changes](DEPRECATIONS.md) for the full list.*

- **Nov 30, 2026** - 🚫 **Deprecation** - [Deprecating redirect URI fragments for OAuth and GitHub Apps](https://github.blog/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps)
- **Nov 30, 2026** - 🚫 **Deprecation** - [Claude Opus 4.8 (fast) deprecated on November 30, 2026](https://github.blog/changelog/2026-11-30-claude-opus-4-8-fast-deprecated-on-november-30-2026)
- **Nov 12, 2026** - 🗑️ **Retirement/Removal** - [Actions For Arm32 Linux Windows Retirement](https://github.blog/changelog/2026-11-12-actions-for-arm32-linux-windows-retirement)

---

## This Week (Last 7 Days)

### [Automation and more in GitHub Copilot for JetBrains](https://github.blog/changelog/2026-11-30-automation-and-more-in-github-copilot-for-jetbrains)
*Nov 30, 2026*

This update brings automation, more model options, and expanded change review to GitHub Copilot for JetBrains. It also makes settings easier to navigate and chat sessions more reliable. In Copilot for JetBrains, you can now create automated tasks and run them on a regular schedule.

### [Deprecating redirect URI fragments for OAuth and GitHub Apps](https://github.blog/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps)
*Nov 30, 2026*

Starting February 1, 2027, GitHub will reject OAuth authorization requests that use a redirect URI containing a URL fragment. If your app's callback URL includes a fragment, remove it now to avoid disruption.

### [npm batch approval releases for staged packages](https://github.blog/changelog/2026-11-30-npm-batch-approval-releases-for-staged-packages)
*Nov 30, 2026*

Instead of approving each version separately, a multi-package monorepo release now requires just one approval, bound to the exact set of packages and versions shown at the time of approval. Previously, staged publishing issued a 2FA challenge per release, so releasing many packages at once meant one challenge per package and version.

### [More agents, fewer blind spots: Inside GitHub Copilot code review](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)
*Nov 30, 2026*

Agents are writing more of our code every day, and every pull request still needs a review before it merges. Human reviewers can't read every line of that growing volume, so teams are using AI to help. An AI reviewer has to clear a hard bar, though.

### [GitHub Code Quality enablement and disablement fixes](https://github.blog/changelog/2026-11-30-github-code-quality-enablement-and-disablement-fixes)
*Nov 30, 2026*

We've fixed bugs that prevented your organization-level GitHub Code Quality settings from consistently taking effect across repositories. These bugs could leave Code Quality running and incurring charges after you turned it off or prevent it from running where you turned it on.

---

## Last 30 Days

### [Claude Opus 4.8 (fast) deprecated on November 30, 2026](https://github.blog/changelog/2026-11-30-claude-opus-4-8-fast-deprecated-on-november-30-2026)
*Nov 30, 2026*

As of today, November 30, 2026, we have deprecated Claude Opus 4.8 (fast) across all GitHub Copilot experiences (including Copilot Chat, inline edits, ask and agent modes, and code completions). This change follows Anthropic's decision to end access to the model. Claude Opus 4.8 (fast) is no longer available in the Copilot model picker.

### ["AI code has a smell to it": Char Stiles on LLMs and creative coding](https://www.youtube.com/shorts/gOMIygEIXOw)
*Nov 30, 2026*

Why does computational artist Char Stiles keep AI away from the code behind her live music and visuals? In this clip from The GitHub Podcast, Char explains why large language models act as "averager...

### [Security in 60 Seconds: AI and Your Dependencies](https://www.youtube.com/shorts/3shsewMwDV0)
*Nov 28, 2026*

AI helps you build fast, but it doesn't just write code. It also picks packages, and every package joins your supply chain.

### [Is AI creating a cybersecurity crisis or giving defenders the edge?](https://www.youtube.com/watch?v=wfc5iETZFnQ)
*Nov 26, 2026*

More code. More vulnerabilities. Faster exploits. Is AI creating a cybersecurity crisis, or giving defenders the advantage?

### [How to choose the next safe step in application modernization](https://github.blog/ai-and-ml/github-copilot/how-to-choose-the-next-safe-step-in-application-modernization/)
*Nov 25, 2026*

A request to modernize an application often starts with a technology question: Which framework should replace the old one? Before you choose, find out what still works. Then collect evidence that can act as a regression net for that behavior and show where modernization is necessary.

### [Copilot code review billing will default to the organization](https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization)
*Nov 25, 2026*

If you haven't chosen how to bill Copilot code review for members with a Copilot license, those reviews will be billed to your organization starting December 30, 2026. To keep billing unchanged, select Member before then. This change applies to organizations and enterprises with Copilot Business or Copilot Enterprise.

### [From algoraves to quantum computing: creative coding with Char Stiles | S02E08 | The GitHub Podcast](https://www.youtube.com/watch?v=L9YOFAglB04)
*Nov 25, 2026*

In this episode of The GitHub Podcast Season 2, Cassidy Williams and GPS are joined by Char Stiles, a computational artist, software developer, and educator who performs live-coded music and visuals...

### [More predictable notifications on GitHub.com](https://github.blog/changelog/2026-11-24-more-predictable-notifications-on-github-com)
*Nov 24, 2026*

Starting December 1, 2026, we're migrating notifications on GitHub.com over the course of a week to make subscriptions more predictable, correct unexpected behavior, and support the growing scale of activity. During the rollout, notifications may behave differently for different users. No action is required, but the changes below may affect how you manage and filter notifications.

### [Code coverage uploads now flag invalid report formats](https://github.blog/changelog/2026-11-23-code-coverage-uploads-now-flag-invalid-report-formats)
*Nov 23, 2026*

The GitHub Code Quality upload-code-coverage action now checks that your coverage report is in Cobertura XML format. If it isn't in a supported format, the upload step fails and the Actions log shows this error:
 This file is not a Cobertura XML report. Previously, these uploads appeared to succeed, but no coverage showed up on your pull requests.

### [Issue statuses and repository boards are in public preview](https://github.blog/changelog/2026-11-23-issue-statuses-and-repository-boards-are-in-public-preview)
*Nov 23, 2026*

Open or closed doesn't always tell you where an issue stands. You can now use more specific statuses to give your team and agents shared context about what's in flight and what to work on next, then visualize your progress with repository boards. Track progress directly on an issue.

---

## Older Updates

See [CHANGELOG.md](CHANGELOG.md) for the full historical timeline.

---

_All dates are complete and sorted newest first. For a full list of updates, see [CHANGELOG.md](CHANGELOG.md)._
