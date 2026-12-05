---
sidebar_position: 4
title: Contribution Rewards Policy
---

# Contribution Rewards Policy

Atto may reward useful work that improves the public ecosystem. For normal contributions, the path is a pull request: open a PR, work through review, receive a reward-tier label when the work is accepted for reward, and get it merged.

Bug reports, feature requests, issue comments, Discord messages, and suggestions are appreciated, but they do not qualify for rewards by themselves. If a bug report turns into an accepted fix PR, the PR may qualify.

:::info
This page is the policy reference. If you want the shorter overview, start with the [contribution rewards page](/contributions).
:::

## What Qualifies

Contribution rewards are normally considered during review for PRs that make Atto better:

- Code changes and feature work
- Bug fixes submitted as pull requests
- Tests, tooling, CI, examples, and developer-experience improvements
- Documentation, tutorials, and integration guides
- Wallet, UI, or UX improvements
- Useful ecosystem work connected to Atto repositories

Opening a PR does not guarantee a merge or a reward. Maintainers may decide that a contribution is not a good fit, needs a different approach, or is outside the current project priorities. If the PR is accepted for reward, maintainers assign the reward tier before merge by adding the matching tier label.

For larger work, it is usually better to check in first through an issue, discussion, or draft PR. That avoids spending a lot of time on a direction the project may not accept.

## What Does Not Qualify

These do not qualify by themselves:

- Ordinary bug reports
- Feature requests or product suggestions
- Issue comments, Discord messages, or informal feedback
- Duplicate work
- Abandoned or unmerged PRs
- Generated, low-effort, or noisy changes
- Public disclosure of security vulnerabilities before private review

## Security Exception

Critical vulnerabilities are the only report-only exception. Do not open a public pull request or public issue for security vulnerabilities.

To qualify for the critical vulnerability tier, report the issue privately through [GitHub Security Advisories](https://github.com/attocash/node/security), wait for the team to acknowledge it, and do not share details publicly until the issue is addressed.

## Reward Tiers

| Tier | Reward | Typical Work |
| --- | ---: | --- |
| Critical vulnerability | 1,500,000 ATTO | Private report of an urgent security issue that could threaten users, funds, or core network safety. |
| Epic PR | 1,500,000 ATTO | Large accepted project with broad impact across one or more repositories. |
| Major PR | 400,000 ATTO | Meaningful accepted feature, integration, refactor, documentation project, or fix. |
| Minor PR | 100,000 ATTO | Smaller accepted improvement, bug fix, documentation update, test, or tool change. |
| Tweak PR | 20,000 ATTO | Small accepted cleanup, copy fix, UI polish, optimization, or maintenance change. |

## How Rewards Are Assigned

Maintainers review the PR before it is merged. If the contribution qualifies, they add a tier label to the PR before merge. That label is the reward decision.

After the labeled PR is merged, the reward bot sends ATTO to the address it confirmed on the PR.

The tier can depend on impact, difficulty, completeness, review effort, and how useful the change is to the project.

Reward amounts are guidelines and may change over time. If reward amounts change, maintainers will consider the date when the tier label was assigned or the private security report was acknowledged.

## How To Contribute

1. Pick work that improves Atto for users, developers, or operators.
2. For larger work, check in first with an issue, discussion, or draft PR.
3. Open a pull request in the relevant [Atto repository](https://github.com/attocash).
4. Explain what changed and why it matters.
5. Respond to maintainer review.
6. If the PR qualifies, maintainers add the reward-tier label before merge.
7. If the reward bot asks for an address, add your public `atto://…` receiving address to the **PR description**, even if the PR has already merged. Check the address in the bot's follow-up comment.
8. When the bot says the reward was sent, use the Send block hash from that comment to [verify your reward](#verify-your-reward).

For security vulnerabilities, skip the public PR and use the private security flow instead.

## Verify your reward

1. Paste the Send block hash into the [Atto explorer](/explorer). Check **Receiver** against your public receiving address and **Amount** against the expected reward.
2. Follow **Receiver** to the receiving account. In **Transaction history**, open a candidate **Open** block (if this reward opened the account) or **Receive** block (if the account already existed).
3. Expand **More details** and check that **Send transaction** matches the full Send block hash from the bot. Rewards with the same amount and sender can have different Send hashes.

If you can see the Send but haven't found a matching Open or Receive, the reward was sent but you haven't verified the credit. Web Wallet receives automatically; receiving steps vary across wallets and integrations. The explorer check itself doesn't require a wallet or CLI.
