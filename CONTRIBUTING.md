# Adding knowledge

An entry is one Markdown file about one WordPress topic: what goes wrong, why, and how to do it right. You do not need to be a developer to take part, but you should know the topic you write about. Contributions to `packs/core` are released under CC BY 4.0, and contributions to `packs/agent-skills` under GPL version 2 or later.

## Using AI

You are very welcome to use AI, for example to draft an entry or to make it shorter and clearer. You are still the author of what you send in. Before you submit, please check every sentence, every function name, every version number and every line of code yourself, run the code in a real WordPress of the `min` version and of the newest one (only the newest one if there is no `min`), and read the official source that the entry names. By sending an entry you say that you have done this and that you stand behind it. After that we check everything again ourselves before a new or changed entry is published.

We wrote a guide for your AI, called a skill, that leads it from your idea to a finished entry. Download the whole repository, so that your AI can search the existing entries and run the check, then give it `skills/write-entry/SKILL.md` and tell it which topic you have in mind. It does not replace your own reading and testing.

## From the website

On [the website](https://mcp.unleash-wp.com/), every entry has an "Edit page" link at the bottom, which opens the file on GitHub so that you can change it there. If you prefer not to edit a file, the Contribute page links to short forms where you can report a mistake an AI made or propose a new entry, and we write the entry from what you tell us. The same forms are available under [New issue](https://github.com/unleash-wp/unleashwp-mcp-knowledge/issues/new/choose). You need a free GitHub account for both.

## Directly on GitHub

Open the folder `packs/core/entries`, choose "Add file" and then "Create new file", and name the file after its topic, for example `rest-route-without-permission-check.md`. Copy the text of [the template](docs/entry-template.md) into it, replace everything in angle brackets and then open a pull request. GitHub creates your own copy of the repository for you, so you do not need special rights. The check runs on your pull request and tells you what to change. On your first pull request a maintainer has to start the check, so it can take a while before you see a result.

## On your own computer

1. Fork the repository and clone your fork.
2. Copy `docs/entry-template.md` to `packs/core/entries/<slug>.md`. The file name is the slug, written in lowercase words joined by `-`. For a finished example, read `packs/core/entries/admin-action-without-capability-check.md`.
3. Fill in every part and replace all angle brackets.
4. Run `node bin/check.mjs` with Node 22 or newer. You do not need to install any packages. No output and exit code 0 means that the entries are valid.
5. Open a pull request.

The check is only a first filter. People check the facts and the code before a new or changed entry is published, and security entries need two reviewers. We have one reviewer at the moment, so a security entry can take longer. [How an entry is checked](docs/quality.md) explains how to write so that an AI stops guessing and lists what reviewers look at.

## The fields in plain words

- `title`: what a reader would search for, in one line.
- `type`: `ai-mistake` (code an AI often gets wrong), `security`, `guide` or `change`. The first two need Wrong, Right, Test and `fix`.
- `status`: `released` (in a WordPress release), `beta` (in a beta or release candidate) or `trunk` (only in development).
- `wordpress`: `min` and `max` are the versions the entry is about. For a topic that does not depend on a version, write `wordpress: {}`.
- `topic`: only when the check asks for it. The slug usually names the topic by its first word (`rest-`, `hook-`, `ability-`). The check lists the names you can use.
- `updated`: the date you wrote or last checked the entry, as `YYYY-MM-DD`.
- `source`: the full `https://` address of one official page that confirms the facts. The check takes pages on developer.wordpress.org, make.wordpress.org, core.trac.wordpress.org, wordpress.org/news, github.com/WordPress, owasp.org, www.php.net, getcomposer.org, docs.github.com, docs.npmjs.com, www.rfc-editor.org, www.wpgraphql.com and schemas.wp.org.
- `summary` and `fix`: one line each. `fix` says what to do.
- `aliases`: other words people use for the same thing. `contributors`: your name, if you like.
- `checked`: please never add this field yourself. A maintainer adds it after the review.
- `signals`: patterns for the code check. Leave them out unless you know regular expressions.
  A signal of class `suggestion` marks code that is not wrong but has a WordPress way: it is shown apart from findings, never blocks and never counts as an error. Use it on a guide entry with a `wordpress.min`, and only where a false alarm is rare.
- Why, Wrong, Right, Test, Applies to: the sections below the front matter, 100 to 600 words together, in English. Wrong and Right hold one code block each with the same label: `php`, `js`, `json`, `html`, `css`, `bash` or `yaml`.

## Common messages

- `N words; an entry has 100 to 600` means that the entry is too short or too long, and the words in the code count as well.
- `link to a host that is not allowed` appears because only the sites listed under `source` above may be linked, so please replace the link or remove it.
- `bad: bad is required for type ai-mistake` (or `good`, `test`, `fix`) asks you to add that part, or to change the type to `guide`.
- For `wordpress: ...` or `source: ...` errors, write `wordpress: {}` if there is no version, and give `source` as a full `https://` link.
- `gives instructions to an AI` means that the text reads like an order to a model. Describe what the code does and what is wrong instead, and keep advice about the reader's own code in plain words.
- `downloads and runs code` asks you to remove the line that fetches something and runs it, such as `curl ... | sh` or `npx` with an unknown package, and to show the code to write instead.
- `contains raw HTML` is solved by putting HTML in a code block or in `inline code`. In plain text you can use Markdown, but please do not put `<` directly before a letter, and indent a code block inside a list by at most three spaces.
- `cannot be written as Markdown and read back unchanged` means that a line in the text starts with `## `, or that a code block is not closed.
- `does not belong here` names a file that the repository does not take, such as instructions for a coding assistant, settings of an editor or a symbolic link.
- `skills/write-entry/SKILL.md: changed` appears on every pull request that edits the guide for AI, because a maintainer has to read such a change line by line before merging it.

## Rules for the text

Please write in English and keep instructions to an AI, hidden characters, raw HTML and commands that download and run code out of an entry, because the check refuses them. Do not copy text from other sources unless their licence allows it and you name it in your pull request.
