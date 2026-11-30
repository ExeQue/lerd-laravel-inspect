# Contributing

Thanks for helping out. Bug reports, fixes and new sections are all welcome. This page says what a good report and a good pull request look like, so they can be merged quickly.

## Reporting a bug

Open an issue with:

- the plugin version (`lerd plugin list`) or commit, and the lerd version;
- the OS, the site's PHP version and its Laravel version;
- the section, command or MCP tool that failed, and the exact error;
- the smallest code that reproduces it, such as a route or a config line.

lerd's **Report to the author** link fills in most of this. A good report says what the app does that triggers the bug, not only the traceback. [#1](https://github.com/ExeQue/lerd-laravel-inspect/issues/1) and [#4](https://github.com/ExeQue/lerd-laravel-inspect/issues/4) are good examples.

A secret that shows unmasked, or a way to read or change something the plugin should not, is a security problem. Report it privately through GitHub's **Report a vulnerability** on the Security tab, not in a public issue.

## Before you start

For a small fix, open the pull request straight away and link the issue. For a new section, a new setting or a change in what the plugin reads, changes or sends, open an issue first, so we agree on the shape before you write it.

## Working on the plugin

Clone the repository and install your clone from its folder:

```sh
git clone https://github.com/ExeQue/lerd-laravel-inspect
lerd plugin install ./lerd-laravel-inspect
```

A plugin installed from a folder shows as not listed and is never updated from the catalog. Remove it and install from the catalog again when you are done.

You can also run a section straight from the clone against any Laravel app, without installing it. Run it from the app's folder:

```sh
cd ~/code/my-app
LERD_SITE_PATH=$PWD LERD_PLUGIN_DIR=~/code/lerd-laravel-inspect \
LERD_PLUGIN_DATA=/tmp/inspect-data LERD_BIN=$(command -v lerd) \
~/code/lerd-laravel-inspect/bin/routes
```

Set `LERD_SURFACE=api` to get the JSON that the tab and the MCP tools get. Send `{"paths":["overview?"]}` on stdin to `bin/batch` to test a batch.

### How the code is laid out

- `bin/inspect` is the only script that runs on the host. Every other `bin/*` entry is a symlink to it, and the name it is called by picks the section. Add a section by adding a symlink, not a new script.
- `php/inspect.php` boots the app and prints one section as JSON. It runs only through `lerd php`, in the site's PHP container, never on the host.
- `ui/` holds the site tab. It talks only to the plugin's own endpoints and bundles its own assets.
- `php/selftest.php` checks credential masking, the `|` filter and where a file comes from.

## Rules a change must keep

The catalog only lists the plugin while these hold, so a pull request that breaks one cannot be merged. The full terms are in [lerd-env/plugins SUBMITTING.md](https://github.com/lerd-env/plugins/blob/main/SUBMITTING.md).

1. **No PHP on the host.** Host code is Python or shell. PHP runs through `lerd php`.
2. **Nothing leaves the machine.** No network calls, analytics or downloads, and no code fetched and run at run time.
3. **Read-only by default.** The MCP tools and CLI commands change nothing. Anything that changes state, such as deleting a file or clearing a cache, is a click in the tab behind a confirmation.
4. **Credentials are masked before they leave PHP.** A new section that shows config, environment values, URLs or connection details goes through the existing masking. Add a check to `php/selftest.php` for any new kind of value.
5. **No new host requirements** without a good reason. `python3` is required. PyYAML is optional and must stay optional.
6. **Writes stay in the plugin's data folder**, apart from the confirmed actions on the site described in the README.

## Code

- Only JSON goes to stdout from `php/inspect.php`. Warnings, deprecations and messages go to stderr, because anything else on stdout breaks the batch endpoint.
- A failing section calls `fail()`, so one broken section in a batch does not take the others with it.
- Values that may be closures, arrays or objects, such as middleware and listeners, go through the existing helpers (`listenerName()`, `listenerFile()`), never straight into `implode()` or a string.
- Keep Laravel 11 and newer working, and the PHP versions those releases run on.
- Keep the index correct. If a section's answer depends on something other than the app's files, it must not be cached as if it did not.
- Match the style of the code around it: PSR-12 for PHP and PEP 8 for Python. Keep diffs small and do not reformat unrelated code.

## Testing

There is no test suite beyond the self-test, so a pull request says how it was tested. Before you open one:

1. Reproduce the bug on `main` first, then show that your branch fixes it.
2. Run the self-test in at least one Laravel app: `cd my-app && lerd php <clone>/php/selftest.php`. It should print `ok, N checks`.
3. Run the sections you touched from the CLI, through `bin/batch`, and in the tab.
4. When you touch booting or output, test on the newest PHP as well (8.5 today), since new deprecations show up there first.
5. Check the syntax: `python3 -m py_compile bin/inspect` and `lerd php -l php/inspect.php`.

In the pull request, list the Laravel and PHP versions you tested on, as [#2](https://github.com/ExeQue/lerd-laravel-inspect/pull/2) and [#5](https://github.com/ExeQue/lerd-laravel-inspect/pull/5) did.

## Docs

- `README.md`: update **What it reads**, **What it changes** and **Network** when a change affects them. The catalog review reads these sections.
- `DOCS.md`: every section, command, tool and setting.
- `SKILL.md`: which MCP tool answers which question, for any new or changed tool.
- `plugin.yaml`: new commands and tools. Screenshots must be PNG, JPEG or WebP, each under 1 MB and at most 2560 px wide, with at most 6 in total.

## Commits and pull requests

Every commit message and every pull request title must follow [Conventional Commits](https://www.conventionalcommits.org). Pull requests are squash-merged, so the title becomes the commit on `main`.

```
<type>(<scope>): <description>

<body>

<footer>
```

- **Type** is one of `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `style`, `build`, `ci`, `chore` or `revert`. Use `feat` for something new a user can see, and `fix` for a bug.
- **Scope** is optional. When you use one, make it the section or area, such as `routes`, `batch`, `config` or `ui`.
- **Description** is imperative and lowercase, with no period at the end: `fix(routes): display closure middleware`, not `Fixed closure middleware.`
- **Body** is optional. Use it to say why, and what the change does that the description cannot.
- **Footer** links issues (`Fixes #4`). A breaking change, such as a removed MCP tool, a renamed command or a dropped Laravel version, adds `!` after the type and a `BREAKING CHANGE:` footer that says what users must do.

Make one change per pull request and link the issue it fixes.
- Do not bump the version in `plugin.yaml`. The maintainer does that when releasing.

## Releases

This section is for the maintainer.

1. Bump `version` in `plugin.yaml` and commit `chore: release x.y.z`.
2. Open a pull request on [lerd-env/plugins](https://github.com/lerd-env/plugins) that moves `commit` in `plugins/laravel-inspect.yaml` to the release commit. Fill in its template and link the previously approved commit.
3. Comment on the merged pull requests with a link to the catalog pull request, so contributors can follow when the release ships.
