---
title: "My AI Agent Setup, December 2026"
date: 2026-12-13
updated:
tags: [ai-agents, claude-code, automation, developer-tools, productivity]
image: /images/blog/my-ai-agent-setup-december-2026-cover.png
status: published
---

## TL;DR

- I use Claude Code everywhere: my Macs and the university Linux servers.
- Opus 5.5 with medium effort is my default. I switch to high effort when a task gets complex.
- An always-on Mac mini stays on the university VPN, with a script that reconnects it and handles 2FA.
- My MacBook reaches the lab machines by jumping through the Mac mini over SSH.
- Rex runs on every machine, even my phone, and that is how I manage all the agent sessions.

I have shared my agent setup in previous posts, but things change fast, and I keep iterating on it.
So this post is a snapshot of how I work as of December 2026.

## Claude Code Everywhere

I used to run a mix of harnesses and models, but I got tired of managing them, especially since every harness updates like crazy.
Now I just use Claude Code everywhere (I even stop trying new models these days).
With a single harness, it's so much easier to customize the configuration and context, and to coordinate multiple agents.

Opus 5.5 with medium effort is my default nowadays, and it's good enough (and relatively fast) for most of my tasks.
I only switch to high effort when the task gets complex.

## Agent Orchestration

I have played with agent orchestration, especially the kind where one main agent is the orchestrator and other agents are workers.
It's an idea that sounds a lot better than it actually is.
The complexity of a task won't go away just because you add a hierarchy to your team of agents.
If anything, the hierarchy makes it worse, because orchestration adds a lot of overhead.
What works for me is still many separate agent sessions, organized by project.
Tools like Herdr and Rex are perfect for managing these sessions.

## Fleet of Machines

If possible, I recommend running everything on one machine.
Once your setup has more than one machine, it becomes a distributed system, and many issues come with it.
But I happen to be in a situation where I have to deal with multiple machines.

Ever since our baby was born, I have spent most of my time at home.
I have a Mac mini in my home office, where I spend some of my working hours.
I also have a MacBook in the nursery, where I can work while watching the baby.
So even at home, I have to switch between two machines.
At the university, I also have a Mac Studio in my office and a few Linux servers.
I have to run many tasks on these machines because they have large disks and GPUs.

## Connecting the Machines

### The Problem

The problem is that the Mac Studio and the Linux servers sit behind the university VPN.
Tailscale would be the easy answer.
But my university's IT policy on Tailscale is unclear, and I did not want to install it on university machines without a clear yes.

The VPN works, but the client (Cisco Secure Client) is clunky:
- It allows only one device at a time.
- The server ends the session about every five hours.
- It asks for 2FA every time it connects.

So I could not keep both Macs on the VPN.
And even the one Mac on the VPN would drop off a few times a day, waiting for me to type a code.

### The Solution

![How my machines connect](/images/blog/my-ai-agent-setup-december-2026-diagram.png)

After some messing around, I ended up with the following setup.

I configured the Mac mini to never sleep (the displays still sleep).
For the VPN connection, it turns out Cisco Secure Client has a command-line tool.
The login asks for a username, a password, and a one-time 2FA code.
The 2FA code is a standard time-based one-time password (TOTP), the same kind an authenticator app shows.
If you have the secret key behind it, `oathtool` can generate the same code on the Mac.
With these two pieces, I wrote a script that keeps the Mac mini on the VPN by itself.
(Thanks to Claude for helping me figure all this out.)

With the Mac mini always on the VPN, the MacBook can reach the lab through it.
SSH has a built-in option for this: `ProxyJump`.
The MacBook connects to the Mac mini first, and then through it to the target machine.
See the diagram above for an illustration of my setup.

## Managing Sessions With Rex

With the connections in place, I use Rex to manage the agent sessions on all my devices.
Rex runs on every machine in the setup: the Mac mini, the MacBook, the Mac Studio, the Linux servers, and even my phone.
The phone connects straight to the MacBook and the Mac mini at home.

With this setup, I can start an agent on the Mac mini in the office, check on it from the MacBook in the nursery, and glance at it on my phone while the baby naps.

A note on Rex.
I used the Herdr app for a while, and it was great.
In functionality, the Herdr app and Rex are almost the same.
But Rex feels more polished to me (especially its built-in cursor trail which I really like), so I switched to it recently.