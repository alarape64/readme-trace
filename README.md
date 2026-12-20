# readme-trace

Catch broken local links before you push. A screenshot can render on your laptop and disappear on GitHub because you forgot to stage it. A link to `guide.md` can also work on a case-insensitive drive even though the file is named `Guide.md`.

`readme-trace` checks Markdown files offline and reports the source line of each problem. Use `--tracked` to catch files missing from the Git index.

```text
README.md:4: wrong case: 'docs/guide.md' (try 'Guide.md')
README.md:7: untracked: 'assets/screen.png'
docs/Guide.md:9: missing heading: '#instal' (try '#install')
2 Markdown files, 3 local references, 3 findings
```

## Install

Use Python 3.10 or later. Run the following commands from a local checkout in a virtual environment.

```sh
git clone https://github.com/vishalpatel04/readme-trace.git
cd readme-trace
python -m pip install .
readme-trace --tracked .
```

## Check another project

Pass the repository root. Scans include nested Markdown files.

```sh
readme-trace ../my-project
readme-trace --tracked ../my-project
readme-trace --json ../my-project
```

| Option | Behaviour |
| --- | --- |
| Default | Check local targets on disk, including new files |
| `--tracked` | Scan only tracked Markdown and flag targets missing from Git’s index. Reads current file contents, including unstaged edits |
| `--json` | Print counts and a list of findings with file, line, target, reason and suggestion |

Exit code **0** means the check found no problems, **1** means it found broken references, and **2** means the scan could not run. Check the file count when using a new path.

## Try it in a minute

In an empty temporary directory, run these shell commands with the installed checker.

```sh
git init -q
printf '# Setup\n\n[Guide](Guide.md#install)\n' > README.md
printf '# Install\n' > Guide.md
git add README.md
readme-trace --tracked .
```

The checker flags `Guide.md` as untracked. Run `git add Guide.md` and repeat the check. Now change `#install` to `#instal` in the link to see a suggested correction.

## Scope

- Parses inline and reference links, images and tables with markdown-it-py. Skips code examples, raw HTML tags and network destinations.
- Resolves relative paths from each source file and leading slashes from the scan root. Checks exact spelling on every platform. Reports links through symlinks or above the scan root.
- Checks fragments in Markdown targets using a simplified GitHub-style heading rule with numbered duplicates. Custom HTML anchors, emoji and unusual punctuation can differ from GitHub. Line numbers for multiline inline elements are approximate.
- Scans UTF-8 `.md` and `.markdown` files. Skips symlinks and directories named `.git`, `.venv`, `node_modules`, `__pycache__`, `build` or `dist`.

## Contributing

See the [contribution guide](CONTRIBUTING.md) for tests and the [MIT license](LICENSE) for reuse.
