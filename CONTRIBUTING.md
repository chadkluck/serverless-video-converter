# Contributing

Thank you for your interest in this project. It is a personal repository that I share as open source, and I maintain it on my own time. Please read this guide before you open an issue or a pull request.

## What this project is

- **A working starting point, not a complete package.** It does one job and is meant to be extended by the people who use it.
- **Personally maintained.** I decide what goes into this repository. Replies may take a while.
- **Developed with AI, using specs.** All changes are planned and built with [Kiro](https://kiro.dev) through spec-driven development. See [How development works here](#how-development-works-here).
- **Built on the [Atlantis platform](https://atlantis.63klabs.net)** by 63Klabs, where noted in the README.

## Ways to contribute

| Contribution | Where | Notes |
|---|---|---|
| Bug reports | GitHub Issues | Most welcome. See [Reporting bugs](#reporting-bugs). |
| Ideas and questions | GitHub Issues | Welcome. Ideas may be adopted, or left for others to build. |
| Security vulnerabilities | Private report | Do not open a public issue. Follow [SECURITY.md](SECURITY.md). |
| Features and enhancements | Your fork or add-on | Encouraged. See [Extending this project](#extending-this-project). |
| Pull requests | By arrangement only | See [Pull requests](#pull-requests). |

## Reporting bugs

Search existing issues first. If the bug is new, open an issue that includes:

- The commit or release you are using, and whether you changed the code.
- How you deployed it (for example, through the Atlantis platform or another method) and the AWS Region.
- Steps to reproduce, what you expected, and what happened.
- Relevant log lines or error messages.

Before you post, remove secrets, credentials, account IDs, and anything else you would not publish. Issues are public.

When I accept an issue for work, its text may be copied into the repository as part of planning. Usernames and email addresses are removed when that happens, but the rest of the text is kept, so write it as you would want it published.

## Suggesting ideas and features

Open an issue to describe the idea and the problem it solves. I will reply with one of these:

- **Adopt it**: it fits the core purpose and I will plan it.
- **Build it as an extension**: it is a good idea but belongs outside the core. You, or anyone else, are welcome to build it.
- **Decline it**: it does not fit the project.

Most features end up in the second group. That is intentional, and it does not mean the idea is unwelcome. I'm happy to offer suggestions how how it could be included if you are unsure.

## Extending this project

This project is designed to be extended by its users. To build on it:

- **Prefer an add-on over changing the core.** A separate stack or service that connects through events, outputs, or tags lets you keep taking updates from this repository. Keep each service focused on one job.
- **Fork it** when you need to change the core. Your fork is yours to develop in whatever direction you choose.
- **Keep the license notice.** The project is under the MIT License (see the `LICENSE` or `LICENSE.md` file). Keep the copyright and license notice in copies and substantial portions.
- **Own your fork's security.** [SECURITY.md](SECURITY.md) explains what maintainers of copies and forks are responsible for.
- **Share it.** If you publish an add-on or fork that others could use, open an issue with a link. I may list it in the README.

You do not need to use Kiro or the Atlantis platform in your own fork, but the repository is set up for both and works best with them.

## Pull requests

**Pull requests are accepted only when we have agreed on them first.** Uncoordinated pull requests are closed without review, however good the change.

To propose a contribution:

1. Open an issue, or comment on an existing one, describing what you want to change and why.
2. Wait until I confirm in the issue that I will accept a pull request for it, and we agree on the scope.
3. Build it following [How development works here](#how-development-works-here).

A coordinated pull request must:

- Target the `dev` branch, unless we agreed otherwise.
- Contain one agreed change and nothing else.
- Include the spec directory for the change in `.kiro/specs/` (see below).
- Follow `AGENTS.md` and the steering files in `.kiro/steering/`.
- Include tests for new or changed behavior, and pass the existing ones.
- Update documentation and add an entry under the `(unreleased)` version in `CHANGELOG.md`.
- Contain no secrets, credentials, account IDs, or generated build output.
- Not modify upstream Atlantis platform templates.

## How development works here

This repository is set up for AI-assisted development with Kiro, and it stays that way. The `.kiro/` directory and `AGENTS.md` are part of the project and are maintained along with the code.

### Spec-driven, not vibe coding

Every change starts from a written issue or spec and goes through a reviewed plan before any code is written. Prompting an AI assistant to change code without a spec is not accepted.

The workflow:

1. **Source**: an accepted GitHub issue, imported as `ISSUE.md`, or a `SPEC.md` written by the developer.
2. **Plan**: a `PLAN.md` that reviews the source against the code and records the decisions. Every open question is answered before the plan is locked.
3. **Spec**: `requirements.md`, `design.md`, and `tasks.md`, derived from the locked plan.
4. **Build**: implement the tasks, with tests.
5. **Finish**: update the documentation and `CHANGELOG.md`.

Spec directories are named `.kiro/specs/{version}-{feature-name}/`, where `{version}` is the `(unreleased)` version in `CHANGELOG.md` with dots replaced by dashes, for example `.kiro/specs/1-4-2-retry-option/`.

### Atlantis platform resources

Projects built on Atlantis use what the platform provides instead of reinventing it:

- **Atlantis MCP server**: the authoritative source for templates, starters, naming conventions, documentation, and agent assets. Agents check it before relying on general knowledge.
- **Starters and templates**: follow the starter the project was created from. Extend platform templates through their parameters. Do not edit them.
- **Steering and skills**: the Atlantis steering documents and skills in `.kiro/` define naming, changelog, spec, and planning conventions. Repository-specific steering takes priority where it says so.

See [atlantis.63klabs.net](https://atlantis.63klabs.net) for platform documentation.

## Conduct

Be respectful and constructive. Assume good intent, and keep discussion focused on the work.
