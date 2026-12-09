---
id: project-votes
title: Project Votes
description: "How FINOS projects run and record votes: choosing LFX Self Serve Votes or GitHub issues, voting guidelines, voting group setup, and keeping a public record of every result."
---

FINOS governance requires some project decisions to be made by vote, for example accepting new maintainers or approving releases. Follow the voting procedure in your project's governance for who has a binding vote, quorum, and the winning threshold. This page covers the tools FINOS supports and how to keep the result public.

Projects can run a vote in [LFX Self Serve](#vote-in-lfx-self-serve) or in a [GitHub issue](#vote-in-a-github-issue). Whichever you use, follow the [voting guidelines](#voting-guidelines) and [record the result in a public GitHub issue](#record-the-result).

## Choose where to vote

The main difference is who can see how each person voted.

| | LFX Votes | GitHub issue |
|:---|:---|:---|
| **Who can vote** | Members of the voting group, signed in with an LF ID | Anyone with a GitHub account can react; binding votes are the people listed in the issue |
| **Who sees how each person voted** | Only people who manage the vote | Anyone |
| **Who sees the results** | Invited voters, after the vote closes, and people who manage the vote | Anyone |
| **Recommended for** | Votes about people, such as maintainer nominations and removals, and elections | Technical and release decisions, where an open record of each vote is useful |

LFX votes are not secret ballots: people who manage the vote can see each person's choice. If your project's governance requires a secret ballot, email [help@finos.org](mailto:help@finos.org) before you start the vote.

## Voting guidelines

These guidelines apply to votes held outside a meeting. A vote held during a meeting follows your project's governance and is recorded in the [meeting minutes](/docs/governance/meeting-procedures#keep-minutes).

* A vote **should** stay open for at least 14 days, unless your project's governance sets a different period. In LFX, set the **Close Date** when you create the vote; the LFX default is 7 days.
* When the vote opens, announce it on the project's public channels, such as its mailing list, with a link to the vote and the date it closes.
* Before the vote closes, remind eligible voters who have not voted yet. In LFX, use **Send reminder**.
* Do not close a vote early unless every eligible voter has voted.
* Do not change the question or the options after the vote opens. If they need to change, cancel the vote and start a new one.
* Allow abstentions.

## Vote in LFX Self Serve

[LFX Votes](https://app.lfx.dev/docs/votes) sends ballots and reminders and counts the results. How to use the product is in the LFX documentation linked below; this section covers FINOS access and setup.

### Access

You need **Manage** access to your project in LFX to create votes. See [Get LFX access](/docs/finos-maintainers-cheatsheet#get-lfx-access).

### Set up a voting group

Every LFX vote belongs to a group, and only members of that group can vote. Create a group for the people who have a binding vote, usually the project maintainers, by following [Create a group](https://app.lfx.dev/docs/committees/create-committee). In the **Settings** step, use these settings:

| Setting | FINOS value |
|:---|:---|
| **How Can People Join the Group?** | Closed — admin adds members |
| **Enable Voting** | On |
| **Enable Audit** | On |
| **Make Group Public** | On |

Keep the group's members in line with your project's `MAINTAINERS.md`, or with whoever your project's governance gives a binding vote.

### Create the vote

When you [create a vote](https://app.lfx.dev/docs/votes/create-vote):

* Choose your voting group, and set **Eligible Participants** to match who has a binding vote.
* Choose the vote type, quorum, and winning threshold that your project's governance requires.
* Set **Close Date** to at least 14 days after the vote opens. See [Voting guidelines](#voting-guidelines).
* Set **Allow Abstain** to **Yes**, so that abstentions are counted.

### LFX Votes documentation

Use these LFX guides for the product itself:

* [Votes overview](https://app.lfx.dev/docs/votes)
* [Create a vote](https://app.lfx.dev/docs/votes/create-vote)
* [Manage votes](https://app.lfx.dev/docs/votes/manage-votes), including reminders and closing a vote
* [Present, extend, clone, and send a summary](https://app.lfx.dev/docs/votes/present-extend-clone)
* [Vote results](https://app.lfx.dev/docs/votes/vote-results)
* [Votes FAQ](https://app.lfx.dev/docs/votes/faq)
* [Create a group](https://app.lfx.dev/docs/committees/create-committee)

## Vote in a GitHub issue

A project that runs votes in GitHub needs a repository with a `vote` issue label.

1. The person calling the vote opens a GitHub issue with:
   * a `[VOTE]` prefix in the title, and a description of what is being decided
   * the `vote` label
   * the list of people with a binding vote, typically the project maintainers
2. While the vote is open, people vote by reacting to the issue. People without a GitHub account can vote by replying on the project's public mailing list.
3. When the vote closes, the person who called it counts the votes and posts the result, as described below.

![Vote reactions on a GitHub issue](/img/collab/vote-reactions.png)

## Record the result

LFX vote results can be seen only by signed-in people who were invited to vote, and how each person voted can be seen only by people who manage the vote. So a GitHub issue is the public record for every vote. When a vote closes, post a comment on the `[VOTE]` issue, or on the meeting issue if the vote was held in a meeting, with:

* binding votes in favor, against, and abstaining
* total votes, with links to any votes cast by email
* the result
* for an LFX vote, a link to the vote in LFX

For an LFX vote, post the totals only. Do not list how each person voted.

For a maintainer change, also link the result from the `MAINTAINERS.md` pull request. See [MAINTAINERS.md file](/docs/finos-maintainers-cheatsheet#maintainersmd-file).

## Questions

For access or questions about this page, email [help@finos.org](mailto:help@finos.org).
