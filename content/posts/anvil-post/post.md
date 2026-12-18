---
title: "Anvil: Running Claude Code on My Homelab Instead of My Laptop"
slug: anvil-running-claude-code-on-my-homelab
excerpt: "Why I built Anvil, a place on my own server where Claude Code works on my projects, how I use it from my browser and my phone, and what I ran into on the way."
date: 2026-12-18T12:00:00Z
tags: [homelab, kubernetes, dotnet, react, claude-code]
---
## Why I built it

I code on a MacBook Air. It has no fan, so every time I built and tested something with Docker, it got close to 100 °C and Docker ate around 8 GB of memory. Meanwhile, in the next room, my homelab server was mostly idle. That felt backwards.

The other reason was Claude Code. I use it a lot, and I kept wanting to start something from my phone, put the phone away and check on it later. With Claude Code on my laptop, that meant keeping the laptop open and awake the whole time, and the work stopped when I closed the lid.

So I built **Anvil**. It runs Claude Code sessions on my server, and I follow and steer them from a browser, on my laptop or my phone. My laptop can be closed and the work keeps going.

I started on 4 December, and two weeks later it is something I use every day. It is also the biggest thing I have built on my own so far. The code is public on [GitHub](https://github.com/Megjafari/anvil) if you want to look around.

## What a normal session looks like

Say I want to fix a bug in one of my projects. I open Anvil on my phone, pick the repository and start a session. Anvil gives the session its own copy of the repository and its own branch, and starts Claude Code in it.

I write what I want, and Claude gets to work. I can watch it in a terminal in the browser, or close the tab and do something else. When Claude is done, or has been waiting for an answer for a while, I get a message on Telegram. I can even answer it straight from the chat.

When I come back, I look at what changed, file by file. If something looks off, I leave comments on the lines, the way I would in a code review, and send them all to Claude as one message. When it looks good, I commit, push and open a pull request, still from the phone, and Anvil shows me whether CI passed.

The session list shows which sessions are working, which need me and which are done, with the ones that need me at the top. That list is usually the first thing I open.

## The things I added because I missed them

Most features came from using Anvil and noticing what was missing.

**Checkpoints.** Claude sometimes goes the wrong way, and undoing that by hand is annoying. Now Anvil saves how the files looked before every message I send. I can go back to any earlier message and see exactly which files that changes before I do it. It never rewrites commits, so a branch I already pushed stays safe.

**Build, test and preview.** I wanted to run a project's tests without typing commands in a terminal on my phone. Now there is a button for build and test, with the output live. If a session runs a web app, such as `npm run dev`, I can open it on my phone on an address of its own.

**Tools for Claude.** After a while I wanted Claude to run the same build and tests itself, instead of guessing the commands. Claude now has them as tools, and its runs show up next to mine.

**Docker in every session.** This was the one that finally saved my MacBook. A session can build images and run `docker compose` with the project's own files, and all of it happens on the server.

**A dashboard and settings.** Later I added a dashboard with how busy the server is and what each session uses, and a settings page where I set tokens, notifications and session limits in the app instead of in config files.

## How it fits together

```mermaid
flowchart TB
  me(["Me, laptop or phone"])

  subgraph anvil["Anvil, in my Kubernetes cluster"]
    direction LR
    web["Web app<br/>React"] --> api["API<br/>ASP.NET Core"] --> runner["Runner"]
    api --> db[("PostgreSQL")]
  end

  subgraph sessions["Sessions, each on its own"]
    direction LR
    s1["Session<br/>Claude Code + Docker"] ~~~ s2["Session<br/>Claude Code + Docker"]
  end

  tg(["Telegram"])

  me -->|Tailscale| anvil
  anvil -->|starts and stops| sessions
  anvil -.->|done or waiting| tg
```

The backend is C# and ASP.NET Core with PostgreSQL, and the frontend is React with TypeScript. The terminal in the browser uses xterm.js, and live updates, like a session going from working to waiting, go over SignalR.

| Part | What it does |
| --- | --- |
| `web` | What I see: sessions, terminal, changes, dashboard, settings |
| `anvil-api` | Login, repositories, sessions, live updates, the Telegram bot |
| `anvil-runner` | Starts and stops sessions, and connects the terminal |
| `anvil-agent` | The image every session runs: Claude Code, git and the tools a project needs |

### Why the runner is its own part

This was the first decision I made, before writing much code. Claude Code in a session can run any command. That is what makes it useful, but it also means I have to treat a session as something I do not trust. It could install a bad package, or just do something dumb.

Whoever can start containers on a server is close to having full control of it. So I gave that job to one small part, the runner, which can only do a few fixed things: start, stop, list, attach and show changes. The API cannot start anything on its own, it can only ask the runner. And a session can never reach the runner.

A session also:

- runs as a normal user, not root
- can only write to its own folders
- has limits on CPU and memory
- has internet, but cannot reach Anvil's database, API or runner
- only gets two secrets: my Claude Code token and a GitHub token that reaches only the repositories I picked

### Why every session gets its own copy

My first idea was Git worktrees: one repository, many working folders. It turned out that a worktree shares the repository's `.git` folder, so every session would be able to change every other session's branches. Instead, each session gets its own clone. The runner keeps a mirror of each repository, so a new clone only has to fetch what changed since last time.

### Why the terminal survives

Claude Code runs inside tmux in the session. The browser only attaches to it. If I close the tab, lose signal on the bus or switch from my laptop to my phone, nothing in the session notices. I just attach again and see where it is.

## Moving it to my cluster

The first version ran with Docker Compose on my laptop, which was a bit funny given why I built it. The real home was always the cluster I wrote about in [How a Change Reaches My Homelab Cluster](/blog/how-a-change-reaches-my-homelab-cluster). Anvil already had a Kubernetes mode, where every session is a pod in a namespace of its own, so most of the work was on the cluster side.

**The firewall rules did nothing.** Anvil comes with rules that stop sessions from reaching its database and API. My cluster uses Flannel, and Flannel quietly ignores those rules. Kubernetes accepted them, and nothing happened. I added kube-router next to Flannel to enforce them, and then tested it by hand: first a test pod could reach a web server, and after a blocking rule it could not.

**It is not on the internet.** I reach Anvil over Tailscale, which gives it an HTTPS address only my own devices can see, and Anvil only lets in my own login. That felt right for something that can run code on my server. The secrets are encrypted in Git, like everything else in the cluster.

**Every merge goes live.** Anvil is far from finished, and I wanted to see my changes right away. Now CI builds new images when I merge, and Argo CD Image Updater rolls them out a few minutes later, without me touching the cluster.

## What went wrong on the way

Not everything worked the first time.

- **The security scan stopped my pull request.** CI scans every image for known vulnerabilities and fails on serious ones. When I added Docker, the scan failed on bugs inside Docker's own programs, in the newest version, with no fixed release yet. I accepted exactly those findings, only in those files and only for three months, and wrote down why.
- **The secret scanner flagged my secrets, which were already encrypted.** Encrypted secrets still look like secrets to a scanner. I had to teach it which files are encrypted and safe to commit.
- **Old config left behind.** Every time I changed the runner's settings, Kubernetes kept the old version around, and Argo CD marked the whole app as out of sync. Not dangerous, just confusing the first time.
- **The same tag, an old image.** Sessions use images tagged `main`. When I published a new one, the server still had the old `main` and happily kept using it. I had to pull the new one by hand.

## What I took away from it

- **Decide early what you do not trust.** Splitting out the runner on day one was easy. Adding it later would have meant rewriting a lot.
- **Test that the safety features actually work.** The firewall rules looked right and did nothing. I only found out because I tested them.
- **Build what you miss.** Almost every feature came from using Anvil myself and getting annoyed at something. That kept me from building things nobody needed.
- **Many small pull requests.** Every step was its own branch and pull request, around 75 in two weeks. That is what made it possible to keep track of what changed and why.

## Next up

Getting Docker to run safely inside every session was the hardest part. Each session now gets its own small virtual machine with Kata Containers. On the way there I ran into a fight between Kata and the NVIDIA runtime, a file system Docker could not use, and HTTPS that hung because of a single number. That story gets its own post.
