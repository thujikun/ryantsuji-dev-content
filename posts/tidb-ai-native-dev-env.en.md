---
title: "Verification Is the Bottleneck: Why Our AI-Native Dev Environments Run on TiDB Branches"
publishedAt: "2026-12-25T08:30:00+09:00"
updatedAt: "2026-12-25T08:30:00+09:00"
slug: "tidb-ai-native-dev-env"
summary: "The faster AI writes code, the more verification becomes the bottleneck. A customer-facing service needs production-like environments to verify in, one per feature. So we wanted a database that waits for free while idle (within the free tier) and clones production's shape as many times as we need. Every pull request gets its own database, branched from a daily-anonymized copy of production and ready in a median of 29 seconds. Here is how we keep customer PII out of the development side, and what is still unfinished."
emoji: "🧪"
tags:
  - "tidb"
  - "ai"
  - "database"
  - "devops"
lang: "en"
syndication:
  devto:
    id: 5350420
    slug: "verification-is-the-bottleneck-why-our-ai-native-dev-environments-run-on-tidb-branches-3fab-temp-slug-7132948"
    contentHash: "00fa075f8f15f0b0"
    publishAt: "2026-12-25T08:30:00+09:00"
cover: /images/posts/tidb-ai-native-dev-env.en.cover.png
---

Hi, I'm [Ryan](https://x.com/ryantsuji), CTO at airCloset.

