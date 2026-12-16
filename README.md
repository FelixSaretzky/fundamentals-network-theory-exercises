# Fundamentals of Network Theory: Exercises

Hands-on exercise notebooks for _Fundamentals of Network Theory_ (Prof. Dr. Thomas Engel, [SECAN-Lab](https://www.uni.lu/fstm-en/research-groups/security-and-networking-lab/), University of Luxembourg), Winter 2026/27.

**Open the exercises: https://felixsaretzky.github.io/fundamentals-network-theory-exercises/**

> **Status:** Exercises 0, 1, 2, 3 and 4 are online. The session slides of Exercises 2, 3 and 4 are linked on their cards.
>
> Data of Exercises 1 to 3: see `notebooks/public/DATA_SOURCES.md` (Enron email network, MITRE ATT&CK ©2026 The MITRE Corporation; Internet AS graph from SNAP, western US power grid; Zachary's karate club).

## For students

1. Open the link above and choose an exercise. Use Chrome or Firefox on a laptop.
2. The notebook runs entirely in your browser: nothing to install, no account needed. Everyone who opens the link works on their own private copy.
3. Solve the tasks and check your results against the target values stated in the notebook.
4. Export your work often: press `Ctrl+S` (`Cmd+S` on Mac), then open the menu (round button with three lines, top right) → `Export…` → `Python` → `Export notebook source`. Without `Ctrl+S`/`Cmd+S` first, the downloaded file is empty.
5. The downloaded file is always called `notebook.py`. Rename it, e.g. to `exercise00_<lastname>.py`.
6. Submit only this `.py` file on Moodle before the deadline announced there: `Add submission`, upload the file, tick the submission statement and click `Save changes`. Check that the status reads `Submitted for grading`.

**Requirements and common pitfalls**

- Use Chrome or Firefox on a laptop, in a normal window (not private or incognito, not a tablet or phone). Privacy browsers such as Tor or Mullvad block WebAssembly at stricter security levels.
- Reloading or closing the tab loses all your edits, even after `Ctrl+S`/`Cmd+S`. Only the downloaded `.py` file keeps your work.
- Need a break? Press `Ctrl+S`/`Cmd+S`, then menu → `Share` → `Create WebAssembly link`, and keep the link. Opening it later restores your notebook on marimo.app. Optional: work locally, see the box on the exercise site.
- The Stop button does not work on this site. Code that runs forever forces a reload, so export before you run long loops.
- The first load takes a moment while the Python runtime (tens of MB) is downloaded.

## Repository layout

| Path                           | Content                                                                    |
| ------------------------------ | -------------------------------------------------------------------------- |
| `notebooks/`                   | Exercise notebooks, exported in edit mode                                  |
| `apps/`                        | Lecture demos, exported in run mode (code hidden)                          |
| `notebooks/public/`, `apps/public/` | Data and assets, loaded via `mo.notebook_location() / "public" / "file"` |
| `slides/`                      | Session slide decks, finished HTML files. `slides_exercise_NN.html` gets a "Slides" button on the card of `exercise_NN_*.py` |
| `examples/`                    | Generic marimo template examples, not published (the build only reads `notebooks/` and `apps/`) |
| `templates/tailwind.html.j2`   | Index page (title, logos, texts)                                           |
| `.github/scripts/build.py`     | Exports all notebooks to WebAssembly, copies the slide decks and generates the index page |
| `.github/workflows/deploy.yml` | Builds and deploys to GitHub Pages on every push to `main`                 |

## Local preview

```bash
uv run .github/scripts/build.py
python -m http.server -d _site
```

The site is then available at http://localhost:8000.

## Credits

Exercise track by [Dr. Felix Saretzky](https://felixsaretzky.github.io/). Built with [marimo](https://marimo.io), based on the [marimo-gh-pages-template](https://github.com/marimo-team/marimo-gh-pages-template) (Apache-2.0).
