# Open Code CLI

Copy files and folders from GitHub repositories into your project, keep them up to date, and send your local changes back as a pull request.

Use it when you want another repository's source inside your own codebase, where you can edit it, instead of installing it as a package.

## Install

```bash
npm install -g open-code-cli
```

Or run it without installing:

```bash
npx open-code-cli workflow sync.json
```

You need:

- Node.js and Git
- Git access over HTTPS to any private repository you sync
- The [GitHub CLI](https://cli.github.com), signed in with `gh auth login`, to send changes back

## Sync files into your project

Create `sync.json`:

```json
{
  "workflow": [
    {
      "task": "gh_sync",
      "repos": [
        {
          "repo": "locospec/lens-react",
          "branch": "main",
          "sync": true,
          "forkRepo": "your-name/lens-react",
          "files": [
            { "source": "lib", "local": "src/lens-react/lib" }
          ]
        }
      ]
    }
  ]
}
```

Run it from your project's root and pick the repositories to sync:

```bash
open-code-cli workflow sync.json
```

| Field | Required | What it does |
| --- | --- | --- |
| `repo` | Yes | The GitHub repository, as `owner/name` |
| `files` | Yes | Pairs of `source` (a path in the repository) and `local` (a path in your project). Use `/` for the whole repository |
| `branch` | No | The branch to copy from. Default: `main` |
| `sync` | No | Records what was copied, so later runs fetch only when there are new commits. Needed to send changes back. Default: `false` |
| `force` | No | Copies every file again and overwrites your local edits. Default: `false` |
| `forkRepo` | No | The repository your changes are pushed to. It must already exist. If you have write access, use the same value as `repo` |

With `sync` on, the record is kept in `open-code-cli.tracker.json`. Commit this file.

### What happens to your edits

On each sync, every file is compared with the version last copied:

| What changed | Result |
| --- | --- |
| Only the source | The new version is copied |
| Only your copy | Your copy is kept |
| Both, to the same content | Only the record is updated |
| Both, differently | The two are merged by an AI model |

An AI merge needs an [OpenRouter](https://openrouter.ai) key, and sends both versions of the file to the model. Set it up once:

```bash
open-code-cli init-open-router
```

Commit your work before you sync, and review the result. The first sync of a path overwrites files that are already there. When your folder holds files the source does not have, you are asked whether to delete or keep them.

## Send your changes back

```bash
open-code-cli gh-contribute --dry-run
open-code-cli gh-contribute
```

This clones `forkRepo`, copies your local files over it on a new branch, and opens a pull request against `repo`. If the last pull request is still open, it is updated instead. Files you deleted locally are deleted in the pull request too, so start with the dry run.

## Other commands and tasks

`open-code-cli choose-workflow <file>` lets you pick which tasks in a workflow file to run. `workflow` also accepts an `https` URL. A workflow can run shell commands, so only run files you trust.

| Task | What it does |
| --- | --- |
| `gh_sync` | Syncs files from GitHub |
| `prompt` | Asks a question and stores the answer for later tasks |
| `execute` | Runs a shell command |
| `write` | Writes files |
| `npm_install`, `npm_cmd`, `npm_execute` | Install packages and run package commands |
| `ai_merge_file`, `ai_content_merge`, `ai_modify_file` | Merge or change files with an AI model |
| `workflow` | Runs another workflow file |

See [`examples`](./examples) for full workflow files.

## License

[MIT](./LICENSE). Made by [Teurons](https://teurons.com).
