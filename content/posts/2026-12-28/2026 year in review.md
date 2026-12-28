---
title: "2026 year in review"
date: 2026-12-28T12:16:27-08:00
draft: false
---

2026 year in review
===================

Well...this has certainly been the year of AI. [Opus 5], then [5.5][Opus 5.5],
really moved agentic coding capabilities forward. They still produce "slop",
but at a much lower rate than in the past. Design seems much more intact, and
if you can get agents on the same page with regards to scope and architecture,
these newer models really can start to be left unattended. I mostly code
personal projects these days, and set rules for each project before I start. An
inflection point started to hit about a year ago, in December 2025, when things
came together enough for me to become much more productive, which can be seen
in [wttr] and [controlr] projects. These two projects in 2025 represented
roughly one quarter of all of that year's commits. AI assistance is grouped
into one of the following buckets:

* None: No AI at all, anywhere in the project. This is increasingly becoming
        the minority, but my [AWS Zig library][aws-zig] is the best example of this.
* Tests: I write the code, AI writes the tests. Keeps my development skills up,
         and I enjoy the craft sometimes. But who likes to write tests?
         My [srf] format is a great example of this, and my AWS Zig library is
         likely to move to this soon.
* Human in the loop: AI writes most or all of the code. Human reviews, makes tweaks.
* Human at the helm: AI writes all the code. AI reviews the code. Human spot checks,
                     focuses on design, architecture, and project scope. I have
                     had several projects with over 10k LoC added in a single
                     day in this mode.

I still have a rule for agents that I make all git commits. That does not
necessarily mean that I've read or reviewed the code. For games/personal projects,
I don't review the code. For nearly anything else, I'll do some sort of short
review.

The acceleration has made a significant impact on my projects. A few quick
stats:

* Net code lines added: 605k
* 2,108 commits across 41 repos
* 26 new repos this year
* commits in Zig, Rust, TypeScript, Kotlin, Python, GDScript, JavaScript, Nix,
  SQL, C, and Shell

Compared to statistics for 2025:

* Net code lines added: 9.7k (2026 is 62x)
* 312 commits across 14 repos (2026 is 6.8x the number of commits)
* 5 new repos
* commits in Zig, Nix, and Shell

Over the course of 2026, I now have a system to provide a [single pane of
glass][zfin] to all my finances including review/analysis and planning. I've
[replaced Nextcloud][bureau] with several small services [isolated in their own
VMs][aerodrome], including [photo backup][shoebox] that seems to work better
than Nextcloud's own apps. I've created a couple games that I play on my phone
without worrying about tracking and in-app purchases. They play the way I want
them to, and the [golf game][golf] has my local golf courses. I have a
[calculator app][tally] with the features and UX that work well for me.

| Theme     | Project                 | Purpose                                                  | Type |
|-----------|-------------------------|----------------------------------------------------------|------|
| Hosting   | [aerodrome]             | Self-hosted fly.io/Docker cross                          | Helm |
|           | [beacon]                | Automatically configure aerodrome services               | Helm |
|           | testpilot               | Strands agent that ships services to aerodrome           | Helm |
| Nextcloud | [bureau]                | Nextcloud replacement (calendar, contacts, mail)         | Helm |
|           | [feed-mirror]           | Fills CalDAV calendars from iCal feeds and address books | Helm |
|           | [shoebox]               | One-way Android photo backup over SFTP                   | Helm |
|           | [rustical]              | RustiCal packaged as a static binary                     | Helm |
|           | [zetviel]               | Web client for notmuch                                   | Loop |
| Finance   | [zfin]                  | Portfolio library, CLI, and terminal UI                  | Loop |
|           | [zfin-server]           | HTTP data service backed by zfin's providers             | Loop |
|           | [zfin-vestwell]         | Daily unit values for 529 plan portfolios                | Loop |
|           | finrev                  | Guided weekly portfolio reconciliation                   | Helm |
|           | [biff8]                 | Zig reader for legacy `.xls` workbooks                   | Helm |
| Other     | [tally]                 | Calculator: CLI, terminal UI, and Android app            | Loop |
|           | (undisclosed)           | Web and mobile app (iOS/Android), built on AWS           | Loop |
|           | [wttr]                  | Zig rewrite of wttr.in, first aerodrome flight           | Loop |
|           | [ghostty-flake]         | Ghostty AppImage, packaged as a Nix flake                | Loop |
|           | spamhunter              | CLI for blocking spam senders on the mail server         | Helm |
| Zig stuff | [aws-zig]               | AWS SDK for Zig                                          | None |
|           | [lambda-zig]            | AWS Lambda custom runtime                                | None |
|           | [srf]                   | Data format                                              | Test |
|           | [lsp], [tree-sitter]    | srf language server and grammar                          | Helm |
|           | zig-kcov-builder        | kcov builds for Zig coverage                             | Helm |
| Desktop   | [cosmic-weather-applet] | COSMIC panel weather, using wttr                         | Helm |
|           | cosmic-idle-acfix       | Local patch for an unmerged upstream fix                 | Helm |
| Home      | [alexa-house-control]   | Rinnai recirculation and Home Assistant Alexa skill      | Helm |
|           | [controlr]              | Rinnai controller library                                | Loop |
| Fun       | [golf]                  | Android golf game                                        | Helm |
|           | ticket                  | Ticket to Ride-style game                                | Helm |
| Web       | bbt                     | Brutal Blends Tea site plus a Cloudflare Worker          | Helm |
|           | lerch.org, blog         | Housekeeping                                             | None |
| CI        | [action-hsm-sign]       | Forgejo action to sign files with an HSM                 | Loop |
|           | [action-notify-ntfy]    | Forgejo action to send notifications with ntfy           | Loop |
|           | [cronicle-docker]       | Automatic bundling of Cronicle as a Docker image         | Helm |
|           | purify                  | DNS ad blocker packaged as a Docker image                | Loop |
|           | [syncthing-events]      | Run a command in response to Syncthing activity          | Helm |