This is day 25 of the [TiDB Advent Calendar 2026](https://qiita.com/advent-calendar/2026/tidb).

When I wrote about [the harness behind our internal AI platform](/posts/ai-harness-intro), I admitted that the same approach would not carry over to a consumer product as-is, and promised to write about that separately. [The post on non-engineers shipping PRs](/posts/cortex-non-engineer-prs) deferred the consumer side too. This post covers one part of it.

We are rebuilding one of our existing customer-facing e-commerce services on an AI-native development setup. This post is about the database underneath it, and why it is TiDB.

TiDB is best known as a distributed database that scales writes horizontally, and I suspect that is why most teams adopt it: writes can keep growing without the application having to own the sharding. That matters to us too, of course.

But it is not the main reason we chose it. What decided it was not how far the database can grow in production, but how cheaply and quickly it lets us handle the environments we spin up and throw away during development.

The short version: **the faster AI writes code, the more verification becomes the bottleneck.** Verification needs production-like environments, and one or two of them is nowhere near enough. So we wanted two things from the database:

- It waits for free while idle (as long as it stays within the free tier).
- It clones production's shape quickly, as many times as we need.

Keeping customer PII out of those clones is handled by combining the database's branches with our own anonymization.

Where we are today:

- Opening a pull request stands up a preview environment with its own database. In our setup, the database branch is ready in a median of 29 seconds.
- For the development side (staging, previews and local machines), the only thing that reads the production database is one anonymization job every morning. Every development-side database is a branch of that anonymized copy.
- Local development and the test suites are kept on the same TiDB version as production.

## AI speeds up writing, and verification piles up

AI will keep making implementation faster. What that leaves as the bottleneck, I think, is verifying what was implemented.

Verification gets faster with AI too. In our workflow, AI reviews every pull request first and a human merges it. But for a customer-facing service, tests and review alone don't guarantee quality. Some problems only show up when you click through the real screens against data that looks like production.

**If you can't verify in a production-like environment, you can't vouch for quality in a customer-facing service.** That was the starting point.

## One or two staging environments won't cut it

The next problem is how many of those environments you have.

If code ships faster but there are only one or two places to verify it, a queue forms in front of them. Writing got faster; delivery didn't.

So the goal became: **every feature gets its own environment, stood up fast, where both tests and automated end-to-end checks can run.** In other words, one environment per pull request.

That changes what you want from a database. Running one big environment fast matters less than standing up many small ones cheaply and quickly.

## Then it comes down to cost and speed

"If you want MySQL-compatible and serverless, why not just use Aurora Serverless?" That's where we started too.

With one environment per pull request, most of them sit unused most of the time: while waiting for review, overnight, over the weekend. What matters is **what an idle environment costs** and **how long you wait when you start using it again.**

Set Aurora Serverless to a minimum of 0 ACUs and it auto-pauses, and while paused the instance charge is zero. You still pay for storage and the other cluster-level charges, though. According to [the AWS documentation](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html), resuming typically takes about 15 seconds, and 30 seconds or more if the instance was paused for over 24 hours. Aurora does have copy-on-write [cloning](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html), but each clone is a new cluster that needs an instance attached before you can use it. Separately, building test data for each feature branch would, by our estimate, take tens of minutes every time.

TiDB Cloud Starter (formerly TiDB Cloud Serverless) is [a fully managed, multi-tenant offering](https://docs.pingcap.com/tidbcloud/architecture-concepts/). You pay for what you use, and compute [scales down to zero when idle](https://www.pingcap.com/tidb-cloud-starter/). Storage and requests come with a [free tier](https://docs.pingcap.com/tidbcloud/select-cluster-tier/), and within it the bill is zero. Because it runs on a shared multi-tenant foundation, **there is no cold start at all.** And it has [branching](https://docs.pingcap.com/tidbcloud/branch-overview/): you can cut a copy-on-write branch off an existing database, which gives each feature what is effectively its own database, quickly.

| | Aurora Serverless | TiDB Cloud Starter |
|---|---|---|
| While idle | Instance is free; storage and other cluster charges continue | Compute scales to zero; storage is free within the free tier |
| Starting again | About 15 seconds to resume from pause | No cold start at all |
| A database per feature | Create a clone, attach an instance | Branch off an anonymized copy |

A short aside: the same reasoning is why this service runs on Google Cloud Run rather than AWS ECS on Fargate. Cloud Run's minimum instances [default to zero](https://docs.cloud.google.com/run/docs/configuring/min-instances), it starts instances when requests arrive, and [idle instances aren't billed](https://cloud.google.com/run/pricing). An ECS service can scale its task count down to zero too, but scaling back out is driven by [metrics](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html), not by an incoming request. Preview environments see almost no traffic, so for both the database and the compute the question was the same: can it wait for free?

## A daily anonymized copy of production

Now for how it actually works.

At 5:00 every morning (JST), a job reads the production database, anonymizes it, and loads the result into a separate instance. I'll call that anonymized copy **golden** from here on.

- Golden's schema is rebuilt every time to match the migration version production is currently on, and then every production row is loaded again.
- Anonymization replaces only the columns that hold personal data, with deterministic substitutes. Every other column, including the keys that link rows together, is copied as is, so relationships in the data look exactly like production.
- At 6:00, staging's database is replaced with a fresh branch of golden. Ordinary deploys never replace it, so merges landing throughout the day don't wipe data someone is in the middle of checking.

The property we care most about is that **customer PII never ends up in development-side data.** One golden copy can be branched as many times as we need, so the development side only has to read production once a day.

- For the development side, that morning job is the only thing that reads production, and it can only read. There is no path that reads production on behalf of an individual pull request.
- That job runs inside the production environment. From the development environment, where pull-request code runs, neither the production database nor the credential that reads it is reachable.
- Every column in the schema has to declare whether it holds personal data, and static analysis enforces it. You can't add a column without making that call, and the anonymization targets are derived from those declarations.
- The anonymized output also ships as a local dataset, so developers can run their local stack on production-shaped data without ever touching a production credential.

## Open a pull request, get a database

A preview environment comes up when a pull request is opened.

1. Opening the pull request cuts a branch off golden for that pull request.
2. The pull request's own migrations are applied to that branch, so a schema change can be exercised in a preview before it merges.
3. The preview is published only after the migrations succeed. A version whose migrations fail is never published.
4. Every push that passes CI refreshes the same preview.
5. Merging or closing the pull request tears the preview down, branch included. A daily scheduled job catches anything left behind, along with previews idle for seven days.

Across the 15 runs between December 17 and 23 that created a new branch, the database branch was ready in 21 to 36 seconds, with a median of 29. That covers requesting the branch, waiting for it to become usable, and setting its connection password. The full preview environment, including building and publishing the app, took 4.5 to 5 minutes across five runs we measured in September and October.

Because branches are disposable, we can also relax some permissions. In production and staging, the right to change the schema lives in a separate, migration-only credential. In a preview, the app itself may change its own branch's schema. If it breaks something, the only thing affected is that pull request.

AI agents work on top of all this. An agent implements each change in its own working copy and checks the preview by driving it in a browser. It can read a preview's database through a read-only tool, and it reads and writes the local database through a tool that refuses to connect anywhere but the local machine. **Where it's safe to break things is defined by the shape of the environment**, which makes it easier to hand agents more.

## Local and tests run the same engine as production

At first, local development and the integration tests ran on MySQL 8. TiDB is MySQL-compatible, so that seemed good enough.

Compatible isn't identical, though. A correlated subquery inside a JOIN's `ON` clause, for example, works on MySQL but fails on TiDB with `ON condition doesn't support subqueries yet`. As long as the tests run on MySQL, differences like that never show up in them. So we moved local development and the tests onto the same TiDB version production runs.

The switch surfaced something else. In TiDB, CHECK constraints are controlled by the `tidb_enable_check_constraint` system variable, which is off by default. With it off, `ADD CONSTRAINT` succeeds and records nothing. MySQL had been enforcing a constraint in our tests that production never had.

TiDB runs in a single container: about 330 MiB resident, ready in roughly 15 seconds. The same tests took 57 seconds on TiDB against 44 on MySQL, about 30% slower. A cheap price for removing the gap with production.

One thing a single container can't reproduce is TiFlash, the columnar replica. Locally, our full-text index is applied without the part that depends on TiFlash.

## Being honest about the rough edges

- **Branches have a limit.** The default is five per organization. That isn't enough when every pull request gets its own, so previews start only when a pull request is opened, and the limit can be raised on request.
- **Branching is still in beta.** The official docs say branch creation "usually completes within a few minutes". The 29 seconds above is what we measured in our setup.
- **Automated end-to-end checks aren't there yet.** Today, agents verify previews in a browser; running an end-to-end suite per feature is still ahead of us.
- **Everything rides on the morning refresh.** If golden doesn't refresh, staging and every preview keep yesterday's data. An alert fires if it hasn't refreshed in 26 hours.
- **TiDB isn't the only database that branches.** Neon also offers branches that copy data and can scale to zero. PlanetScale is MySQL-compatible and has branches too, but its development branches copy only the schema; copying the data takes a separate feature. Our current service runs on MySQL and we have to keep moving data out of it, so MySQL compatibility was part of the decision too.

## Summary

- The faster AI writes code, the more verification is the bottleneck, and a customer-facing service needs production-like environments to verify in.
- One or two environments isn't enough; we want one per feature, fast.
- That makes cost and speed the deciding factors. We chose TiDB because it waits for free within the free tier, has no cold start, and can clone production's shape as a branch.
- Staging and every pull request's preview branch off a daily-anonymized copy of production. The development side reads production once a day, and PII never ends up in development-side data.
- Local development and the tests are kept on the same TiDB version as production.

**The more of the implementation we hand to AI, the less we need any single environment to be fast, and the more we need the database to keep as many disposable, production-shaped environments as we need waiting for free.**

I'll write again once automated end-to-end checks are running per feature. I hope this helps anyone building an AI-native development environment of their own.
