+++
title = "Not Everything Belongs in Markdown"
description = "Why I moved iOS build commands and Git rules out of CLAUDE.md and agent Markdown files into a YAML config and a Makefile that both Claude Code and I can run."
type = ["posts","post"]
tags = [
    "ai",
    "agents",
    "claude_code",
    "ios",
    "makefile",
    "yaml",
]
date = "2026-12-09"
draft = false
cover = "/not-everything-belongs-in-markdown.png"
images = ["/not-everything-belongs-in-markdown.png"]
categories = [
    "Development",
]
[ author ]
  name = "Blishtan"
+++

<img src="/not-everything-belongs-in-markdown.png" alt="Two file icons side by side: a solid orange one and a black outlined one" width="1200" height="675" style="height: auto;">

With agentic development, everything ends up in Markdown. Don't get me wrong, Markdown is a perfect format and I love it. It's easy to write and easy to understand for both machines and humans. That makes it a good format for skills and documentation.

I started adding scripts to my `CLAUDE.md` and other Markdown files: how to test the iOS app, how to build it, and which scheme and target to use. I started adding Git commands and defining integration branches, because in one project I push to `main`, while in another everything goes to `develop`.

This started to get out of hand. Multiple files started to diverge: one defined how to build the DEV scheme, another the PROD one. Sometimes a command used a non-existent parameter, and the agent had to figure out how the command should actually run.

When I tried to reuse those scripts, even I struggled to keep track of every command and integration branch.

So I split this into two files that work together: a YAML config and a Makefile.

## The YAML config

For the project's basic commands and configuration, I created a YAML config file:

```yaml
git:
  integration_branch: develop
  branch_pattern: "{type}/{slug}"
  merge_request:
    create: true
    draft: true

docs:
  guidelines: docs/ios-guidelines
  git_guidelines: docs/git-guidelines

build:
  build: make build
  test: make test
```

The YAML config has three sections:

**git**
- which integration branch is used for day-to-day work
- which branch pattern is used: whether it includes the Jira ticket number, or whatever format suits the project
- the merge request strategy: does the agent create it, or do I?

**docs**
- where the documentation lives
- where the Git guidelines live

**build**
- how to build and how to test (for me, the most important part)

YAML is still readable and a perfect fit for config files like this.

## The Makefile

A sharp eye will notice that the build and test commands are Makefile targets. I can run the same commands outside the agent too.

```makefile
# Usage:
#   make build
#   make test
#   make test OS=26.1 DEVICE="iPhone 17"

SCHEME ?= MyApp
OS     ?= 26.1
DEVICE ?= iPhone 17
DEST    = platform=iOS Simulator,name=$(DEVICE),OS=$(OS)

build:
	xcodebuild build -scheme $(SCHEME) -destination '$(DEST)'

test:
	xcodebuild test -scheme $(SCHEME) -destination '$(DEST)'
```

The benefits I see in this approach:

- **One entry point with named targets.** Every command lives in one file as a named target.
- **Overrides for free.** I can override which OS version and which simulator to use, for example `make test OS=26.1 DEVICE="iPhone 17"`.
- **Already on the system.** As an iOS developer, I don't have to install anything: `make` comes with Xcode's Command Line Tools.

The best thing is that these two files aren't limited to iOS. Add `platform:` at the top of your YAML config and you can have the same style of configuration for every repository and platform you use.

In this approach, Markdown stays the home for documentation, while commands and config live in files that tools can run.

Everything has its own place.
