---
layout: post
title: "tc-logview, and the invisible work behind small tools"
date: 2026-06-02
tags: [taskcluster, firefox-ci, debugging, observability, agentic coding, security, gcp]
---

[`tc-logview`](https://github.com/taskcluster/tc-logview) is a small tool for searching [Taskcluster](https://github.com/taskcluster/taskcluster) and [Firefox-CI](https://firefox-ci-tc.services.mozilla.com/) logs. You use it when something breaks and you need to find out why. It might look like something vibe-coded in an afternoon, and the code itself really is small. But it's built on about four years of debugging Taskcluster in production.

During those years I spent a lot of time in GCP Logs Explorer: saving filters, comparing worker-manager behavior across pools, chasing provisioning failures, building dashboards, exporting metrics. When an investigation got too repetitive to redo by hand, I wrote a Python script or a Jupyter notebook for it.

## Knowing what to ask

Over time I got a feeling for how Taskcluster behaves when something goes wrong, and which question to ask next:

> Was this worker never created, or created and then unable to claim work?<br/>
> Did worker-manager decide not to provision it, or did the cloud provider reject the request?<br/>
> Is this one failing task, one pool, one region - or a broader incident?<br/>
> Is the system broken, slow, misconfigured, rate-limited, or working as designed?

Taskcluster has a lot of moving parts - queue, auth, worker-manager, cloud workers, hardware workers, hooks, GitHub integration, secrets, object service and more. One failure that a user sees can involve several of them. To debug it you need to know which logs exist, which fields matter, and how to connect events between services. For a long time that knowledge was spread across dashboards, saved GCP filters, notebooks, and mostly my head.

That's a problem. If only one person knows how to debug something, the next person who hits the same issue has to figure it all out again, or wait for that one person. With `tc-logview` I wanted to package what I know so that the rest of the team - RelOps, RelEng, Taskcluster maintainers - can use it without spending years learning the same things.

## It knows Taskcluster log types

Taskcluster services write structured logs with declared types, and each service publishes those definitions as a schema, for example [worker-manager logs](https://firefox-ci-tc.services.mozilla.com/references/references/worker-manager/v1/logs.json). The `sync` command downloads them ([one file per service](https://firefox-ci-tc.services.mozilla.com/references/references/)), so the tool knows which service emits which log type (`worker-stopped`, `task-claimed`, `hook-fire`, `monitor.error`) and which fields each one has.

So you don't need to write a GCP `jsonPayload` filter by hand. You pick a type and filter on its fields. First, list what a service can emit:

```console
$ tc-logview list --service worker-manager

SERVICE         TYPE                        LEVEL    FIELDS
worker-manager  worker-requested            notice   providerId, terminateAfter, workerGroup, workerId, workerPoolId
worker-manager  worker-running              notice   providerId, registrationDuration, workerId, workerPoolId
worker-manager  worker-stopped              notice   providerId, runningDuration, workerAge, workerId, workerPoolId
worker-manager  worker-removed              notice   providerId, reason, runningDuration, workerAge, workerId, workerPoolId
worker-manager  registration-error-warning  warning  error, message, providerId, workerId, workerPoolId
worker-manager  monitor.error               any      message, name, stack
...
33 log types
```

Then query one of those types with a field filter. The tool turns that into the actual GCP filter with the `jsonPayload` paths, service name and time window:

```console
$ tc-logview query -e fx-ci --type worker-stopped --where workerPoolId="gecko-t/t-linux-docker-amd"

Filter: resource.labels.cluster_name="webservices-high-prod" AND resource.labels.namespace_name="taskcluster-prod" AND jsonPayload.Type="worker-stopped" AND jsonPayload.serviceContext.service="worker-manager" AND jsonPayload.Fields.workerPoolId=gecko-t/t-linux-docker-amd AND timestamp>="2026-06-06T07:53:00Z" AND timestamp<="2026-06-06T08:53:00Z"

TIMESTAMP             SERVICE         PROVIDER_ID      RUNNING_DURATION  WORKER_AGE  WORKER_ID            WORKER_POOL_ID
2026-06-06T08:26:59Z  worker-manager  fxci-level1-gcp  684.994           735.383     7973378544901187612  gecko-t/t-linux-docker-amd
2026-06-06T08:32:17Z  worker-manager  fxci-level1-gcp  1983.631          2034.615    3914679929589886449  gecko-t/t-linux-docker-amd
2026-06-06T08:36:08Z  worker-manager  fxci-level1-gcp  479.527           530.656     6857293518798219018  gecko-t/t-linux-docker-amd
...
100 entries
```

Same thing for recent errors across all services:

```console
$ tc-logview query -e fx-ci --type monitor.error --since 1h --limit=5

Filter: resource.labels.cluster_name="webservices-high-prod" AND resource.labels.namespace_name="taskcluster-prod" AND jsonPayload.Type="monitor.error" AND timestamp>="2026-06-06T07:54:00Z" AND timestamp<="2026-06-06T08:54:00Z"
Time: 2026-06-06T07:54:00Z to 2026-06-06T08:54:00Z

TIMESTAMP             SERVICE         MESSAGE
2026-06-06T08:29:48Z  worker-manager  checkWorker timed out for gecko-t/t-linux-docker-noscratch-amd/2760291242679887762
2026-06-06T08:31:33Z  worker-manager  checkWorker timed out for gecko-t/win11-64-25h2/vm-nxybnlvar2yxkrvhid7tbadqueqajriqdq4
2026-06-06T08:38:36Z  worker-manager  checkWorker timed out for gecko-t/t-linux-docker-noscratch-amd/7168255301421786519
2026-06-06T08:43:41Z  github          Internal error, unknown error code: InternalError
2026-06-06T08:52:52Z  worker-manager  checkWorker timed out for gecko-t/t-linux-docker-noscratch-amd/2362626405496154022

5 entries
```

Without the schemas you'd have to already know the field names, which service writes them, and the filter syntax. That's exactly the stuff that used to live in my saved filters. The schemas also help when an AI agent runs the tool: it reads the same definitions the services publish, so it doesn't have to guess field names.

Debugging is rarely one search. You run a query, look at the result, adjust it and run the next one. Agents are pretty good at that kind of loop, so I spent the last few weeks making sure they can do it safely.

## Read-only access

Giving people and agents access to production logs is useful, but you have to be careful about what else that access allows.

I don't want a debugging tool to have broad credentials. An agent with high-privilege access can do real damage after one prompt injection or one careless command, and there are plenty of stories about dropped production databases, deleted VMs and wiped backups. A log viewer should only be able to read logs.

`tc-logview` supports the usual `gcloud auth application-default login` flow for everyday use. It also supports access-token **impersonation**, which gives the tool a short-lived identity that can only read logs. Whoever runs it, a person or an agent, can read what they need for debugging and can't change anything.

I wrote about a similar idea when I [deleted my WakaTime account](/2026/06/01/leaving-wakatime): tools should do what they say and nothing more, and agents should get as little access as possible.

## Incidents and investigations

I use it day to day, but it's most useful during incidents.

Usually that's a technical failure: something broke and you need to find which worker, which pool, which error. The saved queries help a lot there.

It also turned out to be useful for security work. We got a report that one of our services could allow remote code execution. We patched it, but then we had to answer a harder question: did anyone abuse it? That means going back through the logs and checking every attempt - who, when, and whether anyone got further than the proof of concept from the report.

This is slow work, and an agent with read-only log access did it well. I gave it the time window and it searched for every request to the vulnerable path, grouped them by source and compared them with the report. The only attempts came from the researcher who reported it. Doing this by hand would have taken much longer, at a time when you really want an answer quickly. And because the credentials were read-only, I wasn't worried about letting an agent dig through production logs.

## Being asked less

There's also a selfish reason, and honestly it's the main one for me.

If you're the only person who can read production logs, everyone comes to you. That's nice for a while, then it starts eating your time. And when you're asleep or on holiday, nobody looks.

So a big goal of `tc-logview` was to hand that off. If a teammate can run the same query I would, they don't need to wait for me, and I don't need to drop what I'm doing. It's working: people ask me to look at logs much less often than before, and a few other teams started using it for their own work.

## Looking back

Writing the code was quick. The years went into the investigations: manual at first, then a growing collection of Python queries ([taskcluster-investigator](https://github.com/lotas/taskcluster-investigator)), and slowly learning which log to check first and what normal looks like.

Now that knowledge is written down as [a set of skills](https://github.com/taskcluster/tc-logview/tree/main/.claude/skills/debug-tc-logs/examples) that ship with the tool: [debugging the Azure provider](https://github.com/taskcluster/tc-logview/blob/main/.claude/skills/debug-tc-logs/examples/azure-provider-debugging.md), [debugging a task failure](https://github.com/taskcluster/tc-logview/blob/main/.claude/skills/debug-tc-logs/examples/task-failure-debugging.md), finding [the 502s I wrote about before](/2024/03/15/gcp-load-balancer-502s), queue health, worker removals. Each one lists the steps, the queries to run, and the thresholds to worry about. Teammates can follow them, and so can agents.

I moved the project into the Taskcluster org in H1 2026, and people use it during real incidents now. It doesn't fix bugs by itself, but in my experience the fix is usually the easy part. Most of the time goes into figuring out what actually happened, and that's where this tool helps.
