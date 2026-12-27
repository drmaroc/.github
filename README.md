<p align="center">
  <img src=".github/assets/logo.svg" alt="" width="96" height="96">
</p>

<h1 align="center">Dr Maroc GitHub Defaults</h1>

<p align="center">
  Community files, issue forms, pull request template and public profile<br>
  of the <code>drmaroc</code> organization.
</p>

<p align="center">
  <a href=".github/CONTRIBUTING.md"><b>Contributing</b></a> ·
  <a href=".github/SECURITY.md"><b>Security</b></a> ·
  <a href=".github/SUPPORT.md"><b>Support</b></a>
</p>

---

GitHub applies these files to every repository of the organization that has none of its own.

## How it works

```mermaid
flowchart LR
    defaults[".github repository"] -- "issue forms, PR template,<br/>community files" --> check{"Repository has<br/>its own file?"}
    check -- "no" --> inherited["The default applies"]
    check -- "yes" --> own["Its own file applies"]
    defaults -- "profile/README.md" --> profile["Public organization page"]
```

## Repository visibility

GitHub requires the organization-level `.github` repository to be **public**. All other Dr Maroc repositories are private, and they still inherit these defaults: GitHub applies them regardless of the destination repository's visibility.

Links in these files that point to private repositories (for example the wiki) only work for organization members. That is expected, because only members can open issues and pull requests in private repositories.

## README format

Every repository's README has the same shape. Leave out a section that has nothing to say.

1. **Header**, centered: logo, name, one or two lines on what it is, links, badges.
2. **Introduction**: a short paragraph, without a heading.
3. **Why**: what it gives its users, as short points.
4. **How it works**: a Mermaid diagram.
5. **Quick start**: prerequisites, then commands that work when copied.
6. The repository's own sections.
7. **Repository**: a table of its main paths.
8. **Releasing** or **Deploying**.
9. **License**.

The logo is `.github/assets/logo.svg`: a 128 × 128 tile, corner radius 28, `#111827`, with a simple shape in `#f8fafc`
and one accent in `#04b0a1`.

## Repository

| Path | What |
| --- | --- |
| [`profile/README.md`](profile/README.md) | The organization's public page, with the Dr Maroc logo copied from `platform-config` |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE) | Issue forms: epic, feature, story, task, bug, spike, tech debt |
| [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) | Pull request template |
| [`.github/CONTRIBUTING.md`](.github/CONTRIBUTING.md) | How we work on issues and pull requests |
| [`.github/CODE_OF_CONDUCT.md`](.github/CODE_OF_CONDUCT.md) | Code of conduct |
| [`.github/SECURITY.md`](.github/SECURITY.md) | How to report a vulnerability |
| [`.github/SUPPORT.md`](.github/SUPPORT.md) | Which issue form to use |
