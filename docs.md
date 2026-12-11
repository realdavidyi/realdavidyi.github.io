---
layout: page
title: Docs
---

How I built this site, and the Git workflow I used to build it. This was my
final project for CS3921 at the Naval Postgraduate School.

## How the site works

This site is a **static website** hosted free on **GitHub Pages**, through
the GitHub Student Developer Pack.

- **GitHub Pages** hosts any repository named `<username>.github.io` as a
  website. Every push to the `main` branch triggers a new build and
  deployment, which shows up in the repo's **Actions** tab.
- **Jekyll** is the site generator GitHub Pages runs. It turns my Markdown
  files into HTML pages. I never install it locally; GitHub builds the site.
- **Minima** is the Jekyll theme. It supplies the layouts (page templates),
  the header and footer, and the CSS.

### Repository layout

```
realdavidyi.github.io/
├── _config.yml           site settings: title, description, theme, menu
├── _includes/
│   └── footer.html       my footer, which overrides Minima's
├── .gitattributes        forces LF line endings for all text files
├── index.md              homepage
├── about.md              About page
├── research.md           thesis overview
├── reading-list.md       annotated reading list
├── docs.md               this page
└── README.md
```

### Key pieces

- **Front matter.** Every page starts with a block between two `---` lines.
  It isn't displayed; Jekyll reads it as settings. For example,
  `layout: page` picks the theme template and `title: Docs` sets the page
  heading and the menu label.
- **`_config.yml`.** Site-wide settings in YAML (`key: value`, with a
  required space after the colon). `theme: minima` selects the theme, and
  `header_pages` lists which pages appear in the menu and in what order.
- **Theme overrides.** A file in my repo at the same path as a file in the
  theme replaces the theme's version. My `_includes/footer.html` replaces
  Minima's footer, which removed a duplicated name and puts the disclaimer on
  every page.

## My Git workflow

### One-time setup

```bash
git clone https://github.com/realdavidyi/realdavidyi.github.io.git
cd realdavidyi.github.io
git config user.email "<my GitHub noreply address>"
```

- I cloned the repo to a folder **outside OneDrive**, because cloud sync and
  a `.git` folder can conflict.
- The repo is public, so I set a **repo-only** commit email to GitHub's
  private noreply address. Without `--global`, it applies to this repo only.
- The first `git push` opened Git Credential Manager in the browser to sign
  in. It remembers the login after that.

### Every session

```bash
git status                 # check for uncommitted changes
git pull                   # download anything new from GitHub
git log --oneline -5       # show the last 5 commits
```

### Every change: branch, pull request, merge

```bash
git switch -c my-change            # create a branch and switch to it
# ...edit files and save...
git diff                           # review what changed
git add <files>                    # stage the changes
git commit -m "Short description"  # snapshot them locally
git push -u origin my-change       # upload the branch to GitHub
```

Then on GitHub: **Compare & pull request**, review **Files changed**,
**Merge pull request**, and **Delete branch**. Back on my laptop:

```bash
git switch main
git pull                   # download the merge (a "fast-forward")
git branch -d my-change    # delete the local branch
git fetch --prune          # forget the deleted remote branch
```

Working on a branch means `main`, which is the live site, only receives
changes I have reviewed in a pull request.

### Pull requests on this site

| PR | Change |
|---|---|
| #1 | Site config and the Minima theme |
| #2 | Homepage layout and About page |
| #3 | Fixed a duplicate homepage title and set the menu |
| #4 | Research and Reading List pages, plus a whitespace cleanup commit |
| #5 | Custom footer, reading list layout, homepage links |
| #6 | This Docs page |

## Problems I ran into

- **Mixed line endings.** `git diff` showed `^M` at the end of a line. That
  is a carriage return: Windows ends lines with CRLF, Linux with LF. I fixed
  it by setting VS Code to LF and adding a `.gitattributes` file with
  `* text=auto eol=lf`, so Git stores every text file with LF.
- **"pathspec did not match any files."** I ran `git add` before saving the
  file, so it didn't exist on disk yet.
- **Bash wildcards.** I typed file content (`* text=auto eol=lf`) into the
  terminal by mistake. Bash expanded `*` into the names of the files in the
  folder and tried to run the first one as a command.
- **Duplicate homepage title.** GitHub Pages' *titles-from-headings* plugin
  turns a page's first `#` heading into its title when there's no `title:`
  in the front matter. Minima then printed the title as a heading and added
  it to the menu. I moved the greeting into the front matter and limited the
  menu with `header_pages`.
- **Changes not showing up.** Either the Pages build was still running
  (check **Actions**), or the browser was showing a cached page. **Ctrl+F5**
  forces a fresh copy.
- **Truncated PR title.** GitHub cuts PR titles at about 72 characters, so I
  keep commit subject lines short.

## Publishing safely

This site describes research in progress, so I decided up front what can and
cannot be public:

- **Public:** a plain-language overview of my research question, a reading
  list of published papers in my own words, and documentation of this site.
- **Not public:** experimental results and data, code from the prior capstone
  project my research builds on, details of the computing cluster I use, and
  any credentials.
- My commit email is GitHub's private noreply address, not my school email.
