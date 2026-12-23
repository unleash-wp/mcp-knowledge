# WordPress knowledge for AI tools

AI coding tools often write WordPress code that is out of date, unsafe or simply invented. This repository collects short entries that correct this. Each entry says what goes wrong, why, and how to do it right, and it names an official source. UnleashWP looks after the collection, and we are happy about everyone who fixes an entry or adds one.

The collection is for people who build with WordPress and ask an AI for help, and also for those who simply know one corner of WordPress well. You do not need to be a developer to take part.

## Where the entries end up

The entries are the knowledge of [UnleashWP MCP](https://mcp.unleash-wp.com/). We read every change, and what we accept here is taken over into the website and into the answers that AI tools receive. An entry you improve today can therefore help someone else's assistant to write better code.

Every new or changed entry goes out only after the steps in [How an entry is checked](docs/quality.md). The entries of the first release were written before this process, and one without `checked` has not been checked by a person yet.

## Your first contribution

1. **Choose a form.** [Report a mistake an AI made, report a wrong entry or propose a new one](https://github.com/unleash-wp/unleashwp-mcp-knowledge/issues/new/choose). You only need a free GitHub account, and plain English is good enough.
2. **Say what you know.** Describe what went wrong or what is missing, and add the official page that confirms it if you have one.
3. **Answer our questions.** We read what you sent, ask if something is unclear and write or correct the entry with you.

If you would rather write the entry yourself, [the contribute page](https://mcp.unleash-wp.com/contribute/) and [CONTRIBUTING.md](CONTRIBUTING.md) show how to do that on the website, directly on GitHub or on your own computer. You may use AI to help you, as long as you check everything yourself.

## Check your work

With Node 22 or newer, run `node bin/check.mjs` in the folder of this repository. You do not need to install anything else. No output and exit code 0 means every entry is valid. The same check runs on every pull request.

## Layout

| Path | What it is |
|---|---|
| `packs/core/entries` | Entries about WordPress itself |
| `packs/agent-skills/entries` | Entries adapted from `WordPress/agent-skills` |
| `docs` | The template for a new entry and the way entries are reviewed |
| `skills/write-entry` | A guide for your AI that leads to a finished entry |
| `bin` | The check |

## Working together

Please read our [code of conduct](CODE_OF_CONDUCT.md). If you found a security hole in a plugin or theme, do not open an issue about it, and read [SECURITY.md](SECURITY.md) first.

## Licences

Each folder has its own licence. The entries in `packs/core` are released under [CC BY 4.0](packs/core/LICENSE). Some of them draw on WordPress Security Skills, copyright (c) 2026 Rizvi, MIT licence, as described in [their notice](packs/core/NOTICE). The entries in `packs/agent-skills` are adapted from [WordPress/agent-skills](https://github.com/WordPress/agent-skills), copyright (C) 2026 WordPress Contributors, and stay under [GPL version 2 or later](packs/agent-skills/LICENSE), as described in [the notice](packs/agent-skills/NOTICE). The check in `bin` is released under the [MIT licence](bin/LICENSE), and the libraries built into it are listed in `bin/THIRD-PARTY-LICENSES.txt`. The templates and documents outside these folders may be reused under the same MIT licence.