Looking forward to 2027, I expect capabilities to move beyond projects, to full
systems. I expect a lot more industry effort on how we can ensure that agents
are doing the work that humans intend. AI has reached the point where I now
wish the owners of certain applications and web sites would rewrite them using
agents (looking at you, [British Airways]). Agents produce slop, but at a much
lower rate than a low-cost contractor trying to do the minimum necessary to get
paid. I am curious about the future of interpreted languages, as they are
harder for agents to work with. Also I wonder about languages built to provide
better agent feedback. We have started down this path with experiments like
Anthropic's [Rattle] language. It is very much an interesting time.

AI Disclosure: I use AI heavily in coding, but blog authoring is all human at
keyboard. AI assistance used to add links, gather statistics, and critique
my work only.

[Opus 5]: https://www.anthropic.com/news/claude-opus-5
[Opus 5.5]: https://www.anthropic.com/news/claude-opus-5-5
[British Airways]: https://www.britishairways.com/
[Rattle]: https://github.com/anthropics/rattle
[aerodrome]: https://emil.lerch.org/aerodrome-an-airfield-for-unikernel-and-linux-services-started-on-demand/
[wttr]: https://emil.lerch.org/wttr.in/
[beacon]: https://git.lerch.org/lobo/beacon
[bureau]: https://git.lerch.org/lobo/bureau
[feed-mirror]: https://git.lerch.org/lobo/feed-mirror
[shoebox]: https://git.lerch.org/lobo/shoebox
[rustical]: https://git.lerch.org/lobo/rustical
[zetviel]: https://git.lerch.org/lobo/zetviel
[zfin]: https://git.lerch.org/lobo/zfin
[zfin-server]: https://git.lerch.org/lobo/zfin-server
[zfin-vestwell]: https://git.lerch.org/lobo/zfin-vestwell
[biff8]: https://git.lerch.org/lobo/biff8
[tally]: https://git.lerch.org/lobo/tally
[ghostty-flake]: https://git.lerch.org/lobo/ghostty-flake
[aws-zig]: https://git.lerch.org/lobo/aws-sdk-for-zig
[lambda-zig]: https://git.lerch.org/lobo/lambda-zig
[cosmic-weather-applet]: https://git.lerch.org/lobo/cosmic-weather-applet
[alexa-house-control]: https://git.lerch.org/lobo/alexa-house-control
[controlr]: https://git.lerch.org/lobo/controlr
[golf]: https://git.lerch.org/lobo/golf
[action-hsm-sign]: https://git.lerch.org/lobo/action-hsm-sign
[action-notify-ntfy]: https://git.lerch.org/lobo/action-notify-ntfy
[cronicle-docker]: https://git.lerch.org/lobo/cronicle-docker
[syncthing-events]: https://git.lerch.org/lobo/syncthing-events
[srf]: https://git.lerch.org/lobo/srf
[lsp]: https://git.lerch.org/lobo/srf-lsp
[tree-sitter]: https://git.lerch.org/lobo/srf-tree-sitter
