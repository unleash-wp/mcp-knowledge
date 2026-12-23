---
slug: directory-package-files-and-minified-code
title: "Plugin zip with .git, hidden files, archives, coding assistant folders or minified code without source"
type: ai-mistake
status: released
wordpress:
  min: "5.0"
source: "https://developer.wordpress.org/plugins/wordpress-org/common-issues/"
summary: "A plugin zip made with zip -r from the working folder carries .git, hidden files, coding assistant folders, tests and node_modules. The directory also wants the source of any minified code, in the plugin or linked in the readme."
fix: "Build the zip from a copy that leaves out development files, keep composer.json, and include the readable source of built assets or link to it in readme.txt."
aliases: ["plugin zip contents", "hidden_files", "vcs_present", ".git in plugin", "node_modules in plugin", "compressed_files", "phar_files", "assistant instruction folder", ".claude .cursor folder", ".github directory", "unexpected markdown file", "minified without source", "unneeded folders", "distignore", "localhost in plugin code", "Plugin Check file type", "human readable code"]
updated: 2026-12-20
---

## Why

An assistant zips the working folder with `zip -r acme-forms.zip acme-forms`, and the directory reviews everything in it. The handbook page on common issues asks to remove what the plugin does not need to run: development tools, unneeded vendor folders such as node or grunt, demos and unit tests, while keeping `composer.json` for Composer plugins.

Plugin Check reports these cases in the package. Archives, `.phar` and binary files, ordinary hidden files, core library files and localhost addresses are errors; the coding assistant folders, the `.github` folder and extra root markdown files are warnings:

- archives (zip, gz, tar, rar, 7z) and `.phar` files, and binary program files such as `.exe` or `.sh`;
- version control folders (`.git`, `.svn`, `.hg`, `.bzr`): an error in a production environment without `WP_DEBUG`, a warning otherwise;
- hidden files, where `.gitignore` and `.distignore` are tolerated outside production;
- folders of coding assistants (`.claude`, `.cursor`, `.aider`, `.continue`, `.windsurf`, `.ai`), a `.github` folder, and markdown files in the plugin root other than readme, licence, changelog, contributing and security files, so `CLAUDE.md` or `AGENTS.md` are reported;
- library files that WordPress core already ships, such as jQuery or PHPMailer; see `directory-use-wordpress-bundled-libraries` in the agent-skills pack;
- string values in PHP code that contain a localhost, `127.0.0.1` or `.local` address.

Guideline 4 also asks for readable code: built or minified JavaScript and CSS needs its source in the plugin or linked from `readme.txt`, ideally with the build command. The automatic check only looks for minified PHP files. For a theme see `theme-security-clean-package`.

## Wrong

```bash
zip -r acme-forms.zip acme-forms
```

## Right

```bash
rsync -a --exclude='.*' --exclude='node_modules' --exclude='tests' --exclude='*.zip' --exclude='AGENTS.md' --exclude='CLAUDE.md' acme-forms/ build/acme-forms/
(cd build && zip -r ../acme-forms.zip acme-forms)
```

## Test

Unzip the Wrong archive and run Plugin Check on it: it reports the `.git` folder, the hidden files, the coding assistant folders and the root markdown files `AGENTS.md` and `CLAUDE.md` that the folder holds (other root markdown files such as `NOTES.md` need their own exclude). Unzip the Right archive: those findings are gone, and `composer.json` and the readable source (or the link in the readme) remain.

## Applies to

Plugins that go to the WordPress.org directory, and any plugin zip that others install. Files needed at run time, such as the built `build/` folder, stay in.
